# Разбор на практике: типобезопасный сервер Redfish 🟡

> **Что вы изучите:** как соединить типовое состояние сборщика ответов, токены доступности источников, сериализацию типов размерностей, свёртку состояния здоровья, версионирование схемы и типизированную диспетчеризацию действий в сервер Redfish, который **не может выдать ответ, нарушающий схему**. Это зеркало разбора клиента из [главы 17](ch17-redfish-applied-walkthrough.md).
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) о типизированных командах, обращённых для диспетчеризации действий, [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах полномочий, которые здесь доказывают доступность источника, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) о типах размерностей со стороны сериализации, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) о проверенных границах в обращении «собирай, а не сериализуй», [глава 9](ch09-phantom-types-for-resource-tracking.md) о фантомных типах для версий схемы, [глава 11](ch11-fourteen-tricks-from-the-trenches.md) о приёме 3, `#[non_exhaustive]`, и приёме 4, сборщике с типовым состоянием, [глава 17](ch17-redfish-applied-walkthrough.md) о парном клиенте

## Зеркальная задача

Глава 17 спрашивает: «как правильно **потреблять** Redfish?» Эта глава задаёт
зеркальный вопрос: «как правильно **отдавать** Redfish?»

На стороне клиента опасность в том, что он **доверяет** плохим данным. На стороне
сервера опасность в том, что он **выдаёт** плохие данные, а доверяет им каждый клиент.
Один ответ `GET /redfish/v1/Systems/1` обязан соединить данные из многих источников:

```mermaid
flowchart LR
    subgraph Sources
        SMBIOS["SMBIOS<br/>типы 1 и 17"]
        SDR["Датчики IPMI<br/>(SDR и показания)"]
        SEL["SEL IPMI<br/>(критические события)"]
        PCIe["Пространство<br/>конфигурации PCIe"]
        FW["Таблица версий<br/>прошивки"]
        PWR["Регистр состояния<br/>питания"]
    end

    subgraph Server["Сервер Redfish"]
        Handler["Обработчик GET"]
        Builder["Сборщик<br/>ComputerSystem"]
    end

    SMBIOS -->|"Name, UUID, Serial"| Handler
    SDR -->|"Temperatures, Fans"| Handler
    SEL -->|"Повышение состояния здоровья"| Handler
    PCIe -->|"Связи устройств"| Handler
    FW -->|"Версия BIOS"| Handler
    PWR -->|"PowerState"| Handler
    Handler --> Builder
    Builder -->|".build()"| JSON["Ответ JSON<br/>по схеме"]

    style JSON fill:#c8e6c9,color:#000
    style Builder fill:#e1f5fe,color:#000
```

В C это обработчик на 500 строк, который обращается к шести подсистемам, вручную
собирает дерево JSON через `json_object_set()` и надеется, что все обязательные поля
заполнены. Забыли одно? Ответ нарушает схему Redfish. Ошиблись в единице? Каждый
клиент видит испорченную телеметрию.

```c
// C: задача сборки
json_t *get_computer_system(const char *id) {
    json_t *obj = json_object();
    json_object_set_new(obj, "@odata.type",
        json_string("#ComputerSystem.v1_13_0.ComputerSystem"));

    // 🐛 Забыли задать "Name": схема требует его
    // 🐛 Забыли задать "UUID": схема требует его

    smbios_type1_t *t1 = smbios_get_type1();
    if (t1) {
        json_object_set_new(obj, "Manufacturer",
            json_string(t1->manufacturer));
    }

    json_object_set_new(obj, "PowerState",
        json_string(get_power_state()));  // хотя бы это доступно всегда

    // 🐛 Показание в единицах АЦП, а не в градусах Цельсия: типов нет, поймать нечем
    double cpu_temp = read_sensor(SENSOR_CPU_TEMP);
    // Это число попадёт в тепловой ответ в другом месте...
    // но ничто не связывает его с «градусами Цельсия» на уровне типов

    // 🐛 Состояние здоровья вычислено вручную: забыли состояние блока питания
    json_object_set_new(obj, "Status",
        build_status("Enabled", "OK")); // должно быть "Critical": блок питания отказал

    return obj; // нет 2 обязательных полей, неверное состояние здоровья, сырые единицы
}
```

Четыре ошибки в одном обработчике. На стороне клиента каждая ошибка затрагивает
**одного** клиента. На стороне сервера каждая затрагивает **всех** клиентов,
которые обращаются к этому BMC.

---

## Раздел 1. Типовое состояние сборщика ответа: собирай, а не сериализуй, обращение главы 7

Глава 7 учит «разбирай, а не проверяй»: проверь входные данные один раз и неси
доказательство в типе. Зеркало на стороне сервера — **«собирай, а не сериализуй»**:
строй исходящий ответ через сборщик, который открывает `.build()` только при наличии
всех обязательных полей.

```rust,ignore
use std::marker::PhantomData;

// ──── Отслеживание полей на уровне типов ────

pub struct HasField;
pub struct MissingField;

// ──── Сборщик ответа ────

/// Сборщик ресурса ComputerSystem в Redfish.
/// Параметры типа отслеживают, какие ОБЯЗАТЕЛЬНЫЕ поля уже заданы.
/// Необязательные поля на уровне типов не отслеживаются.
pub struct ComputerSystemBuilder<Name, Uuid, PowerState, Status> {
    // Обязательные поля: отслеживаются на уровне типов
    name: Option<String>,
    uuid: Option<String>,
    power_state: Option<PowerStateValue>,
    status: Option<ResourceStatus>,
    // Необязательные поля: не отслеживаются, задать можно всегда
    manufacturer: Option<String>,
    model: Option<String>,
    serial_number: Option<String>,
    bios_version: Option<String>,
    processor_summary: Option<ProcessorSummary>,
    memory_summary: Option<MemorySummary>,
    _markers: PhantomData<(Name, Uuid, PowerState, Status)>,
}

#[derive(Debug, Clone, serde::Serialize)]
pub enum PowerStateValue { On, Off, PoweringOn, PoweringOff }

#[derive(Debug, Clone, serde::Serialize)]
pub struct ResourceStatus {
    #[serde(rename = "State")]
    pub state: StatusState,
    #[serde(rename = "Health")]
    pub health: HealthValue,
    #[serde(rename = "HealthRollup", skip_serializing_if = "Option::is_none")]
    pub health_rollup: Option<HealthValue>,
}

#[derive(Debug, Clone, Copy, serde::Serialize)]
pub enum StatusState { Enabled, Disabled, Absent, StandbyOffline, Starting }

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, serde::Serialize)]
pub enum HealthValue { OK, Warning, Critical }

#[derive(Debug, Clone, serde::Serialize)]
pub struct ProcessorSummary {
    #[serde(rename = "Count")]
    pub count: u32,
    #[serde(rename = "Status")]
    pub status: ResourceStatus,
}

#[derive(Debug, Clone, serde::Serialize)]
pub struct MemorySummary {
    #[serde(rename = "TotalSystemMemoryGiB")]
    pub total_gib: f64,
    #[serde(rename = "Status")]
    pub status: ResourceStatus,
}

// ──── Конструктор: все поля начинают в MissingField ────

impl ComputerSystemBuilder<MissingField, MissingField, MissingField, MissingField> {
    pub fn new() -> Self {
        ComputerSystemBuilder {
            name: None, uuid: None, power_state: None, status: None,
            manufacturer: None, model: None, serial_number: None,
            bios_version: None, processor_summary: None, memory_summary: None,
            _markers: PhantomData,
        }
    }
}

// ──── Установка обязательных полей: каждая меняет один параметр типа ────

impl<U, P, S> ComputerSystemBuilder<MissingField, U, P, S> {
    pub fn name(self, name: String) -> ComputerSystemBuilder<HasField, U, P, S> {
        ComputerSystemBuilder {
            name: Some(name), uuid: self.uuid,
            power_state: self.power_state, status: self.status,
            manufacturer: self.manufacturer, model: self.model,
            serial_number: self.serial_number, bios_version: self.bios_version,
            processor_summary: self.processor_summary,
            memory_summary: self.memory_summary, _markers: PhantomData,
        }
    }
}

impl<N, P, S> ComputerSystemBuilder<N, MissingField, P, S> {
    pub fn uuid(self, uuid: String) -> ComputerSystemBuilder<N, HasField, P, S> {
        ComputerSystemBuilder {
            name: self.name, uuid: Some(uuid),
            power_state: self.power_state, status: self.status,
            manufacturer: self.manufacturer, model: self.model,
            serial_number: self.serial_number, bios_version: self.bios_version,
            processor_summary: self.processor_summary,
            memory_summary: self.memory_summary, _markers: PhantomData,
        }
    }
}

impl<N, U, S> ComputerSystemBuilder<N, U, MissingField, S> {
    pub fn power_state(self, ps: PowerStateValue)
        -> ComputerSystemBuilder<N, U, HasField, S>
    {
        ComputerSystemBuilder {
            name: self.name, uuid: self.uuid,
            power_state: Some(ps), status: self.status,
            manufacturer: self.manufacturer, model: self.model,
            serial_number: self.serial_number, bios_version: self.bios_version,
            processor_summary: self.processor_summary,
            memory_summary: self.memory_summary, _markers: PhantomData,
        }
    }
}

impl<N, U, P> ComputerSystemBuilder<N, U, P, MissingField> {
    pub fn status(self, status: ResourceStatus)
        -> ComputerSystemBuilder<N, U, P, HasField>
    {
        ComputerSystemBuilder {
            name: self.name, uuid: self.uuid,
            power_state: self.power_state, status: Some(status),
            manufacturer: self.manufacturer, model: self.model,
            serial_number: self.serial_number, bios_version: self.bios_version,
            processor_summary: self.processor_summary,
            memory_summary: self.memory_summary, _markers: PhantomData,
        }
    }
}

// ──── Установка необязательных полей: доступна в любом состоянии ────

impl<N, U, P, S> ComputerSystemBuilder<N, U, P, S> {
    pub fn manufacturer(mut self, m: String) -> Self {
        self.manufacturer = Some(m); self
    }
    pub fn model(mut self, m: String) -> Self {
        self.model = Some(m); self
    }
    pub fn serial_number(mut self, s: String) -> Self {
        self.serial_number = Some(s); self
    }
    pub fn bios_version(mut self, v: String) -> Self {
        self.bios_version = Some(v); self
    }
    pub fn processor_summary(mut self, ps: ProcessorSummary) -> Self {
        self.processor_summary = Some(ps); self
    }
    pub fn memory_summary(mut self, ms: MemorySummary) -> Self {
        self.memory_summary = Some(ms); self
    }
}

// ──── .build() есть ТОЛЬКО когда все обязательные поля в HasField ────

impl ComputerSystemBuilder<HasField, HasField, HasField, HasField> {
    pub fn build(self, id: &str) -> serde_json::Value {
        let mut obj = serde_json::json!({
            "@odata.id": format!("/redfish/v1/Systems/{id}"),
            "@odata.type": "#ComputerSystem.v1_13_0.ComputerSystem",
            "Id": id,
            // Типовое состояние гарантирует Some: .unwrap() здесь безопасен.
            // В рабочем коде лучше .expect("guaranteed by type state").
            "Name": self.name.unwrap(),
            "UUID": self.uuid.unwrap(),
            "PowerState": self.power_state.unwrap(),
            "Status": self.status.unwrap(),
        });

        // Необязательные поля: попадают в ответ только при наличии
        if let Some(m) = self.manufacturer {
            obj["Manufacturer"] = serde_json::json!(m);
        }
        if let Some(m) = self.model {
            obj["Model"] = serde_json::json!(m);
        }
        if let Some(s) = self.serial_number {
            obj["SerialNumber"] = serde_json::json!(s);
        }
        if let Some(v) = self.bios_version {
            obj["BiosVersion"] = serde_json::json!(v);
        }
        // Замечание: .unwrap() у to_value() взят для краткости.
        // Рабочий код должен передавать ошибки сериализации через `?`.
        if let Some(ps) = self.processor_summary {
            obj["ProcessorSummary"] = serde_json::to_value(ps).unwrap();
        }
        if let Some(ms) = self.memory_summary {
            obj["MemorySummary"] = serde_json::to_value(ms).unwrap();
        }

        obj
    }
}

//
// ── Компилятор проверяет полноту ──
//
// ✅ Все обязательные поля заданы: .build() доступен:
// ComputerSystemBuilder::new()
//     .name("PowerEdge R750".into())
//     .uuid("4c4c4544-...".into())
//     .power_state(PowerStateValue::On)
//     .status(ResourceStatus { ... })
//     .manufacturer("Dell".into())        // необязательное: можно задать
//     .build("1")
//
// ❌ Нет поля "Name": ошибка компиляции:
// ComputerSystemBuilder::new()
//     .uuid("4c4c4544-...".into())
//     .power_state(PowerStateValue::On)
//     .status(ResourceStatus { ... })
//     .build("1")
//   ОШИБКА: метод `build` не найден у
//   `ComputerSystemBuilder<MissingField, HasField, HasField, HasField>`
```

**Устранённый класс ошибок:** ответы, нарушающие схему. Обработчик физически не может
сериализовать `ComputerSystem`, не задав каждое обязательное поле. Сообщение компилятора
даже указывает, **какое** поле пропущено: оно прямо в параметре типа, `MissingField`
на месте `Name`.

---

## Раздел 2. Токены доступности источников, токены полномочий из главы 4 в новом повороте

В главах 4 и 17 токены полномочий доказывают **право**: «вызывающему разрешено это
сделать». На стороне сервера тот же приём доказывает **доступность**: «этот источник
данных успешно инициализирован».

Каждая подсистема, к которой обращается BMC, может отказать независимо. Таблицы SMBIOS
могут быть испорчены. Подсистема датчиков может ещё инициализироваться. Обзор шины PCIe
может не уложиться в тайм-аут. Кодируйте каждый случай токеном-доказательством:

```rust,ignore
/// Доказательство, что таблицы SMBIOS успешно разобраны.
/// Выдаёт только функция инициализации SMBIOS.
pub struct SmbiosReady {
    _private: (),
}

/// Доказательство, что подсистема датчиков IPMI отвечает.
pub struct SensorsReady {
    _private: (),
}

/// Доказательство, что обзор шины PCIe завершён.
pub struct PcieReady {
    _private: (),
}

/// Доказательство, что журнал SEL успешно прочитан.
pub struct SelReady {
    _private: (),
}

// ──── Инициализация источников данных ────

pub struct SmbiosTables {
    pub product_name: String,
    pub manufacturer: String,
    pub serial_number: String,
    pub uuid: String,
}

pub struct SensorCache {
    pub cpu_temp: Celsius,
    pub inlet_temp: Celsius,
    pub fan_readings: Vec<(String, Rpm)>,
    pub psu_power: Vec<(String, Watts)>,
}

/// Подробная сводка SEL: состояние здоровья по подсистемам, выведенное из
/// типизированных событий. Строится конвейером потребителя из раздела о SEL
/// главы 7. Заменяет упрощённый `has_critical_events: bool` типизированной
/// детализацией.
pub struct TypedSelSummary {
    pub total_entries: u32,
    pub processor_health: HealthValue,
    pub memory_health: HealthValue,
    pub power_health: HealthValue,
    pub thermal_health: HealthValue,
    pub fan_health: HealthValue,
    pub storage_health: HealthValue,
    pub security_health: HealthValue,
}

pub fn init_smbios() -> Option<(SmbiosReady, SmbiosTables)> {
    // Читаем точку входа SMBIOS, разбираем таблицы...
    // Возвращаем None, если таблиц нет или они испорчены
    Some((
        SmbiosReady { _private: () },
        SmbiosTables {
            product_name: "PowerEdge R750".into(),
            manufacturer: "Dell Inc.".into(),
            serial_number: "SVC1234567".into(),
            uuid: "4c4c4544-004d-5610-804c-b2c04f435031".into(),
        },
    ))
}

pub fn init_sensors() -> Option<(SensorsReady, SensorCache)> {
    // Инициализируем хранилище SDR, читаем все датчики...
    // Возвращаем None, если подсистема IPMI не отвечает
    Some((
        SensorsReady { _private: () },
        SensorCache {
            cpu_temp: Celsius(68.0),
            inlet_temp: Celsius(24.0),
            fan_readings: vec![
                ("Fan1".into(), Rpm(8400)),
                ("Fan2".into(), Rpm(8200)),
            ],
            psu_power: vec![
                ("PSU1".into(), Watts(285.0)),
                ("PSU2".into(), Watts(290.0)),
            ],
        },
    ))
}

pub fn init_sel() -> Option<(SelReady, TypedSelSummary)> {
    // В рабочем коде: читаем записи SEL, разбираем через TryFrom из главы 7,
    // классифицируем через classify_event_health(), сводим через summarize_sel().
    Some((
        SelReady { _private: () },
        TypedSelSummary {
            total_entries: 42,
            processor_health: HealthValue::OK,
            memory_health: HealthValue::OK,
            power_health: HealthValue::OK,
            thermal_health: HealthValue::OK,
            fan_health: HealthValue::OK,
            storage_health: HealthValue::OK,
            security_health: HealthValue::OK,
        },
    ))
}
```

Теперь функции, заполняющие поля сборщика из источника данных, **требуют
соответствующий токен-доказательство**:

```rust,ignore
/// Заполняет поля из SMBIOS. Требует доказательство доступности SMBIOS.
fn populate_from_smbios<P, S>(
    builder: ComputerSystemBuilder<MissingField, MissingField, P, S>,
    _proof: &SmbiosReady,
    tables: &SmbiosTables,
) -> ComputerSystemBuilder<HasField, HasField, P, S> {
    builder
        .name(tables.product_name.clone())
        .uuid(tables.uuid.clone())
        .manufacturer(tables.manufacturer.clone())
        .serial_number(tables.serial_number.clone())
}

/// Запасной путь, когда SMBIOS недоступна: задаёт обязательные поля
/// безопасными значениями.
fn populate_smbios_fallback<P, S>(
    builder: ComputerSystemBuilder<MissingField, MissingField, P, S>,
) -> ComputerSystemBuilder<HasField, HasField, P, S> {
    builder
        .name("Unknown System".into())
        .uuid("00000000-0000-0000-0000-000000000000".into())
}
```

Обработчик выбирает путь по тому, какие токены есть:

```rust,ignore
fn build_computer_system(
    smbios: &Option<(SmbiosReady, SmbiosTables)>,
    power_state: PowerStateValue,
    health: ResourceStatus,
) -> serde_json::Value {
    let builder = ComputerSystemBuilder::new()
        .power_state(power_state)
        .status(health);

    let builder = match smbios {
        Some((proof, tables)) => populate_from_smbios(builder, proof, tables),
        None => populate_smbios_fallback(builder),
    };

    // Оба пути дают HasField для Name и UUID.
    // .build() доступен в любом случае.
    builder.build("1")
}
```

**Устранённый класс ошибок:** обращение к подсистеме, которая не инициализировалась.
Если SMBIOS не разобрана, токена `SmbiosReady` нет, и компилятор ведёт вас по запасному
пути. Проверку `if (smbios != NULL)` забыть нельзя.

### Сочетание токенов источников с примесями возможностей из главы 8

Когда сервер отдаёт несколько видов ресурсов Redfish (ComputerSystem, Chassis, Manager,
Thermal, Power), логика заполнения из источников повторяется в обработчиках. Приём
**примесей** из главы 8 убирает это повторение. Объявите, какие источники есть
у обработчика, и общие реализации сами дадут методы заполнения:

```rust,ignore
/// ── Трейты-ингредиенты из главы 8 для источников данных ──

pub trait HasSmbios {
    fn smbios(&self) -> &(SmbiosReady, SmbiosTables);
}

pub trait HasSensors {
    fn sensors(&self) -> &(SensorsReady, SensorCache);
}

pub trait HasSel {
    fn sel(&self) -> &(SelReady, TypedSelSummary);
}

/// ── Примесь: обработчик с SMBIOS и датчиками получает заполнение идентичности ──

pub trait IdentityMixin: HasSmbios {
    fn populate_identity<P, S>(
        &self,
        builder: ComputerSystemBuilder<MissingField, MissingField, P, S>,
    ) -> ComputerSystemBuilder<HasField, HasField, P, S> {
        let (_, tables) = self.smbios();
        builder
            .name(tables.product_name.clone())
            .uuid(tables.uuid.clone())
            .manufacturer(tables.manufacturer.clone())
            .serial_number(tables.serial_number.clone())
    }
}

/// Реализуется сама для любого типа с возможностью SMBIOS.
impl<T: HasSmbios> IdentityMixin for T {}

/// ── Примесь: обработчик с датчиками и SEL получает свёртку здоровья ──

pub trait HealthMixin: HasSensors + HasSel {
    fn compute_health(&self) -> ResourceStatus {
        let (_, cache) = self.sensors();
        let (_, sel_summary) = self.sel();
        compute_system_health(
            Some(&(SensorsReady { _private: () }, cache.clone())).as_ref(),
            Some(&(SelReady { _private: () }, sel_summary.clone())).as_ref(),
        )
    }
}

impl<T: HasSensors + HasSel> HealthMixin for T {}

/// ── Конкретный обработчик владеет доступными источниками ──

struct FullPlatformHandler {
    smbios: (SmbiosReady, SmbiosTables),
    sensors: (SensorsReady, SensorCache),
    sel: (SelReady, TypedSelSummary),
}

impl HasSmbios  for FullPlatformHandler {
    fn smbios(&self) -> &(SmbiosReady, SmbiosTables) { &self.smbios }
}
impl HasSensors for FullPlatformHandler {
    fn sensors(&self) -> &(SensorsReady, SensorCache) { &self.sensors }
}
impl HasSel     for FullPlatformHandler {
    fn sel(&self) -> &(SelReady, TypedSelSummary) { &self.sel }
}

// FullPlatformHandler автоматически получает:
//   IdentityMixin::populate_identity()   (через HasSmbios)
//   HealthMixin::compute_health()        (через HasSensors + HasSel)
//
// Обработчик SensorsOnlyHandler с HasSensors, но без HasSel,
// получил бы IdentityMixin (если есть SMBIOS), но не HealthMixin.
// Вызов .compute_health() у него даёт ошибку компиляции.
```

Это прямо повторяет приём `BaseBoardController` из главы 8: трейты-ингредиенты
объявляют, что у вас есть, трейты-примеси дают поведение через общие реализации,
а компилятор открывает каждую примесь только при наличии её предпосылок. Новый
источник данных, например `HasNvme`, вместе с примесью `StorageMixin: HasNvme + HasSel`
даёт свёртку здоровья накопителей каждому обработчику с обоими ингредиентами
автоматически.

---

## Раздел 3. Типы размерностей на границе сериализации, глава 6

На стороне клиента, раздел 4 главы 17, типы размерностей не дают **прочитать** обороты
как градусы. На стороне сервера они не дают **записать** обороты в поле градусов.
Это опаснее: неверное значение на сервере расходится по всем клиентам.

```rust,ignore
use serde::Serialize;

// ──── Типы размерностей из главы 6 с поддержкой Serialize ────

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd, Serialize)]
pub struct Celsius(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd, Serialize)]
pub struct Rpm(pub u32);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd, Serialize)]
pub struct Watts(pub f64);

// ──── Элементы теплового ответа Redfish ────
// Типы полей определяют, какая единица допустима в каком свойстве JSON.

#[derive(Serialize)]
#[serde(rename_all = "PascalCase")]
pub struct TemperatureMember {
    pub member_id: String,
    pub name: String,
    pub reading_celsius: Celsius,           // ← обязательно Celsius
    #[serde(skip_serializing_if = "Option::is_none")]
    pub upper_threshold_critical: Option<Celsius>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub upper_threshold_fatal: Option<Celsius>,
    pub status: ResourceStatus,
}

#[derive(Serialize)]
#[serde(rename_all = "PascalCase")]
pub struct FanMember {
    pub member_id: String,
    pub name: String,
    pub reading: Rpm,                       // ← обязательно Rpm
    pub reading_units: &'static str,        // всегда "RPM"
    pub status: ResourceStatus,
}

#[derive(Serialize)]
#[serde(rename_all = "PascalCase")]
pub struct PowerControlMember {
    pub member_id: String,
    pub name: String,
    pub power_consumed_watts: Watts,        // ← обязательно Watts
    #[serde(skip_serializing_if = "Option::is_none")]
    pub power_capacity_watts: Option<Watts>,
    pub status: ResourceStatus,
}

// ──── Сборка теплового ответа из кэша датчиков ────

fn build_thermal_response(
    _proof: &SensorsReady,
    cache: &SensorCache,
) -> serde_json::Value {
    let temps = vec![
        TemperatureMember {
            member_id: "0".into(),
            name: "CPU Temp".into(),
            reading_celsius: cache.cpu_temp,     // Celsius в Celsius ✅
            upper_threshold_critical: Some(Celsius(95.0)),
            upper_threshold_fatal: Some(Celsius(105.0)),
            status: ResourceStatus {
                state: StatusState::Enabled,
                health: if cache.cpu_temp < Celsius(95.0) {
                    HealthValue::OK
                } else {
                    HealthValue::Critical
                },
                health_rollup: None,
            },
        },
        TemperatureMember {
            member_id: "1".into(),
            name: "Inlet Temp".into(),
            reading_celsius: cache.inlet_temp,   // Celsius в Celsius ✅
            upper_threshold_critical: Some(Celsius(42.0)),
            upper_threshold_fatal: None,
            status: ResourceStatus {
                state: StatusState::Enabled,
                health: HealthValue::OK,
                health_rollup: None,
            },
        },

        // ❌ Ошибка компиляции: обороты в поле градусов не поставить
        // TemperatureMember {
        //     reading_celsius: cache.fan_readings[0].1,  // Rpm не Celsius
        //     ...
        // }
    ];

    let fans: Vec<FanMember> = cache.fan_readings.iter().enumerate().map(|(i, (name, rpm))| {
        FanMember {
            member_id: i.to_string(),
            name: name.clone(),
            reading: *rpm,                       // Rpm в Rpm ✅
            reading_units: "RPM",
            status: ResourceStatus {
                state: StatusState::Enabled,
                health: if *rpm > Rpm(1000) { HealthValue::OK } else { HealthValue::Critical },
                health_rollup: None,
            },
        }
    }).collect();

    serde_json::json!({
        "@odata.type": "#Thermal.v1_7_0.Thermal",
        "Temperatures": temps,
        "Fans": fans,
    })
}
```

**Устранённый класс ошибок:** путаница единиц при сериализации. Схема Redfish говорит,
что `ReadingCelsius` задан в градусах Цельсия. Система типов Rust говорит, что
`reading_celsius` обязан быть `Celsius`. Если разработчик случайно передаст `Rpm(8400)`
или `Watts(285.0)`, компилятор поймает это до того, как значение попадёт в JSON.

---

## Раздел 4. Свёртка состояния здоровья как типизированная операция

Поле `Status.Health` в Redfish — это **свёртка**: худшее состояние здоровья среди всех
составляющих. В C это обычно цепочка проверок `if`, которая неизбежно что-то пропускает.
С типизированными перечислениями и `Ord` свёртка становится одной строкой, а компилятор
следит, чтобы каждый источник в неё входил:

```rust,ignore
/// Сводит состояние здоровья из нескольких источников.
/// Ord у HealthValue: OK < Warning < Critical.
/// Возвращает худшее (максимальное) значение.
fn rollup(sources: &[HealthValue]) -> HealthValue {
    sources.iter().copied().max().unwrap_or(HealthValue::OK)
}

/// Вычисляет состояние здоровья системы по всем составляющим.
/// Принимает явные ссылки на каждый источник: вызывающий обязан передать ВСЕ.
fn compute_system_health(
    sensors: Option<&(SensorsReady, SensorCache)>,
    sel: Option<&(SelReady, TypedSelSummary)>,
) -> ResourceStatus {
    let mut inputs = Vec::new();

    // ── Текущие показания датчиков ──
    if let Some((_proof, cache)) = sensors {
        // Здоровье по температуре: сравнение размерностей в градусах
        if cache.cpu_temp > Celsius(95.0) {
            inputs.push(HealthValue::Critical);
        } else if cache.cpu_temp > Celsius(85.0) {
            inputs.push(HealthValue::Warning);
        } else {
            inputs.push(HealthValue::OK);
        }

        // Здоровье вентиляторов: сравнение размерностей в оборотах
        for (_name, rpm) in &cache.fan_readings {
            if *rpm < Rpm(500) {
                inputs.push(HealthValue::Critical);
            } else if *rpm < Rpm(1000) {
                inputs.push(HealthValue::Warning);
            } else {
                inputs.push(HealthValue::OK);
            }
        }

        // Здоровье блоков питания: сравнение размерностей в ваттах
        for (_name, watts) in &cache.psu_power {
            if *watts > Watts(800.0) {
                inputs.push(HealthValue::Critical);
            } else {
                inputs.push(HealthValue::OK);
            }
        }
    }

    // ── Здоровье по подсистемам из SEL, через TypedSelSummary главы 7 ──
    // Здоровье каждой подсистемы выведено полным сопоставлением по всем
    // видам датчиков и вариантам событий. Сведения не потеряны.
    if let Some((_proof, sel_summary)) = sel {
        inputs.push(sel_summary.processor_health);
        inputs.push(sel_summary.memory_health);
        inputs.push(sel_summary.power_health);
        inputs.push(sel_summary.thermal_health);
        inputs.push(sel_summary.fan_health);
        inputs.push(sel_summary.storage_health);
        inputs.push(sel_summary.security_health);
    }

    let health = rollup(&inputs);

    ResourceStatus {
        state: StatusState::Enabled,
        health,
        health_rollup: Some(health),
    }
}
```

**Устранённый класс ошибок:** неполная свёртка состояния здоровья. В C забыть состояние
блока питания в расчёте — молчаливая ошибка: система сообщает «OK», пока блок питания
отказывает. Здесь `compute_system_health` принимает явные ссылки на каждый источник.
Вклад SEL больше не упрощён до `bool`: это семь полей `HealthValue` по подсистемам,
выведенных полным сопоставлением в конвейере потребителя из главы 7. Новый вид датчика
в SEL обязывает классификатор его обработать, новое поле подсистемы обязывает свёртку
его учесть.

---

## Раздел 5. Версионирование схемы фантомными типами, глава 9

Если BMC объявляет `ComputerSystem.v1_13_0`, ответ **обязан** содержать свойства,
появившиеся в этой версии схемы: `LastResetTime` и `BootProgress`. Объявление версии 1.13
без этих полей не проходит проверку Redfish Interop Validator. Маркеры версии на
фантомных типах превращают это в контракт компиляции:

```rust,ignore
use std::marker::PhantomData;

// ──── Маркеры версий схемы ────

pub struct V1_5;
pub struct V1_13;

// ──── Ответ с учётом версии ────

pub struct ComputerSystemResponse<V> {
    pub base: ComputerSystemBase,
    _version: PhantomData<V>,
}

pub struct ComputerSystemBase {
    pub id: String,
    pub name: String,
    pub uuid: String,
    pub power_state: PowerStateValue,
    pub status: ResourceStatus,
    pub manufacturer: Option<String>,
    pub serial_number: Option<String>,
    pub bios_version: Option<String>,
}

// Методы, доступные во всех версиях:
impl<V> ComputerSystemResponse<V> {
    pub fn base_json(&self) -> serde_json::Value {
        serde_json::json!({
            "Id": self.base.id,
            "Name": self.base.name,
            "UUID": self.base.uuid,
            "PowerState": self.base.power_state,
            "Status": self.base.status,
        })
    }
}

// ──── Поля, появившиеся в версии 1.13 ────

/// Дата и время последнего сброса системы.
pub struct LastResetTime(pub String);

/// Сведения о ходе загрузки.
pub struct BootProgress {
    pub last_state: String,
    pub last_state_time: String,
}

impl ComputerSystemResponse<V1_13> {
    /// LastResetTime ОБЯЗАТЕЛЕН начиная с версии 1.13.
    /// Метод есть только у V1_13. Если BMC объявляет 1.13,
    /// а обработчик не вызывает метод, поле пропадает.
    pub fn last_reset_time(&self) -> LastResetTime {
        // Читаем из RTC или регистра метки времени загрузки
        LastResetTime("2026-03-16T08:30:00Z".to_string())
    }

    /// BootProgress ОБЯЗАТЕЛЕН начиная с версии 1.13.
    pub fn boot_progress(&self) -> BootProgress {
        BootProgress {
            last_state: "OSRunning".to_string(),
            last_state_time: "2026-03-16T08:32:00Z".to_string(),
        }
    }

    /// Собирает полный ответ версии 1.13 с полями этой версии.
    pub fn to_json(&self) -> serde_json::Value {
        let mut obj = self.base_json();
        obj["@odata.type"] =
            serde_json::json!("#ComputerSystem.v1_13_0.ComputerSystem");

        let reset_time = self.last_reset_time();
        obj["LastResetTime"] = serde_json::json!(reset_time.0);

        let boot = self.boot_progress();
        obj["BootProgress"] = serde_json::json!({
            "LastState": boot.last_state,
            "LastStateTime": boot.last_state_time,
        });

        obj
    }
}

impl ComputerSystemResponse<V1_5> {
    /// Ответ версии 1.5: без LastResetTime и BootProgress.
    pub fn to_json(&self) -> serde_json::Value {
        let mut obj = self.base_json();
        obj["@odata.type"] =
            serde_json::json!("#ComputerSystem.v1_5_0.ComputerSystem");
        obj
    }

    // Метода last_reset_time() здесь нет.
    // Его вызов даёт ошибку компиляции:
    //   let resp: ComputerSystemResponse<V1_5> = ...;
    //   resp.last_reset_time();
    //   ❌ ОШИБКА: метод `last_reset_time` не найден у
    //            `ComputerSystemResponse<V1_5>`
}
```

**Устранённый класс ошибок:** несовпадение версии схемы. Если BMC настроена объявлять
версию 1.13, берите `ComputerSystemResponse<V1_13>`, и компилятор обеспечит вывод каждого
обязательного в 1.13 поля. Нужна версия 1.5? Смените параметр типа: методы версии 1.13
исчезнут, и в ответ не попадут лишние поля.

---

## Раздел 6. Типизированная диспетчеризация действий, обращение главы 2

В главе 2 приём типизированной команды связывает «запрос» и «ответ» на стороне
**клиента**. На стороне **сервера** тот же приём проверяет входящие тела действий
и выполняет их типобезопасно: направление обратное.

```rust,ignore
use serde::Deserialize;

// ──── Трейт действия: зеркало трейта IpmiCmd из главы 2 ────

/// Действие Redfish: среда разбирает Params из тела POST,
/// затем вызывает execute(). Если JSON не совпадает с Params, разбор
/// не проходит, и execute() никогда не получает неверного ввода.
pub trait RedfishAction {
    /// Ожидаемая структура тела JSON.
    type Params: serde::de::DeserializeOwned;
    /// Результат выполнения действия.
    type Result: serde::Serialize;

    fn execute(&self, params: Self::Params) -> Result<Self::Result, RedfishError>;
}

#[derive(Debug)]
pub enum RedfishError {
    InvalidPayload(String),
    ActionFailed(String),
}

// ──── ComputerSystem.Reset ────

pub struct ComputerSystemReset;

#[derive(Debug, Deserialize)]
pub enum ResetType {
    On,
    ForceOff,
    GracefulShutdown,
    GracefulRestart,
    ForceRestart,
    ForceOn,
    PushPowerButton,
}

#[derive(Debug, Deserialize)]
#[serde(rename_all = "PascalCase")]
pub struct ResetParams {
    pub reset_type: ResetType,
}

impl RedfishAction for ComputerSystemReset {
    type Params = ResetParams;
    type Result = ();

    fn execute(&self, params: ResetParams) -> Result<(), RedfishError> {
        match params.reset_type {
            ResetType::GracefulShutdown => {
                // Отправляем ACPI-команду выключения хосту
                println!("Initiating ACPI shutdown");
                Ok(())
            }
            ResetType::ForceOff => {
                // Принудительно снимаем питание хоста
                println!("Forcing power off");
                Ok(())
            }
            ResetType::On | ResetType::ForceOn => {
                println!("Powering on");
                Ok(())
            }
            ResetType::GracefulRestart => {
                println!("ACPI restart");
                Ok(())
            }
            ResetType::ForceRestart => {
                println!("Forced restart");
                Ok(())
            }
            ResetType::PushPowerButton => {
                println!("Simulating power button press");
                Ok(())
            }
            // Сопоставление полное: пропущенный вариант компилятор поймает
        }
    }
}

// ──── Manager.ResetToDefaults ────

pub struct ManagerResetToDefaults;

#[derive(Debug, Deserialize)]
pub enum ResetToDefaultsType {
    ResetAll,
    PreserveNetworkAndUsers,
    PreserveNetwork,
}

#[derive(Debug, Deserialize)]
#[serde(rename_all = "PascalCase")]
pub struct ResetToDefaultsParams {
    pub reset_to_defaults_type: ResetToDefaultsType,
}

impl RedfishAction for ManagerResetToDefaults {
    type Params = ResetToDefaultsParams;
    type Result = ();

    fn execute(&self, params: ResetToDefaultsParams) -> Result<(), RedfishError> {
        match params.reset_to_defaults_type {
            ResetToDefaultsType::ResetAll => {
                println!("Full factory reset");
                Ok(())
            }
            ResetToDefaultsType::PreserveNetworkAndUsers => {
                println!("Reset preserving network + users");
                Ok(())
            }
            ResetToDefaultsType::PreserveNetwork => {
                println!("Reset preserving network config");
                Ok(())
            }
        }
    }
}

// ──── Обобщённый диспетчер действий ────

fn dispatch_action<A: RedfishAction>(
    action: &A,
    raw_body: &str,
) -> Result<A::Result, RedfishError> {
    // Разбор проверяет структуру тела.
    // Если JSON не совпадает с A::Params, разбор не проходит
    // и execute() не вызывается.
    let params: A::Params = serde_json::from_str(raw_body)
        .map_err(|e| RedfishError::InvalidPayload(e.to_string()))?;

    action.execute(params)
}

// ── Применение ──

fn handle_reset_action(body: &str) -> Result<(), RedfishError> {
    // Типобезопасно: ResetParams проверяет serde до вызова execute()
    dispatch_action(&ComputerSystemReset, body)?;
    Ok(())

    // Неверный JSON: {"ResetType": "Explode"}
    // → ошибка serde: "unknown variant `Explode`"
    // → execute() не вызывается

    // Нет поля: {}
    // → ошибка serde: "missing field `ResetType`"
    // → execute() не вызывается
}
```

**Устранённые классы ошибок:**
- **Неверное тело действия:** serde отклоняет неизвестные варианты перечисления и отсутствующие поля до вызова `execute()`. Ручные цепочки `if (body["ResetType"] == ...)` не нужны.
- **Необработанный вариант:** `match params.reset_type` полный, и новый вариант `ResetType` обязывает обновить каждый обработчик действия.
- **Путаница типов:** `ComputerSystemReset` ожидает `ResetParams`, а `ManagerResetToDefaults` ожидает `ResetToDefaultsParams`. Система трейтов не даёт передать параметры одного действия обработчику другого.

---

## Раздел 7. Всё вместе: обработчик GET

Полный обработчик, соединяющий все шесть разделов в один ответ по схеме:

```rust,ignore
/// Полный обработчик GET /redfish/v1/Systems/1.
///
/// Каждое обязательное поле обеспечено типовым состоянием сборщика.
/// Каждый источник данных закрыт токеном доступности.
/// Каждая единица закреплена своим типом размерности.
/// Каждый вход состояния здоровья попадает в типизированную свёртку.
fn handle_get_computer_system(
    smbios: &Option<(SmbiosReady, SmbiosTables)>,
    sensors: &Option<(SensorsReady, SensorCache)>,
    sel: &Option<(SelReady, TypedSelSummary)>,
    power_state: PowerStateValue,
    bios_version: Option<String>,
) -> serde_json::Value {
    // ── 1. Свёртка здоровья, раздел 4 ──
    // Сводит здоровье из датчиков и SEL в один типизированный статус
    let health = compute_system_health(
        sensors.as_ref(),
        sel.as_ref(),
    );

    // ── 2. Типовое состояние сборщика, раздел 1 ──
    let builder = ComputerSystemBuilder::new()
        .power_state(power_state)
        .status(health);

    // ── 3. Токены доступности источников, раздел 2 ──
    let builder = match smbios {
        Some((proof, tables)) => {
            // SMBIOS доступна: заполняем из оборудования
            populate_from_smbios(builder, proof, tables)
        }
        None => {
            // SMBIOS недоступна: безопасные значения
            populate_smbios_fallback(builder)
        }
    };

    // ── 4. Необязательное обогащение из датчиков, раздел 3 ──
    let builder = if let Some((_proof, cache)) = sensors {
        builder
            .processor_summary(ProcessorSummary {
                count: 2,
                status: ResourceStatus {
                    state: StatusState::Enabled,
                    health: if cache.cpu_temp < Celsius(95.0) {
                        HealthValue::OK
                    } else {
                        HealthValue::Critical
                    },
                    health_rollup: None,
                },
            })
    } else {
        builder
    };

    let builder = match bios_version {
        Some(v) => builder.bios_version(v),
        None => builder,
    };

    // ── 5. Сборка, раздел 1 ──
    // .build() доступен, потому что оба пути, с SMBIOS и без,
    // дают HasField для Name и UUID. Компилятор это проверил.
    builder.build("1")
}

// ──── Запуск сервера ────

fn main() {
    // Инициализируем все источники данных: каждый возвращает токен доступности
    let smbios = init_smbios();
    let sensors = init_sensors();
    let sel = init_sel();

    // Моделируем вызов обработчика
    let response = handle_get_computer_system(
        &smbios,
        &sensors,
        &sel,
        PowerStateValue::On,
        Some("2.10.1".into()),
    );

    // Замечание: .unwrap() взят для краткости, в рабочем коде ошибки обрабатывают.
    println!("{}", serde_json::to_string_pretty(&response).unwrap());
}
```

**Ожидаемый вывод:**

```json
{
  "@odata.id": "/redfish/v1/Systems/1",
  "@odata.type": "#ComputerSystem.v1_13_0.ComputerSystem",
  "Id": "1",
  "Name": "PowerEdge R750",
  "UUID": "4c4c4544-004d-5610-804c-b2c04f435031",
  "PowerState": "On",
  "Status": {
    "State": "Enabled",
    "Health": "OK",
    "HealthRollup": "OK"
  },
  "Manufacturer": "Dell Inc.",
  "SerialNumber": "SVC1234567",
  "BiosVersion": "2.10.1",
  "ProcessorSummary": {
    "Count": 2,
    "Status": {
      "State": "Enabled",
      "Health": "OK"
    }
  }
}
```

### Что доказывает компилятор на стороне сервера

| # | Класс ошибок | Как предотвращён | Приём, раздел |
|---|-----------|-------------------|-------------------|
| 1 | Нет обязательного поля в ответе | `.build()` требует, чтобы все маркеры типового состояния были `HasField` | Типовое состояние сборщика, раздел 1 |
| 2 | Обращение к отказавшей подсистеме | Токены доступности источников закрывают доступ к данным | Токены полномочий, раздел 2 |
| 3 | Нет запасного пути для недоступного источника | Обе ветви `match`, при наличии и при отсутствии, обязаны дать `HasField` | Типовое состояние и полное сопоставление, раздел 2 |
| 4 | Неверная единица в поле JSON | `reading_celsius: Celsius` не равно `Rpm` и `Watts` | Типы размерностей, раздел 3 |
| 5 | Неполная свёртка здоровья | `compute_system_health` принимает явные ссылки на источники, а SEL даёт `HealthValue` по подсистемам через `TypedSelSummary` главы 7 | Типизированная сигнатура и полное сопоставление, раздел 4 |
| 6 | Несовпадение версии схемы | У `ComputerSystemResponse<V1_13>` есть `last_reset_time()`, у `V1_5` нет | Фантомные типы, раздел 5 |
| 7 | Принято неверное тело действия | serde отклоняет неизвестные и отсутствующие поля до `execute()` | Типизированная диспетчеризация действий, раздел 6 |
| 8 | Не обработан вариант действия | `match params.reset_type` полный | Полнота перечисления, раздел 6 |
| 9 | Параметры одного действия попали в чужой обработчик | `RedfishAction::Params` — ассоциированный тип | Типизированные команды в обратном направлении, раздел 6 |

**Суммарные затраты при работе: ноль.** Маркеры сборщика, токены доступности,
фантомные типы версий и newtype размерностей исчезают при компиляции. Полученный JSON
совпадает с версией на C, написанной вручную, но без девяти классов ошибок.

---

## Зеркало: карта приёмов клиента и сервера

| Забота | Клиент, глава 17 | Сервер, эта глава |
|---------|---------------|----------------------|
| **Направление границы** | Вход: JSON в типизированные значения | Выход: типизированные значения в JSON |
| **Основной принцип** | «Разбирай, а не проверяй» | «Собирай, а не сериализуй» |
| **Полнота полей** | `TryFrom` проверяет наличие обязательных полей | Типовое состояние сборщика открывает `.build()` при наличии обязательных полей |
| **Безопасность единиц** | `Celsius` не равно `Rpm` при чтении | `Celsius` не равно `Rpm` при записи |
| **Права и доступность** | Токены полномочий закрывают запросы | Токены доступности закрывают доступ к источникам |
| **Источники данных** | Один источник, BMC | Несколько источников: SMBIOS, датчики, SEL, PCIe и другие |
| **Версия схемы** | Фантомные типы не дают обратиться к неподдерживаемым полям | Фантомные типы обязывают выдать поля, обязательные для версии |
| **Действия** | Клиент отправляет типизированный POST действия | Сервер проверяет и выполняет через трейт `RedfishAction` |
| **Здоровье** | Читает и доверяет `Status.Health` | Вычисляет `Status.Health` типизированной свёрткой |
| **Распространение отказа** | Один плохой разбор даёт ошибку одного клиента | Одна плохая сериализация даёт неверные данные всем клиентам |

Две главы складываются в целую историю. Глава 17: «каждый ответ, который я потребляю,
проверен типами». Эта глава: «каждый ответ, который я отдаю, проверен типами».
Одни и те же приёмы работают в обоих направлениях: системе типов безразлично, на каком
конце провода вы находитесь.

## Главное

1. **«Собирай, а не сериализуй»** — зеркало принципа «разбирай, а не проверяй» на стороне сервера: применяйте типовое состояние сборщика, чтобы `.build()` существовал только при наличии всех обязательных полей.
2. **Токены доступности источников доказывают инициализацию**: тот же приём токенов полномочий из главы 4, применённый к готовности источника данных.
3. **Типы размерностей защищают и производителя, и потребителя**: положить `Rpm` в поле `ReadingCelsius` даёт ошибку компиляции, а не жалобу клиента.
4. **Свёртка здоровья — типизированная операция**: `Ord` у `HealthValue` и явные ссылки на источники дают компилятору возможность поймать «забыли состояние блока питания».
5. **Версионирование схемы на уровне типов**: фантомные параметры делают поля конкретной версии видимыми и невидимыми при компиляции.
6. **Диспетчеризация действий обращает приём главы 2**: serde разбирает тело в типизированную структуру `Params`, а полное сопоставление вариантов перечисления обязывает обновить каждый обработчик при появлении нового `ResetType`.
7. **Ошибки на стороне сервера расходятся по всем клиентам**: поэтому корректность при компиляции на стороне производителя важнее, чем на стороне потребителя.

---
