# 11. Сериализация, данные без копирования, двоичные данные 🟡

> **Что вы изучите:**
> - Основы serde: макросы derive, атрибуты и представления перечислений
> - Десериализацию без копирования для нагрузки с большим числом чтений
> - Экосистему форматов serde: JSON, TOML, bincode, MessagePack
> - Работу с двоичными данными через `repr(C)`, zerocopy и `bytes::Bytes`

## Основы serde

`serde` (SERialize и DEserialize) — универсальный каркас сериализации для Rust.
Он разделяет **модель данных** (ваши структуры) и **формат** (JSON, TOML, двоичный):

```rust,ignore
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
struct ServerConfig {
    name: String,
    port: u16,
    #[serde(default)]                    // При отсутствии берём Default::default()
    max_connections: usize,
    #[serde(skip_serializing_if = "Option::is_none")]
    tls_cert_path: Option<String>,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Десериализация из JSON:
    let json_input = r#"{
        "name": "hw-diag",
        "port": 8080
    }"#;
    let config: ServerConfig = serde_json::from_str(json_input)?;
    println!("{config:?}");
    // ServerConfig { name: "hw-diag", port: 8080, max_connections: 0, tls_cert_path: None }

    // Сериализация в JSON:
    let output = serde_json::to_string_pretty(&config)?;
    println!("{output}");

    // Та же структура, другой формат: код не меняется
    let toml_input = r#"
        name = "hw-diag"
        port = 8080
    "#;
    let config: ServerConfig = toml::from_str(toml_input)?;
    println!("{config:?}");

    Ok(())
}
```

> **Главное**: структура выводит `Serialize` и `Deserialize` один раз. Затем она работает
> с *каждым* совместимым с serde форматом: JSON, TOML, YAML, bincode, MessagePack, CBOR,
> postcard и десятками других.

### Частые атрибуты serde

serde даёт точное управление сериализацией через атрибуты полей и контейнера:

```rust,ignore
use serde::{Serialize, Deserialize};

// --- Атрибуты контейнера: на структуре или перечислении ---
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]       // Соглашение JSON: field_name → fieldName
#[serde(deny_unknown_fields)]            // Отклоняем лишние ключи: строгий разбор
struct DiagResult {
    test_name: String,                   // Сериализуется как "testName"
    pass_count: u32,                     // Сериализуется как "passCount"
    fail_count: u32,                     // Сериализуется как "failCount"
}

// --- Атрибуты полей ---
#[derive(Serialize, Deserialize)]
struct Sensor {
    #[serde(rename = "sensor_id")]       // Своё имя поля при сериализации
    id: u64,

    #[serde(default)]                    // Берём Default, если поля нет во входе
    enabled: bool,

    #[serde(default = "default_threshold")]
    threshold: f64,

    #[serde(skip)]                       // Не сериализуется и не разбирается
    cached_value: Option<f64>,

    #[serde(skip_serializing_if = "Vec::is_empty")]
    tags: Vec<String>,

    #[serde(flatten)]                    // Встраиваем поля вложенной структуры
    metadata: Metadata,

    #[serde(with = "hex_bytes")]         // Свой модуль сериализации
    raw_data: Vec<u8>,
}

fn default_threshold() -> f64 { 1.0 }

#[derive(Serialize, Deserialize)]
struct Metadata {
    vendor: String,
    model: String,
}
// С #[serde(flatten)] JSON выглядит так:
// { "sensor_id": 1, "vendor": "Intel", "model": "X200", ... }
// А НЕ так: { "sensor_id": 1, "metadata": { "vendor": "Intel", ... } }
```

**Шпаргалка по частым атрибутам**:

| Атрибут | Уровень | Действие |
|-----------|-------|--------|
| `rename_all = "camelCase"` | Контейнер | Переименовывает все поля в camelCase, snake_case или SCREAMING_SNAKE_CASE |
| `deny_unknown_fields` | Контейнер | Даёт ошибку на неожиданные ключи: строгий режим |
| `default` | Поле | При отсутствии поля берёт `Default::default()` |
| `rename = "..."` | Поле | Своё имя при сериализации |
| `skip` | Поле | Полностью исключает из сериализации и разбора |
| `skip_serializing_if = "fn"` | Поле | Исключает по условию, например `Option::is_none` |
| `flatten` | Поле | Встраивает поля вложенной структуры |
| `with = "module"` | Поле | Свои функции сериализации и десериализации |
| `alias = "..."` | Поле | Принимает другие имена при разборе |
| `deserialize_with = "fn"` | Поле | Своя функция только для разбора |
| `untagged` | Перечисление | Пробует варианты по порядку, без дискриминанта в выводе |

### Представления перечислений

serde даёт четыре представления перечислений в форматах вроде JSON:

```rust,ignore
use serde::{Serialize, Deserialize};

// 1. Внешняя метка, по умолчанию:
#[derive(Serialize, Deserialize)]
enum Command {
    Reboot,
    RunDiag { test_name: String, timeout_secs: u64 },
    SetFanSpeed(u8),
}
// "Reboot"                                          → Command::Reboot
// {"RunDiag": {"test_name": "gpu", "timeout_secs": 60}}  → Command::RunDiag { ... }

// 2. Внутренняя метка: #[serde(tag = "type")]
#[derive(Serialize, Deserialize)]
#[serde(tag = "type")]
enum Event {
    Start { timestamp: u64 },
    Error { code: i32, message: String },
    End   { timestamp: u64, success: bool },
}
// {"type": "Start", "timestamp": 1706000000}
// {"type": "Error", "code": 42, "message": "timeout"}

// 3. Смежная метка: #[serde(tag = "t", content = "c")]
#[derive(Serialize, Deserialize)]
#[serde(tag = "t", content = "c")]
enum Payload {
    Text(String),
    Binary(Vec<u8>),
}
// {"t": "Text", "c": "hello"}
// {"t": "Binary", "c": [0, 1, 2]}

// 4. Без метки: #[serde(untagged)]
#[derive(Serialize, Deserialize)]
#[serde(untagged)]
enum StringOrNumber {
    Str(String),
    Num(f64),
}
// "hello" → StringOrNumber::Str("hello")
// 42.0    → StringOrNumber::Num(42.0)
// ⚠️ Варианты пробуются ПО ПОРЯДКУ: побеждает первый подходящий
```

> **Как выбрать представление**: для большинства API JSON применяйте внутреннюю метку
> (`tag = "type"`): она читается проще всего и совпадает с соглашениями Go, Python
> и TypeScript. Без метки (`untagged`) делайте только «объединения», где форму
> определяет сама структура данных.

### Десериализация без копирования

serde может разбирать данные без выделения новых строк, заимствуя их напрямую из входного
буфера. Это главное условие высокого быстродействия разбора:

```rust,ignore
use serde::Deserialize;

// --- С владением, с выделением памяти ---
// Каждое поле String копирует байты входа в новое выделение в куче.
#[derive(Deserialize)]
struct OwnedRecord {
    name: String,           // Выделяет новую String
    value: String,          // Выделяет ещё одну String
}

// --- Без копирования, с заимствованием ---
// Поля &'de str заимствуют данные прямо из входа, БЕЗ выделения памяти.
#[derive(Deserialize)]
struct BorrowedRecord<'a> {
    name: &'a str,          // Указывает в буфер входа
    value: &'a str,         // Указывает в буфер входа
}

fn main() {
    let input = r#"{"name": "cpu_temp", "value": "72.5"}"#;

    // С владением: выделяются две String
    let owned: OwnedRecord = serde_json::from_str(input).unwrap();

    // Без копирования: name и value указывают в input, выделения нет
    let borrowed: BorrowedRecord = serde_json::from_str(input).unwrap();

    // Результат связан временем жизни: borrowed не может жить дольше input
    println!("{}: {}", borrowed.name, borrowed.value);
}
```

**Как понимать время жизни**:

```rust,ignore
// Deserialize<'de>: структура может заимствовать данные со временем 'de.
//   struct BorrowedRecord<'a>, где 'a == 'de
//   Работает, только если буфер входа живёт достаточно долго.

// DeserializeOwned: структура владеет всеми данными, заимствования нет.
//   trait DeserializeOwned: for<'de> Deserialize<'de> {}
//   Работает при любом времени жизни входа: структура независима.

use serde::de::DeserializeOwned;

// Эта функция требует типов с владением: вход может быть временным
fn parse_owned<T: DeserializeOwned>(input: &str) -> T {
    serde_json::from_str(input).unwrap()
}

// Эта функция разрешает заимствование: эффективнее, но ограничивает времена жизни
fn parse_borrowed<'a, T: Deserialize<'a>>(input: &'a str) -> T {
    serde_json::from_str(input).unwrap()
}
```

**Когда применять разбор без копирования**:

- Разбор больших файлов, где нужны лишь некоторые поля
- Конвейеры с высокой пропускной способностью: сетевые пакеты, строки журнала
- Когда входной буфер живёт достаточно долго: например, отображённый в память файл

**Когда не применять**:

- Вход временный: сетевой буфер чтения, который переиспользуют
- Результат нужно хранить дольше входа
- Поля требуют преобразования: снятие экранирования, нормализация

> **Практический совет**: `Cow<'a, str>` даёт лучшее из двух: заимствование, когда возможно,
> и выделение, когда нужно, например при снятии экранирования JSON. serde поддерживает
> `Cow` изначально.

### Экосистема форматов

| Формат | Крейт | Читаем человеком | Размер | Скорость | Случай применения |
|--------|-------|:--------------:|:----:|:-----:|----------|
| JSON | `serde_json` | ✅ | Большой | Хорошая | Конфигурация, REST API, журналы |
| TOML | `toml` | ✅ | Средний | Хорошая | Конфигурация в стиле Cargo.toml |
| YAML | `serde_yaml` | ✅ | Средний | Хорошая | Конфигурация со сложной вложенностью |
| bincode | `bincode` | ❌ | Малый | Высокая | Межпроцессное взаимодействие, кэши, обмен Rust с Rust |
| postcard | `postcard` | ❌ | Крошечный | Очень высокая | Встраиваемые системы, `no_std` |
| MessagePack | `rmp-serde` | ❌ | Малый | Высокая | Двоичный протокол между языками |
| CBOR | `ciborium` | ❌ | Малый | Высокая | Интернет вещей, ограниченные среды |

```rust
// Одна структура, много форматов: сила serde

#[derive(serde::Serialize, serde::Deserialize, Debug)]
struct DiagConfig {
    name: String,
    tests: Vec<String>,
    timeout_secs: u64,
}

let config = DiagConfig {
    name: "accel_diag".into(),
    tests: vec!["memory".into(), "compute".into()],
    timeout_secs: 300,
};

// JSON:   {"name":"accel_diag","tests":["memory","compute"],"timeout_secs":300}
let json = serde_json::to_string(&config).unwrap();       // 67 байт

// bincode: компактный двоичный формат, около 40 байт, без имён полей
let bin = bincode::serialize(&config).unwrap();            // Заметно меньше

// postcard: ещё меньше за счёт кодирования переменной длины, хорошо для встраиваемых систем
// let post = postcard::to_allocvec(&config).unwrap();
```

> **Как выбрать формат**:
> - Файлы конфигурации, которые правит человек → TOML или JSON
> - Обмен Rust с Rust, кэширование → bincode: быстро, компактно, не между языками
> - Двоичный обмен между языками → MessagePack или CBOR
> - Встраиваемые системы и `no_std` → postcard

### Двоичные данные и repr(C)

В диагностике оборудования часто нужно разбирать двоичные данные протоколов. Rust даёт
средства безопасной работы с такими данными без копирования:

```rust
// --- #[repr(C)]: предсказуемая раскладка памяти ---
// Поля идут в порядке объявления по правилам выравнивания C.
// Это обязательно для раскладок регистров оборудования и заголовков протоколов.

#[repr(C)]
#[derive(Debug, Clone, Copy)]
struct IpmiHeader {
    rs_addr: u8,
    net_fn_lun: u8,
    checksum: u8,
    rq_addr: u8,
    rq_seq_lun: u8,
    cmd: u8,
}

// --- Безопасный разбор двоичных данных вручную ---
impl IpmiHeader {
    fn from_bytes(data: &[u8]) -> Option<Self> {
        if data.len() < size_of::<Self>() {
            return None;
        }
        Some(IpmiHeader {
            rs_addr:     data[0],
            net_fn_lun:  data[1],
            checksum:    data[2],
            rq_addr:     data[3],
            rq_seq_lun:  data[4],
            cmd:         data[5],
        })
    }

    fn net_fn(&self) -> u8 { self.net_fn_lun >> 2 }
    fn lun(&self)    -> u8 { self.net_fn_lun & 0x03 }
}

// --- Разбор с учётом порядка байтов ---
fn read_u16_le(data: &[u8], offset: usize) -> u16 {
    u16::from_le_bytes([data[offset], data[offset + 1]])
}

fn read_u32_be(data: &[u8], offset: usize) -> u32 {
    u32::from_be_bytes([
        data[offset], data[offset + 1],
        data[offset + 2], data[offset + 3],
    ])
}

// --- #[repr(C, packed)]: убираем выравнивание, alignment = 1 ---
#[repr(C, packed)]
#[derive(Debug, Clone, Copy)]
struct PcieCapabilityHeader {
    cap_id: u8,        // Идентификатор возможности
    next_cap: u8,      // Указатель на следующую возможность
    cap_reg: u16,      // Регистр, зависящий от возможности
}
// ⚠️ Упакованные структуры: взятие &field даёт невыровненную ссылку, это
// неопределённое поведение. Всегда копируйте поля: let id = header.cap_id; // OK, Copy.
// Никогда не делайте: let r = &header.cap_reg; // Неопределённое поведение при невыравненности
```

### zerocopy и bytemuck — безопасная переинтерпретация

Вместо `unsafe` transmute применяйте крейты, которые проверяют безопасность раскладки при компиляции:

```rust
// --- zerocopy: проверяемые при компиляции преобразования без копирования ---
// Cargo.toml: zerocopy = { version = "0.8", features = ["derive"] }

use zerocopy::{FromBytes, IntoBytes, KnownLayout, Immutable};

#[derive(FromBytes, IntoBytes, KnownLayout, Immutable, Debug)]
#[repr(C)]
struct SensorReading {
    sensor_id: u16,
    flags: u8,
    _reserved: u8,
    value: u32,     // Фиксированная точка: значение делим на 1000.0
}

fn parse_sensor(raw: &[u8]) -> Option<&SensorReading> {
    // Безопасно: выравнивание и размер проверяются ПРИ КОМПИЛЯЦИИ
    SensorReading::ref_from_bytes(raw).ok()
    // Возвращает &SensorReading внутрь raw: без копии и без выделения
}

// --- bytemuck: простой и проверенный ---
// Cargo.toml: bytemuck = { version = "1", features = ["derive"] }

use bytemuck::{Pod, Zeroable};

#[derive(Pod, Zeroable, Clone, Copy, Debug)]
#[repr(C)]
struct GpuRegister {
    address: u32,
    value: u32,
}

fn cast_registers(data: &[u8]) -> &[GpuRegister] {
    // Безопасное приведение: Pod гарантирует допустимость всех наборов битов
    bytemuck::cast_slice(data)
}
```

**Что применять**:

| Подход | Безопасность | Затраты | Когда применять |
|----------|:------:|:--------:|----------|
| Ручной разбор по полям | ✅ Безопасно | Копирование полей | Небольшие структуры, сложная раскладка |
| `zerocopy` | ✅ Безопасно | Без копирования | Большие буферы, много чтений, проверки при компиляции |
| `bytemuck` | ✅ Безопасно | Без копирования | Простые типы `Pod`, приведение срезов |
| `unsafe { transmute() }` | ❌ Небезопасно | Без копирования | Крайний случай: избегайте в прикладном коде |

### bytes::Bytes — буферы с подсчётом ссылок

Крейт `bytes` (его применяют tokio, hyper, tonic) даёт буферы байт без копирования
с подсчётом ссылок. `Bytes` относится к `Vec<u8>` так же, как `Arc<[u8]>` к срезам
с владением:

```rust
use bytes::{Bytes, BytesMut, Buf, BufMut};

fn main() {
    // --- BytesMut: изменяемый буфер для сборки данных ---
    let mut buf = BytesMut::with_capacity(1024);
    buf.put_u8(0x01);                    // Записываем байт
    buf.put_u16(0x1234);                 // Записываем u16 в порядке big-endian
    buf.put_slice(b"hello");             // Записываем сырые байты
    buf.put(&b"world"[..]);              // Записываем из среза

    // Превращаем в неизменяемый Bytes без затрат:
    let data: Bytes = buf.freeze();

    // --- Bytes: неизменяемый, с подсчётом ссылок, клонируется ---
    let data2 = data.clone();            // Дёшево: счётчик ссылок растёт, копии данных нет
    let slice = data.slice(3..8);        // Подсрез без копирования: общий буфер

    // Читаем из Bytes через трейт Buf:
    let mut reader = &data[..];
    let byte = reader.get_u8();          // 0x01
    let short = reader.get_u16();        // 0x1234

    // Разделяем без копирования:
    let mut original = Bytes::from_static(b"HEADER\x00PAYLOAD");
    let header = original.split_to(6);   // header = "HEADER", original = "\x00PAYLOAD"

    println!("header: {:?}", &header[..]);
    println!("payload: {:?}", &original[1..]);
}
```

**`bytes` и `Vec<u8>`**:

| Свойство | `Vec<u8>` | `Bytes` |
|---------|-----------|---------|
| Цена клонирования | Глубокая копия O(n) | Увеличение счётчика ссылок O(1) |
| Подсрезы | Заимствование со временем жизни | Собственные, со счётчиком ссылок |
| Потокобезопасность | Не `Sync`: нужен `Arc` | `Send` и `Sync` изначально |
| Изменяемость | Прямой `&mut` | Сначала разделить в `BytesMut` |
| Экосистема | Стандартная библиотека | tokio, hyper, tonic, axum |

> **Когда применять bytes**: сетевые протоколы, разбор пакетов, любой случай, где полученный
> буфер делят на части для разных компонентов или потоков. Разделение без копирования —
> главное преимущество.

> **Главное — сериализация и двоичные данные**
> - Макросы derive serde закрывают 90 % случаев; для остального есть атрибуты (`rename`, `skip`, `default`)
> - Десериализация без копирования (`&'a str` в структурах) убирает выделения при нагрузке с чтением
> - `repr(C)` вместе с `zerocopy` или `bytemuck` для раскладок регистров; `bytes::Bytes` для буферов с подсчётом ссылок

> **См. также:** [глава 10 — обработка ошибок](ch10-error-handling-patterns.md) объясняет совмещение ошибок serde с `thiserror`. [Глава 12 — небезопасный Rust](ch12-unsafe-rust-controlled-danger.md) разбирает `repr(C)` и раскладки данных FFI.

```mermaid
flowchart LR
    subgraph Input
        JSON["JSON"]
        TOML["TOML"]
        Bin["bincode"]
        MsgP["MessagePack"]
    end

    subgraph serde["Модель данных serde"]
        Ser["Serialize"]
        De["Deserialize"]
    end

    subgraph Output
        Struct["Структура Rust"]
        Enum["Перечисление Rust"]
    end

    JSON --> De
    TOML --> De
    Bin --> De
    MsgP --> De
    De --> Struct
    De --> Enum
    Struct --> Ser
    Enum --> Ser
    Ser --> JSON
    Ser --> Bin

    style JSON fill:#e8f4f8,stroke:#2980b9,color:#000
    style TOML fill:#e8f4f8,stroke:#2980b9,color:#000
    style Bin fill:#e8f4f8,stroke:#2980b9,color:#000
    style MsgP fill:#e8f4f8,stroke:#2980b9,color:#000
    style Ser fill:#fef9e7,stroke:#f1c40f,color:#000
    style De fill:#fef9e7,stroke:#f1c40f,color:#000
    style Struct fill:#d4efdf,stroke:#27ae60,color:#000
    style Enum fill:#d4efdf,stroke:#27ae60,color:#000
```

---

### Упражнение: своя десериализация serde ★★★ (около 45 минут)

Спроектируйте обёртку `HumanDuration`, которая разбирается из понятных человеку строк
`"30s"`, `"5m"`, `"2h"` через свой десериализатор serde. Структура должна сериализоваться
обратно в тот же формат.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use serde::{Deserialize, Deserializer, Serialize, Serializer};
use std::fmt;

#[derive(Debug, Clone, PartialEq)]
struct HumanDuration(std::time::Duration);

impl HumanDuration {
    fn from_str(s: &str) -> Result<Self, String> {
        let s = s.trim();
        if s.is_empty() { return Err("empty duration string".into()); }

        let (num_str, suffix) = s.split_at(
            s.find(|c: char| !c.is_ascii_digit()).unwrap_or(s.len())
        );
        let value: u64 = num_str.parse()
            .map_err(|_| format!("invalid number: {num_str}"))?;

        let duration = match suffix {
            "s" | "sec"  => std::time::Duration::from_secs(value),
            "m" | "min"  => std::time::Duration::from_secs(value * 60),
            "h" | "hr"   => std::time::Duration::from_secs(value * 3600),
            "ms"         => std::time::Duration::from_millis(value),
            other        => return Err(format!("unknown suffix: {other}")),
        };
        Ok(HumanDuration(duration))
    }
}

impl fmt::Display for HumanDuration {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let secs = self.0.as_secs();
        if secs == 0 {
            write!(f, "{}ms", self.0.as_millis())
        } else if secs % 3600 == 0 {
            write!(f, "{}h", secs / 3600)
        } else if secs % 60 == 0 {
            write!(f, "{}m", secs / 60)
        } else {
            write!(f, "{}s", secs)
        }
    }
}

impl Serialize for HumanDuration {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_str(&self.to_string())
    }
}

impl<'de> Deserialize<'de> for HumanDuration {
    fn deserialize<D: Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        let s = String::deserialize(deserializer)?;
        HumanDuration::from_str(&s).map_err(serde::de::Error::custom)
    }
}

#[derive(Debug, Deserialize, Serialize)]
struct Config {
    timeout: HumanDuration,
    retry_interval: HumanDuration,
}

fn main() {
    let json = r#"{ "timeout": "30s", "retry_interval": "5m" }"#;
    let config: Config = serde_json::from_str(json).unwrap();

    assert_eq!(config.timeout.0, std::time::Duration::from_secs(30));
    assert_eq!(config.retry_interval.0, std::time::Duration::from_secs(300));

    let serialized = serde_json::to_string(&config).unwrap();
    assert!(serialized.contains("30s"));
    println!("Config: {serialized}");
}
```

</details>

***
