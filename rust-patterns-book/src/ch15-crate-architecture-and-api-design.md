# 15. Архитектура крейта и проектирование API 🟡

> **Что вы изучите:**
> - Соглашения о структуре модулей и приёмы повторного экспорта
> - Чек-лист проектирования открытого API отточенного крейта
> - Удобные параметры: `impl Into`, `AsRef`, `Cow`
> - Принцип «разбирай, не проверяй» через `TryFrom` и проверенные типы
> - Флаги возможностей, условную компиляцию и организацию рабочего пространства

## Соглашения о структуре модулей

```text
my_crate/
├── Cargo.toml
├── src/
│   ├── lib.rs          # Корень крейта: повторные экспорты и открытый API
│   ├── config.rs       # Модуль по назначению
│   ├── parser/         # Сложный модуль с подмодулями
│   │   ├── mod.rs      # или parser.rs на уровне родителя: Rust 2018+
│   │   ├── lexer.rs
│   │   └── ast.rs
│   ├── error.rs        # Типы ошибок
│   └── utils.rs        # Внутренние помощники, pub(crate)
├── tests/
│   └── integration.rs  # Интеграционные тесты
├── benches/
│   └── perf.rs         # Измерения быстродействия
└── examples/
    └── basic.rs        # cargo run --example basic
```

```rust
// lib.rs: собираем открытый API повторными экспортами
mod config;
mod error;
mod parser;
mod utils;

// Экспортируем то, что нужно пользователям:
pub use config::Config;
pub use error::Error;
pub use parser::Parser;

// Открытые типы находятся в корне крейта, поэтому пользователи пишут:
// use my_crate::Config;
// А НЕ: use my_crate::config::Config;
```

**Модификаторы видимости**:

| Модификатор | Кому видно |
|----------|-----------|
| `pub` | Всем |
| `pub(crate)` | Только этому крейту |
| `pub(super)` | Родительскому модулю |
| `pub(in path)` | Указанному модулю-предку |
| нет модификатора | Текущему модулю и дочерним |

### Чек-лист открытого API

1. **Принимайте ссылки, возвращайте владение**: `fn process(input: &str) -> String`
2. **Применяйте `impl Trait` в параметрах**: `fn read(r: impl Read)` вместо `fn read<R: Read>(r: R)`: сигнатура чище
3. **Возвращайте `Result`, а не паникуйте**: пусть вызывающий решает, как обрабатывать ошибку
4. **Реализуйте стандартные трейты**: `Debug`, `Display`, `Clone`, `Default`, `From` и `Into`
5. **Делайте некорректные состояния непредставимыми**: применяйте типовое состояние и newtype
6. **Применяйте построитель для сложной конфигурации**: с типовым состоянием, если поля обязательны
7. **Закрывайте трейты, которые пользователи не должны реализовывать**: `pub trait Sealed: private::Sealed {}`
8. **Помечайте типы и функции `#[must_use]`**: так нельзя молча отбросить важные `Result`, guard или значения. Помечайте всё, где игнорирование результата почти наверняка ошибка:
   ````rust
   #[must_use = "dropping the guard immediately releases the lock"]
   pub struct LockGuard<'a, T> { /* ... */ }

   #[must_use]
   pub fn validate(input: &str) -> Result<ValidInput, ValidationError> { /* ... */ }
   ````

```rust
// Закрытый трейт: пользователи применяют, но не реализуют
mod private {
    pub trait Sealed {}
}

pub trait DatabaseDriver: private::Sealed {
    fn connect(&self, url: &str) -> Connection;
}

// Только типы ЭТОГО крейта могут реализовать Sealed,
// значит только мы можем реализовать DatabaseDriver
pub struct PostgresDriver;
impl private::Sealed for PostgresDriver {}
impl DatabaseDriver for PostgresDriver {
    fn connect(&self, url: &str) -> Connection { /* ... */ }
}
```

> **`#[non_exhaustive]`**: помечайте так открытые перечисления и структуры, чтобы
> добавление вариантов или полей не было несовместимым изменением. Зависимый код обязан
> применять ветвь по умолчанию `_ =>` в `match` и не может создать тип литералом структуры:
> ```rust
> #[non_exhaustive]
> pub enum DiagError {
>     Timeout,
>     HardwareFault,
>     // Новый вариант в будущем выпуске НЕ нарушает semver.
> }
> ```

### Удобные параметры: `impl Into`, `AsRef`, `Cow`

Один из самых полезных приёмов API в Rust — принимать в параметрах **самый общий тип**.
Тогда вызывающему не нужны повторяющиеся `.to_string()`, `&*s` и `.as_ref()` в каждом
месте вызова. Это версия Rust для принципа «будь снисходителен к тому, что принимаешь».

#### `impl Into<T>`: принимаем всё преобразуемое

```rust
// ❌ Трение: вызывающий преобразует вручную
fn connect(host: String, port: u16) -> Connection {
    // ...
}
connect("localhost".to_string(), 5432);  // Раздражающий .to_string()
connect(hostname.clone(), 5432);          // Лишний клон, хотя String уже есть

// ✅ Удобно: принимаем всё, что преобразуется в String
fn connect(host: impl Into<String>, port: u16) -> Connection {
    let host = host.into();  // Преобразуем один раз внутри функции
    // ...
}
connect("localhost", 5432);     // &str: без трения
connect(hostname, 5432);        // String: перемещение, без клона
```

Это работает, потому что пара трейтов `From` и `Into` даёт общие преобразования.
Принимая `impl Into<T>`, вы говорите: «дайте что угодно, что умеет стать `T`».

#### `AsRef<T>`: заимствование как ссылка

`AsRef<T>` — заимствующий аналог `Into<T>`. Применяйте его, когда данные нужно только
*читать*, а не забирать во владение:

```rust
use std::path::Path;

// ❌ Заставляем вызывающего преобразовывать в &Path
fn file_exists(path: &Path) -> bool {
    path.exists()
}
file_exists(Path::new("/tmp/test.txt"));  // Неудобно

// ✅ Принимаем всё, что ведёт себя как &Path
fn file_exists(path: impl AsRef<Path>) -> bool {
    path.as_ref().exists()
}
file_exists("/tmp/test.txt");                    // &str ✅
file_exists(String::from("/tmp/test.txt"));      // String ✅
file_exists(Path::new("/tmp/test.txt"));         // &Path ✅
file_exists(PathBuf::from("/tmp/test.txt"));     // PathBuf ✅

// Тот же приём для строковых параметров:
fn log_message(msg: impl AsRef<str>) {
    println!("[LOG] {}", msg.as_ref());
}
log_message("hello");                    // &str ✅
log_message(String::from("hello"));      // String ✅
```

#### `Cow<T>`: клонирование при записи

`Cow<'a, T>` (Clone on Write) откладывает выделение памяти до необходимости изменения.
Он хранит либо заимствованный `&T`, либо собственный `T::Owned`. Это идеально, когда
большинству вызовов изменение не нужно:

```rust
use std::borrow::Cow;

/// Нормализует сообщение диагностики: выделяет память, только если изменения нужны.
fn normalize_message(msg: &str) -> Cow<'_, str> {
    if msg.contains('\t') || msg.contains('\r') {
        // Нужно выделить память: содержимое меняется
        Cow::Owned(msg.replace('\t', "    ").replace('\r', ""))
    } else {
        // Без выделения: заимствуем исходное
        Cow::Borrowed(msg)
    }
}

// Большинство сообщений проходят без выделения памяти:
let clean = normalize_message("All tests passed");          // Borrowed: бесплатно
let fixed = normalize_message("Error:\tfailed\r\n");        // Owned: выделено

// Cow<str> реализует Deref<Target = str>, поэтому работает как &str:
println!("{}", clean);
println!("{}", fixed.to_uppercase());
```

#### Кратко: что выбрать

```text
Нужно владение данными внутри функции?
├── ДА → impl Into<T>
│        «Дайте что угодно, что может стать T»
└── НЕТ → Данные нужно только читать?
     ├── ДА → impl AsRef<T> или &T
     │        «Дайте что угодно, что я могу заимствовать как &T»
     └── ВОЗМОЖНО, иногда нужно менять?
          └── Cow<'_, T>
              «Заимствуй, если можно, клонируй только при необходимости»
```

| Приём | Владение | Выделение памяти | Когда применять |
|---------|-----------|------------|-------------|
| `&str` | Заимствование | Никогда | Простые строковые параметры |
| `impl AsRef<str>` | Заимствование | Никогда | Принимает String, &str и другое, только чтение |
| `impl Into<String>` | Владение | При преобразовании | Принимает &str, String, значение будет храниться |
| `Cow<'_, str>` | Любое | Только при изменении | Обработка, которая обычно не меняет данные |
| `&[u8]` и `impl AsRef<[u8]>` | Заимствование | Никогда | API для байт |

> **`Borrow<T>` и `AsRef<T>`**: оба дают `&T`, но `Borrow<T>` дополнительно гарантирует,
> что `Eq`, `Ord` и `Hash` **согласованы** между исходной и заимствованной формой. Поэтому
> `HashMap<String, V>::get()` принимает `&Q где String: Borrow<Q>`, а не `AsRef`. Применяйте
> `Borrow`, когда заимствованная форма служит ключом поиска. `AsRef` — для обычных
> параметров «дайте ссылку».

#### Сочетание преобразований в API

```rust
/// Продуманный API диагностики с удобными параметрами:
pub struct DiagRunner {
    name: String,
    config_path: PathBuf,
    results: HashMap<String, TestResult>,
}

impl DiagRunner {
    /// Принимает строкоподобный тип для имени и путь любого вида.
    pub fn new(
        name: impl Into<String>,
        config_path: impl Into<PathBuf>,
    ) -> Self {
        DiagRunner {
            name: name.into(),
            config_path: config_path.into(),
        }
    }

    /// Принимает любой AsRef<str> для поиска без изменения.
    pub fn get_result(&self, test_name: impl AsRef<str>) -> Option<&TestResult> {
        self.results.get(test_name.as_ref())
    }
}

// Все варианты работают без трения у вызывающего:
let runner = DiagRunner::new("GPU Diag", "/etc/diag_tool/config.json");
let runner = DiagRunner::new(format!("Diag-{}", node_id), config_path);
let runner = DiagRunner::new(name_string, path_buf);
```

***

## Разбор: открытый API крейта до и после

Реальный пример: внутренний API на строках превращается в удобный типобезопасный открытый API.
Рассмотрим крейт разбора конфигурации.

**Было** (всё строки, легко ошибиться):

```rust
// ❌ Все параметры строки: проверки при компиляции нет
pub fn parse_config(path: &str, format: &str, strict: bool) -> Result<Config, String> {
    // Какие форматы допустимы: "json"? "JSON"? "Json"?
    // path — путь к файлу или URL?
    // Что вообще значит "strict"?
    todo!()
}
```

**Стало** (типобезопасно, самодокументируемо):

```rust
use std::path::Path;

/// Поддерживаемые форматы конфигурации.
#[derive(Debug, Clone, Copy)]
#[non_exhaustive]  // Новые форматы не ломают зависимый код
pub enum Format {
    Json,
    Toml,
    Yaml,
}

/// Задаёт строгость разбора.
#[derive(Debug, Clone, Copy, Default)]
pub enum Strictness {
    /// Отклонять неизвестные поля: режим по умолчанию для библиотек
    #[default]
    Strict,
    /// Игнорировать неизвестные поля: удобно для совместимых конфигураций
    Lenient,
}

pub fn parse_config(
    path: &Path,          // Тип обязывает: путь в файловой системе
    format: Format,       // Перечисление: неверный формат передать нельзя
    strictness: Strictness,  // Именованные варианты вместо голого bool
) -> Result<Config, ConfigError> {
    todo!()
}
```

**Что улучшилось**:

| Свойство | Было | Стало |
|--------|--------|-------|
| Проверка формата | Сравнение строк при работе | Перечисление при компиляции |
| Тип пути | Голый `&str`: могло быть что угодно | `&Path`: путь в файловой системе |
| Строгость | Загадочный `bool` | Самодокументируемое перечисление |
| Тип ошибки | `String` без структуры | `ConfigError` со структурой |
| Расширяемость | Ломает зависимый код | `#[non_exhaustive]` |

> **Правило**: если вы пишете `match` по строковым значениям, замените параметр
> перечислением. Если параметр — `bool`, смысл которого неочевиден из контекста,
> возьмите перечисление из двух вариантов.

***

### Разбирай, не проверяй: `TryFrom` и проверенные типы

Принцип «разбирай, не проверяй» говорит: **не проверяйте данные и не передавайте дальше
непроверенную форму. Разберите данные в тип, который существует, только если данные
корректны.** Стандартный инструмент — трейт `TryFrom`.

#### Проблема: проверка без принуждения

```rust
// ❌ Проверка и использование: ничто не мешает применить некорректное значение
fn process_port(port: u16) {
    if port == 0 || port > 65535 {
        panic!("Invalid port");           // Мы проверили, но...
    }
    start_server(port);                    // А если кто-то вызовет start_server(0) напрямую?
}

// ❌ Всё строки: адрес почты это просто String, любой мусор проходит
fn send_email(to: String, body: String) {
    // to — действительно адрес почты? Мы не знаем.
    // Кто-то может передать "not-an-email", и мы узнаем это только на сервере SMTP.
}
```

#### Решение: разбор в проверенный newtype через `TryFrom`

```rust
use std::convert::TryFrom;
use std::fmt;

/// Проверенный номер порта TCP, от 1 до 65535.
/// Если у вас есть Port, значение гарантированно корректно.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Port(u16);

impl TryFrom<u16> for Port {
    type Error = PortError;

    fn try_from(value: u16) -> Result<Self, Self::Error> {
        if value == 0 {
            Err(PortError::Zero)
        } else {
            Ok(Port(value))
        }
    }
}

impl Port {
    pub fn get(&self) -> u16 { self.0 }
}

#[derive(Debug)]
pub enum PortError {
    Zero,
    InvalidFormat,
}

impl fmt::Display for PortError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            PortError::Zero => write!(f, "port must be non-zero"),
            PortError::InvalidFormat => write!(f, "invalid port format"),
        }
    }
}

impl std::error::Error for PortError {}

// Теперь корректность обеспечивает система типов:
fn start_server(port: Port) {
    // Проверка не нужна: Port создаётся только через TryFrom,
    // а он уже проверил корректность.
    println!("Listening on port {}", port.get());
}

// Применение:
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let port = Port::try_from(8080)?;   // ✅ Проверено один раз на границе
    start_server(port);                  // Ниже повторных проверок нет

    let bad = Port::try_from(0);         // ❌ Err(PortError::Zero)
    Ok(())
}
```

#### Реальный пример: проверенный адрес IPMI

```rust
/// Проверенный адрес подчинённого устройства IPMI: 0x20–0xFE, только чётные.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct IpmiAddr(u8);

#[derive(Debug)]
pub enum IpmiAddrError {
    Odd(u8),
    OutOfRange(u8),
}

impl fmt::Display for IpmiAddrError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            IpmiAddrError::Odd(v) => write!(f, "IPMI address 0x{v:02X} must be even"),
            IpmiAddrError::OutOfRange(v) => {
                write!(f, "IPMI address 0x{v:02X} out of range (0x20..=0xFE)")
            }
        }
    }
}

impl TryFrom<u8> for IpmiAddr {
    type Error = IpmiAddrError;

    fn try_from(value: u8) -> Result<Self, Self::Error> {
        if value % 2 != 0 {
            Err(IpmiAddrError::Odd(value))
        } else if value < 0x20 || value > 0xFE {
            Err(IpmiAddrError::OutOfRange(value))
        } else {
            Ok(IpmiAddr(value))
        }
    }
}

impl IpmiAddr {
    pub fn get(&self) -> u8 { self.0 }
}

// Зависимому коду повторная проверка не нужна:
fn send_ipmi_command(addr: IpmiAddr, cmd: u8, data: &[u8]) -> Result<Vec<u8>, IpmiError> {
    // addr.get() гарантированно даёт корректный чётный адрес IPMI
    raw_ipmi_send(addr.get(), cmd, data)
}
```

#### Разбор строк через `FromStr`

Для типов, которые часто разбирают из текста (аргументы командной строки, файлы
конфигурации), реализуйте `FromStr`:

```rust
use std::str::FromStr;

impl FromStr for Port {
    type Err = PortError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let n: u16 = s.parse().map_err(|_| PortError::InvalidFormat)?;
        Port::try_from(n)
    }
}

// Теперь работает .parse():
let port: Port = "8080".parse()?;   // Проверка за один шаг

// И работа с clap:
// #[derive(Parser)]
// struct Args {
//     #[arg(short, long)]
//     port: Port,   // clap сам вызывает FromStr
// }
```

#### Цепочка `TryFrom` для сложной проверки

```rust
// Заготовки типов для примера. В рабочем коде они живут
// в отдельных модулях со своими реализациями TryFrom.
```

```rust
# struct Hostname(String);
# impl TryFrom<String> for Hostname {
#     type Error = String;
#     fn try_from(s: String) -> Result<Self, String> { Ok(Hostname(s)) }
# }
# struct Timeout(u64);
# impl TryFrom<u64> for Timeout {
#     type Error = String;
#     fn try_from(ms: u64) -> Result<Self, String> {
#         if ms == 0 { Err("timeout must be > 0".into()) } else { Ok(Timeout(ms)) }
#     }
# }
# struct RawConfig { host: String, port: u16, timeout_ms: u64 }
# #[derive(Debug)]
# enum ConfigError {
#     InvalidHost(String),
#     InvalidPort(PortError),
#     InvalidTimeout(String),
# }
# impl From<std::io::Error> for ConfigError {
#     fn from(e: std::io::Error) -> Self { ConfigError::InvalidHost(e.to_string()) }
# }
# impl From<serde_json::Error> for ConfigError {
#     fn from(e: serde_json::Error) -> Self { ConfigError::InvalidHost(e.to_string()) }
# }
/// Проверенная конфигурация: существует, только если корректны все поля.
pub struct ValidConfig {
    pub host: Hostname,
    pub port: Port,
    pub timeout_ms: Timeout,
}

impl TryFrom<RawConfig> for ValidConfig {
    type Error = ConfigError;

    fn try_from(raw: RawConfig) -> Result<Self, Self::Error> {
        Ok(ValidConfig {
            host: Hostname::try_from(raw.host)
                .map_err(ConfigError::InvalidHost)?,
            port: Port::try_from(raw.port)
                .map_err(ConfigError::InvalidPort)?,
            timeout_ms: Timeout::try_from(raw.timeout_ms)
                .map_err(ConfigError::InvalidTimeout)?,
        })
    }
}

// Разбираем один раз на границе, дальше применяем проверенный тип:
fn load_config(path: &str) -> Result<ValidConfig, ConfigError> {
    let raw: RawConfig = serde_json::from_str(&std::fs::read_to_string(path)?)?;
    ValidConfig::try_from(raw)  // Вся проверка происходит здесь
}
```

#### Итог: проверять или разбирать

| Подход | Данные проверены? | Компилятор обеспечивает корректность? | Нужна повторная проверка? |
|----------|:---:|:---:|:---:|
| Проверки при работе, `if` и `assert` | ✅ | ❌ | На каждой границе функции |
| Проверенный newtype и `TryFrom` | ✅ | ✅ | Никогда: тип служит доказательством |

Правило: **разбирайте на границе, внутри применяйте проверенные типы.** Сырые строки,
целые числа и срезы байт входят в систему, разбираются в проверенные типы через
`TryFrom` и `FromStr`, и дальше система типов гарантирует их корректность.

### Флаги возможностей и условная компиляция

```toml
# Cargo.toml
[features]
default = ["json"]          # Включено по умолчанию
json = ["dep:serde_json"]   # Включает поддержку JSON
xml = ["dep:quick-xml"]     # Включает поддержку XML
full = ["json", "xml"]      # Мета-возможность: включает всё

[dependencies]
serde = "1"
serde_json = { version = "1", optional = true }
quick-xml = { version = "0.31", optional = true }
```

```rust
// Условная компиляция по возможностям:
#[cfg(feature = "json")]
pub fn to_json<T: serde::Serialize>(value: &T) -> String {
    serde_json::to_string(value).unwrap()
}

#[cfg(feature = "xml")]
pub fn to_xml<T: serde::Serialize>(value: &T) -> String {
    quick_xml::se::to_string(value).unwrap()
}

// Ошибка компиляции, если ни одна нужная возможность не включена:
#[cfg(not(any(feature = "json", feature = "xml")))]
compile_error!("At least one format feature (json, xml) must be enabled");
```

**Лучшие практики**:

- Держите возможности `default` минимальными: пользователь включает нужное сам
- Применяйте синтаксис `dep:` (Rust 1.60+) для необязательных зависимостей: он не создаёт неявных возможностей
- Описывайте возможности в README и документации крейта

### Организация рабочего пространства

В больших проектах рабочее пространство Cargo даёт общие зависимости и артефакты сборки:

```toml
# Корневой Cargo.toml
[workspace]
members = [
    "core",         # Общие типы и трейты
    "parser",       # Библиотека разбора
    "server",       # Двоичный файл: основное приложение
    "client",       # Клиентская библиотека
    "cli",          # Двоичный файл командной строки
]

# Общие версии зависимостей:
[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
tracing = "0.1"

# В Cargo.toml каждого члена:
# [dependencies]
# serde = { workspace = true }
```

**Преимущества**:

- Один `Cargo.lock`: все крейты применяют одни версии зависимостей
- `cargo test --workspace` запускает все тесты
- Общий кэш сборки: сборка одного крейта помогает всем
- Чистые границы зависимостей между компонентами

### `.cargo/config.toml`: настройка уровня проекта

Файл `.cargo/config.toml` в корне рабочего пространства или в `$HOME/.cargo/` настраивает
поведение Cargo без правки `Cargo.toml`:

```toml
# .cargo/config.toml

# Цель сборки по умолчанию для рабочего пространства
[build]
target = "x86_64-unknown-linux-gnu"

# Своё средство запуска: например, QEMU для кросс-скомпилированных файлов
[target.aarch64-unknown-linux-gnu]
runner = "qemu-aarch64-static"
linker = "aarch64-linux-gnu-gcc"

# Псевдонимы Cargo: свои короткие команды
[alias]
xt = "test --workspace --release"        # cargo xt: все тесты в режиме выпуска
ci = "clippy --workspace -- -D warnings" # cargo ci: проверки с ошибками на предупреждения
cov = "llvm-cov --workspace"             # cargo cov: покрытие, нужен cargo-llvm-cov

# Переменные окружения для сценариев сборки
[env]
IPMI_LIB_PATH = "/usr/lib/bmc"

# Свой реестр для внутренних пакетов
# [registries.internal]
# index = "https://gitlab.internal/crates/index"
```

Частые настройки:

| Настройка | Назначение | Пример |
|---------|---------|---------|
| `[build] target` | Цель сборки по умолчанию | `x86_64-unknown-linux-musl` для статических сборок |
| `[target.X] runner` | Как запускать файл | `"qemu-aarch64-static"` для кросс-сборки |
| `[target.X] linker` | Какой линковщик применять | `"aarch64-linux-gnu-gcc"` |
| `[alias]` | Свои подкоманды `cargo` | `xt = "test --workspace"` |
| `[env]` | Переменные окружения при сборке | Пути к библиотекам, флаги возможностей |
| `[net] offline` | Запрет доступа к сети | `true` для сборок без сети |

### Переменные окружения при компиляции: `env!()` и `option_env!()`

Rust может встроить переменные окружения в двоичный файл при компиляции. Это полезно
для строк версии, метаданных сборки и конфигурации:

```rust
// env!(): ошибка компиляции, если переменной нет
const VERSION: &str = env!("CARGO_PKG_VERSION"); // "0.1.0" из Cargo.toml
const PKG_NAME: &str = env!("CARGO_PKG_NAME");   // Имя крейта из Cargo.toml

// option_env!(): возвращает Option<&str>, без ошибки при отсутствии
const BUILD_SHA: Option<&str> = option_env!("GIT_SHA");
const BUILD_TIME: Option<&str> = option_env!("BUILD_TIMESTAMP");

fn print_version() {
    println!("{PKG_NAME} v{VERSION}");
    if let Some(sha) = BUILD_SHA {
        println!("  commit: {sha}");
    }
    if let Some(time) = BUILD_TIME {
        println!("  built:  {time}");
    }
}
```

Cargo сам задаёт много полезных переменных:

| Переменная | Значение | Случай применения |
|----------|-------|----------|
| `CARGO_PKG_VERSION` | `"1.2.3"` | Вывод версии |
| `CARGO_PKG_NAME` | `"diag_tool"` | Идентификация файла |
| `CARGO_PKG_AUTHORS` | Из `Cargo.toml` | Текст справки и сведений |
| `CARGO_MANIFEST_DIR` | Абсолютный путь к `Cargo.toml` | Поиск тестовых данных |
| `OUT_DIR` | Каталог результатов сборки | Цель генерации кода в `build.rs` |
| `TARGET` | Тройка цели | Логика платформы в `build.rs` |

Свои переменные окружения задают из `build.rs`:
```rust
// build.rs
fn main() {
    println!("cargo::rustc-env=GIT_SHA={}", git_sha());
    println!("cargo::rustc-env=BUILD_TIMESTAMP={}", timestamp());
}
```

### `cfg_attr`: условные атрибуты

`cfg_attr` применяет атрибут **только когда** условие истинно. Это точнее, чем `#[cfg()]`,
который включает или исключает элемент целиком:

```rust
// Выводим Serialize, только если включена возможность "serde":
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[derive(Debug, Clone)]
pub struct DiagResult {
    pub fc: u32,
    pub passed: bool,
    pub message: String,
}
// Без возможности "serde" зависимость serde не нужна вообще
// С возможностью "serde" DiagResult сериализуется

// Условный атрибут для тестов:
#[cfg_attr(test, derive(PartialEq))]  // PartialEq только в тестовых сборках
pub struct LargeStruct { /* ... */ }

// Атрибуты функции для конкретной платформы:
#[cfg_attr(target_os = "linux", link_name = "ioctl")]
#[cfg_attr(target_os = "freebsd", link_name = "__ioctl")]
extern "C" fn platform_ioctl(fd: i32, request: u64) -> i32;
```

| Приём | Что делает |
|---------|-------------|
| `#[cfg(feature = "x")]` | Включает или исключает элемент целиком |
| `#[cfg_attr(feature = "x", derive(Foo))]` | Добавляет `derive(Foo)`, только когда включена возможность "x" |
| `#[cfg_attr(test, allow(unused))]` | Убирает предупреждения только в тестовых сборках |
| `#[cfg_attr(doc, doc = "...")]` | Документация видна только в `cargo doc` |

### `cargo deny` и `cargo audit`: безопасность цепочки поставок

```bash
# Устанавливаем инструменты аудита
cargo install cargo-deny
cargo install cargo-audit

# Ищем известные уязвимости в зависимостях
cargo audit

# Полная проверка: лицензии, запреты, уведомления, источники
cargo deny check
```

Настройте `cargo deny` файлом `deny.toml` в корне рабочего пространства:

```toml
# deny.toml
[advisories]
vulnerability = "deny"      # Ошибка при известных уязвимостях
unmaintained = "warn"        # Предупреждение о крейтах без поддержки

[licenses]
allow = ["MIT", "Apache-2.0", "BSD-2-Clause", "BSD-3-Clause"]
deny = ["GPL-3.0"]          # Отклоняем copyleft-лицензии

[bans]
multiple-versions = "warn"  # Предупреждение о нескольких версиях одного крейта
deny = [
    { name = "openssl" },   # Обязываем применять rustls
]

[sources]
allow-git = []              # В рабочем коде зависимостей из git нет
```

| Инструмент | Назначение | Когда запускать |
|------|---------|-------------|
| `cargo audit` | Поиск известных уязвимостей в зависимостях | В CI и перед выпуском |
| `cargo deny check` | Лицензии, запреты, уведомления, источники | В CI |
| `cargo deny check licenses` | Только проверка лицензий | Перед открытием кода |
| `cargo deny check bans` | Запрет конкретных крейтов | Для соблюдения архитектурных решений |

### Doc-тесты: тесты внутри документации

Комментарии документации Rust (`///`) могут содержать блоки кода, которые **компилируются
и выполняются как тесты**:

```rust
/// Разбирает код неисправности диагностики из строки.
///
/// # Примеры
///
/// ```
/// use my_crate::parse_fc;
///
/// let fc = parse_fc("FC:12345").unwrap();
/// assert_eq!(fc, 12345);
/// ```
///
/// Некорректный вход даёт ошибку:
///
/// ```
/// use my_crate::parse_fc;
///
/// assert!(parse_fc("not-a-fc").is_err());
/// ```
pub fn parse_fc(input: &str) -> Result<u32, ParseError> {
    input.strip_prefix("FC:")
        .ok_or(ParseError::MissingPrefix)?
        .parse()
        .map_err(ParseError::InvalidNumber)
}
```

```bash
cargo test --doc  # Только doc-тесты
cargo test        # Модульные, интеграционные и doc-тесты
```

**Документация модуля** пишется через `//!` в начале файла:

```rust
//! # Каркас диагностики
//!
//! Крейт даёт движок выполнения диагностики.
//! Он запускает диагностические тесты, собирает результаты
//! и передаёт отчёт в BMC по IPMI.
//!
//! ## Быстрый старт
//!
//! ```no_run
//! use diag_framework::Framework;
//!
//! let mut fw = Framework::new("config.json")?;
//! fw.run_all_tests()?;
//! ```
```

### Измерение быстродействия через Criterion

> **Полное описание**: настройка `criterion`, примеры API и сравнение с `cargo bench`
> даны в разделе [Измерение через criterion](ch14-testing-and-benchmarking-patterns.md#измерение-быстродействия-через-criterion)
> главы 14. Ниже краткая справка по применению в архитектуре крейта.

Измеряя открытый API крейта, размещайте измерения в `benches/` и сосредотачивайте их
на горячем пути: обычно это разборщики, сериализаторы и границы проверки:

```bash
cargo bench                  # Все измерения
cargo bench -- parse_config  # Отдельное измерение
# Результаты в target/criterion/ с отчётами HTML
```

> **Главное — архитектура и API**
> - Принимайте самый общий тип (`impl Into`, `impl AsRef`, `Cow`), возвращайте самый конкретный
> - Разбирай, не проверяй: `TryFrom` создаёт типы, корректные по построению
> - `#[non_exhaustive]` на открытых перечислениях не даёт добавлению вариантов ломать зависимый код
> - `#[must_use]` ловит молчаливый отброс важных значений

> **См. также:** [глава 10 — обработка ошибок](ch10-error-handling-patterns.md) разбирает проектирование типов ошибок в открытом API. [Глава 14 — тестирование](ch14-testing-and-benchmarking-patterns.md) объясняет проверку открытого API крейта.

---

### Упражнение: перестройка API крейта ★★ (около 30 минут)

Перестройте API на строках в API на `TryFrom`, newtype и построителе:

```rust,ignore
// БЫЛО: легко ошибиться
fn create_server(host: &str, port: &str, max_conn: &str) -> Server { ... }
```

Спроектируйте `ServerConfig` с проверенными типами `Host`, `Port` (1–65535) и
`MaxConnections` (1–10000). Некорректные значения отклоняются при разборе.

<details>
<summary>🔑 Решение</summary>

```rust
#[derive(Debug, Clone)]
struct Host(String);

impl TryFrom<&str> for Host {
    type Error = String;
    fn try_from(s: &str) -> Result<Self, String> {
        if s.is_empty() { return Err("host cannot be empty".into()); }
        if s.contains(' ') { return Err("host cannot contain spaces".into()); }
        Ok(Host(s.to_string()))
    }
}

#[derive(Debug, Clone, Copy)]
struct Port(u16);

impl TryFrom<u16> for Port {
    type Error = String;
    fn try_from(p: u16) -> Result<Self, String> {
        if p == 0 { return Err("port must be >= 1".into()); }
        Ok(Port(p))
    }
}

#[derive(Debug, Clone, Copy)]
struct MaxConnections(u32);

impl TryFrom<u32> for MaxConnections {
    type Error = String;
    fn try_from(n: u32) -> Result<Self, String> {
        if n == 0 || n > 10_000 {
            return Err(format!("max_connections must be 1–10000, got {n}"));
        }
        Ok(MaxConnections(n))
    }
}

#[derive(Debug)]
struct ServerConfig {
    host: Host,
    port: Port,
    max_connections: MaxConnections,
}

impl ServerConfig {
    fn new(host: Host, port: Port, max_connections: MaxConnections) -> Self {
        ServerConfig { host, port, max_connections }
    }
}

fn main() {
    let config = ServerConfig::new(
        Host::try_from("localhost").unwrap(),
        Port::try_from(8080).unwrap(),
        MaxConnections::try_from(100).unwrap(),
    );
    println!("{config:?}");

    // Некорректные значения отклоняются при разборе:
    assert!(Host::try_from("").is_err());
    assert!(Port::try_from(0).is_err());
    assert!(MaxConnections::try_from(99999).is_err());
}
```

</details>

***
