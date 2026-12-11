## Модули Rust и пакеты Python

> **Что вы изучите:** `mod` и `use` вместо `import`, видимость (`pub`) и закрытость по соглашению в Python,
> `Cargo.toml` и `pyproject.toml`, crates.io и PyPI, рабочие пространства и монорепозитории.
>
> **Сложность:** 🟢 начальный уровень

### Система модулей Python
```python
# Python: файлы это модули, каталоги с __init__.py это пакеты

# myproject/
# ├── __init__.py          # Делает каталог пакетом
# ├── main.py
# ├── utils/
# │   ├── __init__.py      # Делает utils подпакетом
# │   ├── helpers.py
# │   └── validators.py
# └── models/
#     ├── __init__.py
#     ├── user.py
#     └── product.py

# Импорт:
from myproject.utils.helpers import format_name
from myproject.models.user import User
import myproject.utils.validators as validators
```

### Система модулей Rust
```rust
// Rust: объявления mod строят дерево модулей, файлы дают содержимое

// src/
// ├── main.rs             # Корень крейта: объявляет модули
// ├── utils/
// │   ├── mod.rs           # Объявление модуля, как __init__.py
// │   ├── helpers.rs
// │   └── validators.rs
// └── models/
//     ├── mod.rs
//     ├── user.rs
//     └── product.rs

// В src/main.rs:
mod utils;       // Rust ищет src/utils/mod.rs
mod models;      // Rust ищет src/models/mod.rs

use utils::helpers::format_name;
use models::user::User;

// В src/utils/mod.rs:
pub mod helpers;      // Объявляет и экспортирует helpers.rs
pub mod validators;   // Объявляет и экспортирует validators.rs
```

```mermaid
graph TD
    A["main.rs<br/>корень крейта"] --> B["mod utils"]
    A --> C["mod models"]
    B --> D["utils/mod.rs"]
    D --> E["helpers.rs"]
    D --> F["validators.rs"]
    C --> G["models/mod.rs"]
    G --> H["user.rs"]
    G --> I["product.rs"]
    style A fill:#d4edda,stroke:#28a745
    style D fill:#fff3cd,stroke:#ffc107
    style G fill:#fff3cd,stroke:#ffc107
```

> **Аналог в Python**: считайте `mod.rs` файлом `__init__.py`: он объявляет, что экспортирует модуль. Корень крейта (`main.rs` или `lib.rs`) похож на `__init__.py` верхнего пакета.

### Главные различия

| Понятие | Python | Rust |
|---------|--------|------|
| Модуль — файл | ✅ Автоматически | Нужно объявить через `mod` |
| Пакет — каталог | `__init__.py` | `mod.rs` |
| Открыто по умолчанию | ✅ Всё | ❌ По умолчанию закрыто |
| Сделать открытым | Соглашение `_prefix` | Ключевое слово `pub` |
| Синтаксис импорта | `from x import y` | `use x::y;` |
| Импорт всего | `from x import *` | `use x::*;`, не рекомендуется |
| Относительные импорты | `from . import sibling` | `use super::sibling;` |
| Повторный экспорт | `__all__` или явно | `pub use inner::Thing;` |

### Видимость: по умолчанию закрыто
```python
# Python: «все мы взрослые люди»
class User:
    def __init__(self):
        self.name = "Alice"       # Открыто по соглашению
        self._age = 30            # «Закрыто» по соглашению: одно подчёркивание
        self.__secret = "shhh"    # Искажение имени, но не настоящая закрытость

# Ничто не мешает обратиться к _age и даже к __secret
print(user._age)                  # Работает
print(user._User__secret)        # Тоже работает: искажение имени
```

```rust
// Rust: закрытость проверяет компилятор
pub struct User {
    pub name: String,      // Открыто: доступно всем
    age: i32,              // Закрыто: доступно только этому модулю
}

impl User {
    pub fn new(name: &str, age: i32) -> Self {
        User { name: name.to_string(), age }
    }

    pub fn age(&self) -> i32 {   // Открытый метод чтения
        self.age
    }

    fn validate(&self) -> bool { // Закрытый метод
        self.age > 0
    }
}

// Вне модуля:
let user = User::new("Alice", 30);
println!("{}", user.name);        // ✅ Открытое поле
// println!("{}", user.age);      // ❌ Ошибка компиляции: поле закрыто
println!("{}", user.age());       // ✅ Открытый метод
```

***

## Крейты и пакеты PyPI

### Пакеты Python (PyPI)
```bash
# Python
pip install requests           # Установка из PyPI
pip install "requests>=2.28"   # Ограничение версии
pip freeze > requirements.txt  # Фиксация версий
pip install -r requirements.txt # Воспроизведение среды
```

### Крейты Rust (crates.io)
```bash
# Rust
cargo add reqwest              # Установка из crates.io: добавляет в Cargo.toml
cargo add reqwest@0.12         # Ограничение версии
# Cargo.lock создаётся сам, ручной шаг не нужен
cargo build                    # Скачивает и компилирует зависимости
```

### Cargo.toml и pyproject.toml
```toml
# Rust: Cargo.toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }  # С возможностями
reqwest = { version = "0.12", features = ["json"] }
tokio = { version = "1", features = ["full"] }
log = "0.4"

[dev-dependencies]
mockall = "0.13"
```

### Основные крейты для разработчиков на Python

| Библиотека Python | Крейт Rust | Назначение |
|---------------|------------|---------|
| `requests` | `reqwest` | Клиент HTTP |
| `json` из стандартной библиотеки | `serde_json` | Разбор JSON |
| `pydantic` | `serde` | Сериализация и проверка |
| `pathlib` | `std::path` из стандартной библиотеки | Работа с путями |
| `os`, `shutil` | `std::fs` из стандартной библиотеки | Файловые операции |
| `re` | `regex` | Регулярные выражения |
| `logging` | `tracing`, `log` | Журналирование |
| `click`, `argparse` | `clap` | Разбор аргументов командной строки |
| `asyncio` | `tokio` | Асинхронная среда |
| `datetime` | `chrono` | Дата и время |
| `pytest` | Встроенные тесты и `rstest` | Тестирование |
| `dataclasses` | `#[derive(...)]` | Структуры данных |
| `typing.Protocol` | Трейты | Структурная типизация |
| `subprocess` | `std::process` из стандартной библиотеки | Запуск внешних команд |
| `sqlite3` | `rusqlite` | SQLite |
| `sqlalchemy` | `diesel`, `sqlx` | ORM и работа с SQL |
| `fastapi` | `axum`, `actix-web` | Веб-каркас |

***

## Рабочие пространства и монорепозитории

### Монорепозиторий Python (типичный)
```text
# Монорепозиторий Python: подходы разные, стандарта нет
myproject/
├── pyproject.toml           # Корневой проект
├── packages/
│   ├── core/
│   │   ├── pyproject.toml   # У каждого пакета своя конфигурация
│   │   └── src/core/...
│   ├── api/
│   │   ├── pyproject.toml
│   │   └── src/api/...
│   └── cli/
│       ├── pyproject.toml
│       └── src/cli/...
# Инструменты: рабочие пространства poetry, pip -e ., uv, но стандарта нет
```

### Рабочее пространство Rust
```toml
# Rust: Cargo.toml в корне
[workspace]
members = [
    "core",
    "api",
    "cli",
]

# Общие зависимости рабочего пространства
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
```

```text
# Структура рабочего пространства Rust: стандартизована и встроена в Cargo
myproject/
├── Cargo.toml               # Корень рабочего пространства
├── Cargo.lock               # Один файл блокировки для всех крейтов
├── core/
│   ├── Cargo.toml            # [dependencies] serde.workspace = true
│   └── src/lib.rs
├── api/
│   ├── Cargo.toml
│   └── src/lib.rs
└── cli/
    ├── Cargo.toml
    └── src/main.rs
```

```bash
# Команды рабочего пространства
cargo build                  # Собрать всё
cargo test                   # Проверить всё
cargo build -p core          # Собрать только крейт core
cargo test -p api            # Проверить только крейт api
cargo clippy --all           # Проверить весь код
```

> **Главное**: рабочие пространства Rust встроены в Cargo и поддерживаются изначально.
> Монорепозиториям Python нужны сторонние инструменты: poetry, uv, pants, с разной
> полнотой поддержки. В рабочем пространстве Rust все крейты делят один `Cargo.lock`,
> поэтому версии зависимостей согласованы.

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: видимость модулей</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** при такой структуре модулей предскажите, какие строки компилируются, а какие нет:

```rust
mod kitchen {
    fn secret_recipe() -> &'static str { "42 spices" }
    pub fn menu() -> &'static str { "Today's special" }

    pub mod staff {
        pub fn cook() -> String {
            format!("Cooking with {}", super::secret_recipe())
        }
    }
}

fn main() {
    println!("{}", kitchen::menu());             // Строка A
    println!("{}", kitchen::secret_recipe());     // Строка B
    println!("{}", kitchen::staff::cook());       // Строка C
}
```

<details>
<summary>🔑 Решение</summary>

- **Строка A**: ✅ Компилируется: `menu()` объявлена `pub`
- **Строка B**: ❌ Ошибка компиляции: `secret_recipe()` закрыта внутри модуля `kitchen`
- **Строка C**: ✅ Компилируется: `staff::cook()` объявлена `pub`, а `cook()` видит `secret_recipe()` через `super::`. Дочерние модули видят закрытые элементы родителя.

**Главное**: в Rust дочерние модули видят закрытые элементы родителя, как соглашение `_private` в Python, но с проверкой. Внешний код их не видит. В Python `_private` — только подсказка.

</details>
</details>

***
