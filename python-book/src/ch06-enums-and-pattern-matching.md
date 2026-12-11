## Алгебраические типы данных и объединения типов

> **Что вы изучите:** перечисления Rust с данными и объединения типов `Union` в Python, сопоставление без пропусков и `match`/`case`,
> `Option<T>` как замена `None` с проверкой при компиляции и образцы с условиями.
>
> **Сложность:** 🟡 средний уровень

В Python 3.10 появились оператор `match` и объединения типов. Перечисления Rust идут дальше:
каждый вариант хранит свои данные, а компилятор требует обработать все случаи.

### Объединения типов и match в Python
```python
# Python 3.10+: структурное сопоставление с образцом
from typing import Union
from dataclasses import dataclass

@dataclass
class Circle:
    radius: float

@dataclass
class Rectangle:
    width: float
    height: float

@dataclass
class Triangle:
    base: float
    height: float

Shape = Union[Circle, Rectangle, Triangle]  # Псевдоним типа

def area(shape: Shape) -> float:
    match shape:
        case Circle(radius=r):
            return 3.14159 * r * r
        case Rectangle(width=w, height=h):
            return w * h
        case Triangle(base=b, height=h):
            return 0.5 * b * h
        # Если случай пропущен, компилятор не предупредит!
        # Добавили новую фигуру? Ищите по коду и надейтесь найти все match.
```

### Перечисления Rust: варианты с данными
```rust
// Rust: варианты перечисления хранят данные.
// Компилятор требует обработать все варианты.
enum Shape {
    Circle(f64),                // Circle хранит радиус
    Rectangle(f64, f64),        // Rectangle хранит ширину и высоту
    Triangle { base: f64, height: f64 }, // Именованные поля тоже допустимы
}

fn area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle(r) => std::f64::consts::PI * r * r,
        Shape::Rectangle(w, h) => w * h,
        Shape::Triangle { base, height } => 0.5 * base * height,
        // ❌ Если добавить Shape::Pentagon и забыть обработать его здесь,
        //    компилятор не соберёт программу. Искать по коду не нужно.
    }
}
```

> **Главное**: `match` в Rust **без пропусков**: компилятор проверяет, что обработаны все варианты.
> Добавьте вариант к перечислению, и компилятор укажет все блоки `match`, которые нужно изменить.
> `match` в Python такой гарантии не даёт.

### Перечисления заменяют несколько приёмов Python

```python
# Python: несколько приёмов, которые заменяет перечисление Rust

# 1. Строковые константы
STATUS_PENDING = "pending"
STATUS_ACTIVE = "active"
STATUS_CLOSED = "closed"

# 2. enum из Python, без данных
from enum import Enum
class Status(Enum):
    PENDING = "pending"
    ACTIVE = "active"
    CLOSED = "closed"

# 3. Объединения с тегом: класс и поле kind
class Message:
    def __init__(self, kind, **data):
        self.kind = kind
        self.data = data
# Message(kind="text", content="hello")
# Message(kind="image", url="...", width=100)
```

```rust
// Rust: одно перечисление делает всё это и больше

// 1. Простое перечисление, как enum в Python
enum Status {
    Pending,
    Active,
    Closed,
}

// 2. Перечисление с данными: объединение с тегом, безопасное по типам
enum Message {
    Text(String),
    Image { url: String, width: u32, height: u32 },
    Quit,                    // Без данных
    Move { x: i32, y: i32 },
}
```

```mermaid
flowchart TD
    E["enum Message"] --> T["Text(String)<br/>🏷️ тег 0 и данные String"]
    E --> I["Image { url, width, height }<br/>🏷️ тег 1 и 3 поля"]
    E --> Q["Quit<br/>🏷️ тег 2 без данных"]
    E --> M["Move { x, y }<br/>🏷️ тег 3 и 2 поля"]
    style E fill:#d4edda,stroke:#28a745
    style T fill:#fff3cd
    style I fill:#fff3cd
    style Q fill:#fff3cd
    style M fill:#fff3cd
```

> **О памяти**: перечисления Rust — объединения с тегом. Компилятор хранит тег варианта и место под самый большой вариант. Аналог в Python, `Union[str, dict, None]`, компактного представления не имеет.
>
> 📌 **См. также**: [глава 9 — обработка ошибок](ch09-error-handling.md) широко применяет перечисления: `Result<T, E>` и `Option<T>` — это перечисления с `match`.

```rust
fn process(msg: &Message) {
    match msg {
        Message::Text(content) => println!("Text: {content}"),
        Message::Image { url, width, height } => {
            println!("Image: {url} ({width}x{height})")
        }
        Message::Quit => println!("Quitting"),
        Message::Move { x, y } => println!("Moving to ({x}, {y})"),
    }
}
```

***

## Сопоставление без пропусков

### match в Python: пропуски допустимы
```python
# Python: вариант по умолчанию необязателен, компилятор не помогает
def describe(value):
    match value:
        case 0:
            return "zero"
        case 1:
            return "one"
        # Пропустили вариант по умолчанию: Python молча вернёт None.
        # Ни предупреждения, ни ошибки.

describe(42)  # Возвращает None: скрытая ошибка
```

### match в Rust: проверяет компилятор
```rust
// Rust: ОБЯЗАТЕЛЬНО обработать все возможные случаи
fn describe(value: i32) -> &'static str {
    match value {
        0 => "zero",
        1 => "one",
        // ❌ Ошибка компиляции: образцы не покрывают весь тип:
        //    не покрыты i32::MIN..=-1_i32 и 2_i32..=i32::MAX
        _ => "other",   // _ — общий случай. Для открытых типов он нужен.
    }
}

// Для перечислений общий случай НЕ нужен: компилятор знает все варианты
enum Color { Red, Green, Blue }

fn color_hex(c: Color) -> &'static str {
    match c {
        Color::Red => "#ff0000",
        Color::Green => "#00ff00",
        Color::Blue => "#0000ff",
        // _ не нужен: все варианты покрыты.
        // Добавим Color::Yellow позже: ошибка компиляции будет ЗДЕСЬ.
    }
}
```

### Возможности сопоставления
```rust
// Несколько значений, как case 1 | 2 | 3: в Python
match value {
    1 | 2 | 3 => println!("small"),
    4..=9 => println!("medium"),    // Образцы-диапазоны
    _ => println!("large"),
}

// Условия в образцах, как case x if x > 0: в Python
match temperature {
    t if t > 100 => println!("boiling"),
    t if t < 0 => println!("freezing"),
    t => println!("normal: {t}°"),
}

// Вложенная деструктуризация
let point = (3, (4, 5));
match point {
    (0, _) => println!("on y-axis"),
    (_, (0, _)) => println!("y=0"),
    (x, (y, z)) => println!("x={x}, y={y}, z={z}"),
}
```

***

## Option вместо None

`Option<T>` — важнейшее перечисление Rust для разработчиков на Python. Оно заменяет
`None` безопасным по типам вариантом.

### None в Python

```python
# Python: None — значение, которое может появиться где угодно
def find_user(user_id: int) -> dict | None:
    users = {1: {"name": "Alice"}}
    return users.get(user_id)

user = find_user(999)
# user равен None, но проверить его ничто не заставляет
print(user["name"])  # 💥 TypeError во время работы
```

### Option в Rust

```rust
// Rust: Option<T> заставляет обработать случай None
fn find_user(user_id: i64) -> Option<User> {
    let users = HashMap::from([(1, User { name: "Alice".into() })]);
    users.get(&user_id).cloned()
}

let user = find_user(999);
// user имеет тип Option<User>: применить без обработки None НЕЛЬЗЯ

// Способ 1: match
match find_user(999) {
    Some(user) => println!("Found: {}", user.name),
    None => println!("Not found"),
}

// Способ 2: if let, как if (x := expr) is not None в Python
if let Some(user) = find_user(1) {
    println!("Found: {}", user.name);
}

// Способ 3: unwrap_or
let name = find_user(999)
    .map(|u| u.name)
    .unwrap_or_else(|| "Unknown".to_string());

// Способ 4: оператор ? в функциях, возвращающих Option
fn get_user_name(id: i64) -> Option<String> {
    let user = find_user(id)?;     // Возврат None сразу, если не найден
    Some(user.name)
}
```

### Методы Option и аналоги в Python

| Приём | Python | Rust |
|---------|--------|------|
| Проверка наличия | `if x is not None:` | `if let Some(x) = opt {` |
| Значение по умолчанию | `x or default` | `opt.unwrap_or(default)` |
| Вычисляемое значение по умолчанию | `x or compute()` | `opt.unwrap_or_else(\|\| compute())` |
| Преобразование при наличии | `f(x) if x else None` | `opt.map(f)` |
| Цепочка обращений | `x and x.attr and x.attr.method()` | `opt.and_then(\|x\| x.method())` |
| Падение при None | Предотвратить нельзя | `opt.unwrap()` с паникой или `opt.expect("msg")` |
| Значение или исключение | `x if x else raise` | `opt.ok_or(Error)?` |

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: площадь фигур</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** объявите перечисление `Shape` с вариантами `Circle(f64)` (радиус), `Rectangle(f64, f64)` (ширина и высота) и `Triangle(f64, f64)` (основание и высота). Реализуйте метод `fn area(&self) -> f64` через `match`. Создайте по одной фигуре каждого вида и напечатайте площадь.

<details>
<summary>🔑 Решение</summary>

```rust
use std::f64::consts::PI;

enum Shape {
    Circle(f64),
    Rectangle(f64, f64),
    Triangle(f64, f64),
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => PI * r * r,
            Shape::Rectangle(w, h) => w * h,
            Shape::Triangle(b, h) => 0.5 * b * h,
        }
    }
}

fn main() {
    let shapes = [
        Shape::Circle(5.0),
        Shape::Rectangle(4.0, 6.0),
        Shape::Triangle(3.0, 8.0),
    ];
    for shape in &shapes {
        println!("Area: {:.2}", shape.area());
    }
}
```

**Главное**: перечисления Rust заменяют `Union[Circle, Rectangle, Triangle]` и проверки `isinstance()` в Python. Компилятор требует обработать каждый вариант: новая фигура без правки `area()` даёт ошибку компиляции.

</details>
</details>

***
