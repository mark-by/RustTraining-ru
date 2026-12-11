## Функции и методы

> **Что вы изучите:** функции и методы в Rust в сравнении с C#, важное различие выражений
> и операторов, синтаксис `if`, `match`, `loop`, `while` и `for`, а также то, как
> ориентация Rust на выражения убирает нужду в тернарном операторе.
>
> **Сложность:** 🟢 Начальный уровень

### Объявление функций в C#
```csharp
// C#: методы внутри классов
public class Calculator
{
    // Метод экземпляра
    public int Add(int a, int b)
    {
        return a + b;
    }
    
    // Статический метод
    public static int Multiply(int a, int b)
    {
        return a * b;
    }
    
    // Метод с параметром ref
    public void Increment(ref int value)
    {
        value++;
    }
}
```

### Объявление функций в Rust
```rust
// Rust: функции существуют отдельно от типов
fn add(a: i32, b: i32) -> i32 {
    a + b  // Для последнего выражения 'return' не нужен
}

fn multiply(a: i32, b: i32) -> i32 {
    return a * b;  // Явный return тоже годится
}

// Функция с изменяемой ссылкой
fn increment(value: &mut i32) {
    *value += 1;
}

fn main() {
    let result = add(5, 3);
    println!("5 + 3 = {}", result);
    
    let mut x = 10;
    increment(&mut x);
    println!("After increment: {}", x);
}
```

### Выражение и оператор: это важно

```mermaid
graph LR
    subgraph "C#: операторы"
        CS1["if (cond)"] --> CS2["return 42;"]
        CS1 --> CS3["return 0;"]
        CS2 --> CS4["Значение уходит через return"]
        CS3 --> CS4
    end
    subgraph "Rust: выражения"
        RS1["if cond"] --> RS2["42  без точки с запятой"]
        RS1 --> RS3["0  без точки с запятой"]
        RS2 --> RS4["Блок И ЕСТЬ значение"]
        RS3 --> RS4
    end

    style CS4 fill:#bbdefb,color:#000
    style RS4 fill:#c8e6c9,color:#000
```

```csharp
// C#: операторы и выражения
public int GetValue()
{
    if (condition)
    {
        return 42;  // Оператор
    }
    return 0;       // Оператор
}
```

```rust
// Rust: всё может быть выражением
fn get_value(condition: bool) -> i32 {
    if condition {
        42  // Выражение, без точки с запятой
    } else {
        0   // Выражение, без точки с запятой
    }
    // Сам блок if-else это выражение, которое возвращает значение
}

// Или ещё короче
fn get_value_ternary(condition: bool) -> i32 {
    if condition { 42 } else { 0 }
}
```

### Параметры и типы возврата
```rust
// Нет параметров и нет возврата, возвращается единичный тип ()
fn say_hello() {
    println!("Hello!");
}

// Несколько параметров
fn greet(name: &str, age: u32) {
    println!("{} is {} years old", name, age);
}

// Несколько значений возврата через кортеж
fn divide_and_remainder(dividend: i32, divisor: i32) -> (i32, i32) {
    (dividend / divisor, dividend % divisor)
}

fn main() {
    let (quotient, remainder) = divide_and_remainder(10, 3);
    println!("10 ÷ 3 = {} remainder {}", quotient, remainder);
}
```

***

## Основы управляющих конструкций

### Условные конструкции
```csharp
// Операторы if в C#
int x = 5;
if (x > 10)
{
    Console.WriteLine("Big number");
}
else if (x > 5)
{
    Console.WriteLine("Medium number");
}
else
{
    Console.WriteLine("Small number");
}

// Тернарный оператор C#
string message = x > 10 ? "Big" : "Small";
```

```rust
// Выражения if в Rust
let x = 5;
if x > 10 {
    println!("Big number");
} else if x > 5 {
    println!("Medium number");
} else {
    println!("Small number");
}

// if как выражение, вместо тернарного оператора
let message = if x > 10 { "Big" } else { "Small" };

// Несколько условий
let message = if x > 10 {
    "Big"
} else if x > 5 {
    "Medium"
} else {
    "Small"
};
```

### Циклы
```csharp
// Циклы C#
// Цикл for
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}

// Цикл foreach
var numbers = new[] { 1, 2, 3, 4, 5 };
foreach (var num in numbers)
{
    Console.WriteLine(num);
}

// Цикл while
int count = 0;
while (count < 3)
{
    Console.WriteLine(count);
    count++;
}
```

```rust
// Циклы Rust
// Цикл for по диапазону
for i in 0..5 {  // от 0 до 4, правый конец не входит
    println!("{}", i);
}

// Перебор коллекции
let numbers = vec![1, 2, 3, 4, 5];
for num in numbers {  // Забирает владение
    println!("{}", num);
}

// Перебор по ссылкам, так чаще
let numbers = vec![1, 2, 3, 4, 5];
for num in &numbers {  // Заимствует элементы
    println!("{}", num);
}

// Цикл while
let mut count = 0;
while count < 3 {
    println!("{}", count);
    count += 1;
}

// Бесконечный цикл с выходом
let mut counter = 0;
loop {
    if counter >= 3 {
        break;
    }
    println!("{}", counter);
    counter += 1;
}
```

### Управление циклом
```csharp
// Управление циклом в C#
for (int i = 0; i < 10; i++)
{
    if (i == 3) continue;
    if (i == 7) break;
    Console.WriteLine(i);
}
```

```rust
// Управление циклом в Rust
for i in 0..10 {
    if i == 3 { continue; }
    if i == 7 { break; }
    println!("{}", i);
}

// Метки циклов, для вложенных циклов
'outer: for i in 0..3 {
    'inner: for j in 0..3 {
        if i == 1 && j == 1 {
            break 'outer;  // Выход из внешнего цикла
        }
        println!("i: {}, j: {}", i, j);
    }
}
```

***

<details>
<summary><strong>🏋️ Упражнение: конвертер температур</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: переведите эту программу C# в идиоматичный Rust. Примените выражения,
сопоставление с образцом и правильную обработку ошибок.

```csharp
// C#: переведите этот код на Rust
public static double Convert(double value, string from, string to)
{
    double celsius = from switch
    {
        "F" => (value - 32.0) * 5.0 / 9.0,
        "K" => value - 273.15,
        "C" => value,
        _ => throw new ArgumentException($"Unknown unit: {from}")
    };
    return to switch
    {
        "F" => celsius * 9.0 / 5.0 + 32.0,
        "K" => celsius + 273.15,
        "C" => celsius,
        _ => throw new ArgumentException($"Unknown unit: {to}")
    };
}
```

<details>
<summary>🔑 Решение</summary>

```rust
#[derive(Debug, Clone, Copy)]
enum TempUnit { Celsius, Fahrenheit, Kelvin }

fn parse_unit(s: &str) -> Result<TempUnit, String> {
    match s {
        "C" => Ok(TempUnit::Celsius),
        "F" => Ok(TempUnit::Fahrenheit),
        "K" => Ok(TempUnit::Kelvin),
        _   => Err(format!("Unknown unit: {s}")),
    }
}

fn convert(value: f64, from: TempUnit, to: TempUnit) -> f64 {
    let celsius = match from {
        TempUnit::Fahrenheit => (value - 32.0) * 5.0 / 9.0,
        TempUnit::Kelvin     => value - 273.15,
        TempUnit::Celsius    => value,
    };
    match to {
        TempUnit::Fahrenheit => celsius * 9.0 / 5.0 + 32.0,
        TempUnit::Kelvin     => celsius + 273.15,
        TempUnit::Celsius    => celsius,
    }
}

fn main() -> Result<(), String> {
    let from = parse_unit("F")?;
    let to   = parse_unit("C")?;
    println!("212°F = {:.1}°C", convert(212.0, from, to));
    Ok(())
}
```

**Главное**:
- Перечисления заменяют магические строки, а полное сопоставление ловит пропущенные единицы при компиляции
- `Result<T, E>` заменяет исключения: вызывающий видит возможные отказы в сигнатуре
- `match` это выражение, которое возвращает значение, поэтому операторы `return` не нужны

</details>
</details>
