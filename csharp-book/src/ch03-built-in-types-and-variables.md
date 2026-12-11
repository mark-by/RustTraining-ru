## Переменные и изменяемость

> **Что вы изучите:** модель объявления переменных и изменяемости в Rust в сравнении с `var` и `const` в C#,
> соответствие примитивных типов, важное различие `String` и `&str`, вывод типов,
> а также отличие приведения и преобразования типов в Rust от C#.
>
> **Сложность:** 🟢 Начальный уровень

### Объявление переменных в C#
```csharp
// C#: переменные изменяемы по умолчанию
int count = 0;           // Изменяема
count = 5;               // ✅ Работает

// поля readonly, только на уровне класса, не для локальных переменных
// readonly int maxSize = 100;  // Неизменяемо после инициализации

const int BUFFER_SIZE = 1024; // Константа времени компиляции, годится как локальная и как поле
```

### Объявление переменных в Rust
```rust
// Rust: переменные неизменяемы по умолчанию
let count = 0;           // Неизменяема по умолчанию
// count = 5;            // ❌ Ошибка компиляции: неизменяемой переменной нельзя присвоить второй раз

let mut count = 0;       // Изменяемость задана явно
count = 5;               // ✅ Работает

const BUFFER_SIZE: usize = 1024; // Константа времени компиляции
```

### Главный сдвиг в мышлении для разработчика на C#
```rust
// Воспринимайте 'let' как семантику поля readonly из C#, применённую ко всем переменным
let name = "John";       // Как поле readonly: задано один раз, менять нельзя
let mut age = 30;        // Как: int age = 30;

// Затенение переменных, особенность Rust
let spaces = "   ";      // Строка
let spaces = spaces.len(); // Теперь это число (usize)
// Это не изменение, а создание новой переменной
```

### Практический пример: счётчик
```csharp
// Версия на C#
public class Counter
{
    private int value = 0;
    
    public void Increment()
    {
        value++;  // Изменение
    }
    
    public int GetValue() => value;
}
```

```rust
// Версия на Rust
pub struct Counter {
    value: i32,  // Закрытое по умолчанию
}

impl Counter {
    pub fn new() -> Counter {
        Counter { value: 0 }
    }
    
    pub fn increment(&mut self) {  // Для изменения нужен &mut
        self.value += 1;
    }
    
    pub fn get_value(&self) -> i32 {
        self.value
    }
}
```

***

## Сравнение типов данных

### Примитивные типы

| Тип C# | Тип Rust | Размер | Диапазон |
|---------|-----------|------|-------|
| `byte` | `u8` | 8 бит | от 0 до 255 |
| `sbyte` | `i8` | 8 бит | от -128 до 127 |
| `short` | `i16` | 16 бит | от -32 768 до 32 767 |
| `ushort` | `u16` | 16 бит | от 0 до 65 535 |
| `int` | `i32` | 32 бита | от -2³¹ до 2³¹-1 |
| `uint` | `u32` | 32 бита | от 0 до 2³²-1 |
| `long` | `i64` | 64 бита | от -2⁶³ до 2⁶³-1 |
| `ulong` | `u64` | 64 бита | от 0 до 2⁶⁴-1 |
| `float` | `f32` | 32 бита | IEEE 754 |
| `double` | `f64` | 64 бита | IEEE 754 |
| `bool` | `bool` | 1 бит | true или false |
| `char` | `char` | 32 бита | Скалярное значение Unicode |

### Типы размера, это важно
```csharp
// C#: int всегда 32-битный
int arrayIndex = 0;
long fileSize = file.Length;
```

```rust
// Rust: типы размера совпадают с размером указателя, 32 или 64 бита
let array_index: usize = 0;    // Как size_t в C
let file_size: u64 = file.len(); // Явно 64 бита
```

### Вывод типов
```csharp
// C#: ключевое слово var
var name = "John";        // string
var count = 42;           // int
var price = 29.99;        // double
```

```rust
// Rust: автоматический вывод типов
let name = "John";        // &str, срез строки
let count = 42;           // i32, целое по умолчанию
let price = 29.99;        // f64, дробное по умолчанию

// Явные аннотации типов
let count: u32 = 42;
let price: f32 = 29.99;
```

### Обзор массивов и коллекций
```csharp
// C#: ссылочные типы, память в куче
int[] numbers = new int[5];        // Фиксированный размер
List<int> list = new List<int>();  // Динамический размер
```

```rust
// Rust: несколько вариантов
let numbers: [i32; 5] = [1, 2, 3, 4, 5];  // Массив на стеке, фиксированный размер
let mut list: Vec<i32> = Vec::new();       // Вектор в куче, динамический размер
```

***

## Строковые типы: String и &str

Это одно из самых запутанных понятий для разработчика на C#, поэтому разберём его
внимательно.

### Работа со строками в C#
```csharp
// C#: простая модель строк
string name = "John";           // Строковый литерал
string greeting = "Hello, " + name;  // Склейка строк
string upper = name.ToUpper();  // Вызов метода
```

### Строковые типы Rust
```rust
// Rust: два основных строковых типа

// 1. &str это срез строки, как ReadOnlySpan<char> в C#
let name: &str = "John";        // Строковый литерал, неизменяем, заимствован

// 2. String, как StringBuilder или изменяемая строка
let mut greeting = String::new();       // Пустая строка
greeting.push_str("Hello, ");          // Дописываем
greeting.push_str(name);               // Дописываем

// Или создаём сразу
let greeting = String::from("Hello, John");
let greeting = "Hello, John".to_string();  // Преобразуем &str в String
```

### Что когда применять

| Сценарий | Что брать | Аналог в C# |
|----------|-----|---------------|
| Строковые литералы | `&str` | Литерал `string` |
| Параметры функций только для чтения | `&str` | `string` или `ReadOnlySpan<char>` |
| Строки во владении, изменяемые | `String` | `StringBuilder` |
| Возврат строки во владение | `String` | `string` |

### Практические примеры
```rust
// Функция принимает любой строковый тип
fn greet(name: &str) {  // Принимает и String, и &str
    println!("Hello, {}!", name);
}

fn main() {
    let literal = "John";                    // &str
    let owned = String::from("Jane");        // String
    
    greet(literal);                          // Работает
    greet(&owned);                           // Работает: String заимствуется как &str
    greet("Bob");                            // Работает
}

// Функция возвращает строку во владении
fn create_greeting(name: &str) -> String {
    format!("Hello, {}!", name)  // Макрос format! возвращает String
}
```

### Как это понимать разработчику на C#
```rust
// &str это как ReadOnlySpan<char>: вид на строковые данные
// String это как char[], которым вы владеете и который можете менять

let borrowed: &str = "I don't own this data";
let owned: String = String::from("I own this data");

// Преобразование между ними
let owned_copy: String = borrowed.to_string();  // Копия во владение
let borrowed_view: &str = &owned;               // Заимствование у владельца
```

***

## Вывод и форматирование строк

Разработчик на C# активно применяет `Console.WriteLine` и интерполяцию строк через
`$""`. Система форматирования Rust не слабее, но вместо этого использует макросы
и спецификаторы формата.

### Базовый вывод
```csharp
// Вывод в C#
Console.Write("no newline");
Console.WriteLine("with newline");
Console.Error.WriteLine("to stderr");

// Интерполяция строк, C# 6+
string name = "Alice";
int age = 30;
Console.WriteLine($"{name} is {age} years old");
```

```rust
// Вывод в Rust: всё макросы, обратите внимание на !
print!("no newline");              // → stdout, без перевода строки
println!("with newline");           // → stdout и перевод строки
eprint!("to stderr");              // → stderr, без перевода строки
eprintln!("to stderr with newline"); // → stderr и перевод строки

// Форматирование строк, как интерполяция через $""
let name = "Alice";
let age = 30;
println!("{name} is {age} years old");     // Захват переменных в строке, Rust 1.58+
println!("{} is {} years old", name, age); // Позиционные аргументы

// format! возвращает String вместо вывода
let msg = format!("{name} is {age} years old");
```

### Спецификаторы формата
```csharp
// Спецификаторы формата C#
Console.WriteLine($"{price:F2}");         // Фиксированное число знаков: 29.99
Console.WriteLine($"{count:D5}");         // Дополнение нулями: 00042
Console.WriteLine($"{value,10}");         // Выравнивание справа, ширина 10
Console.WriteLine($"{value,-10}");        // Выравнивание слева, ширина 10
Console.WriteLine($"{hex:X}");            // Шестнадцатеричное: FF
Console.WriteLine($"{ratio:P1}");         // Проценты: 85.0%
```

```rust
// Спецификаторы формата Rust
println!("{price:.2}");          // 2 знака после запятой: 29.99
println!("{count:05}");          // Дополнение нулями, ширина 5: 00042
println!("{value:>10}");         // Выравнивание справа, ширина 10
println!("{value:<10}");         // Выравнивание слева, ширина 10
println!("{value:^10}");         // Выравнивание по центру, ширина 10
println!("{hex:#X}");            // Шестнадцатеричное с префиксом: 0xFF
println!("{hex:08X}");           // Шестнадцатеричное с нулями: 000000FF
println!("{bits:#010b}");        // Двоичное с префиксом: 0b00001010
println!("{big}", big = 1_000_000); // Именованный параметр
```

### Вывод для отладки и для пользователя
```rust
// {:?}  это трейт Debug, для разработчика, выводится автоматически
// {:#?} это Debug с отступами, многострочный
// {}    это трейт Display, для пользователя, реализуется вручную

#[derive(Debug)] // Автоматически создаёт вывод Debug
struct Point { x: f64, y: f64 }

let p = Point { x: 1.5, y: 2.7 };

println!("{:?}", p);   // Point { x: 1.5, y: 2.7 }   — компактная отладка
println!("{:#?}", p);  // Point {                     — отладка с отступами
                        //     x: 1.5,
                        //     y: 2.7,
                        // }
// println!("{}", p);  // ❌ ОШИБКА: у Point нет реализации Display

// Реализуем Display для вывода пользователю:
use std::fmt;

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}
println!("{}", p);    // (1.5, 2.7)  — понятно пользователю
```

```csharp
// Аналог в C#:
// {:?}  примерно как object.GetType().ToString() или дамп через рефлексию
// {}    примерно как object.ToString()
// В C# вы переопределяете ToString(), в Rust реализуете Display
```

### Краткий справочник

| C# | Rust | Результат |
|----|------|--------|
| `Console.WriteLine(x)` | `println!("{x}")` | Форматирование через Display |
| `$"{x}"`, интерполяция | `format!("{x}")` | Возвращает `String` |
| `x.ToString()` | `x.to_string()` | Требует трейт `Display` |
| Переопределение `ToString()` | `impl Display` | Вывод для пользователя |
| Просмотр в отладчике | `{:?}` или `dbg!(x)` | Вывод для разработчика |
| `String.Format("{0:F2}", x)` | `format!("{x:.2}")` | Форматированная `String` |
| `Console.Error.WriteLine` | `eprintln!()` | Запись в stderr |

***

## Приведение и преобразование типов

В C# есть неявные преобразования, явное приведение `(int)x` и методы `Convert.To*()`.
Rust строже: неявных числовых преобразований нет вовсе.

### Числовые преобразования
```csharp
// C#: неявные и явные преобразования
int small = 42;
long big = small;              // Неявное расширение: можно
double d = small;              // Неявное расширение: можно
int truncated = (int)3.14;     // Явное сужение: 3
byte b = (byte)300;            // Молчаливое переполнение: 44

// Безопасное преобразование
if (int.TryParse("42", out int parsed)) { /* ... */ }
```

```rust
// Rust: ВСЕ числовые преобразования явные
let small: i32 = 42;
let big: i64 = small as i64;       // Расширение: явно через as
let d: f64 = small as f64;         // Целое в дробное: явно
let truncated: i32 = 3.14_f64 as i32; // Сужение: 3, дробная часть отброшена
let b: u8 = 300_u16 as u8;        // Переполнение: станет 44, как unchecked в C#

// Безопасное преобразование через TryFrom
use std::convert::TryFrom;
let safe: Result<u8, _> = u8::try_from(300_u16); // Err: вне диапазона
let ok: Result<u8, _>   = u8::try_from(42_u16);  // Ok(42)

// Разбор строки возвращает Result, а не bool и out-параметр
let parsed: Result<i32, _> = "42".parse::<i32>();   // Ok(42)
let bad: Result<i32, _>    = "abc".parse::<i32>();  // Err(ParseIntError)

// Синтаксис турбо-рыбы:
let n = "42".parse::<f64>().unwrap(); // 42.0
```

### Преобразования строк
```csharp
// C#
int n = 42;
string s = n.ToString();          // "42"
string formatted = $"{n:X}";
int back = int.Parse(s);          // 42 или исключение
bool ok = int.TryParse(s, out int result);
```

```rust
// Rust: to_string() через Display, parse() через FromStr
let n: i32 = 42;
let s: String = n.to_string();            // "42", использует трейт Display
let formatted = format!("{n:X}");         // "2A"
let back: i32 = s.parse().unwrap();       // 42 или паника
let result: Result<i32, _> = s.parse();   // Ok(42), безопасный вариант

// Преобразования &str и String, самое частое в Rust
let owned: String = "hello".to_string();    // &str в String
let owned2: String = String::from("hello"); // &str в String, то же самое
let borrowed: &str = &owned;               // String в &str, бесплатно, это заимствование
```

### Преобразования ссылок, приведения наследников нет
```csharp
// C#: приведение вверх и вниз
Animal a = new Dog();              // Приведение вверх, неявное
Dog d = (Dog)a;                    // Приведение вниз, явное, может дать исключение
if (a is Dog dog) { /* ... */ }    // Безопасное приведение вниз с образцом
```

```rust
// Rust: наследования нет, приведения вверх и вниз нет
// Для полиморфизма применяйте объекты трейтов:
let animal: Box<dyn Animal> = Box::new(Dog);

// «Приведение вниз» требует трейта Any, нужно редко:
use std::any::Any;
if let Some(dog) = animal_any.downcast_ref::<Dog>() {
    // Используем dog
}
// На практике вместо приведения вниз применяйте перечисления:
enum Animal {
    Dog(Dog),
    Cat(Cat),
}
match animal {
    Animal::Dog(d) => { /* используем d */ }
    Animal::Cat(c) => { /* используем c */ }
}
```

### Краткий справочник

| C# | Rust | Замечания |
|----|------|-------|
| `(int)x` | `x as i32` | Приведение с отбрасыванием или переполнением |
| Неявное расширение | Нужно `as` | Неявных числовых преобразований нет |
| `Convert.ToInt32(x)` | `i32::try_from(x)` | Безопасно, возвращает `Result` |
| `int.Parse(s)` | `s.parse::<i32>().unwrap()` | Паника при неудаче |
| `int.TryParse(s, out n)` | `s.parse::<i32>()` | Возвращает `Result<i32, _>` |
| `(Dog)animal` | Недоступно | Применяйте перечисления или `Any` |
| `as Dog`, `is Dog` | `downcast_ref::<Dog>()` | Через трейт `Any`, лучше перечисления |

***

## Комментарии и документация

### Обычные комментарии
```csharp
// Комментарии C#
// Однострочный комментарий
/* Многострочный
   комментарий */

/// <summary>
/// Комментарий документации XML
/// </summary>
/// <param name="name">Имя пользователя</param>
/// <returns>Строка приветствия</returns>
public string Greet(string name)
{
    return $"Hello, {name}!";
}
```

```rust
// Комментарии Rust
// Однострочный комментарий
/* Многострочный
   комментарий */

/// Комментарий документации, как /// в C#
/// Эта функция приветствует пользователя по имени.
/// 
/// # Аргументы
/// 
/// * `name` это имя пользователя в виде среза строки
/// 
/// # Возвращает
/// 
/// `String` с приветствием
/// 
/// # Примеры
/// 
/// ```
/// let greeting = greet("Alice");
/// assert_eq!(greeting, "Hello, Alice!");
/// ```
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

### Создание документации
```bash
# Сборка документации, как XML-документация в C#
cargo doc --open

# Запуск тестов из примеров документации
cargo test --doc
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: типобезопасная температура</strong> (нажмите, чтобы раскрыть)</summary>

Создайте программу на Rust, которая:
1. Объявляет `const` для абсолютного нуля в градусах Цельсия (`-273.15`)
2. Объявляет `static` счётчик числа выполненных преобразований, примените `AtomicU32`
3. Пишет функцию `celsius_to_fahrenheit(c: f64) -> f64`, которая отклоняет температуру ниже абсолютного нуля, возвращая `f64::NAN`
4. Показывает затенение: разбирает строку `"98.6"` в `f64`, затем преобразует её

<details>
<summary>🔑 Решение</summary>

```rust
use std::sync::atomic::{AtomicU32, Ordering};

const ABSOLUTE_ZERO_C: f64 = -273.15;
static CONVERSION_COUNT: AtomicU32 = AtomicU32::new(0);

fn celsius_to_fahrenheit(c: f64) -> f64 {
    if c < ABSOLUTE_ZERO_C {
        return f64::NAN;
    }
    CONVERSION_COUNT.fetch_add(1, Ordering::Relaxed);
    c * 9.0 / 5.0 + 32.0
}

fn main() {
    let temp = "98.6";           // &str
    let temp: f64 = temp.parse().unwrap(); // затеняем как f64
    let temp = celsius_to_fahrenheit(temp); // затеняем как градусы Фаренгейта
    println!("{temp:.1}°F");
    println!("Conversions: {}", CONVERSION_COUNT.load(Ordering::Relaxed));
}
```

</details>
</details>

***
