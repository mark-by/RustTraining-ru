## Условные конструкции

> **Что вы изучите:** `if` и `else` без скобок вокруг условия, но с фигурными скобками; `loop`, `while` и `for` в сравнении с моделью итерации Python;
> блоки-выражения (всё возвращает значение) и сигнатуры функций с обязательным типом возврата.
>
> **Сложность:** 🟢 начальный уровень

### if и else

```python
# Python
if temperature > 100:
    print("Too hot!")
elif temperature < 0:
    print("Too cold!")
else:
    print("Just right")

# Тернарный оператор
status = "hot" if temperature > 100 else "ok"
```

```rust
// Rust: скобки обязательны, двоеточий нет, вместо elif пишут else if
if temperature > 100 {
    println!("Too hot!");
} else if temperature < 0 {
    println!("Too cold!");
} else {
    println!("Just right");
}

// if — ВЫРАЖЕНИЕ и возвращает значение.
// Это как тернарный оператор Python, но мощнее.
let status = if temperature > 100 { "hot" } else { "ok" };
```

### Важные различия
```rust
// 1. Условие должно быть bool: истинности значений нет
let x = 42;
// if x { }          // ❌ Ошибка: нужен bool, получено целое
if x != 0 { }        // ✅ Нужно явное сравнение

// В Python эти значения дают истину или ложь:
// if []:      → False    пустой список
// if "":      → False    пустая строка
// if 0:       → False    ноль
// if None:    → False

// В Rust в условии работает ТОЛЬКО bool:
let items: Vec<i32> = vec![];
// if items { }           // ❌ Ошибка
if !items.is_empty() { }  // ✅ Явная проверка

let name = "";
// if name { }             // ❌ Ошибка
if !name.is_empty() { }    // ✅ Явная проверка
```

***

## Циклы и итерация

### Циклы for
```python
# Python
for i in range(5):
    print(i)

for item in ["a", "b", "c"]:
    print(item)

for i, item in enumerate(["a", "b", "c"]):
    print(f"{i}: {item}")

for key, value in {"x": 1, "y": 2}.items():
    print(f"{key} = {value}")
```

```rust
// Rust
for i in 0..5 {                           // range(5) → 0..5
    println!("{}", i);
}

for item in ["a", "b", "c"] {             // Прямая итерация
    println!("{}", item);
}

for (i, item) in ["a", "b", "c"].iter().enumerate() {  // enumerate()
    println!("{}: {}", i, item);
}

// Итерация по HashMap
use std::collections::HashMap;
let map = HashMap::from([("x", 1), ("y", 2)]);
for (key, value) in &map {                // & заимствует map
    println!("{} = {}", key, value);
}
```

### Синтаксис диапазонов
```text
Python:              Rust:               Примечание:
range(5)             0..5                Правая граница не входит
range(1, 10)         1..10               Правая граница не входит
range(1, 11)         1..=10              Правая граница входит
range(0, 10, 2)      (0..10).step_by(2)  Шаг задают методом, а не синтаксисом
```

### Циклы while
```python
# Python
count = 0
while count < 5:
    print(count)
    count += 1

# Бесконечный цикл
while True:
    data = get_input()
    if data == "quit":
        break
```

```rust
// Rust
let mut count = 0;
while count < 5 {
    println!("{}", count);
    count += 1;
}

// Бесконечный цикл: применяйте loop, а не while true
loop {
    let data = get_input();
    if data == "quit" {
        break;
    }
}

// loop может вернуть значение: особенность Rust
let result = loop {
    let input = get_input();
    if let Ok(num) = input.parse::<i32>() {
        break num;  // break со значением, как return для цикла
    }
    println!("Not a number, try again");
};
```

### Генераторы списков и цепочки итераторов
```python
# Python: генераторы списков
squares = [x ** 2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]
pairs = [(x, y) for x in range(3) for y in range(3)]
```

```rust
// Rust: цепочки итераторов (.map, .filter, .collect)
let squares: Vec<i32> = (0..10).map(|x| x * x).collect();
let evens: Vec<i32> = (0..20).filter(|x| x % 2 == 0).collect();
let pairs: Vec<(i32, i32)> = (0..3)
    .flat_map(|x| (0..3).map(move |y| (x, y)))
    .collect();

// Итераторы ЛЕНИВЫ: ничего не выполняется до .collect().
// Генераторы Python работают сразу.
// Для больших данных итераторы Rust бывают эффективнее.
```

***

## Блоки-выражения

В Rust почти всё является выражением. В Python `if` и `for` — операторы.

```python
# Python: if — оператор, кроме тернарного оператора
if condition:
    result = "yes"
else:
    result = "no"

# Или тернарный оператор, ограниченный одним выражением:
result = "yes" if condition else "no"
```

```rust
// Rust: if — выражение и возвращает значение
let result = if condition { "yes" } else { "no" };

// Блоки — выражения. Последняя строка без точки с запятой даёт значение блока.
let value = {
    let x = 5;
    let y = 10;
    x + y    // Без точки с запятой: это значение блока, 15
};

// match тоже выражение
let description = match temperature {
    t if t > 100 => "boiling",
    t if t > 50 => "hot",
    t if t > 20 => "warm",
    _ => "cold",
};
```

Схема показывает главное различие между операторным управлением в Python и выражен­иями в Rust:

```mermaid
flowchart LR
    subgraph Python ["Python: операторы"]
        P1["if condition:"] --> P2["result = 'yes'"]
        P1 --> P3["result = 'no'"]
        P2 --> P4["значение используется позже"]
        P3 --> P4
    end

    Python ~~~ Rust
    subgraph Rust ["Rust: выражения"]
        R1["let result = if cond"] --> R2["{ 'yes' }"]
        R1 --> R3["{ 'no' }"]
        R2 --> R4["значение возвращается сразу"]
        R3 --> R4
    end
    style Python fill:#ffeeba
    style Rust fill:#d4edda
```

> **Правило точки с запятой**: последнее выражение в блоке **без точки с запятой**
> даёт значение блока. Точка с запятой превращает его в оператор с результатом `()`.
> Разработчики на Python сначала на этом путаются: это неявный `return`.

***

## Функции и сигнатуры типов

### Функции Python
```python
# Python: типы необязательны, вызов динамический
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"

# Аргументы по умолчанию, *args, **kwargs
def flexible(*args, **kwargs):
    pass

# Функции как значения
def apply(f, x):
    return f(x)

result = apply(lambda x: x * 2, 5)  # 10
```

### Функции Rust
```rust
// Rust: типы в сигнатурах ОБЯЗАТЕЛЬНЫ, значений по умолчанию нет
fn greet(name: &str, greeting: &str) -> String {
    format!("{}, {}!", greeting, name)
}

// Аргументов по умолчанию нет: применяйте построитель или Option
fn greet_with_default(name: &str, greeting: Option<&str>) -> String {
    let greeting = greeting.unwrap_or("Hello");
    format!("{}, {}!", greeting, name)
}

// *args и **kwargs нет: применяйте срезы или структуры
fn sum_all(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}

// Функции как значения и замыкания
fn apply(f: fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

let result = apply(|x| x * 2, 5);  // 10
```

### Возвращаемые значения
```python
# Python: return явный, None неявный
def divide(a, b):
    if b == 0:
        return None  # Или возбудить исключение
    return a / b
```

```rust
// Rust: значение даёт последнее выражение, без точки с запятой
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 {
        None              // Ранний выход, можно и return None;
    } else {
        Some(a / b)       // Последнее выражение: неявный возврат
    }
}
```

### Несколько возвращаемых значений
```python
# Python: возвращаем кортеж
def min_max(numbers):
    return min(numbers), max(numbers)

lo, hi = min_max([3, 1, 4, 1, 5])
```

```rust
// Rust: возвращаем кортеж, понятие то же
fn min_max(numbers: &[i32]) -> (i32, i32) {
    let min = *numbers.iter().min().unwrap();
    let max = *numbers.iter().max().unwrap();
    (min, max)
}

let (lo, hi) = min_max(&[3, 1, 4, 1, 5]);
```

### Методы: self, &self и &mut self
```rust
// В Python self всегда изменяемая ссылка на объект.
// В Rust вы выбираете:

impl MyStruct {
    fn new() -> Self { ... }                // Без self: «статический метод»
    fn read_only(&self) { ... }             // &self: неизменяемое заимствование
    fn modify(&mut self) { ... }            // &mut self: изменяемое заимствование
    fn consume(self) { ... }                // self: владение переходит методу
}

// Аналог в Python:
// class MyStruct:
//     @classmethod
//     def new(cls): ...                    # Экземпляр не нужен
//     def read_only(self): ...             # Все три варианта в Python одинаковы:
//     def modify(self): ...                # self в Python всегда изменяем
//     def consume(self): ...               # Python никогда не «потребляет» self
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: FizzBuzz через выражения</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите FizzBuzz для чисел от 1 до 30 включительно через выражение `match`. Для каждого числа печатайте "Fizz", "Buzz", "FizzBuzz" или само число. Примените `match (n % 3, n % 5)` как выражение.

<details>
<summary>🔑 Решение</summary>

```rust
fn main() {
    for n in 1..=30 {
        let result = match (n % 3, n % 5) {
            (0, 0) => String::from("FizzBuzz"),
            (0, _) => String::from("Fizz"),
            (_, 0) => String::from("Buzz"),
            _ => n.to_string(),
        };
        println!("{result}");
    }
}
```

**Главное**: `match` — выражение и возвращает значение. Цепочка `if` и `elif` не нужна. Образец `_` заменяет вариант по умолчанию `case _:` в Python.

</details>
</details>

***
