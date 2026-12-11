## Установка и настройка

> **Что вы изучите:** как установить Rust и набор инструментов, систему сборки Cargo и её отличие от pip и Poetry,
> настройку среды разработки, первую программу `Hello, world!` и основные ключевые слова Rust в сравнении с Python.
>
> **Сложность:** 🟢 начальный уровень

### Установка Rust
```bash
# Установка Rust через rustup: Linux, macOS, WSL
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Проверка установки
rustc --version     # Компилятор Rust
cargo --version     # Сборка и управление пакетами: pip и setuptools вместе

# Обновление Rust
rustup update
```

### Инструменты Rust и Python

| Назначение | Python | Rust |
|---------|--------|------|
| Среда выполнения языка | `python`, интерпретатор | `rustc`, компилятор; вызывают редко |
| Управление пакетами | `pip`, `poetry`, `uv` | `cargo`, встроен |
| Конфигурация проекта | `pyproject.toml` | `Cargo.toml` |
| Файл блокировки | `poetry.lock`, `requirements.txt` | `Cargo.lock` |
| Виртуальная среда | `venv`, `conda` | Не нужна: зависимости у каждого проекта свои |
| Форматирование | `black`, `ruff format` | `rustfmt`, встроен: `cargo fmt` |
| Проверка кода | `ruff`, `flake8`, `pylint` | `clippy`, встроен: `cargo clippy` |
| Проверка типов | `mypy`, `pyright` | Встроена в компилятор, работает всегда |
| Запуск тестов | `pytest` | `cargo test`, встроен |
| Документация | `sphinx`, `mkdocs` | `cargo doc`, встроен |
| REPL | `python`, `ipython` | Нет: применяйте `cargo test` или Rust Playground |

### Настройка среды разработки

**VS Code**, рекомендуемый вариант:
```text
Расширения:
- rust-analyzer        ← Обязательно: подсказки, типы, автодополнение
- Even Better TOML     ← Подсветка синтаксиса Cargo.toml
- CodeLLDB             ← Поддержка отладчика

# Соответствия инструментам Python:
# rust-analyzer ≈ Pylance, но с полным покрытием типов всегда
# cargo clippy  ≈ ruff, но проверяет корректность, а не только стиль
```

***

## Первая программа на Rust

### Hello World на Python
```python
# hello.py: запускается сразу
print("Hello, World!")

# Запуск:
# python hello.py
```

### Hello World на Rust
```rust
// src/main.rs: сначала нужно скомпилировать
fn main() {
    println!("Hello, World!");   // println! — макрос, обратите внимание на !
}

// Сборка и запуск:
// cargo run
```

### Главные различия для разработчиков на Python

```text
Python:                              Rust:
─────────                            ─────
- main() не нужен                    - fn main() — точка входа
- Блоки по отступам                  - Блоки в фигурных скобках {}
- print() — функция                  - println!() — макрос, ! обязателен
- Точек с запятой нет                - Точка с запятой завершает оператор
- Объявлений типов нет               - Типы выводятся, но всегда известны
- Интерпретация, запуск сразу        - Компиляция: cargo build, затем запуск
- Ошибки во время работы             - Большинство ошибок при компиляции
```

### Создание первого проекта
```bash
# Python                              # Rust
mkdir myproject                        cargo new myproject
cd myproject                           cd myproject
python -m venv .venv                   # Виртуальная среда не нужна
source .venv/bin/activate              # Активация не нужна
# Файлы создаются вручную             # src/main.rs уже создан

# Структура проекта Python:            Структура проекта Rust:
# myproject/                           myproject/
# ├── pyproject.toml                   ├── Cargo.toml        (аналог pyproject.toml)
# ├── src/                             ├── src/
# │   └── myproject/                   │   └── main.rs       (точка входа)
# │       ├── __init__.py              └── (__init__.py не нужен)
# │       └── main.py
# └── tests/
#     └── test_main.py
```

```mermaid
graph LR
    subgraph Python ["Проект Python"]
        PP["pyproject.toml"] --- PS["src/"]
        PS --- PM["myproject/"]
        PM --- PI["__init__.py"]
        PM --- PMN["main.py"]
        PP --- PT["tests/"]
    end
    subgraph Rust ["Проект Rust"]
        RC["Cargo.toml"] --- RS["src/"]
        RS --- RM["main.rs"]
        RC --- RTG["target/, создаётся автоматически"]
    end
    Python ~~~ Rust
    style Python fill:#ffeeba
    style Rust fill:#d4edda
```

> **Главное различие**: проекты Rust проще. Нет `__init__.py`, нет виртуальных сред, нет путаницы между `setup.py`, `setup.cfg` и `pyproject.toml`. Только `Cargo.toml` и `src/`.

***

## Cargo и pip, Poetry

### Конфигурация проекта

```toml
# Python: pyproject.toml
[project]
name = "myproject"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.28",
    "pydantic>=2.0",
]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]
```

```toml
# Rust: Cargo.toml
[package]
name = "myproject"
version = "0.1.0"
edition = "2021"          # Редакция Rust, аналог версии Python

[dependencies]
reqwest = "0.12"          # Клиент HTTP, аналог requests
serde = { version = "1.0", features = ["derive"] }  # Сериализация, аналог pydantic

[dev-dependencies]
# Зависимости тестов: компилируются только для cargo test.
# Отдельная конфигурация тестов не нужна: cargo test встроен.
```

### Частые команды Cargo
```bash
# Аналог в Python                  # Rust
pip install requests               cargo add reqwest
pip install -r requirements.txt    cargo build           # сам ставит зависимости
pip install -e .                   cargo build            # всегда «редактируемая» сборка
python -m pytest                   cargo test
python -m mypy .                   # Встроено в компилятор, работает всегда
ruff check .                       cargo clippy
ruff format .                      cargo fmt
python main.py                     cargo run
python -c "..."                    # Аналога нет: cargo run или тесты

# Только в Rust:
cargo new myproject                # Создать проект
cargo build --release              # Оптимизированная сборка, в 10–100 раз быстрее
cargo doc --open                   # Документация API в браузере
cargo update                       # Обновить зависимости, как pip install --upgrade
```

***


## Основные ключевые слова Rust для разработчиков на Python

### Переменные и изменяемость

```rust
// let: объявление переменной. Как присваивание в Python, но неизменяемой
let name = "Alice";          // Python: name = "Alice", но изменяемая
// name = "Bob";             // ❌ Ошибка компиляции: по умолчанию неизменяемая

// mut: включаем изменяемость
let mut count = 0;           // Python: count = 0, в Python изменяема всегда
count += 1;                  // ✅ Разрешено благодаря mut

// const: константа времени компиляции. В Python есть только соглашение об именах
const MAX_SIZE: usize = 1024;   // Python: MAX_SIZE = 1024, только соглашение

// static: глобальная переменная. Применяйте редко; в Python глобальные переменные модуля
static VERSION: &str = "1.0";
```

### Владение и заимствование

```rust
// Аналогов в Python нет: это понятия только Rust

// &: заимствование, ссылка только для чтения
fn print_name(name: &str) { }    // Python: def print_name(name: str), но в Python всегда ссылка

// &mut: изменяемое заимствование
fn append(list: &mut Vec<i32>) { }  // Python: def append(lst: list), в Python всегда изменяемо

// move: передача владения. В Rust происходит неявно, в Python никогда
let s1 = String::from("hello");
let s2 = s1;    // s1 ПЕРЕМЕЩЁН в s2, s1 больше недействителен
// println!("{}", s1);  // ❌ Ошибка компиляции: значение перемещено
```

### Определение типов

```rust
// struct: как dataclass или NamedTuple в Python
struct Point {               // @dataclass
    x: f64,                  // class Point:
    y: f64,                  //     x: float
}                            //     y: float

// enum: как enum в Python, но намного мощнее: варианты хранят данные
enum Shape {                 // Прямого аналога в Python нет
    Circle(f64),             // Каждый вариант хранит свои данные
    Rectangle(f64, f64),
}

// impl: методы типа, как методы класса
impl Point {                 // class Point:
    fn distance(&self) -> f64 {  //     def distance(self) -> float:
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

// trait: как ABC или Protocol (PEP 544) в Python
trait Drawable {             // class Drawable(Protocol):
    fn draw(&self);          //     def draw(self) -> None: ...
}

// type: псевдоним типа, как TypeAlias в Python
type UserId = i64;           // UserId = int  или  TypeAlias
```

### Управление ходом выполнения

```rust
// match: сопоставление с образцом без пропусков, как match в Python 3.10+, но с проверкой
match value {
    1 => println!("one"),
    2 | 3 => println!("two or three"),
    _ => println!("other"),          // _ — образец по умолчанию, как case _: в Python
}

// if let: деструктуризация с условием. Похоже на if (m := regex.match(s)): в Python
if let Some(x) = optional_value {
    println!("{}", x);
}

// loop: бесконечный цикл, как while True:
loop {
    break;  // Для выхода нужен break
}

// for: итерация, как в Python, но чаще нужен .iter()
for item in collection.iter() {      // for item in collection:
    println!("{}", item);
}

// while let: цикл с деструктуризацией
while let Some(item) = stack.pop() {
    process(item);
}
```

### Видимость

```rust
// pub: открытый элемент. В Python настоящей закрытости нет, есть соглашение _
pub fn greet() { }           // def greet(): всё «открыто» в Python

// pub(crate): виден только внутри крейта
pub(crate) fn internal() { } // def _internal(): соглашение об одном подчёркивании

// без ключевого слова: закрыт для модуля
fn private_helper() { }      // def __private(): искажение имён с двумя подчёркиваниями

// В Python «закрытость» — договорённость.
// В Rust закрытость проверяет компилятор.
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: первая программа на Rust</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** создайте проект Rust и напишите программу, которая:
1. Объявляет переменную `name` с вашим именем типа `&str`
2. Объявляет изменяемую переменную `count` со значением 0
3. В цикле `for` от 1 до 5 включительно увеличивает `count` и печатает `"Hello, {name}! (count: {count})"`
4. После цикла печатает, чётное ли число `count`, через выражение `match`

<details>
<summary>🔑 Решение</summary>

```bash
cargo new hello_rust && cd hello_rust
```

```rust
// src/main.rs
fn main() {
    let name = "Pythonista";
    let mut count = 0u32;

    for _ in 1..=5 {
        count += 1;
        println!("Hello, {name}! (count: {count})");
    }

    let parity = match count % 2 {
        0 => "even",
        _ => "odd",
    };
    println!("Final count {count} is {parity}");
}
```

**Главное**:
- `let` по умолчанию неизменяема: для изменения `count` нужен `mut`
- `1..=5` — диапазон с включением правой границы, аналог `range(1, 6)` в Python
- `match` — выражение, оно возвращает значение
- Нет `self`, нет `if __name__ == "__main__"`: только `fn main()`

</details>
</details>

***
