## Замыкания Rust и лямбды Python

> **Что вы изучите:** многострочные замыкания вместо лямбд из одного выражения, семантику захвата `Fn`, `FnMut` и `FnOnce`,
> цепочки итераторов и генераторы списков, `map`, `filter`, `fold` и основы `macro_rules!`.
>
> **Сложность:** 🟡 средний уровень

### Замыкания и лямбды в Python
```python
# Python: лямбды — анонимные функции из одного выражения
double = lambda x: x * 2
result = double(5)  # 10

# Полные замыкания захватывают переменные из внешней области:
def make_adder(n):
    def adder(x):
        return x + n    # Захватывает n из внешней области
    return adder

add_5 = make_adder(5)
print(add_5(10))  # 15

# Функции высшего порядка:
numbers = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
```

### Замыкания Rust
```rust
// Rust: замыкания записывают как |аргументы| тело
let double = |x: i32| x * 2;
let result = double(5);  // 10

// Замыкания захватывают переменные из внешней области:
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n    // move передаёт владение n в замыкание
}

let add_5 = make_adder(5);
println!("{}", add_5(10));  // 15

// Функции высшего порядка с итераторами:
let numbers = vec![1, 2, 3, 4, 5];
let doubled: Vec<i32> = numbers.iter().map(|x| x * 2).collect();
let evens: Vec<i32> = numbers.iter().filter(|&&x| x % 2 == 0).copied().collect();
```

### Сравнение синтаксиса замыканий
```text
Python:                              Rust:
─────────                            ─────
lambda x: x * 2                      |x| x * 2
lambda x, y: x + y                   |x, y| x + y
lambda: 42                           || 42

# Многострочный вариант
def f(x):                            |x| {
    y = x * 2                            let y = x * 2;
    return y + 1                         y + 1
                                      }
```

### Захват в замыканиях: отличие Rust
```python
# Python: замыкания захватывают по ссылке, с поздним связыванием
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])  # [2, 2, 2]: все захватили одну и ту же i

# Обход через аргумент по умолчанию:
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]
```

```rust
// Rust: замыкания захватывают значения правильно, без позднего связывания
let funcs: Vec<Box<dyn Fn() -> i32>> = (0..3)
    .map(|i| Box::new(move || i) as Box<dyn Fn() -> i32>)
    .collect();

let results: Vec<i32> = funcs.iter().map(|f| f()).collect();
println!("{:?}", results);  // [0, 1, 2]: верно

// move захватывает КОПИЮ i для каждого замыкания:
// неожиданностей с поздним связыванием нет.
```

### Три трейта замыканий
```rust
// Замыкания Rust реализуют один или несколько трейтов:

// Fn: можно вызывать многократно, захваты не меняются, самый частый случай
fn apply(f: impl Fn(i32) -> i32, x: i32) -> i32 { f(x) }

// FnMut: можно вызывать многократно, захваты МОГУТ меняться
fn apply_mut(mut f: impl FnMut(i32) -> i32, x: i32) -> i32 { f(x) }

// FnOnce: можно вызвать ТОЛЬКО ОДИН раз, захваты расходуются
fn apply_once(f: impl FnOnce() -> String) -> String { f() }

// В Python аналога нет: замыкания ведут себя как Fn.
// В Rust компилятор сам определяет нужный трейт.
```

***

## Итераторы и генераторы

### Генераторы Python
```python
# Python: генераторы через yield
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# Ленивые: значения вычисляются по требованию
fib = fibonacci()
first_10 = [next(fib) for _ in range(10)]

# Генераторные выражения: ленивые аналоги генераторов списков
squares = (x ** 2 for x in range(1000000))  # Память не выделяется
first_5 = [next(squares) for _ in range(5)]
```

### Итераторы Rust
```rust
// Rust: трейт Iterator, понятие похоже, синтаксис другой
struct Fibonacci {
    a: u64,
    b: u64,
}

impl Fibonacci {
    fn new() -> Self {
        Fibonacci { a: 0, b: 1 }
    }
}

impl Iterator for Fibonacci {
    type Item = u64;

    fn next(&mut self) -> Option<Self::Item> {
        let current = self.a;
        self.a = self.b;
        self.b = current + self.b;
        Some(current)
    }
}

// Ленивые: значения вычисляются по требованию, как генераторы Python
let first_10: Vec<u64> = Fibonacci::new().take(10).collect();

// Цепочки итераторов: аналоги генераторных выражений
let squares: Vec<u64> = (0..1_000_000u64).map(|x| x * x).take(5).collect();
```

***

## Генераторы списков и цепочки итераторов

Раздел сопоставляет синтаксис генераторов списков Python и цепочек итераторов Rust.

### Генератор списка и map, filter, collect
```python
# Генераторы списков Python:
squares = [x ** 2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]
names = [user.name for user in users if user.active]
pairs = [(x, y) for x in range(3) for y in range(3)]
flat = [item for sublist in nested for item in sublist]
```

```mermaid
flowchart LR
    A["Источник<br/>[1,2,3,4,5]"] -->|".iter()"| B["Итератор"]
    B -->|".filter(x: x%2==0)"| C["[2, 4]"]
    C -->|".map(x: x*x)"| D["[4, 16]"]
    D -->|".collect()"| E["Vec&lt;i32&gt;<br/>[4, 16]"]
    style A fill:#ffeeba
    style E fill:#d4edda
```

> **Главное**: итераторы Rust ленивы: ничего не выполняется до `.collect()`. Генераторы Python работают похоже, но генераторы списков вычисляются сразу.

```rust
// Цепочки итераторов Rust:
let squares: Vec<i32> = (0..10).map(|x| x * x).collect();
let evens: Vec<i32> = (0..20).filter(|x| x % 2 == 0).collect();
let names: Vec<&str> = users.iter()
    .filter(|u| u.active)
    .map(|u| u.name.as_str())
    .collect();
let pairs: Vec<(i32, i32)> = (0..3)
    .flat_map(|x| (0..3).map(move |y| (x, y)))
    .collect();
let flat: Vec<i32> = nested.iter()
    .flat_map(|sublist| sublist.iter().copied())
    .collect();
```

### Генератор словаря и сбор в HashMap
```python
# Python
word_lengths = {word: len(word) for word in words}
inverted = {v: k for k, v in mapping.items()}
```

```rust
// Rust
let word_lengths: HashMap<&str, usize> = words.iter()
    .map(|w| (*w, w.len()))
    .collect();
let inverted: HashMap<&V, &K> = mapping.iter()
    .map(|(k, v)| (v, k))
    .collect();
```

### Генератор множества и сбор в HashSet
```python
# Python
unique_lengths = {len(word) for word in words}
```

```rust
// Rust
let unique_lengths: HashSet<usize> = words.iter()
    .map(|w| w.len())
    .collect();
```

### Частые методы итераторов

| Python | Rust | Примечание |
|--------|------|-------|
| `map(f, iter)` | `.map(f)` | Преобразовать каждый элемент |
| `filter(f, iter)` | `.filter(f)` | Оставить подходящие элементы |
| `sum(iter)` | `.sum()` | Сумма элементов |
| `min(iter)`, `max(iter)` | `.min()`, `.max()` | Возвращают `Option` |
| `any(f(x) for x in iter)` | `.any(f)` | Истина, если подходит хотя бы один |
| `all(f(x) for x in iter)` | `.all(f)` | Истина, если подходят все |
| `enumerate(iter)` | `.enumerate()` | Индекс и значение |
| `zip(a, b)` | `a.zip(b)` | Объединить элементы парами |
| `len(list)` | `.count()`, расходует итератор, или `.len()` | Число элементов |
| `list(reversed(x))` | `.rev()` | Обратная итерация |
| `itertools.chain(a, b)` | `a.chain(b)` | Соединить итераторы |
| `next(iter)` | `.next()` | Следующий элемент |
| `next(iter, default)` | `.next().unwrap_or(default)` | С значением по умолчанию |
| `list(iter)` | `.collect::<Vec<_>>()` | Собрать в коллекцию |
| `sorted(iter)` | Собрать, затем `.sort()` | Ленивого sorted нет |
| `functools.reduce(f, iter)` | `.fold(init, f)` или `.reduce(f)` | Накопление |

### Главные различия
```text
Итераторы Python:                     Итераторы Rust:
─────────────────                     ──────────────
- Ленивые по умолчанию, генераторы   - Ленивые по умолчанию, все цепочки
- yield создаёт генератор             - impl Iterator { fn next() }
- Конец через StopIteration           - Конец через None
- Расходуются один раз                - Расходуются один раз
- Без проверки типов                  - Полная проверка типов
- Чуть медленнее, интерпретация       - Без затрат, компилируются
```

***


<!-- ch12a: макросы -->
## Зачем в Rust макросы

В Python нет системы макросов: метапрограммирование делают декораторами, метаклассами
и самоанализом во время работы. В Rust макросы порождают код при компиляции.

### Метапрограммирование Python и макросы Rust
```python
# Python: декораторы и метаклассы для метапрограммирования
from dataclasses import dataclass
from functools import wraps

@dataclass              # Создаёт __init__, __repr__, __eq__ при импорте
class Point:
    x: float
    y: float

# Свой декоратор
def log_calls(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_calls
def process(data):
    return data.upper()
```

```rust
// Rust: макросы derive и декларативные макросы для генерации кода
#[derive(Debug, Clone, PartialEq)]  // Создаёт реализации Debug, Clone, PartialEq ПРИ КОМПИЛЯЦИИ
struct Point {
    x: f64,
    y: f64,
}

// Декларативный макрос, как шаблон
macro_rules! log_call {
    ($func_name:expr, $body:expr) => {
        {
            println!("Calling {}", $func_name);
            $body
        }
    };
}

fn process(data: &str) -> String {
    log_call!("process", data.to_uppercase())
}
```

### Частые встроенные макросы
```rust
// Эти макросы применяют повсюду в Rust:

println!("Hello, {}!", name);           // Вывод с форматированием
format!("Value: {}", x);               // Создать отформатированную String
vec![1, 2, 3];                          // Создать Vec
assert_eq!(2 + 2, 4);                  // Утверждение в тесте
assert!(value > 0, "must be positive"); // Логическое утверждение
dbg!(expression);                       // Отладочный вывод: выражение И значение
todo!();                                // Заглушка: компилируется, но даёт панику
unimplemented!();                       // Пометить код как нереализованный
panic!("something went wrong");         // Аварийное завершение, как raise RuntimeError

// Почему это макросы, а не функции:
// - println! принимает переменное число аргументов, функции Rust так не умеют;
// - vec! порождает код для любого типа и размера;
// - assert_eq! знает ИСХОДНЫЙ КОД сравниваемых значений;
// - dbg! знает ИМЯ ФАЙЛА и НОМЕР СТРОКИ.
```

## Простой макрос на macro_rules!
```rust
// Аналог dict() в Python:
// Python: d = dict(a=1, b=2)
// Rust:   let d = hashmap!{ "a" => 1, "b" => 2 };

macro_rules! hashmap {
    ($($key:expr => $value:expr),* $(,)?) => {
        {
            let mut map = std::collections::HashMap::new();
            $(map.insert($key, $value);)*
            map
        }
    };
}

let scores = hashmap! {
    "Alice" => 100,
    "Bob" => 85,
    "Charlie" => 90,
};
```

## Макросы derive: автоматические реализации трейтов
```rust
// #[derive(...)] в Rust соответствует декоратору @dataclass в Python

// Python:
// @dataclass(frozen=True, order=True)
// class Student:
//     name: str
//     grade: int

// Rust:
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord, Hash)]
struct Student {
    name: String,
    grade: i32,
}

// Частые макросы derive:
// Debug          → формат {:?}, как __repr__
// Clone          → .clone(), глубокая копия
// Copy           → неявное копирование, только для простых типов
// PartialEq, Eq  → сравнение ==, как __eq__
// PartialOrd, Ord → <, >, сортировка, как __lt__ и другие
// Hash           → ключ HashMap, как __hash__
// Default        → MyType::default(), как __init__ без аргументов

// Макросы derive из крейтов:
// Serialize, Deserialize (serde) → JSON, YAML, TOML: типизированный аналог
//                                   json.dumps и json.loads в Python
```

### Декоратор Python и derive в Rust

| Декоратор Python | Derive в Rust | Назначение |
|-----------------|-------------|---------|
| `@dataclass` | `#[derive(Debug, Clone, PartialEq)]` | Класс данных |
| `@dataclass(frozen=True)` | Неизменяемость по умолчанию | Неизменяемость |
| `@dataclass(order=True)` | `#[derive(Ord, PartialOrd)]` | Сравнение и сортировка |
| `@total_ordering` | `#[derive(PartialOrd, Ord)]` | Полный порядок |
| JSON `json.dumps(obj.__dict__)` | `#[derive(Serialize)]` | Сериализация |
| JSON `MyClass(**json.loads(s))` | `#[derive(Deserialize)]` | Десериализация |

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: derive и свой Debug</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** создайте структуру `User` с полями `name: String`, `email: String` и `password_hash: String`. Выведите `Clone` и `PartialEq`, а `Debug` реализуйте вручную так, чтобы печатались имя и почта, а пароль скрывался как `"***"`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::fmt;

#[derive(Clone, PartialEq)]
struct User {
    name: String,
    email: String,
    password_hash: String,
}

impl fmt::Debug for User {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("User")
            .field("name", &self.name)
            .field("email", &self.email)
            .field("password_hash", &"***")
            .finish()
    }
}

fn main() {
    let user = User {
        name: "Alice".into(),
        email: "alice@example.com".into(),
        password_hash: "a1b2c3d4e5f6".into(),
    };
    println!("{user:?}");
    // Вывод: User { name: "Alice", email: "alice@example.com", password_hash: "***" }
}
```

**Главное**: в отличие от `__repr__` в Python, `Debug` в Rust можно вывести автоматически и переопределить для чувствительных полей. Это безопаснее: `print(user)` в Python может случайно вывести секрет.

</details>
</details>

***
