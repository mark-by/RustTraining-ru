## Исключения и Result

> **Что вы изучите:** `Result<T, E>` и `try`/`except`, оператор `?` для краткой передачи ошибок,
> свои типы ошибок через `thiserror`, `anyhow` для приложений и то, как явные ошибки предотвращают скрытые дефекты.
>
> **Сложность:** 🟡 средний уровень

Это одно из главных изменений мышления для разработчиков на Python. В Python ошибки
обрабатывают исключениями: ошибку можно возбудить в любом месте и поймать в любом месте
или не поймать вовсе. В Rust применяют `Result<T, E>`: ошибка — это значение, которое
обрабатывают явно.

### Обработка исключений в Python
```python
# Python: исключение можно возбудить в любом месте
import json

def load_config(path: str) -> dict:
    try:
        with open(path) as f:
            data = json.load(f)     # Может возбудить JSONDecodeError
            if "version" not in data:
                raise ValueError("Missing version field")
            return data
    except FileNotFoundError:
        print(f"Config file not found: {path}")
        return {}
    except json.JSONDecodeError as e:
        print(f"Invalid JSON: {e}")
        return {}
    # Какие ещё исключения может возбудить функция?
    # IOError? PermissionError? UnicodeDecodeError?
    # По сигнатуре функции этого не узнать.
```

### Обработка ошибок через Result в Rust
```rust
// Rust: ошибки — возвращаемые значения, они видны в сигнатуре
use std::fs;
use serde_json::Value;

fn load_config(path: &str) -> Result<Value, ConfigError> {
    let contents = fs::read_to_string(path)    // Возвращает Result
        .map_err(|e| ConfigError::FileError(e.to_string()))?;

    let data: Value = serde_json::from_str(&contents)  // Возвращает Result
        .map_err(|e| ConfigError::ParseError(e.to_string()))?;

    if data.get("version").is_none() {
        return Err(ConfigError::MissingField("version".to_string()));
    }

    Ok(data)
}

#[derive(Debug)]
enum ConfigError {
    FileError(String),
    ParseError(String),
    MissingField(String),
}
```

### Главные различия

```text
Python:                                 Rust:
─────────                               ─────
- Ошибки — исключения, их возбуждают     - Ошибки — значения, их возвращают
- Скрытый ход выполнения, разматывание   - Явный ход выполнения, оператор ?
- По сигнатуре ошибки не видны           - Ошибки ОБЯЗАТЕЛЬНО видны в типе возврата
- Непойманное исключение роняет программу - Необработанный Result даёт предупреждение
- try и except необязательны             - Обработка Result обязательна
- Широкий except ловит всё               - Ветви match без пропусков
```

### Два варианта Result
```rust
// У Result<T, E> ровно два варианта:
enum Result<T, E> {
    Ok(T),    // Успех: содержит значение, как возврат в Python
    Err(E),   // Ошибка: содержит ошибку, как возбуждённое исключение
}

// Применение Result:
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err("Division by zero".to_string())  // Как raise ValueError(...)
    } else {
        Ok(a / b)                             // Как return a / b
    }
}

// Обработка Result: как try и except, но явно
match divide(10.0, 0.0) {
    Ok(result) => println!("Result: {result}"),
    Err(msg) => println!("Error: {msg}"),
}
```

***

## Оператор ?

Оператор `?` в Rust заменяет неявную передачу исключения вверх по стеку вызовов,
но делает её видимой и явной.

### Python: неявная передача
```python
# Python: исключения молча идут вверх по стеку
def read_username() -> str:
    with open("config.txt") as f:      # FileNotFoundError идёт вверх
        return f.readline().strip()    # IOError идёт вверх

def greet():
    name = read_username()             # Если исключение здесь, greet тоже его передаст
    print(f"Hello, {name}!")           # При ошибке эта строка не выполняется

# Передачу ошибки НЕ ВИДНО: чтобы узнать, какие исключения могут выйти,
# нужно читать реализацию.
```

### Rust: явная передача через ?
```rust
// Rust: ? передаёт ошибку, и это видно в коде И в сигнатуре
use std::fs;
use std::io;

fn read_username() -> Result<String, io::Error> {
    let contents = fs::read_to_string("config.txt")?;  // ? = передать при Err
    Ok(contents.lines().next().unwrap_or("").to_string())
}

fn greet() -> Result<(), io::Error> {
    let name = read_username()?;       // ? = при Err сразу вернуть Err
    println!("Hello, {name}!");        // Строка выполняется только при Ok
    Ok(())
}

// ? означает: «если здесь Err, немедленно вернуть его из ЭТОЙ функции».
// Это как передача исключения в Python, но:
// 1. она видна: вы видите ?;
// 2. она есть в типе возврата: Result<..., io::Error>;
// 3. компилятор требует обработать её хотя бы где-то.
```

### Цепочки с ?
```python
# Python: несколько операций, которые могут упасть
def process_file(path: str) -> dict:
    with open(path) as f:                    # Может упасть
        text = f.read()                       # Может упасть
    data = json.loads(text)                   # Может упасть
    validate(data)                            # Может упасть
    return transform(data)                    # Может упасть
    # Любая строка может возбудить исключение, причём тип разный
```

```rust
// Rust: та же цепочка, но явно
fn process_file(path: &str) -> Result<Data, AppError> {
    let text = fs::read_to_string(path)?;     // ? передаёт io::Error
    let data: Value = serde_json::from_str(&text)?;  // ? передаёт ошибку serde
    let validated = validate(&data)?;          // ? передаёт ошибку проверки
    let result = transform(&validated)?;       // ? передаёт ошибку преобразования
    Ok(result)
}
// Каждый ? — возможный ранний выход, и все они видны.
```

```mermaid
flowchart TD
    A["read_to_string(path)?"] -->|Ok| B["serde_json::from_str?"]
    A -->|Err| X["Вернуть Err(io::Error)"]
    B -->|Ok| C["validate(&data)?"]
    B -->|Err| Y["Вернуть Err(serde::Error)"]
    C -->|Ok| D["transform(&validated)?"]
    C -->|Err| Z["Вернуть Err(ValidationError)"]
    D -->|Ok| E["Ok(result) ✅"]
    D -->|Err| W["Вернуть Err(TransformError)"]
    style E fill:#d4edda,stroke:#28a745
    style X fill:#f8d7da,stroke:#dc3545
    style Y fill:#f8d7da,stroke:#dc3545
    style Z fill:#f8d7da,stroke:#dc3545
    style W fill:#f8d7da,stroke:#dc3545
```

> Каждый `?` — точка выхода. В Python с `try` и `except` это не видно без чтения документации.
> Непонятно, какая строка может возбудить исключение.
>
> 📌 **См. также**: [глава 15 — приёмы перехода](ch15-migration-patterns.md) показывает перенос приёмов `try`/`except` в Rust на реальном коде.

***

## Свои типы ошибок через thiserror

```mermaid
graph TD
    AE["AppError, перечисление"] --> NF["NotFound<br/>{ entity, id }"]
    AE --> VE["Validation<br/>{ field, message }"]
    AE --> IO["Io(std::io::Error)<br/>#[from]"]
    AE --> JSON["Json(serde_json::Error)<br/>#[from]"]
    IO2["std::io::Error"] -->|"преобразование через From"| IO
    JSON2["serde_json::Error"] -->|"преобразование через From"| JSON
    style AE fill:#d4edda,stroke:#28a745
    style NF fill:#fff3cd
    style VE fill:#fff3cd
    style IO fill:#fff3cd
    style JSON fill:#fff3cd
    style IO2 fill:#f8d7da
    style JSON2 fill:#f8d7da
```

> Атрибут `#[from]` сам создаёт `impl From<io::Error> for AppError`, поэтому `?` автоматически превращает ошибку библиотеки в ошибку приложения.

### Свои исключения в Python
```python
# Python: свои классы исключений
class AppError(Exception):
    pass

class NotFoundError(AppError):
    def __init__(self, entity: str, id: int):
        self.entity = entity
        self.id = id
        super().__init__(f"{entity} with id {id} not found")

class ValidationError(AppError):
    def __init__(self, field: str, message: str):
        self.field = field
        super().__init__(f"Validation error on {field}: {message}")

# Применение:
def find_user(user_id: int) -> dict:
    if user_id not in users:
        raise NotFoundError("User", user_id)
    return users[user_id]
```

### Свои ошибки в Rust через thiserror
```rust
// Rust: перечисления ошибок с thiserror, самый частый подход
// Cargo.toml: thiserror = "2"

use thiserror::Error;

#[derive(Debug, Error)]
enum AppError {
    #[error("{entity} with id {id} not found")]
    NotFound { entity: String, id: i64 },

    #[error("Validation error on {field}: {message}")]
    Validation { field: String, message: String },

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),        // Автопреобразование из io::Error

    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),   // Автопреобразование из ошибки serde
}

// Применение:
fn find_user(user_id: i64) -> Result<User, AppError> {
    users.get(&user_id)
        .cloned()
        .ok_or(AppError::NotFound {
            entity: "User".to_string(),
            id: user_id,
        })
}

// Атрибут #[from] означает, что ? сам превращает io::Error в AppError::Io
fn load_users(path: &str) -> Result<Vec<User>, AppError> {
    let data = fs::read_to_string(path)?;  // io::Error → AppError::Io автоматически
    let users: Vec<User> = serde_json::from_str(&data)?;  // → AppError::Json
    Ok(users)
}
```

### Краткая справка по обработке ошибок

| Python | Rust | Примечание |
|--------|------|-------|
| `raise ValueError("msg")` | `return Err(AppError::Validation {...})` | Явный возврат |
| `try: ... except:` | `match result { Ok(v) => ..., Err(e) => ... }` | Без пропусков |
| `except ValueError as e:` | `Err(AppError::Validation { .. }) =>` | Сопоставление с образцом |
| `raise ... from e` | Атрибут `#[from]` или `.map_err()` | Цепочка ошибок |
| `finally:` | Трейт `Drop`, автоматически | Очистка с определённым моментом |
| `with open(...):` | Уничтожение по области видимости | Приём RAII |
| Исключение идёт вверх молча | `?` передаёт видимо | Всегда есть в типе возврата |
| `isinstance(e, ValueError)` | `matches!(e, AppError::Validation {..})` | Проверка типа |

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: разбор значения конфигурации</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите функцию `parse_port(s: &str) -> Result<u16, String>`, которая:
1. Отклоняет пустую строку с ошибкой `"empty input"`
2. Разбирает строку в `u16` и превращает ошибку разбора в `"invalid number: {исходная_ошибка}"`
3. Отклоняет порты меньше 1024 с ошибкой `"port {n} is privileged"`

Вызовите её с `""`, `"hello"`, `"80"` и `"8080"` и напечатайте результаты.

<details>
<summary>🔑 Решение</summary>

```rust
fn parse_port(s: &str) -> Result<u16, String> {
    if s.is_empty() {
        return Err("empty input".to_string());
    }
    let port: u16 = s.parse().map_err(|e| format!("invalid number: {e}"))?;
    if port < 1024 {
        return Err(format!("port {port} is privileged"));
    }
    Ok(port)
}

fn main() {
    for input in ["", "hello", "80", "8080"] {
        match parse_port(input) {
            Ok(port) => println!("✅ {input} → {port}"),
            Err(e) => println!("❌ {input:?} → {e}"),
        }
    }
}
```

**Главное**: `?` вместе с `.map_err()` заменяет в Python конструкцию `try/except ValueError as e: raise ConfigError(...) from e`. Каждый путь ошибки виден в типе возврата.

</details>
</details>

***
