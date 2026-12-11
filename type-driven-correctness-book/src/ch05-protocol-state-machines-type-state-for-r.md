# Конечные автоматы протоколов: типовое состояние для реального оборудования 🔴

> **Что вы изучите:** как кодирование типовым состоянием превращает нарушения протокола (команды не в том порядке, работа после закрытия) в ошибки компиляции. Приём показан на жизненном цикле сессии IPMI и обучении линии PCIe.
>
> **Связанные главы:** [глава 1](ch01-the-philosophy-why-types-beat-tests.md) об уровне 2, корректности состояний, [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах, [глава 9](ch09-phantom-types-for-resource-tracking.md) о фантомных типах, [глава 11](ch11-fourteen-tricks-from-the-trenches.md) о приёме 4, сборщике с типовым состоянием, и приёме 8, асинхронном типовом состоянии

## Проблема: нарушения протокола

У протоколов оборудования **строгие конечные автоматы**. Сессия IPMI проходит состояния:
не аутентифицирована, аутентифицирована, активна, закрыта. Обучение линии PCIe идёт
по шагам: обнаружение, опрос, конфигурация, L0. Команда не в том состоянии портит
сессию или подвешивает шину.

**Конечный автомат сессии IPMI:**

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Authenticated : authenticate(user, pass)
    Authenticated --> Active : activate_session()
    Active --> Active : send_command(cmd)
    Active --> Closed : close()
    Closed --> [*]

    note right of Active : send_command() есть только здесь
    note right of Idle : send_command() даёт ошибку компиляции
```

**Конечный автомат обучения линии PCIe (LTSSM):**

```mermaid
stateDiagram-v2
    [*] --> Detect
    Detect --> Polling : приёмник обнаружен
    Polling --> Configuration : битовая и символьная синхронизация
    Configuration --> L0 : назначены номер линии и полоса
    L0 --> L0 : send_tlp() / receive_tlp()
    L0 --> Recovery : порог ошибок
    Recovery --> L0 : линия переобучена
    Recovery --> Detect : переобучение не удалось

    note right of L0 : передача TLP только в L0
```

В C и C++ состояние хранят в перечислении и проверяют при работе:

```c
typedef enum { IDLE, AUTHENTICATED, ACTIVE, CLOSED } session_state_t;

typedef struct {
    session_state_t state;
    uint32_t session_id;
    // ...
} ipmi_session_t;

int ipmi_send_command(ipmi_session_t *s, uint8_t cmd, uint8_t *data, int len) {
    if (s->state != ACTIVE) {        // проверка при работе: легко забыть
        return -EINVAL;
    }
    // ... отправляем команду ...
    return 0;
}
```

## Приём типового состояния

При типовом состоянии каждое состояние протокола — **отдельный тип**. Переходы —
методы, которые расходуют одно состояние и возвращают другое. Компилятор не даёт
вызвать метод не в том состоянии, потому что **у этого типа таких методов нет**.

```rust,ignore
use std::marker::PhantomData;

// Состояния: типы-маркеры нулевого размера
pub struct Idle;
## Разбор: жизненный цикл сессии IPMI

pub struct Authenticated;
pub struct Active;
pub struct Closed;

/// Сессия IPMI, параметризованная текущим состоянием.
/// Состояние существует ТОЛЬКО в системе типов: PhantomData нулевого размера.
pub struct IpmiSession<State> {
    transport: String,     // например, "192.168.1.100"
    session_id: Option<u32>,
    _state: PhantomData<State>,
}

// Переход: Idle → Authenticated
impl IpmiSession<Idle> {
    pub fn new(host: &str) -> Self {
        IpmiSession {
            transport: host.to_string(),
            session_id: None,
            _state: PhantomData,
        }
    }

    pub fn authenticate(
        self,              // ← расходует сессию Idle
        user: &str,
        pass: &str,
    ) -> Result<IpmiSession<Authenticated>, String> {
        println!("Authenticating {user} on {}", self.transport);
        Ok(IpmiSession {
            transport: self.transport,
            session_id: Some(42),
            _state: PhantomData,
        })
    }
}

// Переход: Authenticated → Active
impl IpmiSession<Authenticated> {
    pub fn activate(self) -> Result<IpmiSession<Active>, String> {
        // Путь переходов гарантирует, что session_id равен Some.
        println!("Activating session {}", self.session_id.unwrap());
        Ok(IpmiSession {
            transport: self.transport,
            session_id: self.session_id,
            _state: PhantomData,
        })
    }
}

// Операции только в состоянии Active
impl IpmiSession<Active> {
    pub fn send_command(&mut self, netfn: u8, cmd: u8, data: &[u8]) -> Vec<u8> {
        // В состоянии Active session_id гарантированно равен Some.
        println!("Sending cmd 0x{cmd:02X} on session {}", self.session_id.unwrap());
        vec![0x00] // заглушка: код завершения в норме
    }

    pub fn close(self) -> IpmiSession<Closed> {
        // В состоянии Active session_id гарантированно равен Some.
        println!("Closing session {}", self.session_id.unwrap());
        IpmiSession {
            transport: self.transport,
            session_id: None,
            _state: PhantomData,
        }
    }
}

fn ipmi_workflow() -> Result<(), String> {
    let session = IpmiSession::new("192.168.1.100");

    // session.send_command(0x04, 0x2D, &[]);
    //  ^^^^^^ ОШИБКА: у IpmiSession<Idle> нет метода send_command ❌

    let session = session.authenticate("admin", "password")?;

    // session.send_command(0x04, 0x2D, &[]);
    //  ^^^^^^ ОШИБКА: у IpmiSession<Authenticated> нет метода send_command ❌

    let mut session = session.activate()?;

    // ✅ Теперь send_command существует:
    let response = session.send_command(0x04, 0x2D, &[1]);

    let _closed = session.close();

    // _closed.send_command(0x04, 0x2D, &[]);
    //  ^^^^^^ ОШИБКА: у IpmiSession<Closed> нет метода send_command ❌

    Ok(())
}
```

**Проверок состояния при работе нет нигде.** Компилятор обеспечивает:
- аутентификацию до активации;
- активацию до отправки команд;
- запрет команд после закрытия.

## Конечный автомат обучения линии PCIe

Обучение линии PCIe — многофазный протокол из спецификации PCIe. Типовое состояние
не даёт передавать данные раньше готовности линии:

```rust,ignore
use std::marker::PhantomData;

// Состояния LTSSM PCIe: упрощённо
pub struct Detect;
pub struct Polling;
pub struct Configuration;
pub struct L0;         // полностью рабочее
pub struct Recovery;

pub struct PcieLink<State> {
    slot: u32,
    width: u8,          // согласованная ширина: x1, x4, x8, x16
    speed: u8,          // Gen1=1, Gen2=2, Gen3=3, Gen4=4, Gen5=5
    _state: PhantomData<State>,
}

impl PcieLink<Detect> {
    pub fn new(slot: u32) -> Self {
        PcieLink {
            slot, width: 0, speed: 0,
            _state: PhantomData,
        }
    }

    pub fn detect_receiver(self) -> Result<PcieLink<Polling>, String> {
        println!("Slot {}: receiver detected", self.slot);
        Ok(PcieLink {
            slot: self.slot, width: 0, speed: 0,
            _state: PhantomData,
        })
    }
}

impl PcieLink<Polling> {
    pub fn poll_compliance(self) -> Result<PcieLink<Configuration>, String> {
        println!("Slot {}: polling complete, entering configuration", self.slot);
        Ok(PcieLink {
            slot: self.slot, width: 0, speed: 0,
            _state: PhantomData,
        })
    }
}

impl PcieLink<Configuration> {
    pub fn negotiate(self, width: u8, speed: u8) -> Result<PcieLink<L0>, String> {
        println!("Slot {}: negotiated x{width} Gen{speed}", self.slot);
        Ok(PcieLink {
            slot: self.slot, width, speed,
            _state: PhantomData,
        })
    }
}

impl PcieLink<L0> {
    /// Отправляет TLP: возможно только при полностью обученной линии, в L0.
    pub fn send_tlp(&mut self, tlp: &[u8]) -> Vec<u8> {
        println!("Slot {}: sending {} byte TLP", self.slot, tlp.len());
        vec![0x00] // заглушка
    }

    /// Переводит линию в восстановление.
    pub fn enter_recovery(self) -> PcieLink<Recovery> {
        PcieLink {
            slot: self.slot, width: self.width, speed: self.speed,
            _state: PhantomData,
        }
    }

    pub fn link_info(&self) -> String {
        format!("x{} Gen{}", self.width, self.speed)
    }
}

impl PcieLink<Recovery> {
    pub fn retrain(self, speed: u8) -> Result<PcieLink<L0>, String> {
        println!("Slot {}: retrained at Gen{speed}", self.slot);
        Ok(PcieLink {
            slot: self.slot, width: self.width, speed,
            _state: PhantomData,
        })
    }
}

fn pcie_workflow() -> Result<(), String> {
    let link = PcieLink::new(0);

    // link.send_tlp(&[0x01]);  // ❌ у PcieLink<Detect> нет метода send_tlp

    let link = link.detect_receiver()?;
    let link = link.poll_compliance()?;
    let mut link = link.negotiate(16, 5)?; // x16 Gen5

    // ✅ Теперь TLP можно отправлять:
    let _resp = link.send_tlp(&[0x00, 0x01, 0x02]);
    println!("Link: {}", link.link_info());

    // Восстановление и переобучение:
    let recovery = link.enter_recovery();
    let mut link = recovery.retrain(4)?;  // понижение до Gen4
    let _resp = link.send_tlp(&[0x03]);

    Ok(())
}
```

## Сочетание с токенами полномочий

Типовое состояние и токены полномочий складываются естественно. Диагностика, которой нужна
и активная сессия IPMI, и права администратора:

```rust,ignore
# use std::marker::PhantomData;
# pub struct Active;
# pub struct AdminToken { _p: () }
# pub struct IpmiSession<S> { _s: PhantomData<S> }
# impl IpmiSession<Active> {
#     pub fn send_command(&mut self, _nf: u8, _cmd: u8, _d: &[u8]) -> Vec<u8> { vec![] }
# }

/// Запуск обновления прошивки. Нужны:
/// 1. Активная сессия IPMI: типовое состояние
/// 2. Права администратора: токен полномочий
pub fn firmware_update(
    session: &mut IpmiSession<Active>,   // доказывает, что сессия активна
    _admin: &AdminToken,                 // доказывает, что вызывающий администратор
    image: &[u8],
) -> Result<(), String> {
    // Проверки при работе не нужны: сигнатура И ЕСТЬ проверка
    session.send_command(0x2C, 0x01, image);
    Ok(())
}
```

Вызывающий должен:
1. Создать сессию в состоянии `Idle`
2. Пройти аутентификацию, получив `Authenticated`
3. Активировать, получив `Active`
4. Получить `AdminToken`
5. И только после этого вызвать `firmware_update()`

Всё проверяется при компиляции, без затрат при работе.

## Такт 3: обновление прошивки, многофазный автомат с композицией

У жизненного цикла обновления прошивки больше состояний, чем у сессии, и он
складывается и с токенами полномочий, и с одноразовыми типами из главы 3.
Это самый сложный пример типового состояния в книге: если вы разобрались с ним,
приём освоен.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Uploading : begin_upload(admin, image)
    Uploading --> Verifying : finish_upload()
    Uploading --> Idle : abort()
    Verifying --> Verified : verify_ok()
    Verifying --> Idle : verify_fail()
    Verified --> Applying : apply(одноразовый токен VerifiedImage)
    Applying --> WaitingReboot : apply_complete()
    WaitingReboot --> [*] : reboot()

    note right of Verified : токен VerifiedImage расходуется в apply()
    note right of Uploading : abort() безопасно возвращает в Idle
```

```rust,ignore
use std::marker::PhantomData;

// ── Состояния ──
pub struct Idle;
pub struct Uploading;
pub struct Verifying;
pub struct Verified;
pub struct Applying;
pub struct WaitingReboot;

// ── Одноразовое доказательство проверки образа, глава 3 ──
pub struct VerifiedImage {
    _private: (),
    pub digest: [u8; 32],
}

// ── Токен полномочий: начать может только администратор, глава 4 ──
pub struct FirmwareAdminToken { _private: () }

pub struct FwUpdate<S> {
    version: String,
    _state: PhantomData<S>,
}

impl FwUpdate<Idle> {
    pub fn new() -> Self {
        FwUpdate { version: String::new(), _state: PhantomData }
    }

    /// Начинает загрузку: нужны права администратора.
    pub fn begin_upload(
        self,
        _admin: &FirmwareAdminToken,
        version: &str,
    ) -> FwUpdate<Uploading> {
        println!("Uploading firmware v{version}...");
        FwUpdate { version: version.to_string(), _state: PhantomData }
    }
}

impl FwUpdate<Uploading> {
    pub fn finish_upload(self) -> FwUpdate<Verifying> {
        println!("Upload complete, verifying v{}...", self.version);
        FwUpdate { version: self.version, _state: PhantomData }
    }

    /// Прерывание возвращает в Idle: безопасно на любом шаге загрузки.
    pub fn abort(self) -> FwUpdate<Idle> {
        println!("Upload aborted.");
        FwUpdate { version: String::new(), _state: PhantomData }
    }
}

impl FwUpdate<Verifying> {
    /// При успехе порождает одноразовый токен VerifiedImage.
    pub fn verify_ok(self, digest: [u8; 32]) -> (FwUpdate<Verified>, VerifiedImage) {
        println!("Verification passed for v{}", self.version);
        (
            FwUpdate { version: self.version, _state: PhantomData },
            VerifiedImage { _private: (), digest },
        )
    }

    pub fn verify_fail(self) -> FwUpdate<Idle> {
        println!("Verification failed — returning to idle.");
        FwUpdate { version: String::new(), _state: PhantomData }
    }
}

impl FwUpdate<Verified> {
    /// Применение РАСХОДУЕТ токен VerifiedImage: применить дважды нельзя.
    pub fn apply(self, proof: VerifiedImage) -> FwUpdate<Applying> {
        println!("Applying v{} (digest: {:02x?})", self.version, &proof.digest[..4]);
        // proof перемещён: повторно применить нельзя
        FwUpdate { version: self.version, _state: PhantomData }
    }
}

impl FwUpdate<Applying> {
    pub fn apply_complete(self) -> FwUpdate<WaitingReboot> {
        println!("Apply complete — waiting for reboot.");
        FwUpdate { version: self.version, _state: PhantomData }
    }
}

impl FwUpdate<WaitingReboot> {
    pub fn reboot(self) {
        println!("Rebooting into v{}...", self.version);
    }
}

// ── Применение ──

fn firmware_workflow() {
    let fw = FwUpdate::new();

    // fw.finish_upload();  // ❌ у FwUpdate<Idle> нет метода finish_upload

    let admin = FirmwareAdminToken { _private: () }; // из системы аутентификации
    let fw = fw.begin_upload(&admin, "2.10.1");
    let fw = fw.finish_upload();

    let digest = [0xAB; 32]; // вычислен при проверке
    let (fw, token) = fw.verify_ok(digest);

    let fw = fw.apply(token);
    // fw.apply(token);  // ❌ применение перемещённого значения: `token`

    let fw = fw.apply_complete();
    fw.reboot();
}
```

**Что показывают три такта вместе:**

| Такт | Протокол | Состояний | Композиция |
|:----:|----------|:------:|-------------|
| 1 | Сессия IPMI | 4 | Чистое типовое состояние |
| 2 | LTSSM PCIe | 5 | Типовое состояние и ветвь восстановления |
| 3 | Обновление прошивки | 6 | Типовое состояние, токены полномочий из главы 4 и одноразовое доказательство из главы 3 |

Каждый такт добавляет слой сложности. К третьему такту компилятор обеспечивает
порядок состояний, права администратора И однократное применение: три класса ошибок
устранены в одном автомате.

### Когда нужно типовое состояние

| Протокол | Типовое состояние оправдано? |
|----------|:------:|
| Жизненный цикл сессии IPMI | ✅ Да: аутентификация, активация, команда, закрытие |
| Обучение линии PCIe | ✅ Да: обнаружение, опрос, конфигурация, L0 |
| Рукопожатие TLS | ✅ Да: ClientHello, ServerHello, Finished |
| Перечисление USB | ✅ Да: подключено, запитано, по умолчанию, адресовано, сконфигурировано |
| Простой запрос и ответ | ⚠️ Скорее нет: всего два состояния |
| Сообщения без ответа | ❌ Нет: состояние отслеживать нечего |

## Упражнение: типовое состояние перечисления устройств USB

Смоделируйте устройство USB, проходящее шаги: `Attached` → `Powered` → `Default`
→ `Addressed` → `Configured`. Каждый переход расходует предыдущее состояние
и порождает следующее. Метод `send_data()` должен быть доступен только в `Configured`.

<details>
<summary>Решение</summary>

```rust,ignore
use std::marker::PhantomData;

pub struct Attached;
pub struct Powered;
pub struct Default;
pub struct Addressed;
pub struct Configured;

pub struct UsbDevice<State> {
    address: u8,
    _state: PhantomData<State>,
}

impl UsbDevice<Attached> {
    pub fn new() -> Self {
        UsbDevice { address: 0, _state: PhantomData }
    }
    pub fn power_on(self) -> UsbDevice<Powered> {
        UsbDevice { address: self.address, _state: PhantomData }
    }
}

impl UsbDevice<Powered> {
    pub fn reset(self) -> UsbDevice<Default> {
        UsbDevice { address: self.address, _state: PhantomData }
    }
}

impl UsbDevice<Default> {
    pub fn set_address(self, addr: u8) -> UsbDevice<Addressed> {
        UsbDevice { address: addr, _state: PhantomData }
    }
}

impl UsbDevice<Addressed> {
    pub fn configure(self) -> UsbDevice<Configured> {
        UsbDevice { address: self.address, _state: PhantomData }
    }
}

impl UsbDevice<Configured> {
    pub fn send_data(&self, _data: &[u8]) {
        // Доступно только в состоянии Configured
    }
}
```

</details>

## Главное

1. **Типовое состояние делает вызовы не в том порядке невозможными**: методы есть только в том состоянии, где они допустимы.
2. **Каждый переход расходует `self`**: сохранить старое состояние после перехода нельзя.
3. **Сочетайте с токенами полномочий**: `firmware_update()` требует И `Session<Active>`, И `AdminToken`.
4. **Три такта нарастающей сложности**: сессия IPMI даёт чистый автомат, LTSSM PCIe добавляет ветвь восстановления, обновление прошивки складывает автомат, токены и одноразовые доказательства.
5. **Не применяйте без нужды**: у протоколов запроса и ответа с двумя состояниями типовое состояние только усложняет код.
6. **Приём расширяется на весь Redfish**: глава 17 применяет типовое состояние к жизненному циклу сессии Redfish, глава 18 — к сборке ответов.

---
