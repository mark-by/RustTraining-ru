# 3. Приёмы newtype и типового состояния 🟡

> **Что вы изучите:**
> - Приём newtype для типобезопасности без затрат при компиляции
> - Приём типового состояния: недопустимые переходы становятся непредставимыми
> - Построитель с типовыми состояниями для проверяемого построения при компиляции
> - Приём конфигурационного трейта против роста числа обобщённых параметров

## newtype: типобезопасность без затрат

Приём newtype оборачивает существующий тип в кортежную структуру с одним полем.
Получается отдельный тип без накладных расходов при работе:

```rust
// Без newtype легко перепутать:
fn create_user(name: String, email: String, age: u32, employee_id: u32) { }
// create_user(name, email, age, id);  — а если перепутать age и id?
// create_user(name, email, id, age);  — КОМПИЛИРУЕТСЯ, НО ЭТО ОШИБКА

// С newtype компилятор ловит ошибку:
struct UserName(String);
struct Email(String);
struct Age(u32);
struct EmployeeId(u32);

fn create_user(name: UserName, email: Email, age: Age, id: EmployeeId) { }
// create_user(name, email, EmployeeId(42), Age(30));
// ❌ Ошибка компиляции: нужен Age, получен EmployeeId
```

### `impl Deref` для newtype: сила и ловушки

Реализация `Deref` на newtype даёт автоматическое приведение к ссылке на внутренний тип.
Так все методы внутреннего типа становятся доступны «бесплатно»:

```rust
use std::ops::Deref;

struct Email(String);

impl Email {
    fn new(raw: &str) -> Result<Self, &'static str> {
        if raw.contains('@') {
            Ok(Email(raw.to_string()))
        } else {
            Err("invalid email: missing @")
        }
    }
}

impl Deref for Email {
    type Target = str;
    fn deref(&self) -> &str { &self.0 }
}

// Теперь Email автоматически приводится к &str:
let email = Email::new("user@example.com").unwrap();
println!("Length: {}", email.len()); // Применяет str::len через Deref
```

Это удобно, но **пробивает дыру** в границе абстракции newtype: *каждый* метод целевого
типа становится вызываемым на обёртке.

#### Когда `Deref` уместен

| Случай | Пример | Почему это нормально |
|----------|---------|---------------|
| Обёртки умных указателей | `Box<T>`, `Arc<T>`, `MutexGuard<T>` | Вся цель обёртки — вести себя как `T` |
| Прозрачные «тонкие» обёртки | `String` и `str`, `PathBuf` и `Path`, `Vec<T>` и `[T]` | Обёртка есть надмножество целевого типа |
| newtype действительно И ЕСТЬ внутренний тип | `struct Hostname(String)`, где всегда нужны все строковые операции | Ограничение API ничего не даёт |

#### Когда `Deref` — антипаттерн

| Случай | Проблема |
|----------|---------|
| **Доменные типы с инвариантами** | `Email` приводится к `&str`, поэтому вызывающий может вызвать `.split_at()`, `.trim()` и другое, а они не сохраняют инвариант «должен быть @». Если кто-то сохранит обрезанный `&str` и восстановит тип, инвариант потеряется |
| **Типы с намеренно узким API** | `struct Password(String)` с `Deref<Target = str>` открывает `.as_bytes()`, `.chars()` и вывод `Debug`: ровно то, что вы хотели скрыть |
| **Имитация наследования** | `Deref` для автоматического приведения `ManagerWidget` к `Widget` имитирует наследование ООП. Это прямо не рекомендуется: см. Rust API Guidelines, C-DEREF |

> **Правило**: если newtype нужен для *типобезопасности* или *сужения API*, не реализуйте
> `Deref`. Если он нужен для *добавления возможностей* с сохранением всей поверхности
> внутреннего типа, как умный указатель, `Deref` подходит.

#### `DerefMut` удваивает риск

Если реализовать ещё и `DerefMut`, вызывающий сможет *менять* внутреннее значение напрямую,
обходя проверки в конструкторах:

```rust
use std::ops::{Deref, DerefMut};

struct PortNumber(u16);

impl Deref for PortNumber {
    type Target = u16;
    fn deref(&self) -> &u16 { &self.0 }
}

impl DerefMut for PortNumber {
    fn deref_mut(&mut self) -> &mut u16 { &mut self.0 }
}

let mut port = PortNumber(443);
*port = 0; // Обходит проверки: теперь порт некорректен
```

Реализуйте `DerefMut`, только если у внутреннего типа нет инвариантов, которые нужно хранить.

#### Предпочитайте явное делегирование

Когда нужна лишь *часть* методов внутреннего типа, делегируйте явно:

```rust
struct Email(String);

impl Email {
    fn new(raw: &str) -> Result<Self, &'static str> {
        if raw.contains('@') { Ok(Email(raw.to_string())) }
        else { Err("missing @") }
    }

    // Открываем только то, что имеет смысл:
    pub fn as_str(&self) -> &str { &self.0 }
    pub fn len(&self) -> usize { self.0.len() }
    pub fn domain(&self) -> &str {
        self.0.split('@').nth(1).unwrap_or("")
    }
    // .split_at(), .trim(), .replace() НЕ открыты
}
```

#### Clippy и экосистема

- **`clippy::wrong_self_convention`** может сработать, когда приведение `Deref` делает разрешение методов неожиданным: например, `is_empty()` выбирает версию внутреннего типа вместо вашей.
- **Rust API Guidelines** (C-DEREF) говорят: *«`Deref` должны реализовывать только умные указатели»*. Считайте это сильным правилом по умолчанию. Отступайте только с ясным обоснованием.
- Если нужна совместимость с трейтами, например передача `Email` туда, где ждут `&str`, реализуйте `AsRef<str>` и `Borrow<str>`. Это явные преобразования без неожиданного приведения.

#### Матрица решения

```text
Нужны ВСЕ методы внутреннего типа?
  ├─ ДА → Тип хранит инварианты или сужает API?
  │    ├─ НЕТ  → impl Deref ✅  умный указатель или прозрачная обёртка
  │    └─ ДА   → НЕ impl Deref ❌  инвариант утекает
  └─ НЕТ  → НЕ impl Deref ❌  применяйте AsRef или явное делегирование
```

### Типовое состояние: проверка протокола при компиляции

Приём типового состояния применяет систему типов, чтобы операции шли в верном порядке.
Недопустимые состояния становятся **непредставимыми**.

```mermaid
stateDiagram-v2
    [*] --> Disconnected: new()
    Disconnected --> Connected: connect()
    Connected --> Authenticated: authenticate()
    Authenticated --> Authenticated: request()
    Authenticated --> [*]: drop

    Disconnected --> Disconnected: ❌ request() не компилируется
    Connected --> Connected: ❌ request() не компилируется
```

> Каждый переход *расходует* `self` и возвращает новый тип: порядок проверяет компилятор.

```rust
// Задача: сетевое соединение должно быть:
// 1. Создано
// 2. Подключено
// 3. Аутентифицировано
// 4. Затем использовано для запросов
// Вызов request() до authenticate() должен быть ОШИБКОЙ КОМПИЛЯЦИИ.

// --- Маркеры типового состояния: типы нулевого размера ---
struct Disconnected;
struct Connected;
struct Authenticated;

// --- Соединение, параметризованное состоянием ---
struct Connection<State> {
    address: String,
    _state: std::marker::PhantomData<State>,
}

// Подключаться могут только неподключённые соединения:
impl Connection<Disconnected> {
    fn new(address: &str) -> Self {
        Connection {
            address: address.to_string(),
            _state: std::marker::PhantomData,
        }
    }

    fn connect(self) -> Connection<Connected> {
        println!("Connecting to {}...", self.address);
        Connection {
            address: self.address,
            _state: std::marker::PhantomData,
        }
    }
}

// Аутентифицироваться могут только подключённые:
impl Connection<Connected> {
    fn authenticate(self, _token: &str) -> Connection<Authenticated> {
        println!("Authenticating...");
        Connection {
            address: self.address,
            _state: std::marker::PhantomData,
        }
    }
}

// Запросы может делать только аутентифицированное соединение:
impl Connection<Authenticated> {
    fn request(&self, path: &str) -> String {
        format!("GET {} from {}", path, self.address)
    }
}

fn main() {
    let conn = Connection::new("api.example.com");
    // conn.request("/data"); // ❌ Ошибка компиляции: у Connection<Disconnected> нет метода request

    let conn = conn.connect();
    // conn.request("/data"); // ❌ Ошибка компиляции: у Connection<Connected> нет метода request

    let conn = conn.authenticate("secret-token");
    let response = conn.request("/data"); // ✅ Работает только после аутентификации
    println!("{response}");
}
```

> **Главное**: каждый переход *расходует* `self` и возвращает новый тип. После перехода
> старое состояние применить нельзя: это проверяет компилятор. Затрат при работе нет:
> `PhantomData` имеет нулевой размер, состояния стираются при компиляции.

**Сравнение с C++ и C#**: в C++ или C# такой порядок проверяют при работе: `if (!authenticated) throw ...`.
Приём типового состояния в Rust переносит проверку на компиляцию. Недопустимые состояния
в системе типов просто непредставимы.

### Построитель с типовыми состояниями

Практическое применение: построитель, который требует обязательные поля:

```rust
use std::marker::PhantomData;

// Маркеры обязательных полей
struct NeedsName;
struct NeedsPort;
struct Ready;

struct ServerConfig<State> {
    name: Option<String>,
    port: Option<u16>,
    max_connections: usize, // Необязательно, есть значение по умолчанию
    _state: PhantomData<State>,
}

impl ServerConfig<NeedsName> {
    fn new() -> Self {
        ServerConfig {
            name: None,
            port: None,
            max_connections: 100,
            _state: PhantomData,
        }
    }

    fn name(self, name: &str) -> ServerConfig<NeedsPort> {
        ServerConfig {
            name: Some(name.to_string()),
            port: self.port,
            max_connections: self.max_connections,
            _state: PhantomData,
        }
    }
}

impl ServerConfig<NeedsPort> {
    fn port(self, port: u16) -> ServerConfig<Ready> {
        ServerConfig {
            name: self.name,
            port: Some(port),
            max_connections: self.max_connections,
            _state: PhantomData,
        }
    }
}

impl ServerConfig<Ready> {
    fn max_connections(mut self, n: usize) -> Self {
        self.max_connections = n;
        self
    }

    fn build(self) -> Server {
        Server {
            name: self.name.unwrap(),
            port: self.port.unwrap(),
            max_connections: self.max_connections,
        }
    }
}

struct Server {
    name: String,
    port: u16,
    max_connections: usize,
}

fn main() {
    // Сначала имя, затем порт, затем сборка:
    let server = ServerConfig::new()
        .name("my-server")
        .port(8080)
        .max_connections(500)
        .build();

    // ServerConfig::new().port(8080); // ❌ Ошибка компиляции: у NeedsName нет метода port
    // ServerConfig::new().name("x").build(); // ❌ Ошибка компиляции: у NeedsPort нет метода build
}
```

***

## Разбор: типобезопасный пул соединений

Реальным системам нужны пулы соединений, где соединения проходят через определённые
состояния. Вот как приём типового состояния обеспечивает корректность в рабочем пуле:

```mermaid
stateDiagram-v2
    [*] --> Idle: pool.acquire()
    Idle --> Active: conn.begin_transaction()
    Active --> Active: conn.execute(query)
    Active --> Idle: conn.commit() или conn.rollback()
    Idle --> [*]: pool.release(conn)

    Active --> [*]: ❌ нельзя вернуть в пул посреди транзакции
```

```rust
use std::marker::PhantomData;

// Состояния
struct Idle;
struct InTransaction;

struct PooledConnection<State> {
    id: u32,
    _state: PhantomData<State>,
}

struct Pool {
    next_id: u32,
}

impl Pool {
    fn new() -> Self { Pool { next_id: 0 } }

    fn acquire(&mut self) -> PooledConnection<Idle> {
        self.next_id += 1;
        println!("[pool] Acquired connection #{}", self.next_id);
        PooledConnection { id: self.next_id, _state: PhantomData }
    }

    // Вернуть в пул можно только свободное соединение:
    // так транзакция не потеряется посреди работы
    fn release(&self, conn: PooledConnection<Idle>) {
        println!("[pool] Released connection #{}", conn.id);
    }
}

impl PooledConnection<Idle> {
    fn begin_transaction(self) -> PooledConnection<InTransaction> {
        println!("[conn #{}] BEGIN", self.id);
        PooledConnection { id: self.id, _state: PhantomData }
    }
}

impl PooledConnection<InTransaction> {
    fn execute(&self, query: &str) {
        println!("[conn #{}] EXEC: {}", self.id, query);
    }

    fn commit(self) -> PooledConnection<Idle> {
        println!("[conn #{}] COMMIT", self.id);
        PooledConnection { id: self.id, _state: PhantomData }
    }

    fn rollback(self) -> PooledConnection<Idle> {
        println!("[conn #{}] ROLLBACK", self.id);
        PooledConnection { id: self.id, _state: PhantomData }
    }
}

fn main() {
    let mut pool = Pool::new();

    let conn = pool.acquire();
    let conn = conn.begin_transaction();
    conn.execute("INSERT INTO users VALUES ('Alice')");
    conn.execute("INSERT INTO orders VALUES (1, 42)");
    let conn = conn.commit(); // Снова Idle
    pool.release(conn);       // ✅ Работает только для Idle

    // pool.release(conn_active); // ❌ Ошибка компиляции: InTransaction вернуть нельзя
}
```

**Почему это важно в рабочем коде**: соединение, потерянное посреди транзакции, держит
блокировки базы данных неограниченно долго. Приём типового состояния делает это
невозможным: вернуть соединение в пул до фиксации или отката нельзя.

***

## Приём конфигурационного трейта: против роста числа параметров

### Проблема

Когда у структуры появляется всё больше обязанностей, каждая опирается на обобщение
с ограничением трейта, и сигнатура типа разрастается:

```rust
trait SpiBus   { fn spi_transfer(&self, tx: &[u8], rx: &mut [u8]) -> Result<(), BusError>; }
trait ComPort  { fn com_send(&self, data: &[u8]) -> Result<usize, BusError>; }
trait I3cBus   { fn i3c_read(&self, addr: u8, buf: &mut [u8]) -> Result<(), BusError>; }
trait SmBus    { fn smbus_read_byte(&self, addr: u8, cmd: u8) -> Result<u8, BusError>; }
trait GpioBus  { fn gpio_set(&self, pin: u32, high: bool); }

// ❌ Каждый новый трейт шины добавляет ещё один обобщённый параметр
struct DiagController<S: SpiBus, C: ComPort, I: I3cBus, M: SmBus, G: GpioBus> {
    spi: S,
    com: C,
    i3c: I,
    smbus: M,
    gpio: G,
}
// Блоки impl, сигнатуры функций и вызывающий код повторяют весь список.
// Шестая шина означает правку каждого упоминания DiagController<S, C, I, M, G>.
```

Это называют **ростом числа обобщённых параметров**. Он размножается по блокам `impl`,
параметрам функций и зависимому коду: каждый обязан повторить полный список.

### Решение: конфигурационный трейт

Соберите все связанные типы в один трейт. Тогда у структуры **один** обобщённый параметр,
сколько бы компонентов она ни содержала:

```rust
#[derive(Debug)]
enum BusError {
    Timeout,
    NakReceived,
    HardwareFault(String),
}

// --- Трейты шин, без изменений ---
trait SpiBus {
    fn spi_transfer(&self, tx: &[u8], rx: &mut [u8]) -> Result<(), BusError>;
    fn spi_write(&self, data: &[u8]) -> Result<(), BusError>;
}

trait ComPort {
    fn com_send(&self, data: &[u8]) -> Result<usize, BusError>;
    fn com_recv(&self, buf: &mut [u8], timeout_ms: u32) -> Result<usize, BusError>;
}

trait I3cBus {
    fn i3c_read(&self, addr: u8, buf: &mut [u8]) -> Result<(), BusError>;
    fn i3c_write(&self, addr: u8, data: &[u8]) -> Result<(), BusError>;
}

// --- Конфигурационный трейт: по одному связанному типу на компонент ---
trait BoardConfig {
    type Spi: SpiBus;
    type Com: ComPort;
    type I3c: I3cBus;
}

// --- У DiagController РОВНО ОДИН обобщённый параметр ---
struct DiagController<Cfg: BoardConfig> {
    spi: Cfg::Spi,
    com: Cfg::Com,
    i3c: Cfg::I3c,
}
```

`DiagController<Cfg>` больше никогда не получит новый обобщённый параметр. Четвёртая шина
означает один связанный тип в `BoardConfig` и одно поле в `DiagController`. Сигнатуры
зависимого кода не меняются.

### Реализация контроллера

```rust
impl<Cfg: BoardConfig> DiagController<Cfg> {
    fn new(spi: Cfg::Spi, com: Cfg::Com, i3c: Cfg::I3c) -> Self {
        DiagController { spi, com, i3c }
    }

    fn read_flash_id(&self) -> Result<u32, BusError> {
        let cmd = [0x9F]; // JEDEC Read ID
        let mut id = [0u8; 4];
        self.spi.spi_transfer(&cmd, &mut id)?;
        Ok(u32::from_be_bytes(id))
    }

    fn send_bmc_command(&self, cmd: &[u8]) -> Result<Vec<u8>, BusError> {
        self.com.com_send(cmd)?;
        let mut resp = vec![0u8; 256];
        let n = self.com.com_recv(&mut resp, 1000)?;
        resp.truncate(n);
        Ok(resp)
    }

    fn read_sensor_temp(&self, sensor_addr: u8) -> Result<i16, BusError> {
        let mut buf = [0u8; 2];
        self.i3c.i3c_read(sensor_addr, &mut buf)?;
        Ok(i16::from_be_bytes(buf))
    }

    fn run_full_diag(&self) -> Result<DiagReport, BusError> {
        let flash_id = self.read_flash_id()?;
        let bmc_resp = self.send_bmc_command(b"VERSION\n")?;
        let cpu_temp = self.read_sensor_temp(0x48)?;
        let gpu_temp = self.read_sensor_temp(0x49)?;

        Ok(DiagReport {
            flash_id,
            bmc_version: String::from_utf8_lossy(&bmc_resp).to_string(),
            cpu_temp_c: cpu_temp,
            gpu_temp_c: gpu_temp,
        })
    }
}

#[derive(Debug)]
struct DiagReport {
    flash_id: u32,
    bmc_version: String,
    cpu_temp_c: i16,
    gpu_temp_c: i16,
}
```

### Сборка для рабочей системы

Одна реализация `BoardConfig` выбирает конкретные драйверы оборудования:

```rust
struct PlatformSpi  { dev: String, speed_hz: u32 }
struct UartCom      { dev: String, baud: u32 }
struct LinuxI3c     { dev: String }

impl SpiBus for PlatformSpi {
    fn spi_transfer(&self, tx: &[u8], rx: &mut [u8]) -> Result<(), BusError> {
        // В рабочем коде здесь ioctl(SPI_IOC_MESSAGE)
        rx[0..4].copy_from_slice(&[0xEF, 0x40, 0x18, 0x00]);
        Ok(())
    }
    fn spi_write(&self, _data: &[u8]) -> Result<(), BusError> { Ok(()) }
}

impl ComPort for UartCom {
    fn com_send(&self, _data: &[u8]) -> Result<usize, BusError> { Ok(0) }
    fn com_recv(&self, buf: &mut [u8], _timeout: u32) -> Result<usize, BusError> {
        let resp = b"BMC v2.4.1\n";
        buf[..resp.len()].copy_from_slice(resp);
        Ok(resp.len())
    }
}

impl I3cBus for LinuxI3c {
    fn i3c_read(&self, _addr: u8, buf: &mut [u8]) -> Result<(), BusError> {
        buf[0] = 0x00; buf[1] = 0x2D; // 45 °C
        Ok(())
    }
    fn i3c_write(&self, _addr: u8, _data: &[u8]) -> Result<(), BusError> { Ok(()) }
}

// ✅ Одна структура, одна реализация: все конкретные типы разрешаются здесь
struct ProductionBoard;
impl BoardConfig for ProductionBoard {
    type Spi = PlatformSpi;
    type Com = UartCom;
    type I3c = LinuxI3c;
}

fn main() {
    let ctrl = DiagController::<ProductionBoard>::new(
        PlatformSpi { dev: "/dev/spidev0.0".into(), speed_hz: 10_000_000 },
        UartCom     { dev: "/dev/ttyS0".into(),     baud: 115200 },
        LinuxI3c    { dev: "/dev/i3c-0".into() },
    );
    let report = ctrl.run_full_diag().unwrap();
    println!("{report:#?}");
}
```

### Сборка для тестов с подменой

Весь слой оборудования меняется другой реализацией `BoardConfig`:

```rust
struct MockSpi  { flash_id: [u8; 4] }
struct MockCom  { response: Vec<u8> }
struct MockI3c  { temps: std::collections::HashMap<u8, i16> }

impl SpiBus for MockSpi {
    fn spi_transfer(&self, _tx: &[u8], rx: &mut [u8]) -> Result<(), BusError> {
        rx[..4].copy_from_slice(&self.flash_id);
        Ok(())
    }
    fn spi_write(&self, _data: &[u8]) -> Result<(), BusError> { Ok(()) }
}

impl ComPort for MockCom {
    fn com_send(&self, _data: &[u8]) -> Result<usize, BusError> { Ok(0) }
    fn com_recv(&self, buf: &mut [u8], _timeout: u32) -> Result<usize, BusError> {
        let n = self.response.len().min(buf.len());
        buf[..n].copy_from_slice(&self.response[..n]);
        Ok(n)
    }
}

impl I3cBus for MockI3c {
    fn i3c_read(&self, addr: u8, buf: &mut [u8]) -> Result<(), BusError> {
        let temp = self.temps.get(&addr).copied().unwrap_or(0);
        buf[..2].copy_from_slice(&temp.to_be_bytes());
        Ok(())
    }
    fn i3c_write(&self, _addr: u8, _data: &[u8]) -> Result<(), BusError> { Ok(()) }
}

struct TestBoard;
impl BoardConfig for TestBoard {
    type Spi = MockSpi;
    type Com = MockCom;
    type I3c = MockI3c;
}

#[cfg(test)]
mod tests {
    use super::*;

    fn make_test_controller() -> DiagController<TestBoard> {
        let mut temps = std::collections::HashMap::new();
        temps.insert(0x48, 45i16);
        temps.insert(0x49, 72i16);

        DiagController::<TestBoard>::new(
            MockSpi  { flash_id: [0xEF, 0x40, 0x18, 0x00] },
            MockCom  { response: b"BMC v2.4.1\n".to_vec() },
            MockI3c  { temps },
        )
    }

    #[test]
    fn test_flash_id() {
        let ctrl = make_test_controller();
        assert_eq!(ctrl.read_flash_id().unwrap(), 0xEF401800);
    }

    #[test]
    fn test_sensor_temps() {
        let ctrl = make_test_controller();
        assert_eq!(ctrl.read_sensor_temp(0x48).unwrap(), 45);
        assert_eq!(ctrl.read_sensor_temp(0x49).unwrap(), 72);
    }

    #[test]
    fn test_full_diag() {
        let ctrl = make_test_controller();
        let report = ctrl.run_full_diag().unwrap();
        assert_eq!(report.flash_id, 0xEF401800);
        assert_eq!(report.cpu_temp_c, 45);
        assert_eq!(report.gpu_temp_c, 72);
        assert!(report.bmc_version.contains("2.4.1"));
    }
}
```

### Добавление новой шины позже

Когда нужна четвёртая шина, меняются только два места. Это `BoardConfig` и `DiagController`.
**Сигнатуры зависимого кода не меняются.** Число обобщённых параметров остаётся равным одному:

```rust
trait SmBus {
    fn smbus_read_byte(&self, addr: u8, cmd: u8) -> Result<u8, BusError>;
}

// 1. Добавляем один связанный тип:
trait BoardConfig {
    type Spi: SpiBus;
    type Com: ComPort;
    type I3c: I3cBus;
    type Smb: SmBus;     // ← новое
}

// 2. Добавляем одно поле:
struct DiagController<Cfg: BoardConfig> {
    spi: Cfg::Spi,
    com: Cfg::Com,
    i3c: Cfg::I3c,
    smb: Cfg::Smb,       // ← новое
}

// 3. Указываем конкретный тип в каждой реализации конфигурации:
impl BoardConfig for ProductionBoard {
    type Spi = PlatformSpi;
    type Com = UartCom;
    type I3c = LinuxI3c;
    type Smb = LinuxSmbus; // ← новое
}
```

### Когда применять этот приём

| Ситуация | Конфигурационный трейт? | Альтернатива |
|-----------|:-:|---|
| Три и больше обобщений с ограничениями трейтов | ✅ Да | — |
| Нужно менять весь слой оборудования или платформы | ✅ Да | — |
| Всего одно-два обобщения | ❌ Избыточно | Прямые обобщения |
| Нужен полиморфизм при работе | ❌ | Трейт-объекты `dyn Trait` |
| Открытая система расширений | ❌ | Карта типов или `Any` |
| Трейты компонентов образуют естественную группу: плата, платформа | ✅ Да | — |

### Главные свойства

- **Один обобщённый параметр навсегда**: у `DiagController<Cfg>` не появятся новые `<A, B, C, ...>`
- **Полностью статическая диспетчеризация**: без vtable, `dyn` и выделения памяти под трейт-объекты
- **Простая подмена в тестах**: `TestBoard` с подменёнными реализациями, без условной компиляции
- **Проверка при компиляции**: забытый связанный тип даёт ошибку компиляции, а не падение при работе
- **Проверено в бою**: этот приём применяет система `frame` в Substrate и Polkadot: более 20 связанных типов через один трейт `Config`

> **Главное — newtype и типовое состояние**
> - Newtype даёт типобезопасность при компиляции без затрат при работе
> - Типовое состояние превращает недопустимый переход в ошибку компиляции, а не в ошибку при работе
> - Конфигурационные трейты сдерживают рост числа обобщённых параметров в больших системах

> **См. также:** [глава 4 — PhantomData](ch04-phantomdata-types-that-carry-no-data.md) разбирает маркеры нулевого размера, на которых держится типовое состояние. [Глава 2 — трейты подробно](ch02-traits-in-depth.md) объясняет связанные типы в конфигурационном трейте.

---

## Разбор: две оси типового состояния — производитель и состояние протокола

Приёмы выше работают с одной осью за раз: типовое состояние проверяет *порядок протокола*,
абстракция трейтов поддерживает *разных производителей*. Реальным системам часто нужны
**обе оси сразу**: обёртка `Handle<Vendor, State>`, где доступные методы зависят и от
*производителя*, и от *текущего состояния*.

Раздел показывает приём **условных `impl` по двум осям**: блоки `impl` ограничены и
границей трейта производителя, и маркером состояния.

### Двумерная задача

Рассмотрим интерфейс отладочного пробника (JTAG и SWD). Пробники делают разные
производители. Каждый пробник нужно разблокировать, прежде чем регистры станут доступны.
Некоторые производители дополнительно поддерживают прямой доступ к памяти, но только
после *расширенной разблокировки*, которая настраивает порт доступа к памяти:

```mermaid
graph LR
    subgraph "Все производители"
        L["🔒 Locked"] -- "unlock()" --> U["🔓 Unlocked"]
    end
    subgraph "Только производители с памятью"
        U -- "extended_unlock()" --> E["🔓🧠 ExtendedUnlocked"]
    end

    U -. "read_reg() / write_reg()" .-> U
    E -. "read_reg() / write_reg()" .-> E
    E -. "read_memory() / write_memory()" .-> E

    style L fill:#fee,stroke:#c33
    style U fill:#efe,stroke:#3a3
    style E fill:#eef,stroke:#33c
```

**Матрица возможностей**, то есть какие методы есть для пары «производитель и состояние»,
двумерна:

```mermaid
block-beta
    columns 4
    space header1["Locked"] header2["Unlocked"] header3["ExtendedUnlocked"]
    basic["Базовый производитель"]:1 b1["unlock()"] b2["read_reg()<br/>write_reg()"] b3["— недостижимо —"]
    memory["Производитель с памятью"]:1 m1["unlock()"] m2["read_reg()<br/>write_reg()<br/>extended_unlock()"] m3["read_reg()<br/>write_reg()<br/>read_memory()<br/>write_memory()"]

    style b1 fill:#ffd,stroke:#aa0
    style b2 fill:#efe,stroke:#3a3
    style b3 fill:#eee,stroke:#999,stroke-dasharray: 5 5
    style m1 fill:#ffd,stroke:#aa0
    style m2 fill:#efe,stroke:#3a3
    style m3 fill:#eef,stroke:#33c
```

Задача: выразить эту матрицу **полностью при компиляции** со статической диспетчеризацией.
Тогда вызов `extended_unlock()` на базовом пробнике или `read_memory()` на соединении
без расширенной разблокировки будет ошибкой компиляции.

### Решение: `Jtag<V, S>` с маркерными трейтами

**Шаг 1. Маркеры состояний и возможностей:**

```rust,ignore
use std::marker::PhantomData;

// Маркеры состояний нулевого размера: затрат при работе нет
struct Locked;
struct Unlocked;
struct ExtendedUnlocked;

// Маркерные трейты говорят, какие возможности есть у состояния
trait HasRegAccess {}
impl HasRegAccess for Unlocked {}
impl HasRegAccess for ExtendedUnlocked {}

trait HasMemAccess {}
impl HasMemAccess for ExtendedUnlocked {}
```

> **Зачем маркерные трейты, а не только конкретные состояния?**
> Запись `impl<V, S: HasRegAccess> Jtag<V, S>` означает, что `read_reg()` работает в *любом*
> состоянии с доступом к регистрам. Сегодня это `Unlocked` и `ExtendedUnlocked`. Если завтра
> появится `DebugHalted`, достаточно одной строки: `impl HasRegAccess for DebugHalted {}`.
> Все функции регистров заработают с ним автоматически, без правок.

**Шаг 2. Трейты производителей с низкоуровневыми операциями:**

```rust,ignore
// Каждый производитель пробников реализует это
trait JtagVendor {
    fn raw_unlock(&mut self);
    fn raw_read_reg(&self, addr: u32) -> u32;
    fn raw_write_reg(&mut self, addr: u32, val: u32);
}

// Производители с доступом к памяти реализуют ещё и этот надтрейт
trait JtagMemoryVendor: JtagVendor {
    fn raw_extended_unlock(&mut self);
    fn raw_read_memory(&self, addr: u64, buf: &mut [u8]);
    fn raw_write_memory(&mut self, addr: u64, data: &[u8]);
}
```

**Шаг 3. Обёртка с условными блоками `impl`:**

```rust,ignore
struct Jtag<V, S = Locked> {
    vendor: V,
    _state: PhantomData<S>,
}

// Создание: всегда в состоянии Locked
impl<V: JtagVendor> Jtag<V, Locked> {
    fn new(vendor: V) -> Self {
        Jtag { vendor, _state: PhantomData }
    }

    fn unlock(mut self) -> Jtag<V, Unlocked> {
        self.vendor.raw_unlock();
        Jtag { vendor: self.vendor, _state: PhantomData }
    }
}

// Работа с регистрами: любой производитель, любое состояние с HasRegAccess
impl<V: JtagVendor, S: HasRegAccess> Jtag<V, S> {
    fn read_reg(&self, addr: u32) -> u32 {
        self.vendor.raw_read_reg(addr)
    }
    fn write_reg(&mut self, addr: u32, val: u32) {
        self.vendor.raw_write_reg(addr, val);
    }
}

// Расширенная разблокировка: только производители с памятью, только из Unlocked
impl<V: JtagMemoryVendor> Jtag<V, Unlocked> {
    fn extended_unlock(mut self) -> Jtag<V, ExtendedUnlocked> {
        self.vendor.raw_extended_unlock();
        Jtag { vendor: self.vendor, _state: PhantomData }
    }
}

// Работа с памятью: только производители с памятью, только ExtendedUnlocked
impl<V: JtagMemoryVendor, S: HasMemAccess> Jtag<V, S> {
    fn read_memory(&self, addr: u64, buf: &mut [u8]) {
        self.vendor.raw_read_memory(addr, buf);
    }
    fn write_memory(&mut self, addr: u64, data: &[u8]) {
        self.vendor.raw_write_memory(addr, data);
    }
}
```

Каждый блок `impl` кодирует одну ячейку или строку матрицы возможностей. Матрицу проверяет
компилятор, проверок при работе нет.

### Реализации производителей

Новый производитель означает реализацию низкоуровневых методов на **одной структуре**.
Копирования структуры для каждого состояния и шаблонного делегирования нет:

```rust,ignore
// Производитель A: базовый пробник, только доступ к регистрам
struct BasicProbe { port: u16 }

impl JtagVendor for BasicProbe {
    fn raw_unlock(&mut self)                    { /* последовательность сброса TAP */ }
    fn raw_read_reg(&self, addr: u32) -> u32    { /* сканирование DR */  0 }
    fn raw_write_reg(&mut self, addr: u32, val: u32) { /* сканирование DR */ }
}
// BasicProbe НЕ реализует JtagMemoryVendor.
// extended_unlock() не скомпилируется для Jtag<BasicProbe, _>.

// Производитель B: полный пробник, регистры и память
struct DapProbe { serial: String }

impl JtagVendor for DapProbe {
    fn raw_unlock(&mut self)                    { /* переключение SWD, чтение DPIDR */ }
    fn raw_read_reg(&self, addr: u32) -> u32    { /* чтение регистра AP */ 0 }
    fn raw_write_reg(&mut self, addr: u32, val: u32) { /* запись регистра AP */ }
}

impl JtagMemoryVendor for DapProbe {
    fn raw_extended_unlock(&mut self)           { /* выбор MEM-AP, включение питания */ }
    fn raw_read_memory(&self, addr: u64, buf: &mut [u8])  { /* чтение MEM-AP */ }
    fn raw_write_memory(&mut self, addr: u64, data: &[u8]) { /* запись MEM-AP */ }
}
```

### Что запрещает компилятор

| Попытка | Ошибка | Причина |
|---------|-------|-----|
| `Jtag<_, Locked>::read_reg()` | нет метода `read_reg` | `Locked` не реализует `HasRegAccess` |
| `Jtag<BasicProbe, _>::extended_unlock()` | нет метода `extended_unlock` | `BasicProbe` не реализует `JtagMemoryVendor` |
| `Jtag<_, Unlocked>::read_memory()` | нет метода `read_memory` | `Unlocked` не реализует `HasMemAccess` |
| Повторный вызов `unlock()` | значение использовано после перемещения | `unlock()` расходует `self` |

Все четыре ошибки находятся **при компиляции**. Паник, `Option` и перечисления состояния
при работе нет.

### Обобщённые функции

Функции ограничивают только те оси, которые им нужны:

```rust,ignore
/// Работает с ЛЮБЫМ производителем и ЛЮБЫМ состоянием с доступом к регистрам.
fn read_idcode<V: JtagVendor, S: HasRegAccess>(jtag: &Jtag<V, S>) -> u32 {
    jtag.read_reg(0x00)
}

/// Компилируется только для производителей с памятью в состоянии ExtendedUnlocked.
fn dump_firmware<V: JtagMemoryVendor, S: HasMemAccess>(jtag: &Jtag<V, S>) {
    let mut buf = [0u8; 256];
    jtag.read_memory(0x0800_0000, &mut buf);
}
```

`read_idcode` не важно, `Unlocked` это или `ExtendedUnlocked`: требуется только
`HasRegAccess`. Здесь маркерные трейты выигрывают у жёстко заданных состояний в сигнатурах.

### Тот же приём в другой области: хранилища

Приём двух осей не привязан к оборудованию. Вот та же структура для слоя хранения,
где часть хранилищ поддерживает транзакции:

```rust,ignore
// Состояния
struct Closed;
struct Open;
struct InTransaction;

trait HasReadWrite {}
impl HasReadWrite for Open {}
impl HasReadWrite for InTransaction {}

// Трейты хранилищ
trait StorageBackend {
    fn raw_open(&mut self);
    fn raw_read(&self, key: &[u8]) -> Option<Vec<u8>>;
    fn raw_write(&mut self, key: &[u8], value: &[u8]);
}

trait TransactionalBackend: StorageBackend {
    fn raw_begin(&mut self);
    fn raw_commit(&mut self);
    fn raw_rollback(&mut self);
}

// Обёртка
struct Store<B, S = Closed> { backend: B, _s: PhantomData<S> }

impl<B: StorageBackend> Store<B, Closed> {
    fn open(mut self) -> Store<B, Open> { self.backend.raw_open(); /* ... */ todo!() }
}
impl<B: StorageBackend, S: HasReadWrite> Store<B, S> {
    fn read(&self, key: &[u8]) -> Option<Vec<u8>>  { self.backend.raw_read(key) }
    fn write(&mut self, key: &[u8], val: &[u8])    { self.backend.raw_write(key, val) }
}
impl<B: TransactionalBackend> Store<B, Open> {
    fn begin(mut self) -> Store<B, InTransaction>   { /* ... */ todo!() }
}
impl<B: TransactionalBackend> Store<B, InTransaction> {
    fn commit(mut self) -> Store<B, Open>           { /* ... */ todo!() }
    fn rollback(mut self) -> Store<B, Open>         { /* ... */ todo!() }
}
```

Хранилище плоских файлов реализует только `StorageBackend`: `begin()` не скомпилируется.
Хранилище на базе данных добавляет `TransactionalBackend`, и становится доступен полный
цикл `Open → InTransaction → Open`.

### Когда брать этот приём

| Признак | Почему подходят две оси |
|--------|--------------------|
| Две независимые оси: «кто предоставляет» и «в каком состоянии» | Матрица блоков `impl` кодирует обе |
| У части поставщиков строго больше возможностей | Надтрейт `MemoryVendor: Vendor` и условный `impl` |
| Ошибка состояния или возможности — дефект безопасности или корректности | Запрет при компиляции лучше проверок при работе |
| Нужна статическая диспетчеризация без vtable | `PhantomData` и обобщения дают отсутствие затрат |

| Признак | Что проще |
|--------|---------------------------|
| Меняется только одна ось: состояние ИЛИ производитель | Одна ось типового состояния или обычные трейт-объекты |
| Три и больше независимых осей | Приём конфигурационного трейта выше: он собирает оси в связанные типы |
| Полиморфизм при работе допустим | Перечисление состояний и `dyn` проще |

> **Когда осей становится три и больше:**
> Если вы пишете `Handle<V, S, D, T>` (производитель, состояние, уровень отладки, транспорт),
> список обобщённых параметров вас предупреждает. Соберите *ось производителя* в
> конфигурационный трейт со связанными типами ([приём конфигурационного трейта](#приём-конфигурационного-трейта-против-роста-числа-параметров)
> из начала главы), оставив обобщённым
> только *состояние*: `Handle<Cfg, S>`. Конфигурационный трейт соберёт `type Vendor`,
> `type Transport` и другое в один параметр, а ось состояния сохранит проверку переходов
> при компиляции. Это естественное развитие, а не переписывание: типы производителя
> переезжают в `Cfg`, механизм типового состояния не меняется.

> **Главное**: приём двух осей — пересечение типового состояния и абстракции трейтов.
> Каждый блок `impl` соответствует одной ячейке матрицы «производитель × состояние».
> Компилятор проверяет всю матрицу: без проверок при работе, без паник на невозможных
> состояниях и без затрат.

---

### Упражнение: типобезопасный автомат состояний ★★ (около 30 минут)

Постройте автомат светофора на приёме типового состояния. Светофор должен переходить
`Red → Green → Yellow → Red`, другие порядки невозможны.

<details>
<summary>🔑 Решение</summary>

```rust
use std::marker::PhantomData;

struct Red;
struct Green;
struct Yellow;

struct TrafficLight<State> {
    _state: PhantomData<State>,
}

impl TrafficLight<Red> {
    fn new() -> Self {
        println!("🔴 Red — STOP");
        TrafficLight { _state: PhantomData }
    }

    fn go(self) -> TrafficLight<Green> {
        println!("🟢 Green — GO");
        TrafficLight { _state: PhantomData }
    }
}

impl TrafficLight<Green> {
    fn caution(self) -> TrafficLight<Yellow> {
        println!("🟡 Yellow — CAUTION");
        TrafficLight { _state: PhantomData }
    }
}

impl TrafficLight<Yellow> {
    fn stop(self) -> TrafficLight<Red> {
        println!("🔴 Red — STOP");
        TrafficLight { _state: PhantomData }
    }
}

fn main() {
    let light = TrafficLight::new(); // Red
    let light = light.go();          // Green
    let light = light.caution();     // Yellow
    let _light = light.stop();       // Red

    // light.caution(); // ❌ Ошибка компиляции: у Red нет метода caution
    // TrafficLight::new().stop(); // ❌ Ошибка компиляции: у Red нет метода stop
}
```

**Главное**: недопустимые переходы дают ошибку компиляции, а не панику при работе.

</details>

***
