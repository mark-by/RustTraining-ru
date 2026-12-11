# Разбор на практике: типобезопасный клиент Redfish 🟡

> **Что вы изучите:** как соединить сессии с типовым состоянием, токены полномочий, навигацию по ресурсам с фантомными типами, анализ размерностей, проверенные границы, типовое состояние сборщика и одноразовые типы в полный клиент Redfish без затрат при работе. Каждое нарушение протокола даёт ошибку компиляции.
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) о типизированных командах, [глава 3](ch03-single-use-types-cryptographic-guarantee.md) об одноразовых типах, [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах полномочий, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о типовом состоянии, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) о типах размерностей, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) о проверенных границах, [глава 9](ch09-phantom-types-for-resource-tracking.md) о фантомных типах, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) об интеграции с IPMI, [глава 11](ch11-fourteen-tricks-from-the-trenches.md) о приёме 4, сборщике с типовым состоянием

## Почему Redfish заслуживает своей главы

Глава 10 соединяет основные приёмы вокруг IPMI, протокола на уровне байтов. Но большинство
платформ BMC теперь дают **Redfish** REST API вместе с IPMI или вместо него. А Redfish
приносит свои источники ошибок:

| Опасность | Пример | Последствие |
|--------|---------|-------------|
| Неверный URI | `GET /redfish/v1/Chassis/1/Processors`, неверный родитель | Ответ 404 или молча неверные данные |
| Действие не в том состоянии питания | `Reset(ForceOff)` у уже выключенной системы | BMC вернёт ошибку или, хуже, столкнётся с другой операцией |
| Нет прав | Код уровня оператора вызывает `Manager.ResetToDefaults` | Ответ 403 в рабочей среде и замечание аудита безопасности |
| Неполный PATCH | В теле PATCH нет обязательного атрибута BIOS | Молчаливое отсутствие эффекта или частичная порча конфигурации |
| Непроверенная прошивка | `SimpleUpdate` вызван до проверки целостности образа | BMC выведен из строя |
| Несовпадение версии схемы | Обращение к `LastResetTime` на BMC версии 1.5, поле появилось в 1.13 | Поле `null` и паника при работе |
| Путаница единиц в телеметрии | Сравнение температуры на входе в °C с потреблением в Вт | Бессмысленные решения по порогам |

В C, Python или Rust без типов всё это предотвращают только дисциплина и тесты.
Эта глава превращает нарушения в **ошибки компиляции**.

## Клиент Redfish без типов

Типичный клиент Redfish выглядит так:

```rust,ignore
use std::collections::HashMap;

struct RedfishClient {
    base_url: String,
    token: Option<String>,
}

impl RedfishClient {
    fn get(&self, path: &str) -> Result<serde_json::Value, String> {
        // ... HTTP GET ...
        Ok(serde_json::json!({})) // заглушка
    }

    fn patch(&self, path: &str, body: &serde_json::Value) -> Result<(), String> {
        // ... HTTP PATCH ...
        Ok(()) // заглушка
    }

    fn post_action(&self, path: &str, body: &serde_json::Value) -> Result<(), String> {
        // ... HTTP POST ...
        Ok(()) // заглушка
    }
}

fn check_thermal(client: &RedfishClient) -> Result<(), String> {
    let resp = client.get("/redfish/v1/Chassis/1/Thermal")?;

    // 🐛 А это поле всегда есть? Что если BMC вернёт null?
    let cpu_temp = resp["Temperatures"][0]["ReadingCelsius"]
        .as_f64().unwrap();

    let fan_rpm = resp["Fans"][0]["Reading"]
        .as_f64().unwrap();

    // 🐛 Сравнение °C с оборотами: оба значения f64
    if cpu_temp > fan_rpm {
        println!("thermal issue");
    }

    // 🐛 Это правильный путь? Проверки при компиляции нет.
    client.post_action(
        "/redfish/v1/Systems/1/Actions/ComputerSystem.Reset",
        &serde_json::json!({"ResetType": "ForceOff"})
    )?;

    Ok(())
}
```

Код «работает», пока не перестанет. Каждый `unwrap()` может дать панику, каждый строковый
путь — непроверенное допущение, а путаницу единиц не видно вовсе.

---

## Раздел 1. Жизненный цикл сессии, типовое состояние из главы 5

У сессии Redfish строгий жизненный цикл: подключение, аутентификация, работа, закрытие.
Кодируйте каждое состояние отдельным типом.

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connected : connect(host)
    Connected --> Authenticated : login(user, pass)
    Authenticated --> Authenticated : get() / patch() / post_action()
    Authenticated --> Closed : logout()
    Closed --> [*]

    note right of Authenticated : вызовы API есть только здесь
    note right of Connected : get() даёт ошибку компиляции
```

```rust,ignore
use std::marker::PhantomData;

// ──── Состояния сессии ────

pub struct Disconnected;
pub struct Connected;
pub struct Authenticated;

pub struct RedfishSession<S> {
    base_url: String,
    auth_token: Option<String>,
    _state: PhantomData<S>,
}

impl RedfishSession<Disconnected> {
    pub fn new(host: &str) -> Self {
        RedfishSession {
            base_url: format!("https://{}", host),
            auth_token: None,
            _state: PhantomData,
        }
    }

    /// Переход Disconnected → Connected.
    /// Проверяет доступность корня службы.
    pub fn connect(self) -> Result<RedfishSession<Connected>, RedfishError> {
        // GET /redfish/v1: проверяем корень службы
        println!("Connecting to {}/redfish/v1", self.base_url);
        Ok(RedfishSession {
            base_url: self.base_url,
            auth_token: None,
            _state: PhantomData,
        })
    }
}

impl RedfishSession<Connected> {
    /// Переход Connected → Authenticated.
    /// Создаёт сессию через POST /redfish/v1/SessionService/Sessions.
    pub fn login(
        self,
        user: &str,
        _pass: &str,
    ) -> Result<(RedfishSession<Authenticated>, LoginToken), RedfishError> {
        // POST /redfish/v1/SessionService/Sessions
        println!("Authenticated as {}", user);
        let token = "X-Auth-Token-abc123".to_string();
        Ok((
            RedfishSession {
                base_url: self.base_url,
                auth_token: Some(token),
                _state: PhantomData,
            },
            LoginToken { _private: () },
        ))
    }
}

impl RedfishSession<Authenticated> {
    /// Доступно только у аутентифицированной сессии.
    fn http_get(&self, path: &str) -> Result<serde_json::Value, RedfishError> {
        let _url = format!("{}{}", self.base_url, path);
        // ... HTTP GET с заголовком auth_token ...
        Ok(serde_json::json!({})) // заглушка
    }

    fn http_patch(
        &self,
        path: &str,
        body: &serde_json::Value,
    ) -> Result<serde_json::Value, RedfishError> {
        let _url = format!("{}{}", self.base_url, path);
        let _ = body;
        Ok(serde_json::json!({})) // заглушка
    }

    fn http_post(
        &self,
        path: &str,
        body: &serde_json::Value,
    ) -> Result<serde_json::Value, RedfishError> {
        let _url = format!("{}{}", self.base_url, path);
        let _ = body;
        Ok(serde_json::json!({})) // заглушка
    }

    /// Переход Authenticated → Closed: сессия расходуется.
    pub fn logout(self) {
        // DELETE /redfish/v1/SessionService/Sessions/{id}
        println!("Session closed");
        // self израсходован: применить сессию после закрытия нельзя
    }
}

// Вызов http_get у неаутентифицированной сессии:
//
//   let session = RedfishSession::new("bmc01").connect()?;
//   session.http_get("/redfish/v1/Systems");
//   ❌ ОШИБКА: метод `http_get` не найден у `RedfishSession<Connected>`

#[derive(Debug)]
pub enum RedfishError {
    ConnectionFailed(String),
    AuthenticationFailed(String),
    HttpError { status: u16, message: String },
    ValidationError(String),
}

impl std::fmt::Display for RedfishError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::ConnectionFailed(msg) => write!(f, "connection failed: {msg}"),
            Self::AuthenticationFailed(msg) => write!(f, "auth failed: {msg}"),
            Self::HttpError { status, message } =>
                write!(f, "HTTP {status}: {message}"),
            Self::ValidationError(msg) => write!(f, "validation: {msg}"),
        }
    }
}
```

**Устранённый класс ошибок:** запросы в отключённой или неаутентифицированной сессии.
Метода просто нет, и проверку при работе забыть нельзя.

---

## Раздел 2. Токены прав, токены полномочий из главы 4

Redfish определяет четыре уровня прав: `Login`, `ConfigureComponents`, `ConfigureManager`
и `ConfigureSelf`. Вместо проверки прав при работе кодируйте их типами-доказательствами
нулевого размера.

```rust,ignore
// ──── Токены прав нулевого размера ────

/// Доказательство права Login.
/// Выдаётся при успешном входе: это единственный способ его получить.
pub struct LoginToken { _private: () }

/// Доказательство права ConfigureComponents.
/// Получить можно только при аутентификации уровня администратора.
pub struct ConfigureComponentsToken { _private: () }

/// Доказательство права ConfigureManager: обновление прошивки и подобное.
pub struct ConfigureManagerToken { _private: () }

// Расширим вход так, чтобы он возвращал токены прав по роли:

impl RedfishSession<Connected> {
    /// Вход администратора: возвращает все токены прав.
    pub fn login_admin(
        self,
        user: &str,
        pass: &str,
    ) -> Result<(
        RedfishSession<Authenticated>,
        LoginToken,
        ConfigureComponentsToken,
        ConfigureManagerToken,
    ), RedfishError> {
        let (session, login_tok) = self.login(user, pass)?;
        Ok((
            session,
            login_tok,
            ConfigureComponentsToken { _private: () },
            ConfigureManagerToken { _private: () },
        ))
    }

    /// Вход оператора: возвращает только Login и ConfigureComponents.
    pub fn login_operator(
        self,
        user: &str,
        pass: &str,
    ) -> Result<(
        RedfishSession<Authenticated>,
        LoginToken,
        ConfigureComponentsToken,
    ), RedfishError> {
        let (session, login_tok) = self.login(user, pass)?;
        Ok((
            session,
            login_tok,
            ConfigureComponentsToken { _private: () },
        ))
    }

    /// Вход только на чтение: возвращает только токен Login.
    pub fn login_readonly(
        self,
        user: &str,
        pass: &str,
    ) -> Result<(RedfishSession<Authenticated>, LoginToken), RedfishError> {
        self.login(user, pass)
    }
}
```

Теперь требования к правам входят в сигнатуру функции:

```rust,ignore
# use std::marker::PhantomData;
# pub struct Authenticated;
# pub struct RedfishSession<S> { base_url: String, auth_token: Option<String>, _state: PhantomData<S> }
# pub struct LoginToken { _private: () }
# pub struct ConfigureComponentsToken { _private: () }
# pub struct ConfigureManagerToken { _private: () }
# #[derive(Debug)] pub enum RedfishError { HttpError { status: u16, message: String } }

/// Тепловые данные читает любой с правом Login.
fn get_thermal(
    session: &RedfishSession<Authenticated>,
    _proof: &LoginToken,
) -> Result<serde_json::Value, RedfishError> {
    // GET /redfish/v1/Chassis/1/Thermal
    Ok(serde_json::json!({})) // заглушка
}

/// Смена порядка загрузки требует ConfigureComponents.
fn set_boot_order(
    session: &RedfishSession<Authenticated>,
    _proof: &ConfigureComponentsToken,
    order: &[&str],
) -> Result<(), RedfishError> {
    let _ = order;
    // PATCH /redfish/v1/Systems/1
    Ok(())
}

/// Сброс к заводским настройкам требует ConfigureManager.
fn reset_to_defaults(
    session: &RedfishSession<Authenticated>,
    _proof: &ConfigureManagerToken,
) -> Result<(), RedfishError> {
    // POST .../Actions/Manager.ResetToDefaults
    Ok(())
}

// Код оператора вызывает reset_to_defaults:
//
//   let (session, login, configure) = session.login_operator("op", "pass")?;
//   reset_to_defaults(&session, &???);
//   ❌ ОШИБКА: ConfigureManagerToken нет, оператору это недоступно
```

**Устранённый класс ошибок:** повышение прав. Вход уровня оператора физически не может
породить `ConfigureManagerToken`, и компилятор не даст сослаться на него.
Затрат при работе нет: в скомпилированном файле этих токенов не существует.

---

## Раздел 3. Навигация по ресурсам с типами, фантомные типы из главы 9

Ресурсы Redfish образуют дерево. Кодирование иерархии типами не даёт собрать
недопустимый URI:

```mermaid
graph TD
    SR[ServiceRoot] --> Systems
    SR --> Chassis
    SR --> Managers
    SR --> UpdateService
    Systems --> CS[ComputerSystem]
    CS --> Processors
    CS --> Memory
    CS --> Bios
    Chassis --> Ch1[Chassis Instance]
    Ch1 --> Thermal
    Ch1 --> Power
    Managers --> Mgr[Manager Instance]
```

```rust,ignore
use std::marker::PhantomData;

// ──── Маркеры видов ресурсов ────

pub struct ServiceRoot;
pub struct SystemsCollection;
pub struct ComputerSystem;
pub struct ChassisCollection;
pub struct ChassisInstance;
pub struct ThermalResource;
pub struct PowerResource;
pub struct BiosResource;
pub struct ManagersCollection;
pub struct ManagerInstance;
pub struct UpdateServiceResource;

// ──── Типизированный путь к ресурсу ────

pub struct RedfishPath<R> {
    uri: String,
    _resource: PhantomData<R>,
}

impl RedfishPath<ServiceRoot> {
    pub fn root() -> Self {
        RedfishPath {
            uri: "/redfish/v1".to_string(),
            _resource: PhantomData,
        }
    }

    pub fn systems(&self) -> RedfishPath<SystemsCollection> {
        RedfishPath {
            uri: format!("{}/Systems", self.uri),
            _resource: PhantomData,
        }
    }

    pub fn chassis(&self) -> RedfishPath<ChassisCollection> {
        RedfishPath {
            uri: format!("{}/Chassis", self.uri),
            _resource: PhantomData,
        }
    }

    pub fn managers(&self) -> RedfishPath<ManagersCollection> {
        RedfishPath {
            uri: format!("{}/Managers", self.uri),
            _resource: PhantomData,
        }
    }

    pub fn update_service(&self) -> RedfishPath<UpdateServiceResource> {
        RedfishPath {
            uri: format!("{}/UpdateService", self.uri),
            _resource: PhantomData,
        }
    }
}

impl RedfishPath<SystemsCollection> {
    pub fn system(&self, id: &str) -> RedfishPath<ComputerSystem> {
        RedfishPath {
            uri: format!("{}/{}", self.uri, id),
            _resource: PhantomData,
        }
    }
}

impl RedfishPath<ComputerSystem> {
    pub fn bios(&self) -> RedfishPath<BiosResource> {
        RedfishPath {
            uri: format!("{}/Bios", self.uri),
            _resource: PhantomData,
        }
    }
}

impl RedfishPath<ChassisCollection> {
    pub fn instance(&self, id: &str) -> RedfishPath<ChassisInstance> {
        RedfishPath {
            uri: format!("{}/{}", self.uri, id),
            _resource: PhantomData,
        }
    }
}

impl RedfishPath<ChassisInstance> {
    pub fn thermal(&self) -> RedfishPath<ThermalResource> {
        RedfishPath {
            uri: format!("{}/Thermal", self.uri),
            _resource: PhantomData,
        }
    }

    pub fn power(&self) -> RedfishPath<PowerResource> {
        RedfishPath {
            uri: format!("{}/Power", self.uri),
            _resource: PhantomData,
        }
    }
}

impl RedfishPath<ManagersCollection> {
    pub fn manager(&self, id: &str) -> RedfishPath<ManagerInstance> {
        RedfishPath {
            uri: format!("{}/{}", self.uri, id),
            _resource: PhantomData,
        }
    }
}

impl<R> RedfishPath<R> {
    pub fn uri(&self) -> &str {
        &self.uri
    }
}

// ── Применение ──

fn build_paths() {
    let root = RedfishPath::root();

    // ✅ Допустимая навигация
    let thermal = root.chassis().instance("1").thermal();
    assert_eq!(thermal.uri(), "/redfish/v1/Chassis/1/Thermal");

    let bios = root.systems().system("1").bios();
    assert_eq!(bios.uri(), "/redfish/v1/Systems/1/Bios");

    // ❌ Ошибка компиляции: у ServiceRoot нет метода .thermal()
    // root.thermal();

    // ❌ Ошибка компиляции: у SystemsCollection нет метода .bios()
    // root.systems().bios();

    // ❌ Ошибка компиляции: у ChassisInstance нет метода .bios()
    // root.chassis().instance("1").bios();
}
```

**Устранённый класс ошибок:** неверные URI, переход к дочернему ресурсу, которого нет
под данным родителем. Иерархия проверяется структурно: к `Thermal` ведёт только путь
`Chassis` → экземпляр → `Thermal`.

---

## Раздел 4. Типизированное чтение телеметрии, типизированные команды и анализ размерностей из глав 2 и 6

Соедините типизированные пути с типами размерностей, чтобы компилятор знал единицу
каждого показания:

```rust,ignore
use std::marker::PhantomData;

// ──── Типы размерностей, глава 6 ────

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Celsius(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Rpm(pub u32);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Watts(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Volts(pub f64);

// ──── Типизированный GET в Redfish: приём главы 2 для REST ────

/// Вид ресурса Redfish определяет тип разобранного ответа.
pub trait RedfishResource {
    type Response;
    fn parse(json: &serde_json::Value) -> Result<Self::Response, RedfishError>;
}

// ──── Проверенный тепловой ответ, глава 7 ────

#[derive(Debug)]
pub struct ValidThermalResponse {
    pub temperatures: Vec<TemperatureReading>,
    pub fans: Vec<FanReading>,
}

#[derive(Debug)]
pub struct TemperatureReading {
    pub name: String,
    pub reading: Celsius,           // ← тип размерности, а не f64
    pub upper_critical: Celsius,
    pub status: HealthStatus,
}

#[derive(Debug)]
pub struct FanReading {
    pub name: String,
    pub reading: Rpm,               // ← тип размерности, а не u32
    pub status: HealthStatus,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum HealthStatus { Ok, Warning, Critical }

impl RedfishResource for ThermalResource {
    type Response = ValidThermalResponse;

    fn parse(json: &serde_json::Value) -> Result<ValidThermalResponse, RedfishError> {
        // Разбор и проверка за один проход: проверка на границе, глава 7
        let temps = json["Temperatures"]
            .as_array()
            .ok_or_else(|| RedfishError::ValidationError(
                "missing Temperatures array".into(),
            ))?
            .iter()
            .map(|t| {
                Ok(TemperatureReading {
                    name: t["Name"]
                        .as_str()
                        .ok_or_else(|| RedfishError::ValidationError(
                            "missing Name".into(),
                        ))?
                        .to_string(),
                    reading: Celsius(
                        t["ReadingCelsius"]
                            .as_f64()
                            .ok_or_else(|| RedfishError::ValidationError(
                                "missing ReadingCelsius".into(),
                            ))?,
                    ),
                    upper_critical: Celsius(
                        t["UpperThresholdCritical"]
                            .as_f64()
                            .unwrap_or(105.0), // безопасное значение по умолчанию
                    ),
                    status: parse_health(
                        t["Status"]["Health"]
                            .as_str()
                            .unwrap_or("OK"),
                    ),
                })
            })
            .collect::<Result<Vec<_>, _>>()?;

        let fans = json["Fans"]
            .as_array()
            .ok_or_else(|| RedfishError::ValidationError(
                "missing Fans array".into(),
            ))?
            .iter()
            .map(|f| {
                Ok(FanReading {
                    name: f["Name"]
                        .as_str()
                        .ok_or_else(|| RedfishError::ValidationError(
                            "missing Name".into(),
                        ))?
                        .to_string(),
                    reading: Rpm(
                        f["Reading"]
                            .as_u64()
                            .ok_or_else(|| RedfishError::ValidationError(
                                "missing Reading".into(),
                            ))? as u32,
                    ),
                    status: parse_health(
                        f["Status"]["Health"]
                            .as_str()
                            .unwrap_or("OK"),
                    ),
                })
            })
            .collect::<Result<Vec<_>, _>>()?;

        Ok(ValidThermalResponse { temperatures: temps, fans })
    }
}

fn parse_health(s: &str) -> HealthStatus {
    match s {
        "OK" => HealthStatus::Ok,
        "Warning" => HealthStatus::Warning,
        _ => HealthStatus::Critical,
    }
}

// ──── Типизированный GET у аутентифицированной сессии ────

impl RedfishSession<Authenticated> {
    pub fn get_resource<R: RedfishResource>(
        &self,
        path: &RedfishPath<R>,
    ) -> Result<R::Response, RedfishError> {
        let json = self.http_get(path.uri())?;
        R::parse(&json)
    }
}

// ── Применение ──

fn read_thermal(
    session: &RedfishSession<Authenticated>,
    _proof: &LoginToken,
) -> Result<(), RedfishError> {
    let path = RedfishPath::root().chassis().instance("1").thermal();

    // Тип ответа выводится: ValidThermalResponse
    let thermal = session.get_resource(&path)?;

    for t in &thermal.temperatures {
        // t.reading имеет тип Celsius: сравнить можно только с Celsius
        if t.reading > t.upper_critical {
            println!("CRITICAL: {} at {:?}", t.name, t.reading);
        }

        // ❌ Ошибка компиляции: Celsius с Rpm не сравнить
        // if t.reading > thermal.fans[0].reading { }

        // ❌ Ошибка компиляции: Celsius с Watts не сравнить
        // if t.reading > Watts(350.0) { }
    }

    Ok(())
}
```

**Устранённые классы ошибок:**
- **Путаница единиц:** `Celsius`, `Rpm` и `Watts` несовместимы, компилятор отклоняет сравнение.
- **Паники из-за отсутствующих полей:** `parse()` проверяет на границе, а `ValidThermalResponse` гарантирует наличие всех полей.
- **Неверный тип ответа:** `get_resource(&thermal_path)` возвращает `ValidThermalResponse`, а не сырой JSON. Тип ресурса определяет тип ответа при компиляции.

---

## Раздел 5. PATCH со сборщиком и типовым состоянием, приём 4 из главы 11

Тело PATCH в Redfish должно содержать определённые поля. Сборщик, который открывает
`.apply()` только после заполнения обязательных полей, не даёт отправить неполный
или пустой запрос:

```rust,ignore
use std::marker::PhantomData;

// ──── Логические значения уровня типов для обязательных полей ────

pub struct FieldUnset;
pub struct FieldSet;

// ──── Сборщик PATCH настроек BIOS ────

pub struct BiosPatchBuilder<BootOrder, TpmState> {
    boot_order: Option<Vec<String>>,
    tpm_enabled: Option<bool>,
    _markers: PhantomData<(BootOrder, TpmState)>,
}

impl BiosPatchBuilder<FieldUnset, FieldUnset> {
    pub fn new() -> Self {
        BiosPatchBuilder {
            boot_order: None,
            tpm_enabled: None,
            _markers: PhantomData,
        }
    }
}

impl<T> BiosPatchBuilder<FieldUnset, T> {
    /// Задаёт порядок загрузки: маркер BootOrder переходит в FieldSet.
    pub fn boot_order(self, order: Vec<String>) -> BiosPatchBuilder<FieldSet, T> {
        BiosPatchBuilder {
            boot_order: Some(order),
            tpm_enabled: self.tpm_enabled,
            _markers: PhantomData,
        }
    }
}

impl<B> BiosPatchBuilder<B, FieldUnset> {
    /// Задаёт состояние TPM: маркер TpmState переходит в FieldSet.
    pub fn tpm_enabled(self, enabled: bool) -> BiosPatchBuilder<B, FieldSet> {
        BiosPatchBuilder {
            boot_order: self.boot_order,
            tpm_enabled: Some(enabled),
            _markers: PhantomData,
        }
    }
}

impl BiosPatchBuilder<FieldSet, FieldSet> {
    /// .apply() есть только при заполнении ВСЕХ обязательных полей.
    pub fn apply(
        self,
        session: &RedfishSession<Authenticated>,
        _proof: &ConfigureComponentsToken,
        system: &RedfishPath<ComputerSystem>,
    ) -> Result<(), RedfishError> {
        let body = serde_json::json!({
            "Boot": {
                "BootOrder": self.boot_order.unwrap(),
            },
            "Oem": {
                "TpmEnabled": self.tpm_enabled.unwrap(),
            }
        });
        session.http_patch(
            &format!("{}/Bios/Settings", system.uri()),
            &body,
        )?;
        Ok(())
    }
}

// ── Применение ──

fn configure_bios(
    session: &RedfishSession<Authenticated>,
    configure: &ConfigureComponentsToken,
) -> Result<(), RedfishError> {
    let system = RedfishPath::root().systems().system("1");

    // ✅ Оба обязательных поля заданы: .apply() доступен
    BiosPatchBuilder::new()
        .boot_order(vec!["Pxe".into(), "Hdd".into()])
        .tpm_enabled(true)
        .apply(session, configure, &system)?;

    // ❌ Ошибка компиляции: у BiosPatchBuilder<FieldSet, FieldUnset> нет .apply()
    // BiosPatchBuilder::new()
    //     .boot_order(vec!["Pxe".into()])
    //     .apply(session, configure, &system)?;

    // ❌ Ошибка компиляции: у BiosPatchBuilder<FieldUnset, FieldUnset> нет .apply()
    // BiosPatchBuilder::new()
    //     .apply(session, configure, &system)?;

    Ok(())
}
```

**Устранённые классы ошибок:**
- **Пустой PATCH:** `.apply()` не вызвать, не заполнив каждое обязательное поле.
- **Нет прав:** `.apply()` требует `&ConfigureComponentsToken`.
- **Не тот ресурс:** принимается `&RedfishPath<ComputerSystem>`, а не строка.

---

## Раздел 6. Жизненный цикл обновления прошивки, одноразовость и типовое состояние из глав 3 и 5

У `UpdateService` в Redfish строгая последовательность: загрузить образ, проверить,
применить, перезагрузить. Каждая фаза выполняется ровно один раз и по порядку.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Uploading : push_image()
    Uploading --> Uploaded : загрузка завершена
    Uploaded --> Verified : verify() ✓
    Uploaded --> Failed : verify() ✗
    Verified --> Applying : apply() расходует Verified
    Applying --> NeedsReboot : применение завершено
    NeedsReboot --> [*] : reboot()
    Failed --> [*]

    note right of Verified : apply() расходует это состояние,
    note right of Verified : применить дважды нельзя
```

```rust,ignore
use std::marker::PhantomData;

// ──── Состояния обновления прошивки ────

pub struct FwIdle;
pub struct FwUploaded;
pub struct FwVerified;
pub struct FwApplying;
pub struct FwNeedsReboot;

pub struct FirmwareUpdate<S> {
    task_uri: String,
    image_hash: String,
    _phase: PhantomData<S>,
}

impl FirmwareUpdate<FwIdle> {
    pub fn push_image(
        session: &RedfishSession<Authenticated>,
        _proof: &ConfigureManagerToken,
        image: &[u8],
    ) -> Result<FirmwareUpdate<FwUploaded>, RedfishError> {
        // POST /redfish/v1/UpdateService/Actions/UpdateService.SimpleUpdate
        // или загрузка multipart в /redfish/v1/UpdateService/upload
        let _ = image;
        println!("Image uploaded ({} bytes)", image.len());
        Ok(FirmwareUpdate {
            task_uri: "/redfish/v1/TaskService/Tasks/1".to_string(),
            image_hash: "sha256:abc123".to_string(),
            _phase: PhantomData,
        })
    }
}

impl FirmwareUpdate<FwUploaded> {
    /// Проверяет целостность образа. При успехе возвращает FwVerified.
    pub fn verify(self) -> Result<FirmwareUpdate<FwVerified>, RedfishError> {
        // Опрашиваем задачу до завершения проверки
        println!("Image verified: {}", self.image_hash);
        Ok(FirmwareUpdate {
            task_uri: self.task_uri,
            image_hash: self.image_hash,
            _phase: PhantomData,
        })
    }
}

impl FirmwareUpdate<FwVerified> {
    /// Применяет обновление. Расходует self: применить дважды нельзя.
    /// Это приём одноразовых типов из главы 3.
    pub fn apply(self) -> Result<FirmwareUpdate<FwNeedsReboot>, RedfishError> {
        // PATCH /redfish/v1/UpdateService: задаём ApplyTime
        println!("Firmware applied from {}", self.task_uri);
        // self перемещён: повторный вызов apply() даёт ошибку компиляции
        Ok(FirmwareUpdate {
            task_uri: self.task_uri,
            image_hash: self.image_hash,
            _phase: PhantomData,
        })
    }
}

impl FirmwareUpdate<FwNeedsReboot> {
    /// Перезагрузка для включения новой прошивки.
    pub fn reboot(
        self,
        session: &RedfishSession<Authenticated>,
        _proof: &ConfigureManagerToken,
    ) -> Result<(), RedfishError> {
        // POST .../Actions/Manager.Reset {"ResetType": "GracefulRestart"}
        let _ = session;
        println!("BMC rebooting to activate firmware");
        Ok(())
    }
}

// ── Применение ──

fn update_bmc_firmware(
    session: &RedfishSession<Authenticated>,
    manager_proof: &ConfigureManagerToken,
    image: &[u8],
) -> Result<(), RedfishError> {
    // Каждый шаг возвращает следующее состояние, старое расходуется
    let uploaded = FirmwareUpdate::push_image(session, manager_proof, image)?;
    let verified = uploaded.verify()?;
    let needs_reboot = verified.apply()?;
    needs_reboot.reboot(session, manager_proof)?;

    // ❌ Ошибка компиляции: применение перемещённого значения `verified`
    // verified.apply()?;

    // ❌ Ошибка компиляции: у FirmwareUpdate<FwUploaded> нет метода .apply()
    // uploaded.apply()?;      // сначала нужна проверка!

    // ❌ Ошибка компиляции: push_image требует &ConfigureManagerToken
    // FirmwareUpdate::push_image(session, &login_token, image)?;

    Ok(())
}
```

**Устранённые классы ошибок:**
- **Применение непроверенной прошивки:** `.apply()` есть только у `FwVerified`.
- **Двойное применение:** `apply()` расходует `self`, перемещённое значение повторно не применить.
- **Пропуск перезагрузки:** `FwNeedsReboot` — отдельный тип, продолжить обычные операции с подготовленной прошивкой случайно нельзя.
- **Обновление без прав:** `push_image()` требует `&ConfigureManagerToken`.

---

## Раздел 7. Всё вместе

Полный диагностический сценарий, соединяющий все шесть разделов:

```rust,ignore
fn full_redfish_diagnostic() -> Result<(), RedfishError> {
    // ── 1. Жизненный цикл сессии, раздел 1 ──
    let session = RedfishSession::new("bmc01.lab.local");
    let session = session.connect()?;

    // ── 2. Токены прав, раздел 2 ──
    // Вход администратора: получаем все токены возможностей
    let (session, _login, configure, manager) =
        session.login_admin("admin", "p@ssw0rd")?;

    // ── 3. Типизированная навигация, раздел 3 ──
    let thermal_path = RedfishPath::root()
        .chassis()
        .instance("1")
        .thermal();

    // ── 4. Типизированное чтение телеметрии, раздел 4 ──
    let thermal: ValidThermalResponse = session.get_resource(&thermal_path)?;

    for t in &thermal.temperatures {
        // Celsius сравнивается только с Celsius: безопасность размерностей
        if t.reading > t.upper_critical {
            println!("🔥 {} is critical: {:?}", t.name, t.reading);
        }
    }

    for f in &thermal.fans {
        if f.reading < Rpm(1000) {
            println!("⚠ {} below threshold: {:?}", f.name, f.reading);
        }
    }

    // ── 5. Типобезопасный PATCH, раздел 5 ──
    let system_path = RedfishPath::root().systems().system("1");

    BiosPatchBuilder::new()
        .boot_order(vec!["Pxe".into(), "Hdd".into()])
        .tpm_enabled(true)
        .apply(&session, &configure, &system_path)?;

    // ── 6. Жизненный цикл обновления прошивки, раздел 6 ──
    let firmware_image = include_bytes!("bmc_firmware.bin");
    let uploaded = FirmwareUpdate::push_image(&session, &manager, firmware_image)?;
    let verified = uploaded.verify()?;
    let needs_reboot = verified.apply()?;

    // ── 7. Аккуратное завершение ──
    needs_reboot.reboot(&session, &manager)?;
    session.logout();

    Ok(())
}
```

### Что доказывает компилятор

| # | Класс ошибок | Как предотвращён | Приём, раздел |
|---|-----------|-------------------|-------------------|
| 1 | Запрос в неаутентифицированной сессии | `http_get()` есть только у `Session<Authenticated>` | Типовое состояние, раздел 1 |
| 2 | Повышение прав | `ConfigureManagerToken` не выдаётся при входе оператора | Токены полномочий, раздел 2 |
| 3 | Неверный URI Redfish | Методы навигации проверяют иерархию родитель и потомок | Фантомные типы, раздел 3 |
| 4 | Путаница единиц: °C, обороты, ватты | `Celsius`, `Rpm` и `Watts` — разные типы | Анализ размерностей, раздел 4 |
| 5 | Паника из-за отсутствующего поля JSON | `ValidThermalResponse` проверяет данные на границе разбора | Проверенные границы, раздел 4 |
| 6 | Неверный тип ответа | `RedfishResource::Response` фиксирован для ресурса | Типизированные команды, раздел 4 |
| 7 | Неполное тело PATCH | `.apply()` есть только когда все поля в состоянии `FieldSet` | Типовое состояние сборщика, раздел 5 |
| 8 | Нет прав на PATCH | `.apply()` требует `&ConfigureComponentsToken` | Токены полномочий, раздел 5 |
| 9 | Применение непроверенной прошивки | `.apply()` есть только у `FwVerified` | Типовое состояние, раздел 6 |
| 10 | Двойное применение прошивки | `apply()` расходует `self`, значение перемещено | Одноразовые типы, раздел 6 |
| 11 | Обновление прошивки без прав | `push_image()` требует `&ConfigureManagerToken` | Токены полномочий, раздел 6 |
| 12 | Работа после закрытия сессии | `logout()` расходует сессию | Владение, раздел 1 |

**Суммарные затраты при работе для всех двенадцати гарантий: ноль.**

Скомпилированный файл делает те же HTTP-вызовы, что и версия без типов, но у версии
без типов возможны двенадцать классов ошибок. У этой версии их быть не может.

---

## Сравнение: интеграция с IPMI из главы 10 и интеграция с Redfish

| Свойство | Глава 10, IPMI | Эта глава, Redfish |
|-----------|-------------|----------------------|
| Транспорт | Сырые байты через KCS или LAN | JSON через HTTPS |
| Навигация | Плоские коды команд, NetFn и Cmd | Иерархическое дерево URI |
| Связь ответа | `IpmiCmd::Response` | `RedfishResource::Response` |
| Модель прав | Один `AdminToken` | Несколько токенов по ролям |
| Сборка тела запроса | Массивы байтов | Типовое состояние сборщика для JSON |
| Жизненный цикл обновления | Не рассматривается | Полная цепочка типовых состояний |
| Задействовано приёмов | 7 | 8, добавлено типовое состояние сборщика |

Главы дополняют друг друга: глава 10 показывает, что приёмы работают на уровне байтов,
эта глава — что они так же работают на уровне REST и JSON. Системе типов транспорт
безразличен: корректность доказывается в обоих случаях.

## Главное

1. **Восемь приёмов складываются в один клиент Redfish**: типовое состояние сессии, токены полномочий, URI с фантомными типами, типизированные команды, анализ размерностей, проверенные границы, типовое состояние сборщика и одноразовое применение прошивки.
2. **Двенадцать классов ошибок становятся ошибками компиляции**: полный перечень в таблице выше.
3. **Затрат при работе нет**: каждый токен-доказательство, фантомный тип и маркер типового состояния исчезает при компиляции. Файл совпадает с кодом без типов, написанным вручную.
4. **REST API выигрывают так же, как протоколы на байтах**: приёмы глав 2–9 одинаково годятся для JSON через HTTPS в Redfish и для байтов через KCS в IPMI.
5. **Права проверяются структурно, а не процедурно**: сигнатура функции объявляет требуемые права, и компилятор это обеспечивает.
6. **Это шаблон проектирования**: подставьте свои маркеры видов ресурсов, токены полномочий и сборщик под конкретную схему Redfish и иерархию ролей организации.

---
