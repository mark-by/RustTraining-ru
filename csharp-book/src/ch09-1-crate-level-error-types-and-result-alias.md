## Типы ошибок уровня крейта и псевдонимы Result

> **Что вы изучите:** рабочий приём с перечислением ошибок на каждый крейт через `thiserror`,
> псевдоним типа `Result<T>` и выбор между `thiserror` для библиотек и `anyhow` для приложений.
>
> **Сложность:** 🟡 Средний уровень

Важный приём рабочего Rust: объявить перечисление ошибок на каждый крейт и псевдоним типа
`Result`, чтобы убрать повторяющийся код.

### Приём
```rust
// src/error.rs
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),

    #[error("HTTP error: {0}")]
    Http(#[from] reqwest::Error),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),

    #[error("Validation error: {message}")]
    Validation { message: String },

    #[error("Not found: {entity} with id {id}")]
    NotFound { entity: String, id: String },
}

/// Псевдоним Result на весь крейт: его возвращает каждая функция
pub type Result<T> = std::result::Result<T, AppError>;
```

### Применение по всему крейту
```rust
use crate::error::{AppError, Result};

// Предполагается, что пул соединений с базой доступен, например:
// async fn get_user(pool: &PgPool, id: Uuid) -> Result<User>
// Здесь приём показан с сокращением `pool`.
pub async fn get_user(id: Uuid) -> Result<User> {
    let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
        .fetch_optional(&pool)
        .await?;  // sqlx::Error превращается в AppError::Database через #[from]

    user.ok_or_else(|| AppError::NotFound {
        entity: "User".into(),
        id: id.to_string(),
    })
}

pub async fn create_user(req: CreateUserRequest) -> Result<User> {
    if req.name.trim().is_empty() {
        return Err(AppError::Validation {
            message: "Name cannot be empty".into(),
        });
    }
    // ...
}
```

### Сравнение с C#
```csharp
// Эквивалентный приём в C#
public class AppException : Exception
{
    public string ErrorCode { get; }
    public AppException(string code, string message) : base(message)
    {
        ErrorCode = code;
    }
}

// Но в C# вызывающий не знает, каких исключений ждать!
// В Rust тип ошибки виден в сигнатуре функции.
```

### Почему это важно
- **`thiserror`** создаёт реализации `Display` и `Error` автоматически
- **`#[from]`** позволяет оператору `?` преобразовывать ошибки библиотек сам
- Псевдоним `Result<T>` делает сигнатуры чистыми: `fn foo() -> Result<Bar>`
- **В отличие от исключений C#**, вызывающий видит все возможные варианты ошибок в типе


### thiserror и anyhow: что выбирать

В обработке ошибок Rust главенствуют два крейта. Выбор между ними вы делаете первым:

| | `thiserror` | `anyhow` |
|---|---|---|
| **Назначение** | Структурированные типы ошибок для **библиотек** | Быстрая обработка ошибок для **приложений** |
| **Результат** | Своё перечисление под вашим контролем | Непрозрачная обёртка `anyhow::Error` |
| **Что видит вызывающий** | Все варианты ошибок в типе | Только `anyhow::Error`, без подробностей |
| **Лучше для** | Библиотечных крейтов, API, любого кода с потребителями | Исполняемых файлов, скриптов, прототипов, утилит командной строки |
| **Приведение к типу** | `match` по вариантам напрямую | `error.downcast_ref::<MyError>()` |

```rust
// thiserror для БИБЛИОТЕК: вызывающим нужно сопоставлять варианты ошибок
use thiserror::Error;

#[derive(Error, Debug)]
pub enum StorageError {
    #[error("File not found: {path}")]
    NotFound { path: String },

    #[error("Permission denied: {0}")]
    PermissionDenied(String),

    #[error(transparent)]
    Io(#[from] std::io::Error),
}

pub fn read_config(path: &str) -> Result<String, StorageError> {
    std::fs::read_to_string(path).map_err(|e| match e.kind() {
        std::io::ErrorKind::NotFound => StorageError::NotFound { path: path.into() },
        std::io::ErrorKind::PermissionDenied => StorageError::PermissionDenied(path.into()),
        _ => StorageError::Io(e),
    })
}
```

```rust
// anyhow для ПРИЛОЖЕНИЙ: ошибки просто передаются, типы не объявляются
use anyhow::{Context, Result};

fn main() -> Result<()> {
    let config = std::fs::read_to_string("config.toml")
        .context("Failed to read config file")?;

    let port: u16 = config.parse()
        .context("Failed to parse port number")?;

    println!("Listening on port {port}");
    Ok(())
}
// anyhow::Result<T> это Result<T, anyhow::Error>
// .context() добавляет понятное человеку пояснение к любой ошибке
```

```csharp
// Сравнение с C#:
// thiserror примерно как объявление своих классов исключений со свойствами
// anyhow примерно как перехват Exception и обёртка с сообщением:
//   throw new InvalidOperationException("Failed to read config", ex);
```

**Правило**: если ваш код это **библиотека**, которую вызывают другие, берите `thiserror`.
Если ваш код это **приложение**, итоговый исполняемый файл, берите `anyhow`.
Многие проекты применяют оба: `thiserror` в открытом API библиотечного крейта,
`anyhow` в `main()` исполняемого файла.

### Приёмы восстановления после ошибок

Разработчик на C# привык к блокам `try` и `catch`, которые восстанавливаются после
конкретных исключений. В Rust для этого служат комбинаторы `Result`:

```rust
use std::fs;

// Приём 1. Восстановление значением по умолчанию
let config = fs::read_to_string("config.toml")
    .unwrap_or_else(|_| String::from("port = 8080"));  // значение по умолчанию

// Приём 2. Восстановление после конкретных ошибок, остальные передаём дальше
fn read_or_create(path: &str) -> Result<String, std::io::Error> {
    match fs::read_to_string(path) {
        Ok(content) => Ok(content),
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => {
            let default = String::from("# new file");
            fs::write(path, &default)?;
            Ok(default)
        }
        Err(e) => Err(e),  // ошибки доступа и прочие передаём дальше
    }
}

// Приём 3. Добавление пояснения перед передачей
use anyhow::Context;

fn load_config() -> anyhow::Result<Config> {
    let text = fs::read_to_string("config.toml")
        .context("Failed to read config.toml")?;
    let config: Config = toml::from_str(&text)
        .context("Failed to parse config.toml")?;
    Ok(config)
}

// Приём 4. Преобразование ошибки в свой тип предметной области
fn parse_port(s: &str) -> Result<u16, AppError> {
    s.parse::<u16>()
        .map_err(|_| AppError::Validation {
            message: format!("Invalid port: {s}"),
        })
}
```

```csharp
// Аналоги в C#:
try { config = File.ReadAllText("config.toml"); }
catch (FileNotFoundException) { config = "port = 8080"; }  // Приём 1

try { /* ... */ }
catch (FileNotFoundException) { /* создаём файл */ }        // Приём 2
catch { throw; }                                            // остальные пробрасываем
```

**Когда восстанавливаться, а когда передавать ошибку дальше:**
- **Восстанавливайтесь**, когда у ошибки есть разумное значение по умолчанию или стратегия повтора
- **Передавайте через `?`**, когда решение должен принять *вызывающий*
- **Добавляйте пояснение** через `.context()` на границах модулей, чтобы собрать след ошибки

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: спроектируйте тип ошибки крейта</strong> (нажмите, чтобы раскрыть)</summary>

Вы делаете службу регистрации пользователей. Спроектируйте тип ошибки через `thiserror`:

1. Объявите `RegistrationError` с вариантами `DuplicateEmail(String)`, `WeakPassword(String)`, `DatabaseError(#[from] sqlx::Error)`, `RateLimited { retry_after_secs: u64 }`
2. Создайте псевдоним `type Result<T> = std::result::Result<T, RegistrationError>;`
3. Напишите `register_user(email: &str, password: &str) -> Result<()>`, показывающую передачу через `?` и явное создание ошибки

<details>
<summary>🔑 Решение</summary>

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum RegistrationError {
    #[error("Email already registered: {0}")]
    DuplicateEmail(String),

    #[error("Password too weak: {0}")]
    WeakPassword(String),

    #[error("Database error")]
    Database(#[from] sqlx::Error),

    #[error("Rate limited — retry after {retry_after_secs}s")]
    RateLimited { retry_after_secs: u64 },
}

pub type Result<T> = std::result::Result<T, RegistrationError>;

pub fn register_user(email: &str, password: &str) -> Result<()> {
    if password.len() < 8 {
        return Err(RegistrationError::WeakPassword(
            "must be at least 8 characters".into(),
        ));
    }

    // Оператор ? преобразует sqlx::Error в RegistrationError::Database сам
    // db.check_email_unique(email).await?;

    // А здесь ошибка создаётся явно, по правилу предметной области
    if email.contains("+spam") {
        return Err(RegistrationError::DuplicateEmail(email.to_string()));
    }

    Ok(())
}
```

**Главный приём**: `#[from]` включает `?` для ошибок библиотек, а `Err(...)`
применяется для ошибок предметной области. Псевдоним `Result` держит сигнатуры чистыми.

</details>
</details>

***
