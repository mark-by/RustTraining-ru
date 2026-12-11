# Упражнения 🟡

> **Что вы изучите:** практику применения приёмов correct-by-construction к реальным задачам оборудования: команды администрирования NVMe, автоматы обновления прошивки, конвейеры датчиков, фантомные типы PCIe, проверки состояния по нескольким протоколам и диагностические протоколы с типизацией сессий.
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) к упражнению 1, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) к упражнению 2, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) к упражнению 3, [глава 9](ch09-phantom-types-for-resource-tracking.md) к упражнению 4, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) к упражнению 5

## Задачи для практики

### Упражнение 1: команда администрирования NVMe, типизированные команды

Спроектируйте типизированный интерфейс команд администрирования NVMe:

- `Identify` → `IdentifyResponse` с моделью, серийным номером и версией прошивки
- `GetLogPage` → `SmartLog` с температурой, доступным резервом и числом прочитанных блоков
- `GetFeature` → ответ, зависящий от функции

Требования:
1. Тип команды определяет тип ответа
2. Без диспетчеризации при работе: только статическая
3. Добавьте newtype `NamespaceId`, который не даёт смешать идентификатор пространства имён с другими `u32`

**Подсказка:** повторите форму трейта `IpmiCmd` из главы 2, но с константами NVMe.

<details>
<summary>Пример решения, упражнение 1</summary>

```rust,ignore
use std::io;

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct NamespaceId(pub u32);

#[derive(Debug, Clone, PartialEq)]
pub struct IdentifyResponse {
    pub model: String,
    pub serial: String,
    pub firmware_rev: String,
}

#[derive(Debug, Clone, PartialEq)]
pub struct SmartLog {
    pub temperature_kelvin: u16,
    pub available_spare_pct: u8,
    pub data_units_read: u64,
}

#[derive(Debug, Clone, PartialEq)]
pub struct ArbitrationFeature {
    pub high_priority_weight: u8,
    pub medium_priority_weight: u8,
    pub low_priority_weight: u8,
}

/// Основной приём: ассоциированный тип фиксирует ответ каждой команды.
pub trait NvmeAdminCmd {
    type Response;
    fn opcode(&self) -> u8;
    fn nsid(&self) -> Option<NamespaceId>;
    fn parse_response(&self, raw: &[u8]) -> io::Result<Self::Response>;
}

pub struct Identify { pub nsid: NamespaceId }

impl NvmeAdminCmd for Identify {
    type Response = IdentifyResponse;
    fn opcode(&self) -> u8 { 0x06 }
    fn nsid(&self) -> Option<NamespaceId> { Some(self.nsid) }
    fn parse_response(&self, raw: &[u8]) -> io::Result<IdentifyResponse> {
        if raw.len() < 12 {
            return Err(io::Error::new(io::ErrorKind::InvalidData, "too short"));
        }
        Ok(IdentifyResponse {
            model: String::from_utf8_lossy(&raw[0..4]).trim().to_string(),
            serial: String::from_utf8_lossy(&raw[4..8]).trim().to_string(),
            firmware_rev: String::from_utf8_lossy(&raw[8..12]).trim().to_string(),
        })
    }
}

pub struct GetLogPage { pub log_id: u8 }

impl NvmeAdminCmd for GetLogPage {
    type Response = SmartLog;
    fn opcode(&self) -> u8 { 0x02 }
    fn nsid(&self) -> Option<NamespaceId> { None }
    fn parse_response(&self, raw: &[u8]) -> io::Result<SmartLog> {
        if raw.len() < 11 {
            return Err(io::Error::new(io::ErrorKind::InvalidData, "too short"));
        }
        Ok(SmartLog {
            temperature_kelvin: u16::from_le_bytes([raw[0], raw[1]]),
            available_spare_pct: raw[2],
            data_units_read: u64::from_le_bytes(raw[3..11].try_into().unwrap()),
        })
    }
}

pub struct GetFeature { pub feature_id: u8 }

impl NvmeAdminCmd for GetFeature {
    type Response = ArbitrationFeature;
    fn opcode(&self) -> u8 { 0x0A }
    fn nsid(&self) -> Option<NamespaceId> { None }
    fn parse_response(&self, raw: &[u8]) -> io::Result<ArbitrationFeature> {
        if raw.len() < 3 {
            return Err(io::Error::new(io::ErrorKind::InvalidData, "too short"));
        }
        Ok(ArbitrationFeature {
            high_priority_weight: raw[0],
            medium_priority_weight: raw[1],
            low_priority_weight: raw[2],
        })
    }
}

/// Статическая диспетчеризация: компилятор мономорфизирует по типу команды.
pub struct NvmeController;

impl NvmeController {
    pub fn execute<C: NvmeAdminCmd>(&self, cmd: &C) -> io::Result<C::Response> {
        // Собираем SQE по cmd.opcode() и cmd.nsid(),
        // отправляем в SQ, ждём запись в CQ, затем:
        let raw = self.submit_and_read(cmd.opcode())?;
        cmd.parse_response(&raw)
    }

    fn submit_and_read(&self, _opcode: u8) -> io::Result<Vec<u8>> {
        // Рабочая реализация работает с /dev/nvme0
        Ok(vec![0; 512])
    }
}
```

**Главное:**
- `NamespaceId(u32)` не даёт смешать идентификатор пространства имён с произвольными `u32`.
- `NvmeAdminCmd::Response` работает как «индекс типа»: `execute()` возвращает ровно `C::Response`.
- Диспетчеризация полностью статическая: без `Box<dyn ...>`, без приведения типов при работе.

</details>

### Упражнение 2: автомат обновления прошивки, типовое состояние

Смоделируйте жизненный цикл обновления прошивки BMC:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Uploading : begin_upload()
    Uploading --> Uploading : send_chunk(data)
    Uploading --> Verifying : finish_upload()
    Uploading --> Idle : abort()
    Verifying --> Applying : verify() ✅ и токен VerifiedImage
    Verifying --> Idle : verify() ❌ или abort()
    Applying --> Rebooting : apply(token)
    Rebooting --> Complete : reboot_complete()
    Complete --> [*]

    note right of Applying : abort() нет: необратимо
    note right of Verifying : VerifiedImage это токен-доказательство
```

Требования:
1. Каждое состояние — отдельный тип
2. Загрузка начинается только из `Idle`
3. Проверка требует завершённой загрузки
4. Применение возможно только после успешной проверки: принимает токен-доказательство `VerifiedImage`
5. После применения остаётся только перезагрузка
6. Метод `abort()` доступен в `Uploading` и `Verifying`, но не в `Applying`: там уже поздно

**Подсказка:** соедините типовое состояние из главы 5 с токенами полномочий из главы 4.

<details>
<summary>Пример решения, упражнение 2</summary>

```rust,ignore
// --- Типы состояний ---
// Решение: здесь состояние хранится внутри (`_state: S`), а не через
// `PhantomData<S>`, как в главе 5. Так состояние может нести данные:
// `Uploading { bytes_sent: usize }` отслеживает прогресс. Берите `PhantomData`,
// когда состояние только маркер нулевого размера, и храните внутри, когда
// состоянию нужны данные при работе.
pub struct Idle;
pub struct Uploading { bytes_sent: usize }  // не ZST: несёт данные прогресса
pub struct Verifying;
pub struct Applying;
pub struct Rebooting;
pub struct Complete;

/// Токен-доказательство: создаётся только внутри verify().
pub struct VerifiedImage { _private: () }

pub struct FwUpdate<S> {
    bmc_addr: String,
    _state: S,
}

impl FwUpdate<Idle> {
    pub fn new(bmc_addr: &str) -> Self {
        FwUpdate { bmc_addr: bmc_addr.to_string(), _state: Idle }
    }
    pub fn begin_upload(self) -> FwUpdate<Uploading> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Uploading { bytes_sent: 0 } }
    }
}

impl FwUpdate<Uploading> {
    pub fn send_chunk(mut self, chunk: &[u8]) -> Self {
        self._state.bytes_sent += chunk.len();
        self
    }
    pub fn finish_upload(self) -> FwUpdate<Verifying> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Verifying }
    }
    /// Прерывание доступно во время загрузки: возвращает в Idle.
    pub fn abort(self) -> FwUpdate<Idle> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Idle }
    }
}

impl FwUpdate<Verifying> {
    /// При успехе возвращает следующее состояние И токен-доказательство VerifiedImage.
    pub fn verify(self) -> Result<(FwUpdate<Applying>, VerifiedImage), FwUpdate<Idle>> {
        // В рабочем коде: проверка CRC, подписи, совместимости
        let token = VerifiedImage { _private: () };
        Ok((
            FwUpdate { bmc_addr: self.bmc_addr, _state: Applying },
            token,
        ))
    }
    /// Прерывание доступно во время проверки.
    pub fn abort(self) -> FwUpdate<Idle> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Idle }
    }
}

impl FwUpdate<Applying> {
    /// Расходует доказательство VerifiedImage: без проверки применить нельзя.
    /// Метода abort() здесь НЕТ: когда прошивка уже пишется, это опасно.
    pub fn apply(self, _proof: VerifiedImage) -> FwUpdate<Rebooting> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Rebooting }
    }
}

impl FwUpdate<Rebooting> {
    pub fn wait_for_reboot(self) -> FwUpdate<Complete> {
        FwUpdate { bmc_addr: self.bmc_addr, _state: Complete }
    }
}

impl FwUpdate<Complete> {
    pub fn version(&self) -> &str { "2.1.0" }
}

// Применение:
// let fw = FwUpdate::new("192.168.1.100")
//     .begin_upload()
//     .send_chunk(b"image_data")
//     .finish_upload();
// let (fw, proof) = fw.verify().map_err(|_| "verify failed")?;
// let fw = fw.apply(proof).wait_for_reboot();
// println!("New version: {}", fw.version());
```

**Главное:**
- `abort()` есть только у `FwUpdate<Uploading>` и `FwUpdate<Verifying>`. Вызов у
  `FwUpdate<Applying>` даёт **ошибку компиляции**, а не проверку при работе.
- У `VerifiedImage` закрытое поле, поэтому создать его может только `verify()`.
- `apply()` расходует токен-доказательство: пропустить проверку нельзя.

</details>

### Упражнение 3: конвейер показаний датчиков, анализ размерностей

Постройте полный конвейер датчика:

1. Задайте newtype: `RawAdc`, `Celsius`, `Fahrenheit`, `Volts`, `Millivolts`, `Watts`
2. Реализуйте `From<Celsius> for Fahrenheit` и обратное преобразование
3. Создайте `impl Mul<Amperes, Output=Watts> for Volts` по формуле P = V × I
4. Постройте обобщённую проверку `Threshold<T>`
5. Соберите конвейер: АЦП, калибровка, проверка порога, результат

Компилятор должен отклонять сравнение `Celsius` с `Volts`, сложение `Watts` с `Rpm`
и передачу `Millivolts` туда, где нужны `Volts`.

<details>
<summary>Пример решения, упражнение 3</summary>

```rust,ignore
use std::ops::{Add, Sub, Mul};

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct RawAdc(pub u16);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Celsius(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Fahrenheit(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Volts(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Millivolts(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Amperes(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Watts(pub f64);

// --- Безопасные преобразования ---
impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self { Fahrenheit(c.0 * 9.0 / 5.0 + 32.0) }
}
impl From<Fahrenheit> for Celsius {
    fn from(f: Fahrenheit) -> Self { Celsius((f.0 - 32.0) * 5.0 / 9.0) }
}
impl From<Millivolts> for Volts {
    fn from(mv: Millivolts) -> Self { Volts(mv.0 / 1000.0) }
}
impl From<Volts> for Millivolts {
    fn from(v: Volts) -> Self { Millivolts(v.0 * 1000.0) }
}

// --- Арифметика типов одной единицы ---
// Замечание: складывать абсолютные температуры, 25 °C + 30 °C, физически
// сомнительно. Строгий подход с newtype для разности температур описан
// в главе 6. Здесь для упражнения всё упрощено.
impl Add for Celsius {
    type Output = Celsius;
    fn add(self, rhs: Self) -> Celsius { Celsius(self.0 + rhs.0) }
}
impl Sub for Celsius {
    type Output = Celsius;
    fn sub(self, rhs: Self) -> Celsius { Celsius(self.0 - rhs.0) }
}

// P = V × I: умножение разных единиц
impl Mul<Amperes> for Volts {
    type Output = Watts;
    fn mul(self, rhs: Amperes) -> Watts { Watts(self.0 * rhs.0) }
}

// --- Обобщённая проверка порогов ---
// Упражнение 3 расширяет Threshold из главы 6: результат ThresholdResult<T>
// несёт показание, вызвавшее срабатывание. Это развитие простого
// перечисления ThresholdResult { Normal, Warning, Critical } из главы 6.
pub enum ThresholdResult<T> {
    Normal(T),
    Warning(T),
    Critical(T),
}

pub struct Threshold<T> {
    pub warning: T,
    pub critical: T,
}

// Обобщённая реализация: годится для любой единицы с PartialOrd.
impl<T: PartialOrd + Copy> Threshold<T> {
    pub fn check(&self, reading: T) -> ThresholdResult<T> {
        if reading >= self.critical {
            ThresholdResult::Critical(reading)
        } else if reading >= self.warning {
            ThresholdResult::Warning(reading)
        } else {
            ThresholdResult::Normal(reading)
        }
    }
}
// Теперь `Threshold<Rpm>`, `Threshold<Volts>` и прочие работают сами.

// --- Конвейер: АЦП, калибровка, порог, результат ---
pub struct CalibrationParams {
    pub scale: f64,  // единиц АЦП на °C
    pub offset: f64, // °C при АЦП 0
}

pub fn calibrate(raw: RawAdc, params: &CalibrationParams) -> Celsius {
    Celsius(raw.0 as f64 / params.scale + params.offset)
}

pub fn sensor_pipeline(
    raw: RawAdc,
    params: &CalibrationParams,
    threshold: &Threshold<Celsius>,
) -> ThresholdResult<Celsius> {
    let temp = calibrate(raw, params);
    threshold.check(temp)
}

// Безопасность при компиляции: эти строки НЕ скомпилируются:
// let _ = Celsius(25.0) + Volts(12.0);   // ОШИБКА: несовпадение типов
// let _: Millivolts = Volts(1.0);         // ОШИБКА: неявного приведения нет
// let _ = Watts(100.0) + Rpm(3000);       // ОШИБКА: несовпадение типов
```

**Главное:**
- Каждая физическая единица — отдельный тип, смешать их случайно нельзя.
- `Mul<Amperes> for Volts` даёт `Watts` и записывает P = V × I в систему типов.
- Преобразования `From` явные: мВ в В, °C в °F.
- `Threshold<Celsius>` принимает только `Celsius`: проверить по нему обороты нельзя.

</details>

### Упражнение 4: обход возможностей PCIe, фантомные типы и проверенная граница

Смоделируйте связный список возможностей PCIe:

1. `RawCapability`: непроверенные байты из пространства конфигурации
2. `ValidCapability`: разобранные и проверенные значения, через `TryFrom`
3. У каждого вида возможности (MSI, MSI-X, PCIe Express, Power Management) своё
   расположение регистров, помеченное фантомным типом
4. Обход списка возвращает итератор значений `ValidCapability`

**Подсказка:** соедините проверенные границы из главы 7 с фантомными типами из главы 9.

<details>
<summary>Пример решения, упражнение 4</summary>

```rust,ignore
use std::marker::PhantomData;

// --- Фантомные маркеры видов возможностей ---
pub struct Msi;
pub struct MsiX;
pub struct PciExpress;
pub struct PowerMgmt;

// Идентификаторы возможностей PCI из спецификации
const CAP_ID_PM:   u8 = 0x01;
const CAP_ID_MSI:  u8 = 0x05;
const CAP_ID_PCIE: u8 = 0x10;
const CAP_ID_MSIX: u8 = 0x11;

/// Непроверенные байты: могут быть мусором.
#[derive(Debug)]
pub struct RawCapability {
    pub id: u8,
    pub next_ptr: u8,
    pub data: Vec<u8>,
}

/// Проверенная возможность с меткой типа.
#[derive(Debug)]
pub struct ValidCapability<Kind> {
    id: u8,
    next_ptr: u8,
    data: Vec<u8>,
    _kind: PhantomData<Kind>,
}

// --- TryFrom: граница разбора вместо проверки ---
impl TryFrom<RawCapability> for ValidCapability<PowerMgmt> {
    type Error = &'static str;
    fn try_from(raw: RawCapability) -> Result<Self, Self::Error> {
        if raw.id != CAP_ID_PM { return Err("not a PM capability"); }
        if raw.data.len() < 2 { return Err("PM data too short"); }
        Ok(ValidCapability {
            id: raw.id, next_ptr: raw.next_ptr,
            data: raw.data, _kind: PhantomData,
        })
    }
}

impl TryFrom<RawCapability> for ValidCapability<Msi> {
    type Error = &'static str;
    fn try_from(raw: RawCapability) -> Result<Self, Self::Error> {
        if raw.id != CAP_ID_MSI { return Err("not an MSI capability"); }
        if raw.data.len() < 6 { return Err("MSI data too short"); }
        Ok(ValidCapability {
            id: raw.id, next_ptr: raw.next_ptr,
            data: raw.data, _kind: PhantomData,
        })
    }
}

// (Похожие реализации TryFrom для MsiX и PciExpress опущены для краткости)

// --- Доступ к полям: только у правильной возможности ---
impl ValidCapability<PowerMgmt> {
    pub fn pm_control(&self) -> u16 {
        u16::from_le_bytes([self.data[0], self.data[1]])
    }
}

impl ValidCapability<Msi> {
    pub fn message_control(&self) -> u16 {
        u16::from_le_bytes([self.data[0], self.data[1]])
    }
    pub fn vectors_requested(&self) -> u32 {
        1 << ((self.message_control() >> 1) & 0x07)
    }
}

impl ValidCapability<MsiX> {
    pub fn table_size(&self) -> u16 {
        (u16::from_le_bytes([self.data[0], self.data[1]]) & 0x07FF) + 1
    }
}

// --- Обходчик: перебирает связный список ---
pub struct CapabilityWalker<'a> {
    config_space: &'a [u8],
    next_ptr: u8,
}

impl<'a> CapabilityWalker<'a> {
    pub fn new(config_space: &'a [u8]) -> Self {
        // Указатель на первую возможность лежит по смещению 0x34
        let first_ptr = if config_space.len() > 0x34 {
            config_space[0x34]
        } else { 0 };
        CapabilityWalker { config_space, next_ptr: first_ptr }
    }
}

impl<'a> Iterator for CapabilityWalker<'a> {
    type Item = RawCapability;
    fn next(&mut self) -> Option<RawCapability> {
        if self.next_ptr == 0 { return None; }
        let off = self.next_ptr as usize;
        if off + 2 > self.config_space.len() { return None; }
        let id = self.config_space[off];
        let next = self.config_space[off + 1];
        let end = if next > 0 { next as usize } else {
            (off + 16).min(self.config_space.len())
        };
        let data = self.config_space[off + 2..end].to_vec();
        self.next_ptr = next;
        Some(RawCapability { id, next_ptr: next, data })
    }
}

// Применение:
// for raw_cap in CapabilityWalker::new(&config_space) {
//     if let Ok(pm) = ValidCapability::<PowerMgmt>::try_from(raw_cap) {
//         println!("PM control: 0x{:04X}", pm.pm_control());
//     }
// }
```

**Главное:**
- Переход `RawCapability` → `ValidCapability<Kind>` и есть граница разбора вместо проверки.
- `pm_control()` есть только у `ValidCapability<PowerMgmt>`: вызов у возможности MSI
  даёт ошибку компиляции.
- Итератор `CapabilityWalker` выдаёт сырые возможности, а вызывающий проверяет
  нужные ему через `TryFrom`.

</details>

### Упражнение 5: проверка состояния по нескольким протоколам, примеси возможностей

Создайте среду проверки состояния:

1. Задайте трейты-ингредиенты: `HasIpmi`, `HasRedfish`, `HasNvmeCli`, `HasGpio`
2. Создайте трейты-примеси:
   - `ThermalHealthMixin` с требованиями `HasIpmi` и `HasGpio`: читает температуры и проверяет сигналы тревоги
   - `StorageHealthMixin` с требованием `HasNvmeCli`: проверяет данные SMART
   - `BmcHealthMixin` с требованиями `HasIpmi` и `HasRedfish`: сверяет данные BMC из двух источников
3. Постройте `FullPlatformController`, реализующий все ингредиенты
4. Постройте `StorageOnlyController`, реализующий только `HasNvmeCli`
5. Убедитесь, что `StorageOnlyController` получает `StorageHealthMixin`, но не остальные

<details>
<summary>Пример решения, упражнение 5</summary>

```rust,ignore
// --- Трейты-ингредиенты ---
pub trait HasIpmi {
    fn ipmi_read_sensor(&self, id: u8) -> f64;
}
pub trait HasRedfish {
    fn redfish_get(&self, path: &str) -> String;
}
pub trait HasNvmeCli {
    fn nvme_smart_log(&self, dev: &str) -> SmartData;
}
pub trait HasGpio {
    fn gpio_read_alert(&self, pin: u8) -> bool;
}

pub struct SmartData {
    pub temperature_kelvin: u16,
    pub spare_pct: u8,
}

// --- Трейты-примеси с общими реализациями ---
pub trait ThermalHealthMixin: HasIpmi + HasGpio {
    fn thermal_check(&self) -> ThermalStatus {
        let temp = self.ipmi_read_sensor(0x01);
        let alert = self.gpio_read_alert(12);
        ThermalStatus { temperature: temp, alert_active: alert }
    }
}
impl<T: HasIpmi + HasGpio> ThermalHealthMixin for T {}

pub trait StorageHealthMixin: HasNvmeCli {
    fn storage_check(&self) -> StorageStatus {
        let smart = self.nvme_smart_log("/dev/nvme0");
        StorageStatus {
            temperature_ok: smart.temperature_kelvin < 343, // 70 °C
            spare_ok: smart.spare_pct > 10,
        }
    }
}
impl<T: HasNvmeCli> StorageHealthMixin for T {}

pub trait BmcHealthMixin: HasIpmi + HasRedfish {
    fn bmc_health(&self) -> BmcStatus {
        let ipmi_temp = self.ipmi_read_sensor(0x01);
        let rf_temp = self.redfish_get("/Thermal/Temperatures/0");
        BmcStatus { ipmi_temp, redfish_temp: rf_temp, consistent: true }
    }
}
impl<T: HasIpmi + HasRedfish> BmcHealthMixin for T {}

pub struct ThermalStatus { pub temperature: f64, pub alert_active: bool }
pub struct StorageStatus { pub temperature_ok: bool, pub spare_ok: bool }
pub struct BmcStatus { pub ipmi_temp: f64, pub redfish_temp: String, pub consistent: bool }

// --- Полная платформа: все ингредиенты дают все три примеси ---
pub struct FullPlatformController;

impl HasIpmi for FullPlatformController {
    fn ipmi_read_sensor(&self, _id: u8) -> f64 { 42.0 }
}
impl HasRedfish for FullPlatformController {
    fn redfish_get(&self, _path: &str) -> String { "42.0".into() }
}
impl HasNvmeCli for FullPlatformController {
    fn nvme_smart_log(&self, _dev: &str) -> SmartData {
        SmartData { temperature_kelvin: 310, spare_pct: 95 }
    }
}
impl HasGpio for FullPlatformController {
    fn gpio_read_alert(&self, _pin: u8) -> bool { false }
}

// --- Только накопитель: один HasNvmeCli даёт только StorageHealthMixin ---
pub struct StorageOnlyController;

impl HasNvmeCli for StorageOnlyController {
    fn nvme_smart_log(&self, _dev: &str) -> SmartData {
        SmartData { temperature_kelvin: 315, spare_pct: 80 }
    }
}

// StorageOnlyController автоматически получает storage_check().
// Вызов thermal_check() или bmc_health() у него даёт ОШИБКУ КОМПИЛЯЦИИ.
```

**Главное:**
- Общая реализация `impl<T: HasIpmi + HasGpio> ThermalHealthMixin for T {}` даёт примесь
  любому типу, реализующему оба ингредиента.
- `StorageOnlyController` реализует только `HasNvmeCli`, поэтому компилятор даёт ему
  `StorageHealthMixin`, но отклоняет `thermal_check()` и `bmc_health()`. Проверок
  при работе не нужно.
- Новая примесь, например `NetworkHealthMixin: HasRedfish + HasGpio`, это один трейт
+ и одна общая реализация: существующие контроллеры подхватят её, если подходят.

</details>

### Упражнение 6: диагностический протокол с типизацией сессий, одноразовость и типовое состояние

Спроектируйте диагностическую сессию с одноразовыми токенами выполнения тестов:

1. `DiagSession` начинает в состоянии `Setup`
2. Переход в `Running` выдаёт `N` токенов выполнения, по одному на тест
3. Каждый `TestToken` расходуется при запуске теста: повторный запуск того же теста невозможен
4. Когда все токены израсходованы, сессия переходит в `Complete`
5. Отчёт создаётся только в состоянии `Complete`

**Дополнительно:** примените константный параметр `N`, чтобы число оставшихся тестов
отслеживалось на уровне типов.

<details>
<summary>Пример решения, упражнение 6</summary>

```rust,ignore
// --- Типы состояний ---
pub struct Setup;
pub struct Running;
pub struct Complete;

/// Одноразовый токен теста. НЕ Clone, НЕ Copy: расходуется при применении.
pub struct TestToken {
    test_name: String,
}

#[derive(Debug)]
pub struct TestResult {
    pub test_name: String,
    pub passed: bool,
}

pub struct DiagSession<S> {
    name: String,
    results: Vec<TestResult>,
    _state: S,
}

impl DiagSession<Setup> {
    pub fn new(name: &str) -> Self {
        DiagSession {
            name: name.to_string(),
            results: Vec::new(),
            _state: Setup,
        }
    }

    /// Переход в Running выдаёт по одному токену на каждый тест.
    pub fn start(self, test_names: &[&str]) -> (DiagSession<Running>, Vec<TestToken>) {
        let tokens = test_names.iter()
            .map(|n| TestToken { test_name: n.to_string() })
            .collect();
        (
            DiagSession {
                name: self.name,
                results: Vec::new(),
                _state: Running,
            },
            tokens,
        )
    }
}

impl DiagSession<Running> {
    /// Расходует токен на один тест. Перемещение не даёт запустить тест дважды.
    pub fn run_test(mut self, token: TestToken) -> Self {
        let passed = true; // рабочий код запускает настоящую диагностику
        self.results.push(TestResult {
            test_name: token.test_name,
            passed,
        });
        self
    }

    /// Переход в Complete.
    ///
    /// **Замечание:** решение НЕ проверяет, что все токены израсходованы:
    /// `finish()` можно вызвать, когда часть токенов ещё не применена.
    /// Такие токены просто уничтожаются, они не помечены `#[must_use]`.
    /// Для полной проверки при компиляции нужен вариант с константным
    /// параметром из раздела «Дополнительно»: там `finish()` доступен
    /// только у `DiagSession<Running, 0>`.
    pub fn finish(self) -> DiagSession<Complete> {
        DiagSession {
            name: self.name,
            results: self.results,
            _state: Complete,
        }
    }
}

impl DiagSession<Complete> {
    /// Отчёт доступен ТОЛЬКО в состоянии Complete.
    pub fn report(&self) -> String {
        let total = self.results.len();
        let passed = self.results.iter().filter(|r| r.passed).count();
        format!("{}: {}/{} passed", self.name, passed, total)
    }
}

// Применение:
// let session = DiagSession::new("GPU stress");
// let (mut session, tokens) = session.start(&["vram", "compute", "thermal"]);
// for token in tokens {
//     session = session.run_test(token);
// }
// let session = session.finish();
// println!("{}", session.report());  // "GPU stress: 3/3 passed"
//
// // Эти строки НЕ скомпилируются:
// // session.run_test(used_token);  →  ОШИБКА: применение перемещённого значения
// // running_session.report();      →  ОШИБКА: у DiagSession<Running> нет метода report
```

**Главное:**
- `TestToken` не `Clone` и не `Copy`: `run_test(token)` его перемещает, поэтому повторный
  запуск того же теста даёт ошибку компиляции.
- `report()` есть только у `DiagSession<Complete>`: получить его в середине прогона нельзя.
- Вариант **Дополнительно** применяет `DiagSession<Running, N>` с константными параметрами:
  `run_test` возвращает `DiagSession<Running, {N-1}>`, а `finish` доступен только
  у `DiagSession<Running, 0>`. Так все токены обязательно израсходованы до завершения.

</details>

## Главное

1. **Практика на реальных протоколах**: NVMe, обновление прошивки, конвейеры датчиков и PCIe — настоящие задачи для этих приёмов.
2. **Каждое упражнение связано с главой**: перед решением повторите приём по перекрёстной ссылке.
3. **Решения спрятаны в раскрывающихся блоках**: попробуйте решить сами, прежде чем открывать решение.
4. **Упражнение 5 складывает приёмы вместе**: проверка по нескольким протоколам соединяет типизированные команды, типы размерностей и проверенные границы.
5. **Типизация сессий, упражнение 6, это передний край**: она проверяет порядок сообщений между каналами и расширяет типовое состояние на распределённые системы.

---
