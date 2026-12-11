# Токены полномочий: доказательство права без затрат 🟡

> **Что вы изучите:** как типы нулевого размера (ZST) служат токенами-доказательствами при компиляции: они обеспечивают иерархию прав, порядок включения питания и отзываемые полномочия без затрат при работе.
>
> **Связанные главы:** [глава 3](ch03-single-use-types-cryptographic-guarantee.md) об одноразовых типах, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о типовом состоянии, [глава 8](ch08-capability-mixins-compile-time-hardware-.md) о примесях, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) об интеграции

## Проблема: кому что разрешено

В диагностике оборудования часть операций **опасна**:

- Прошивка встроенного программного обеспечения BMC
- Сброс линий PCIe
- Запись OTP-пережиганий
- Включение высоковольтных тестовых режимов

В C и C++ эти операции охраняют проверки при работе:

```c
// C: проверка прав при работе
int reset_pcie_link(bmc_handle_t bmc, int slot) {
    if (!bmc->is_admin) {        // проверка при работе
        return -EPERM;
    }
    if (!bmc->link_trained) {    // ещё одна проверка при работе
        return -EINVAL;
    }
    // ... опасная операция ...
    return 0;
}
```

Каждая функция с опасной операцией обязана повторять эти проверки. Забыли одну —
получили ошибку повышения прав.

## Типы нулевого размера как токены-доказательства

**Токен полномочий** — тип нулевого размера (ZST), который доказывает, что вызывающий
имеет право на действие. При работе он занимает **ноль байт**: он существует только
в системе типов:

```rust,ignore
use std::marker::PhantomData;

/// Доказательство прав администратора.
/// Нулевого размера: полностью исчезает при компиляции.
/// Не Clone и не Copy: передаётся только явно.
pub struct AdminToken {
    _private: (),   // закрытое поле: снаружи модуля токен не создать
}

/// Доказательство, что линия PCIe обучена и готова.
pub struct LinkTrainedToken {
    _private: (),
}

pub struct BmcController { /* ... */ }

impl BmcController {
    /// Аутентификация администратора: возвращает токен полномочий.
    /// Это ЕДИНСТВЕННЫЙ способ создать AdminToken.
    pub fn authenticate_admin(
        &mut self,
        credentials: &[u8],
    ) -> Result<AdminToken, &'static str> {
        // ... проверка учётных данных ...
        # let valid = true;
        if valid {
            Ok(AdminToken { _private: () })
        } else {
            Err("authentication failed")
        }
    }

    /// Обучает линию PCIe: возвращает доказательство обучения.
    pub fn train_link(&mut self) -> Result<LinkTrainedToken, &'static str> {
        // ... обучение линии ...
        Ok(LinkTrainedToken { _private: () })
    }

    /// Сбрасывает линию PCIe: нужны оба доказательства.
    /// Проверок при работе нет: токены И ЕСТЬ доказательство.
    pub fn reset_pcie_link(
        &mut self,
        _admin: &AdminToken,         // доказательство прав без затрат
        _trained: &LinkTrainedToken,  // доказательство состояния без затрат
        slot: u32,
    ) -> Result<(), &'static str> {
        println!("Resetting PCIe link on slot {slot}");
        Ok(())
    }
}
```

Применение: порядок обеспечивает система типов:

```rust,ignore
fn maintenance_workflow(bmc: &mut BmcController) -> Result<(), &'static str> {
    // Шаг 1. Аутентификация: получаем доказательство прав
    let admin = bmc.authenticate_admin(b"secret")?;

    // Шаг 2. Обучение линии: получаем доказательство готовности
    let trained = bmc.train_link()?;

    // Шаг 3. Сброс: компилятор требует оба токена
    bmc.reset_pcie_link(&admin, &trained, 0)?;

    Ok(())
}

// Этот код НЕ компилируется:
fn unprivileged_attempt(bmc: &mut BmcController) -> Result<(), &'static str> {
    let trained = bmc.train_link()?;
    // bmc.reset_pcie_link(???, &trained, 0)?;
    //                     ^^^ нет AdminToken: вызвать нельзя
    Ok(())
}
```

`AdminToken` и `LinkTrainedToken` занимают **ноль байт** в скомпилированном файле.
Они существуют только при проверке типов. Сигнатура
`fn reset_pcie_link(&mut self, _admin: &AdminToken, ...)` — **обязательство доказательства**:
«вызывать можно, только если предъявлен `AdminToken`». Единственный способ его получить —
`authenticate_admin()`.

## Право на порядок включения питания

Включение питания сервера идёт строго по порядку: дежурное, вспомогательное, основное,
процессор. Обратный порядок повреждает оборудование. Токены полномочий обеспечивают порядок:

```rust,ignore
/// Токены состояний: каждый доказывает завершение предыдущего шага.
pub struct StandbyOn { _p: () }
pub struct AuxiliaryOn { _p: () }
pub struct MainOn { _p: () }
pub struct CpuPowered { _p: () }

pub struct PowerController { /* ... */ }

impl PowerController {
    /// Шаг 1. Включаем дежурное питание. Предусловий нет.
    pub fn enable_standby(&mut self) -> Result<StandbyOn, &'static str> {
        println!("Standby power ON");
        Ok(StandbyOn { _p: () })
    }

    /// Шаг 2. Включаем вспомогательное питание: нужно доказательство дежурного.
    pub fn enable_auxiliary(
        &mut self,
        _standby: &StandbyOn,
    ) -> Result<AuxiliaryOn, &'static str> {
        println!("Auxiliary power ON");
        Ok(AuxiliaryOn { _p: () })
    }

    /// Шаг 3. Включаем основное питание: нужно доказательство вспомогательного.
    pub fn enable_main(
        &mut self,
        _aux: &AuxiliaryOn,
    ) -> Result<MainOn, &'static str> {
        println!("Main power ON");
        Ok(MainOn { _p: () })
    }

    /// Шаг 4. Подаём питание процессора: нужно доказательство основного.
    pub fn power_cpu(
        &mut self,
        _main: &MainOn,
    ) -> Result<CpuPowered, &'static str> {
        println!("CPU powered ON");
        Ok(CpuPowered { _p: () })
    }
}

fn power_on_sequence(ctrl: &mut PowerController) -> Result<CpuPowered, &'static str> {
    let standby = ctrl.enable_standby()?;
    let aux = ctrl.enable_auxiliary(&standby)?;
    let main = ctrl.enable_main(&aux)?;
    let cpu = ctrl.power_cpu(&main)?;
    Ok(cpu)
}

// Пропустить шаг нельзя:
// fn wrong_order(ctrl: &mut PowerController) {
//     ctrl.power_cpu(???);  // ❌ MainOn не создать без enable_main()
// }
```

## Иерархия полномочий

В реальных системах права образуют **иерархию**: администратор может всё, что может
пользователь, и больше. Моделируйте её иерархией трейтов:

```rust,ignore
/// Базовое право: есть у любого аутентифицированного.
pub trait Authenticated {
    fn token_id(&self) -> u64;
}

/// Оператор читает датчики и запускает безопасную диагностику.
pub trait Operator: Authenticated {}

/// Администратор может всё, что оператор, и опасные операции.
pub trait Admin: Operator {}

// Конкретные токены:
pub struct UserToken { id: u64 }
pub struct OperatorToken { id: u64 }
pub struct AdminCapToken { id: u64 }

impl Authenticated for UserToken { fn token_id(&self) -> u64 { self.id } }
impl Authenticated for OperatorToken { fn token_id(&self) -> u64 { self.id } }
impl Operator for OperatorToken {}
impl Authenticated for AdminCapToken { fn token_id(&self) -> u64 { self.id } }
impl Operator for AdminCapToken {}
impl Admin for AdminCapToken {}

pub struct Bmc { /* ... */ }

impl Bmc {
    /// Читать датчики может любой аутентифицированный.
    pub fn read_sensor(&self, _who: &impl Authenticated, id: u32) -> f64 {
        42.0 // заглушка
    }

    /// Диагностику запускают операторы и выше.
    pub fn run_diag(&mut self, _who: &impl Operator, test: &str) -> bool {
        true // заглушка
    }

    /// Прошивку пишут только администраторы.
    pub fn flash_firmware(&mut self, _who: &impl Admin, image: &[u8]) -> Result<(), &'static str> {
        Ok(()) // заглушка
    }
}
```

`AdminCapToken` подходит в любую функцию: он реализует `Authenticated`, `Operator`
и `Admin`. `UserToken` может вызвать только `read_sensor()`. Компилятор обеспечивает
всю модель прав **без затрат при работе**.

## Токены с ограничением времени жизни

Иногда право должно быть **ограничено областью**: действовать только в некотором
времени жизни. Проверка заимствований Rust решает это естественно:

```rust,ignore
/// Сессия администратора с областью действия. Токен заимствует сессию,
/// поэтому не может её пережить.
pub struct AdminSession {
    _active: bool,
}

pub struct ScopedAdminToken<'session> {
    _session: &'session AdminSession,
}

impl AdminSession {
    pub fn begin(credentials: &[u8]) -> Result<Self, &'static str> {
        // ... аутентификация ...
        Ok(AdminSession { _active: true })
    }

    /// Создаёт токен с областью: живёт столько же, сколько сессия.
    pub fn token(&self) -> ScopedAdminToken<'_> {
        ScopedAdminToken { _session: self }
    }
}

fn scoped_example() -> Result<(), &'static str> {
    let session = AdminSession::begin(b"credentials")?;
    let token = session.token();

    // Токен применяется внутри этой области...
    // Когда сессия уничтожается, проверка заимствований делает токен недействительным.
    // Проверки срока при работе не нужны.

    // drop(session);
    // ❌ ОШИБКА: нельзя переместить `session`, она заимствована
    //    (токеном, который держит &session).
    //
    // Даже если пропустить drop() и применить `token` после выхода
    // session из области: та же ошибка, несовпадение времён жизни.

    Ok(())
}
```

### Когда применять токены полномочий

| Сценарий | Приём |
|----------|---------|
| Привилегированные операции с оборудованием | Токен-доказательство ZST, например `AdminToken` |
| Многошаговый порядок | Цепочка токенов состояний: `StandbyOn`, `AuxiliaryOn`, ... |
| Ролевой доступ | Иерархия трейтов: `Authenticated`, `Operator`, `Admin` |
| Права с ограничением времени | Токены с временем жизни, `ScopedAdminToken<'a>` |
| Права между модулями | Открытый тип токена, закрытый конструктор |

### Затраты

| Что | Затраты при работе |
|------|:------:|
| Токен ZST в памяти | 0 байт |
| Передача параметром | Оптимизирует LLVM |
| Диспетчеризация иерархии трейтов | Статическая, мономорфизация |
| Проверка времён жизни | Только при компиляции |

**Суммарные затраты при работе: ноль.** Модель прав существует только в системе типов.

## Иерархия токенов полномочий

```mermaid
flowchart TD
    AUTH["authenticate(user, pass)"] -->|"возвращает"| AT["AdminToken"]
    AT -->|"&AdminToken"| FW["firmware_update()"]
    AT -->|"&AdminToken"| RST["reset_pcie_link()"]
    AT -->|"понижение прав"| OP["OperatorToken"]
    OP -->|"&OperatorToken"| RD["read_sensors()"]
    OP -.->|"попытка firmware_update"| ERR["❌ Ошибка компиляции"]
    style AUTH fill:#e1f5fe,color:#000
    style AT fill:#c8e6c9,color:#000
    style OP fill:#fff3e0,color:#000
    style FW fill:#e8f5e9,color:#000
    style RST fill:#e8f5e9,color:#000
    style RD fill:#fff3e0,color:#000
    style ERR fill:#ffcdd2,color:#000
```

## Упражнение: трёхуровневые права диагностики

Спроектируйте систему из трёх уровней: `ViewerToken`, `TechToken`, `EngineerToken`.
- Наблюдатели вызывают `read_status()`
- Техники также вызывают `run_quick_diag()`
- Инженеры также вызывают `flash_firmware()`
- Старшие уровни могут всё, что младшие: примените границы трейтов или преобразование токенов.

<details>
<summary>Решение</summary>

```rust,ignore
// Токены: нулевого размера, с закрытыми конструкторами
pub struct ViewerToken { _private: () }
pub struct TechToken { _private: () }
pub struct EngineerToken { _private: () }

// Трейты прав: иерархия
pub trait CanView {}
pub trait CanDiag: CanView {}
pub trait CanFlash: CanDiag {}

impl CanView for ViewerToken {}
impl CanView for TechToken {}
impl CanView for EngineerToken {}
impl CanDiag for TechToken {}
impl CanDiag for EngineerToken {}
impl CanFlash for EngineerToken {}

pub fn read_status(_tok: &impl CanView) -> String {
    "status: OK".into()
}

pub fn run_quick_diag(_tok: &impl CanDiag) -> String {
    "diag: PASS".into()
}

pub fn flash_firmware(_tok: &impl CanFlash, _image: &[u8]) {
    // Сюда доходят только инженеры
}
```

</details>

## Главное

1. **Токены ZST не занимают памяти**: они существуют только в системе типов, и LLVM их полностью убирает.
2. **Закрытые конструкторы делают токен неподделываемым**: создать токен может только `authenticate()` вашего модуля.
3. **Иерархия трейтов моделирует уровни прав**: `CanFlash: CanDiag: CanView` повторяет ролевой доступ реальных систем.
4. **Токены с временем жизни отзываются автоматически**: `ScopedAdminToken<'session>` не переживёт сессию.
5. **Сочетайте с типовым состоянием, глава 5**, для протоколов, где нужна и аутентификация, и порядок операций.

---
