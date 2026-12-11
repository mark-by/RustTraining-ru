## Итоговый проект: менеджер задач для командной строки

> **Что вы изучите:** как связать всё из курса, построив полное приложение Rust для командной строки,
> которое разработчик на Python обычно пишет на `argparse`, `json` и `pathlib`.
>
> **Сложность:** 🔴 продвинутый уровень

Проект закрепляет понятия из каждой основной главы:
- **Глава 3**: типы и переменные, структуры и перечисления
- **Глава 5**: коллекции (`Vec`, `HashMap`)
- **Глава 6**: перечисления и сопоставление с образцом, статус задачи и команды
- **Глава 7**: владение и заимствование, передача ссылок
- **Глава 9**: обработка ошибок (`Result`, `?`, свои ошибки)
- **Глава 10**: трейты (`Display`, `FromStr`)
- **Глава 11**: преобразования типов (`From`, `TryFrom`)
- **Глава 12**: итераторы и замыкания, фильтрация и преобразование
- **Глава 8**: модули, организация проекта

***

## Проект: `rustdo`

Менеджер задач командной строки, как утилиты `todo.txt` в Python, который хранит задачи в файле JSON.

### Аналог на Python

```python
#!/usr/bin/env python3
"""Простой менеджер задач командной строки: версия на Python."""
import json
import sys
from pathlib import Path
from datetime import datetime
from enum import Enum

TASK_FILE = Path.home() / ".rustdo.json"

class Priority(Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"

class Task:
    def __init__(self, id: int, title: str, priority: Priority, done: bool = False):
        self.id = id
        self.title = title
        self.priority = priority
        self.done = done
        self.created = datetime.now().isoformat()

def load_tasks() -> list[Task]:
    if not TASK_FILE.exists():
        return []
    data = json.loads(TASK_FILE.read_text())
    return [Task(**t) for t in data]

def save_tasks(tasks: list[Task]):
    TASK_FILE.write_text(json.dumps([t.__dict__ for t in tasks], indent=2))

# Команды: add, list, done, remove, stats
# ... (дальше код на Python понятен)
```

### Ваша реализация на Rust

Стройте проект по шагам. Каждый шаг опирается на понятия из указанных глав.

***

## Шаг 1: модель данных (главы 3, 6, 10, 11)

```rust
// src/task.rs
use std::fmt;
use std::str::FromStr;
use serde::{Deserialize, Serialize};
use chrono::Local;

/// Приоритет задачи: соответствует Priority(Enum) в Python
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Priority {
    Low,
    Medium,
    High,
}

// Трейт Display, аналог __str__ в Python
impl fmt::Display for Priority {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Priority::Low => write!(f, "low"),
            Priority::Medium => write!(f, "medium"),
            Priority::High => write!(f, "high"),
        }
    }
}

// Трейт FromStr: разбор "high" в Priority::High
impl FromStr for Priority {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.to_lowercase().as_str() {
            "low" | "l" => Ok(Priority::Low),
            "medium" | "med" | "m" => Ok(Priority::Medium),
            "high" | "h" => Ok(Priority::High),
            other => Err(format!("unknown priority: '{other}' (use low/medium/high)")),
        }
    }
}

/// Одна задача: соответствует классу Task в Python
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub priority: Priority,
    pub done: bool,
    pub created: String,
}

impl Task {
    pub fn new(id: u32, title: String, priority: Priority) -> Self {
        Self {
            id,
            title,
            priority,
            done: false,
            created: Local::now().format("%Y-%m-%dT%H:%M:%S").to_string(),
        }
    }
}

impl fmt::Display for Task {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let status = if self.done { "✅" } else { "⬜" };
        let priority_icon = match self.priority {
            Priority::Low => "🟢",
            Priority::Medium => "🟡",
            Priority::High => "🔴",
        };
        write!(f, "{} {} [{}] {} ({})", status, self.id, priority_icon, self.title, self.created)
    }
}
```

> **Сравнение с Python**: в Python вы бы применили `@dataclass` и `Enum`. В Rust `struct`, `enum` и макросы `derive` бесплатно дают сериализацию, вывод и разбор.

***

## Шаг 2: слой хранения (главы 9, 7)

```rust
// src/storage.rs
use std::fs;
use std::path::PathBuf;
use crate::task::Task;

/// Путь к файлу задач (~/.rustdo.json)
fn task_file_path() -> PathBuf {
    let home = dirs::home_dir().expect("Could not determine home directory");
    home.join(".rustdo.json")
}

/// Загружает задачи с диска. Возвращает пустой Vec, если файла нет.
pub fn load_tasks() -> Result<Vec<Task>, Box<dyn std::error::Error>> {
    let path = task_file_path();
    if !path.exists() {
        return Ok(Vec::new());
    }
    let content = fs::read_to_string(&path)?;  // ? передаёт io::Error
    let tasks: Vec<Task> = serde_json::from_str(&content)?;  // ? передаёт ошибку serde
    Ok(tasks)
}

/// Сохраняет задачи на диск
pub fn save_tasks(tasks: &[Task]) -> Result<(), Box<dyn std::error::Error>> {
    let path = task_file_path();
    let json = serde_json::to_string_pretty(tasks)?;
    fs::write(&path, json)?;
    Ok(())
}
```

> **Сравнение с Python**: Python применяет `Path.read_text()` и `json.loads()`. Rust применяет `fs::read_to_string()` и `serde_json::from_str()`. Обратите внимание на `?`: каждая ошибка явна и передаётся вверх.

***

## Шаг 3: перечисление команд (глава 6)

```rust
// src/command.rs
use crate::task::Priority;

/// Все команды: один вариант перечисления на действие
pub enum Command {
    Add { title: String, priority: Priority },
    List { show_done: bool },
    Done { id: u32 },
    Remove { id: u32 },
    Stats,
    Help,
}

impl Command {
    /// Разбирает аргументы командной строки в Command.
    /// В рабочем коде применяйте clap: разбор здесь учебный.
    pub fn parse(args: &[String]) -> Result<Self, String> {
        match args.first().map(|s| s.as_str()) {
            Some("add") => {
                let title = args.get(1)
                    .ok_or("usage: rustdo add <title> [priority]")?
                    .clone();
                let priority = args.get(2)
                    .map(|p| p.parse::<Priority>())
                    .transpose()
                    .map_err(|e| e.to_string())?
                    .unwrap_or(Priority::Medium);
                Ok(Command::Add { title, priority })
            }
            Some("list") => {
                let show_done = args.get(1).map(|s| s == "--all").unwrap_or(false);
                Ok(Command::List { show_done })
            }
            Some("done") => {
                let id: u32 = args.get(1)
                    .ok_or("usage: rustdo done <id>")?
                    .parse()
                    .map_err(|_| "id must be a number")?;
                Ok(Command::Done { id })
            }
            Some("remove") => {
                let id: u32 = args.get(1)
                    .ok_or("usage: rustdo remove <id>")?
                    .parse()
                    .map_err(|_| "id must be a number")?;
                Ok(Command::Remove { id })
            }
            Some("stats") => Ok(Command::Stats),
            _ => Ok(Command::Help),
        }
    }
}
```

> **Сравнение с Python**: Python применяет `argparse` или `click`. Написанный вручную разбор показывает, как `match` по образцам заменяет цепочки `if` и `elif` в Python. В рабочих проектах применяйте крейт `clap`.

***

## Шаг 4: бизнес-логика (главы 5, 12, 7)

```rust
// src/actions.rs
use crate::task::{Task, Priority};
use crate::storage;

pub fn add_task(title: String, priority: Priority) -> Result<(), Box<dyn std::error::Error>> {
    let mut tasks = storage::load_tasks()?;
    let next_id = tasks.iter().map(|t| t.id).max().unwrap_or(0) + 1;
    let task = Task::new(next_id, title.clone(), priority);
    println!("Added: {task}");
    tasks.push(task);
    storage::save_tasks(&tasks)?;
    Ok(())
}

pub fn list_tasks(show_done: bool) -> Result<(), Box<dyn std::error::Error>> {
    let tasks = storage::load_tasks()?;
    let filtered: Vec<&Task> = tasks.iter()
        .filter(|t| show_done || !t.done)   // Итератор и замыкание, глава 12
        .collect();

    if filtered.is_empty() {
        println!("No tasks! 🎉");
        return Ok(());
    }

    for task in &filtered {
        println!("  {task}");   // Применяет трейт Display, глава 10
    }
    println!("\n{} task(s) shown", filtered.len());
    Ok(())
}

pub fn complete_task(id: u32) -> Result<(), Box<dyn std::error::Error>> {
    let mut tasks = storage::load_tasks()?;
    let task = tasks.iter_mut()
        .find(|t| t.id == id)                // Iterator::find, глава 12
        .ok_or(format!("No task with id {id}"))?;
    task.done = true;
    println!("Completed: {task}");
    storage::save_tasks(&tasks)?;
    Ok(())
}

pub fn remove_task(id: u32) -> Result<(), Box<dyn std::error::Error>> {
    let mut tasks = storage::load_tasks()?;
    let len_before = tasks.len();
    tasks.retain(|t| t.id != id);            // Vec::retain, глава 5
    if tasks.len() == len_before {
        return Err(format!("No task with id {id}").into());
    }
    println!("Removed task {id}");
    storage::save_tasks(&tasks)?;
    Ok(())
}

pub fn show_stats() -> Result<(), Box<dyn std::error::Error>> {
    let tasks = storage::load_tasks()?;
    let total = tasks.len();
    let done = tasks.iter().filter(|t| t.done).count();
    let pending = total - done;

    // Группировка по приоритету итераторами, глава 12
    let high = tasks.iter().filter(|t| !t.done && t.priority == Priority::High).count();
    let medium = tasks.iter().filter(|t| !t.done && t.priority == Priority::Medium).count();
    let low = tasks.iter().filter(|t| !t.done && t.priority == Priority::Low).count();

    println!("📊 Task Statistics");
    println!("   Total:   {total}");
    println!("   Done:    {done} ✅");
    println!("   Pending: {pending}");
    println!("   🔴 High:   {high}");
    println!("   🟡 Medium: {medium}");
    println!("   🟢 Low:    {low}");
    Ok(())
}
```

> **Использованные приёмы Rust**: `iter().map().max()`, `iter().filter().collect()`, `iter_mut().find()`, `retain()`, `iter().filter().count()`. Они заменяют генераторы списков Python, `next(x for x in ...)` и `Counter`.

***

## Шаг 5: сборка приложения (глава 8)

```rust
// src/main.rs
mod task;
mod storage;
mod command;
mod actions;

use command::Command;

fn main() {
    let args: Vec<String> = std::env::args().skip(1).collect();
    let command = match Command::parse(&args) {
        Ok(cmd) => cmd,
        Err(e) => {
            eprintln!("Error: {e}");
            std::process::exit(1);
        }
    };

    let result = match command {
        Command::Add { title, priority } => actions::add_task(title, priority),
        Command::List { show_done } => actions::list_tasks(show_done),
        Command::Done { id } => actions::complete_task(id),
        Command::Remove { id } => actions::remove_task(id),
        Command::Stats => actions::show_stats(),
        Command::Help => {
            print_help();
            Ok(())
        }
    };

    if let Err(e) = result {
        eprintln!("Error: {e}");
        std::process::exit(1);
    }
}

fn print_help() {
    println!("rustdo — a task manager for Pythonistas learning Rust\n");
    println!("USAGE:");
    println!("  rustdo add <title> [low|medium|high]   Add a task");
    println!("  rustdo list [--all]                    List pending tasks");
    println!("  rustdo done <id>                       Mark task complete");
    println!("  rustdo remove <id>                     Remove a task");
    println!("  rustdo stats                           Show statistics");
}
```

```mermaid
graph TD
    CLI["main.rs<br/>точка входа"] --> CMD["command.rs<br/>разбор аргументов"]
    CMD --> ACT["actions.rs<br/>бизнес-логика"]
    ACT --> STORE["storage.rs<br/>хранение в JSON"]
    ACT --> TASK["task.rs<br/>модель данных"]
    STORE --> TASK
    style CLI fill:#d4edda
    style CMD fill:#fff3cd
    style ACT fill:#fff3cd
    style STORE fill:#ffeeba
    style TASK fill:#ffeeba
```

***

## Шаг 6: зависимости в Cargo.toml

```toml
[package]
name = "rustdo"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
chrono = "0.4"
dirs = "5"
```

> **Аналог в Python**: это раздел `[project.dependencies]` в `pyproject.toml`. Команда `cargo add serde serde_json chrono dirs` заменяет `pip install`.

***

## Шаг 7: тесты (глава 14)

```rust
// src/task.rs: добавьте в конец файла
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parse_priority() {
        assert_eq!("high".parse::<Priority>().unwrap(), Priority::High);
        assert_eq!("H".parse::<Priority>().unwrap(), Priority::High);
        assert_eq!("med".parse::<Priority>().unwrap(), Priority::Medium);
        assert!("invalid".parse::<Priority>().is_err());
    }

    #[test]
    fn task_display() {
        let task = Task::new(1, "Write Rust".to_string(), Priority::High);
        let display = format!("{task}");
        assert!(display.contains("Write Rust"));
        assert!(display.contains("🔴"));
        assert!(display.contains("⬜")); // Ещё не выполнена
    }

    #[test]
    fn task_serialization_roundtrip() {
        let task = Task::new(1, "Test".to_string(), Priority::Low);
        let json = serde_json::to_string(&task).unwrap();
        let recovered: Task = serde_json::from_str(&json).unwrap();
        assert_eq!(recovered.title, "Test");
        assert_eq!(recovered.priority, Priority::Low);
    }
}
```

> **Аналог в Python**: тесты `pytest`. Запуск через `cargo test` вместо `pytest`. Автоматического поиска тестов не нужно: `#[test]` явно помечает функции.

***

## Дополнительные цели

Когда базовая версия заработает, попробуйте улучшения.

1. **Разбор аргументов через `clap`.** Замените написанный вручную разбор макросами derive из `clap`:
   ````rust
   #[derive(Parser)]
   enum Command {
       Add { title: String, #[arg(default_value = "medium")] priority: Priority },
       List { #[arg(long)] all: bool },
       Done { id: u32 },
       Remove { id: u32 },
       Stats,
   }
   ````

2. **Цветной вывод.** Примените крейт `colored` для цветов терминала, как `colorama` в Python.

3. **Сроки выполнения.** Добавьте поле `Option<NaiveDate>` и фильтр просроченных задач.

4. **Теги и категории.** Примените `Vec<String>` для тегов и фильтр через `.iter().any()`.

5. **Библиотека и двоичный файл.** Разделите код на `lib.rs` и `main.rs`, чтобы применять логику повторно. Это приём модулей из главы 8.

***

## Что вы отработали

| Глава | Понятие | Где встречается |
|---------|---------|-------------------|
| Глава 3 | Типы и переменные | Поля `Task`, `u32`, `String`, `bool` |
| Глава 5 | Коллекции | `Vec<Task>`, `retain()`, `push()` |
| Глава 6 | Перечисления и `match` | `Priority`, `Command`, сопоставление без пропусков |
| Глава 7 | Владение и заимствование | `&[Task]` и `Vec<Task>`, `&mut` для выполнения |
| Глава 8 | Модули | `mod task; mod storage; mod command; mod actions;` |
| Глава 9 | Обработка ошибок | `Result<T, E>`, оператор `?`, `.ok_or()` |
| Глава 10 | Трейты | `Display`, `FromStr`, `Serialize`, `Deserialize` |
| Глава 11 | From и Into | `FromStr` для `Priority`, `.into()` для ошибок |
| Глава 12 | Итераторы | `filter`, `map`, `find`, `count`, `collect` |
| Глава 14 | Тесты | `#[test]`, `#[cfg(test)]`, макросы утверждений |

> 🎓 **Поздравляем!** Если вы построили этот проект, вы применили все основные понятия Rust из книги. Теперь вы не разработчик на Python, изучающий Rust, а разработчик на Rust, который знает Python.

***
