## Трейты и утиная типизация

> **Что вы изучите:** трейты как явные контракты и утиную типизацию Python, `Protocol` (PEP 544) рядом с трейтом,
> ограничения обобщений через `where`, трейт-объекты (`dyn Trait`) и статическую диспетчеризацию, частые трейты стандартной библиотеки.
>
> **Сложность:** 🟡 средний уровень

Здесь система типов Rust особенно полезна разработчикам на Python. Утиная типизация Python
говорит: «если это ходит как утка и крякает как утка, это утка». Трейты Rust говорят:
«я точно назову, какие поведения утки мне нужны, ещё при компиляции».

### Утиная типизация Python
```python
# Python: утиная типизация. Подходит любой объект с нужными методами
def total_area(shapes):
    """Работает со всем, у чего есть метод area()."""
    return sum(shape.area() for shape in shapes)

class Circle:
    def __init__(self, radius): self.radius = radius
    def area(self): return 3.14159 * self.radius ** 2

class Rectangle:
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

# Работает во время выполнения, наследование не нужно
shapes = [Circle(5), Rectangle(3, 4)]
print(total_area(shapes))  # 90.54

# Но что, если у объекта нет .area()?
class Dog:
    def bark(self): return "Woof!"

total_area([Dog()])  # 💥 AttributeError: у Dog нет атрибута area
# Ошибка возникает ВО ВРЕМЯ РАБОТЫ, а не при определении
```

### Трейты Rust: явная утиная типизация
```rust
// Rust: трейт делает контракт «утки» явным
trait HasArea {
    fn area(&self) -> f64;      // У любого типа с этим трейтом есть .area()
}

struct Circle { radius: f64 }
struct Rectangle { width: f64, height: f64 }

impl HasArea for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }
}

impl HasArea for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
}

// Ограничение трейта явное: компилятор проверяет его при компиляции
fn total_area(shapes: &[&dyn HasArea]) -> f64 {
    shapes.iter().map(|s| s.area()).sum()
}

// Применение:
let shapes: Vec<&dyn HasArea> = vec![&Circle { radius: 5.0 }, &Rectangle { width: 3.0, height: 4.0 }];
println!("{}", total_area(&shapes));  // 90.54

// struct Dog;
// total_area(&[&Dog {}]);  // ❌ Ошибка компиляции: Dog не реализует HasArea
```

> **Главное**: утиная типизация Python откладывает ошибки до времени работы. Трейты Rust
> находят их при компиляции. Гибкость та же, ошибки обнаруживаются раньше.

***

## Протоколы PEP 544 и трейты

В Python 3.8 появился `Protocol` (PEP 544) для структурной типизации. Это ближайшее
к трейтам Rust понятие в Python.

### Protocol в Python
```python
# Python: Protocol, структурная типизация, близко к трейтам Rust
from typing import Protocol, runtime_checkable

@runtime_checkable
class Printable(Protocol):
    def to_string(self) -> str: ...

class User:
    def __init__(self, name: str):
        self.name = name
    def to_string(self) -> str:
        return f"User({self.name})"

class Product:
    def __init__(self, name: str, price: float):
        self.name = name
        self.price = price
    def to_string(self) -> str:
        return f"Product({self.name}, ${self.price:.2f})"

def print_all(items: list[Printable]) -> None:
    for item in items:
        print(item.to_string())

# Работает: у User и Product есть to_string()
print_all([User("Alice"), Product("Widget", 9.99)])

# НО: это проверяет mypy, среда выполнения Python проверку не делает.
# print_all([42])  # mypy предупредит, а Python запустит и упадёт
```

### Трейт Rust: то же, но с проверкой
```rust
// Rust: трейты проверяются при компиляции
trait Printable {
    fn to_string(&self) -> String;
}

struct User { name: String }
struct Product { name: String, price: f64 }

impl Printable for User {
    fn to_string(&self) -> String {
        format!("User({})", self.name)
    }
}

impl Printable for Product {
    fn to_string(&self) -> String {
        format!("Product({}, ${:.2})", self.name, self.price)
    }
}

fn print_all(items: &[&dyn Printable]) {
    for item in items {
        println!("{}", item.to_string());
    }
}

// print_all(&[&42i32]);  // ❌ Ошибка компиляции: i32 не реализует Printable
```

### Таблица сравнения

| Свойство | Protocol в Python | Трейт Rust |
|---------|-----------------|------------|
| Структурная типизация | ✅ Неявная | ❌ Нужен явный `impl` |
| Когда проверяется | Во время работы или mypy | При компиляции, всегда |
| Реализации по умолчанию | ❌ | ✅ |
| Можно добавить чужому типу | ❌ | ✅ В известных пределах |
| Несколько протоколов | ✅ | ✅ Несколько трейтов |
| Связанные типы | ❌ | ✅ |
| Ограничения обобщений | ✅ Через `TypeVar` | ✅ Через ограничения трейта |

***

## Ограничения обобщений

### Обобщения в Python
```python
# Python: TypeVar для обобщённых функций
from typing import TypeVar, Sequence

T = TypeVar('T')

def first(items: Sequence[T]) -> T | None:
    return items[0] if items else None

# TypeVar с ограничением
from typing import SupportsFloat
T = TypeVar('T', bound=SupportsFloat)

def average(items: Sequence[T]) -> float:
    return sum(float(x) for x in items) / len(items)
```

### Обобщения Rust с ограничениями трейтов
```rust
// Rust: обобщения с ограничениями трейтов
fn first<T>(items: &[T]) -> Option<&T> {
    items.first()
}

// С ограничениями: «T должен реализовывать эти трейты»
fn average<T>(items: &[T]) -> f64
where
    T: Into<f64> + Copy,   // T должен преобразовываться в f64 и копироваться
{
    let sum: f64 = items.iter().map(|&x| x.into()).sum();
    sum / items.len() as f64
}

// Несколько ограничений: T реализует Display, Debug и Clone
fn log_and_clone<T: std::fmt::Display + std::fmt::Debug + Clone>(item: &T) -> T {
    println!("Display: {}", item);
    println!("Debug: {:?}", item);
    item.clone()
}

// Краткая форма через impl Trait для простых случаев
fn print_it(item: &impl std::fmt::Display) {
    println!("{}", item);
}
```

### Краткая справка по обобщениям

| Python | Rust | Примечание |
|--------|------|-------|
| `TypeVar('T')` | `<T>` | Обобщение без ограничений |
| `TypeVar('T', bound=X)` | `<T: X>` | Обобщение с ограничением |
| `Union[int, str]` | `enum` или трейт-объект | Объединений типов в Rust нет |
| `Sequence[T]` | `&[T]`, срез | Заимствованная последовательность |
| `Callable[[A], R]` | `Fn(A) -> R` | Трейт функции |
| `Optional[T]` | `Option<T>` | Встроено в язык |

***

## Частые трейты стандартной библиотеки

Это аналоги «магических методов» Python: они задают поведение типов в обычных ситуациях.

### Display и Debug: вывод
```rust
use std::fmt;

// Debug: аналог __repr__, выводится автоматически
#[derive(Debug)]
struct Point { x: f64, y: f64 }
// Теперь можно: println!("{:?}", point);

// Display: аналог __str__, реализуют вручную
impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}
// Теперь можно: println!("{}", point);
```

### Трейты сравнения
```rust
// PartialEq: аналог __eq__
// Eq: полное равенство. f64 реализует PartialEq, но не Eq, потому что NaN != NaN
// PartialOrd: аналог __lt__, __le__ и других
// Ord: полный порядок

#[derive(Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Clone)]
struct Student {
    name: String,
    grade: i32,
}

// Теперь студентов можно сравнивать, сортировать, применять как ключи HashMap и клонировать
let mut students = vec![
    Student { name: "Charlie".into(), grade: 85 },
    Student { name: "Alice".into(), grade: 92 },
];
students.sort();  // Применяет Ord: порядок по полям структуры, сначала name
```

### Трейт Iterator
```rust
// Реализация Iterator: аналог __iter__ и __next__ в Python
struct Countdown { value: i32 }

impl Iterator for Countdown {
    type Item = i32;       // Что выдаёт итератор

    fn next(&mut self) -> Option<Self::Item> {
        if self.value > 0 {
            self.value -= 1;
            Some(self.value + 1)
        } else {
            None             // Итерация закончена
        }
    }
}

// Применение:
for n in (Countdown { value: 5 }) {
    println!("{n}");  // 5, 4, 3, 2, 1
}
```

### Частые трейты кратко

| Трейт Rust | Аналог в Python | Назначение |
|-----------|-------------------|---------|
| `Display` | `__str__` | Строка для человека |
| `Debug` | `__repr__` | Строка для отладки, выводится автоматически |
| `Clone` | `copy.deepcopy` | Глубокая копия |
| `Copy` | Автокопирование int и float | Неявная копия простых типов |
| `PartialEq`, `Eq` | `__eq__` | Сравнение на равенство |
| `PartialOrd`, `Ord` | `__lt__` и другие | Упорядочение |
| `Hash` | `__hash__` | Хеширование для ключей словаря |
| `Default` | `__init__` по умолчанию | Значения по умолчанию |
| `From`, `Into` | Перегрузки `__init__` | Преобразования типов |
| `Iterator` | `__iter__`, `__next__` | Итерация |
| `Drop` | `__del__`, `__exit__` | Очистка |
| `Add`, `Sub`, `Mul` | `__add__`, `__sub__`, `__mul__` | Перегрузка операторов |
| `Index` | `__getitem__` | Доступ по `[]` |
| `Deref` | Аналога нет | Разыменование умного указателя |
| `Send`, `Sync` | Аналога нет | Признаки потокобезопасности |

```mermaid
flowchart TB
    subgraph Static ["Статическая диспетчеризация (impl Trait)"]
        G["fn notify(item: &impl Summary)"] --> M1["Скомпилировано: notify_Article()"]
        G --> M2["Скомпилировано: notify_Tweet()"]
        M1 --> O1["Встроено, без затрат"]
        M2 --> O2["Встроено, без затрат"]
    end
    subgraph Dynamic ["Динамическая диспетчеризация (dyn Trait)"]
        D["fn notify(item: &dyn Summary)"] --> VT["поиск в таблице методов"]
        VT --> I1["Article::summarize()"]
        VT --> I2["Tweet::summarize()"]
    end
    Static ~~~ Dynamic
    style Static fill:#d4edda
    style Dynamic fill:#fff3cd
```

> **Аналог в Python**: Python *всегда* применяет динамическую диспетчеризацию через `getattr` во время работы. Rust по умолчанию использует статическую диспетчеризацию: мономорфизацию, при которой компилятор порождает отдельный код для каждого конкретного типа. `dyn Trait` нужен только для полиморфизма во время работы.
>
> 📌 **См. также**: [глава 11 — трейты From и Into](ch11-from-and-into-traits.md) подробно разбирает трейты преобразования.

### Связанные типы

Трейты Rust могут объявлять *связанные типы*: заполнители, которые задаёт каждая реализация. В Python аналога нет:

```rust
// Iterator объявляет связанный тип Item
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

struct Countdown { remaining: u32 }

impl Iterator for Countdown {
    type Item = u32;  // Этот итератор выдаёт значения u32
    fn next(&mut self) -> Option<u32> {
        if self.remaining > 0 {
            self.remaining -= 1;
            Some(self.remaining)
        } else {
            None
        }
    }
}
```

В Python методы `__iter__` и `__next__` возвращают `Any`. Объявить «этот итератор выдаёт `int`» и потребовать проверки нельзя: подсказка `Iterator[int]` только рекомендация.

### Перегрузка операторов: `__add__` и `impl Add`

В Python применяют магические методы (`__add__`, `__mul__`). В Rust реализуют трейты: идея та же, но типы проверяются при компиляции:

```python
# Python
class Vec2:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __add__(self, other):
        return Vec2(self.x + other.x, self.y + other.y)  # Тип other не проверяется
```

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct Vec2 { x: f64, y: f64 }

impl Add for Vec2 {
    type Output = Vec2;  // Связанный тип: что возвращает +
    fn add(self, rhs: Vec2) -> Vec2 {
        Vec2 { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

let a = Vec2 { x: 1.0, y: 2.0 };
let b = Vec2 { x: 3.0, y: 4.0 };
let c = a + b;  // Безопасно по типам: разрешено только Vec2 + Vec2
```

Главное различие: `__add__` в Python принимает любой `other` во время работы, и типы проверяют вручную или получают `TypeError`. Трейт `Add` в Rust проверяет типы операндов при компиляции: `Vec2 + i32` даёт ошибку, пока не написать явно `impl Add<i32> for Vec2`.

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: обобщённый трейт Summary</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** объявите трейт `Summary` с методом `fn summarize(&self) -> String`. Реализуйте его для двух структур: `Article { title: String, body: String }` и `Tweet { username: String, content: String }`. Затем напишите функцию `fn notify(item: &impl Summary)`, которая печатает сводку.

<details>
<summary>🔑 Решение</summary>

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct Article { title: String, body: String }
struct Tweet { username: String, content: String }

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{} — {}...", self.title, &self.body[..20.min(self.body.len())])
    }
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("@{}: {}", self.username, self.content)
    }
}

fn notify(item: &impl Summary) {
    println!("📢 {}", item.summarize());
}

fn main() {
    let article = Article {
        title: "Rust is great".into(),
        body: "Here is why Rust beats Python for systems...".into(),
    };
    let tweet = Tweet {
        username: "rustacean".into(),
        content: "Just shipped my first crate!".into(),
    };
    notify(&article);
    notify(&tweet);
}
```

**Главное**: `&impl Summary` заменяет `Protocol` Python с методом `summarize`. Но Rust проверяет это при компиляции: тип без `Summary` даёт ошибку компиляции, а не `AttributeError` во время работы.

</details>
</details>

***
