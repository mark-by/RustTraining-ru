# 10. Приёмы обработки ошибок 🟢

> **Что вы изучите:**
> - Когда применять `thiserror` (библиотеки) и `anyhow` (приложения)
> - Цепочки преобразования ошибок через `#[from]` и обёртки `.context()`
> - Как разворачивается оператор `?` и как он работает в `main()`
> - Когда паниковать, когда возвращать ошибку и зачем `catch_unwind` на границах FFI

## thiserror и anyhow: библиотека и приложение

Обработка ошибок в Rust строится на типе `Result<T, E>`. Здесь главные два крейта:

```rust,ignore
// --- thiserror: для БИБЛИОТЕК ---
// Порождает реализации Display, Error и From через макросы derive
use thiserror::Error;

#[derive(Error, Debug)]
pub enum DatabaseError {
    #[error("connection failed: {0}")]
    ConnectionFailed(String),

    #[error("query error: {source}")]
    QueryError {
        #[source]
        source: sqlx::Error,
    },

    #[error("record not found: table={table} id={id}")]
    NotFound { table: String, id: u64 },

    #[error(transparent)] // Display передаётся внутренней ошибке
    Io(#[from] std::io::Error), // Сам создаёт From<io::Error>
}

// --- anyhow: для ПРИЛОЖЕНИЙ ---
// Динамический тип ошибки: удобен на верхнем уровне, где нужно только передать ошибку
use anyhow::{Context, Result, bail, ensure};

fn read_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config from {path}"))?;

    let config: Config = serde_json::from_str(&content)
        .context("failed to parse config JSON")?;

    ensure!(config.port > 0, "port must be positive, got {}", config.port);

    Ok(config)
}

fn main() -> Result<()> {
    let config = read_config("server.toml")?;

    if config.name.is_empty() {
        bail!("server name cannot be empty"); // Сразу вернуть Err
    }

    Ok(())
}
```

**Когда что применять**:

| | `thiserror` | `anyhow` |
|---|---|---|
| **Где применять** | Библиотеки, общие крейты | Приложения, двоичные файлы |
| **Типы ошибок** | Конкретные перечисления: вызывающий код сопоставляет | `anyhow::Error` без конкретного типа |
| **Трудозатраты** | Нужно объявить перечисление ошибок | Достаточно `Result<T>` |
| **Приведение типа** | Не нужно: работает сопоставление | `error.downcast_ref::<MyError>()` |

### Цепочки преобразования ошибок (#[from])

```rust,ignore
use thiserror::Error;

#[derive(Error, Debug)]
enum AppError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("HTTP error: {0}")]
    Http(#[from] reqwest::Error),
}

// Теперь ? преобразует автоматически:
fn fetch_and_parse(url: &str) -> Result<Config, AppError> {
    let body = reqwest::blocking::get(url)?.text()?;  // reqwest::Error → AppError::Http
    let config: Config = serde_json::from_str(&body)?; // serde_json::Error → AppError::Json
    Ok(config)
}
```

### Контекст и обёртки ошибок

Добавляйте понятный человеку контекст, не теряя исходную ошибку:

```rust,ignore
use anyhow::{Context, Result};

fn process_file(path: &str) -> Result<Data> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read {path}"))?;

    let data = parse_content(&content)
        .with_context(|| format!("failed to parse {path}"))?;

    validate(&data)
        .context("validation failed")?;

    Ok(data)
}

// Вывод ошибки:
// Error: validation failed
//
// Caused by:
//    0: failed to parse config.json
//    1: expected ',' at line 5 column 12
```

### Оператор ? подробно

`?` — синтаксический сахар для `match`, преобразования через `From` и раннего возврата:

```rust
// Этот код:
let value = operation()?;

// Разворачивается в:
let value = match operation() {
    Ok(v) => v,
    Err(e) => return Err(From::from(e)),
    //                  ^^^^^^^^^^^^^^
    //                  Автоматическое преобразование через трейт From
};
```

**`?` работает и с `Option`** в функциях, возвращающих `Option`:

```rust
fn find_user_email(users: &[User], name: &str) -> Option<String> {
    let user = users.iter().find(|u| u.name == name)?; // Возврат None, если не найден
    let email = user.email.as_ref()?; // Возврат None, если почты нет
    Some(email.to_uppercase())
}
```

### Паники, catch_unwind и когда прерывать работу

```rust
// Паники: для ОШИБОК В КОДЕ, а не для ожидаемых ошибок
fn get_element(data: &[i32], index: usize) -> &i32 {
    // Паника здесь означает ошибку программиста.
    // Не «обрабатывайте» её: исправьте вызывающий код.
    &data[index]
}

// catch_unwind: для границ (FFI, пулы потоков)
use std::panic;

let result = panic::catch_unwind(|| {
    // Безопасно запускаем код, который может возбудить панику
    risky_operation()
});

match result {
    Ok(value) => println!("Success: {value:?}"),
    Err(_) => eprintln!("Operation panicked — continuing safely"),
}

// Когда что применять:
// - Result<T, E> → ожидаемые отказы: файл не найден, таймаут сети
// - panic!()     → ошибки программиста: выход за границы, нарушенный инвариант
// - process::abort() → невосстановимое состояние: нарушение безопасности, повреждённые данные
```

> **Сравнение с C++**: `Result<T, E>` заменяет исключения для ожидаемых ошибок.
> `panic!()` похож на `assert()` или `std::terminate()`: он для ошибок в коде, а не для
> управления ходом выполнения. Оператор `?` делает передачу ошибок такой же удобной, как
> исключения, но без непредсказуемого хода выполнения.

> **Главное — обработка ошибок**
> - Библиотеки: `thiserror` для структурированных перечислений ошибок. Приложения: `anyhow` для удобной передачи ошибок
> - `#[from]` сам создаёт реализации `From`. `.context()` добавляет понятные обёртки
> - `?` разворачивается в `From::from()` и ранний возврат. Работает в `main()`, возвращающей `Result`

> **См. также:** [глава 15 — проектирование API](ch15-crate-architecture-and-api-design.md) разбирает приём «разбирай, не проверяй». [Глава 11 — сериализация](ch11-serialization-zero-copy-and-binary-data.md) объясняет обработку ошибок serde.

```mermaid
flowchart LR
    A["std::io::Error"] -->|"#[from]"| B["AppError::Io"]
    C["serde_json::Error"] -->|"#[from]"| D["AppError::Json"]
    E["Своя проверка"] -->|"вручную"| F["AppError::Validation"]

    B --> G["Оператор ?"]
    D --> G
    F --> G
    G --> H["Result&lt;T, AppError&gt;"]

    style A fill:#e8f4f8,stroke:#2980b9,color:#000
    style C fill:#e8f4f8,stroke:#2980b9,color:#000
    style E fill:#e8f4f8,stroke:#2980b9,color:#000
    style B fill:#fdebd0,stroke:#e67e22,color:#000
    style D fill:#fdebd0,stroke:#e67e22,color:#000
    style F fill:#fdebd0,stroke:#e67e22,color:#000
    style G fill:#fef9e7,stroke:#f1c40f,color:#000
    style H fill:#d4efdf,stroke:#27ae60,color:#000
```

---

### Упражнение: иерархия ошибок через thiserror ★★ (около 30 минут)

Спроектируйте иерархию типов ошибок для приложения обработки файлов. Отказы возможны при вводе-выводе, разборе (JSON и CSV) и проверке данных. Примените `thiserror` и покажите передачу через `?`.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("CSV error at line {line}: {message}")]
    Csv { line: usize, message: String },

    #[error("validation error: {field} — {reason}")]
    Validation { field: String, reason: String },
}

fn read_file(path: &str) -> Result<String, AppError> {
    Ok(std::fs::read_to_string(path)?) // io::Error → AppError::Io через #[from]
}

fn parse_json(content: &str) -> Result<serde_json::Value, AppError> {
    Ok(serde_json::from_str(content)?) // serde_json::Error → AppError::Json
}

fn validate_name(value: &serde_json::Value) -> Result<String, AppError> {
    let name = value.get("name")
        .and_then(|v| v.as_str())
        .ok_or_else(|| AppError::Validation {
            field: "name".into(),
            reason: "must be a non-null string".into(),
        })?;

    if name.is_empty() {
        return Err(AppError::Validation {
            field: "name".into(),
            reason: "must not be empty".into(),
        });
    }

    Ok(name.to_string())
}

fn process_file(path: &str) -> Result<String, AppError> {
    let content = read_file(path)?;
    let json = parse_json(&content)?;
    let name = validate_name(&json)?;
    Ok(name)
}

fn main() {
    match process_file("config.json") {
        Ok(name) => println!("Name: {name}"),
        Err(e) => eprintln!("Error: {e}"),
    }
}
```

</details>

***
