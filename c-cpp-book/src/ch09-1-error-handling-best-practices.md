# Option и Result: главное

> **Что вы изучите:** идиоматичные приёмы обработки ошибок: безопасные замены `unwrap()`, оператор `?` для передачи ошибок, свои типы ошибок и выбор между `anyhow` и `thiserror` в рабочем коде.

- ```Option``` и ```Result``` неотъемлемая часть идиоматичного Rust
- **Безопасные замены `unwrap()`**:
```rust
// Безопасные замены для Option<T>
let value = opt.unwrap_or(default);              // Значение по умолчанию
let value = opt.unwrap_or_else(|| compute());    // Значение по умолчанию вычисляется лениво
let value = opt.unwrap_or_default();             // Через реализацию трейта Default
let value = opt.expect("descriptive message");   // Только когда паника допустима

// Безопасные замены для Result<T, E>
let value = result.unwrap_or(fallback);          // Ошибку игнорируем, берём значение по умолчанию
let value = result.unwrap_or_else(|e| handle(e)); // Ошибку обрабатываем, возвращаем значение по умолчанию
let value = result.unwrap_or_default();          // Через трейт Default
```
- **Сопоставление с образцом для явного контроля**:
```rust
match some_option {
    Some(value) => println!("Got: {}", value),
    None => println!("No value found"),
}

match some_result {
    Ok(value) => process(value),
    Err(error) => log_error(error),
}
```
- **Оператор `?` для передачи ошибок**: обрывает выполнение и передаёт ошибку наверх
```rust
fn process_file(path: &str) -> Result<String, std::io::Error> {
    let content = std::fs::read_to_string(path)?; // При ошибке управление возвращается сразу
    Ok(content.to_uppercase())
}
```
- **Методы преобразования**:
    - `map()`: преобразует значение успеха, `Ok(T)` в `Ok(U)` или `Some(T)` в `Some(U)`
    - `map_err()`: преобразует тип ошибки, `Err(E)` в `Err(F)`
    - `and_then()`: соединяет операции, которые могут отказать
- **В своих API**: предпочитайте `Result<T, E>` исключениям и кодам ошибок
- **Справка**: [документация Option](https://doc.rust-lang.org/std/option/enum.Option.html) | [документация Result](https://doc.rust-lang.org/std/result/enum.Result.html)

# Частые ошибки в Rust и советы по отладке
- **Проблемы заимствования**: самая частая ошибка новичка
    - «cannot borrow as mutable» означает, что одновременно допустимо только одно изменяемое заимствование
    - «borrowed value does not live long enough» означает, что ссылка переживает данные, на которые указывает
    - **Исправление**: ограничьте время жизни ссылок блоками `{}` или клонируйте данные, когда это нужно
- **Отсутствующие реализации трейтов**: ошибки «method not found»
    - **Исправление**: добавьте `#[derive(Debug, Clone, PartialEq)]` для частых трейтов
    - Применяйте `cargo check`: он даёт более понятные сообщения, чем `cargo run`
- **Переполнение целых в отладочной сборке**: Rust паникует при переполнении
    - **Исправление**: применяйте `wrapping_add()`, `saturating_add()` или `checked_add()` для явного поведения
- **Путаница String и &str**: разные типы для разных задач
    - Для срезов строк берите `&str`, для строк во владении `String`
    - **Исправление**: преобразуйте `&str` в `String` через `.to_string()` или `String::from()`
- **Борьба с проверкой заимствований**: не пытайтесь её перехитрить
    - **Исправление**: перестройте код так, чтобы он работал вместе с правилами владения, а не против них
    - Для сложных случаев общего доступа рассмотрите `Rc<RefCell<T>>`, но применяйте редко

## Примеры обработки ошибок: хорошие и плохие
```rust
// [ERROR] ПЛОХО: возможна неожиданная паника
fn bad_config_reader() -> String {
    let config = std::env::var("CONFIG_FILE").unwrap(); // Паника, если переменной нет!
    std::fs::read_to_string(config).unwrap()           // Паника, если файла нет!
}

// [OK] ХОРОШО: ошибки обрабатываются аккуратно
fn good_config_reader() -> Result<String, ConfigError> {
    let config_path = std::env::var("CONFIG_FILE")
        .unwrap_or_else(|_| "default.conf".to_string()); // Значение по умолчанию
    
    let content = std::fs::read_to_string(config_path)
        .map_err(ConfigError::FileRead)?;                // Преобразуем и передаём ошибку
    
    Ok(content)
}

// [OK] ЕЩЁ ЛУЧШЕ: со своими типами ошибок
use thiserror::Error;

#[derive(Error, Debug)]
enum ConfigError {
    #[error("Failed to read config file: {0}")]
    FileRead(#[from] std::io::Error),
    
    #[error("Invalid configuration: {message}")]
    Invalid { message: String },
}
```

Разберём, что здесь происходит. У `ConfigError` всего **два варианта**: один для ошибок
ввода-вывода, второй для ошибок проверки. Это правильная отправная точка для большинства
модулей:

| Вариант `ConfigError` | Что содержит | Кто создаёт |
|----------------------|-------|-----------|
| `FileRead(io::Error)` | Исходную ошибку ввода-вывода | `#[from]` преобразует сам через `?` |
| `Invalid { message }` | Понятное человеку объяснение | Ваш код проверки |

Теперь можно писать функции, возвращающие `Result<T, ConfigError>`:

```rust
fn read_config(path: &str) -> Result<String, ConfigError> {
    let content = std::fs::read_to_string(path)?;  // io::Error становится ConfigError::FileRead
    if content.is_empty() {
        return Err(ConfigError::Invalid {
            message: "config file is empty".to_string(),
        });
    }
    Ok(content)
}
```

> **🟢 Контрольная точка для самостоятельной работы:** прежде чем идти дальше, убедитесь, что можете ответить:
> 1. Почему `?` у вызова `read_to_string` работает? Потому что `#[from]` создаёт `impl From<io::Error> for ConfigError`
> 2. Что произойдёт, если добавить третий вариант `MissingKey(String)`: какой код изменится? Только добавляется вариант, существующий код компилируется по-прежнему

## Типы ошибок уровня крейта и псевдонимы Result

Когда проект вырастает за один файл, ошибки отдельных модулей складывают в **тип ошибки
уровня крейта**. Это стандартный приём рабочего Rust. Начнём с `ConfigError` выше.

В настоящих проектах на Rust каждый крейт или значимый модуль объявляет своё перечисление
`Error` и псевдоним типа `Result`. Это идиоматичный приём, аналог того, как в C++ объявляют
иерархию исключений библиотеки и `using Result = std::expected<T, Error>`.

### Приём

```rust
// src/error.rs или в начале lib.rs
use thiserror::Error;

/// Любая ошибка, которую может дать этот крейт.
#[derive(Error, Debug)]
pub enum Error {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),          // преобразуется сам через From

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),     // преобразуется сам через From

    #[error("Invalid sensor id: {0}")]
    InvalidSensor(u32),                  // вариант предметной области

    #[error("Timeout after {ms} ms")]
    Timeout { ms: u64 },
}

/// Псевдоним Result на весь крейт: экономит запись.
pub type Result<T> = core::result::Result<T, Error>;
```

### Как это упрощает каждую функцию

Без псевдонима пришлось бы писать:

```rust
// Многословно: тип ошибки повторяется везде
fn read_sensor(id: u32) -> Result<f64, crate::Error> { ... }
fn parse_config(path: &str) -> Result<Config, crate::Error> { ... }
```

С псевдонимом:

```rust
// Чисто: просто Result<T>
use crate::{Error, Result};

fn read_sensor(id: u32) -> Result<f64> {
    if id > 128 {
        return Err(Error::InvalidSensor(id));
    }
    let raw = std::fs::read_to_string(format!("/dev/sensor/{id}"))?; // io::Error становится Error::Io
    let value: f64 = raw.trim().parse()
        .map_err(|_| Error::InvalidSensor(id))?;
    Ok(value)
}
```

Атрибут `#[from]` у варианта `Io` создаёт такую реализацию сам:

```rust
// Создаётся автоматически атрибутом #[from] из thiserror
impl From<std::io::Error> for Error {
    fn from(source: std::io::Error) -> Self {
        Error::Io(source)
    }
}
```

Именно поэтому работает `?`: когда функция возвращает `std::io::Error`, а ваша функция
возвращает `Result<T>` с вашим псевдонимом, компилятор сам вызывает `From::from()`
и преобразует ошибку.

### Композиция ошибок по модулям

Крупные крейты делят ошибки по модулям и складывают их в корне крейта:

```rust
// src/config/error.rs
#[derive(thiserror::Error, Debug)]
pub enum ConfigError {
    #[error("Missing key: {0}")]
    MissingKey(String),
    #[error("Invalid value for '{key}': {reason}")]
    InvalidValue { key: String, reason: String },
}

// src/error.rs, уровень крейта
#[derive(thiserror::Error, Debug)]
pub enum Error {
    #[error(transparent)]               // Display передаётся внутренней ошибке
    Config(#[from] crate::config::ConfigError),

    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
}
pub type Result<T> = core::result::Result<T, Error>;
```

Вызывающие по-прежнему могут сопоставлять конкретные ошибки конфигурации:

```rust
match result {
    Err(Error::Config(ConfigError::MissingKey(k))) => eprintln!("Add '{k}' to config"),
    Err(e) => eprintln!("Other error: {e}"),
    Ok(v) => use_value(v),
}
```

### Сравнение с C++

| Понятие | C++ | Rust |
|---------|-----|------|
| Иерархия ошибок | `class AppError : public std::runtime_error` | `#[derive(thiserror::Error)] enum Error { ... }` |
| Возврат ошибки | `std::expected<T, Error>` или `throw` | `fn foo() -> Result<T>` |
| Преобразование ошибки | Вручную через `try` и `catch` и повторный `throw` | `#[from]` и `?` без обвязки |
| Псевдоним Result | `template<class T> using Result = std::expected<T, Error>;` | `pub type Result<T> = core::result::Result<T, Error>;` |
| Текст ошибки | Переопределение `what()` | `#[error("...")]` компилируется в реализацию `Display` |
