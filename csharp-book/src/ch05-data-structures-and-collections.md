## Кортежи и деструктуризация

> **Что вы изучите:** кортежи Rust в сравнении с `ValueTuple` в C#, массивы и срезы, структуры и классы,
> приём newtype для моделирования предметной области с типобезопасностью без затрат, а также синтаксис деструктуризации.
>
> **Сложность:** 🟢 Начальный уровень

В C# есть `ValueTuple` начиная с C# 7. Кортежи Rust похожи, но глубже встроены в язык.

### Кортежи в C#
```csharp
// ValueTuple в C#, начиная с C# 7
var point = (10, 20);                         // (int, int)
var named = (X: 10, Y: 20);                   // Именованные элементы
Console.WriteLine($"{named.X}, {named.Y}");

// Кортеж как тип возврата
public (int Quotient, int Remainder) Divide(int a, int b)
{
    return (a / b, a % b);
}

var (q, r) = Divide(10, 3);    // Деструктуризация
Console.WriteLine($"{q} remainder {r}");

// Пропуск значений
var (_, remainder) = Divide(10, 3);  // Частное не нужно
```

### Кортежи в Rust
```rust
// Кортежи Rust: неизменяемы по умолчанию, именованных элементов нет
let point = (10, 20);                // (i32, i32)
let point3d: (f64, f64, f64) = (1.0, 2.0, 3.0);

// Доступ по индексу, начиная с нуля
println!("x={}, y={}", point.0, point.1);

// Кортеж как тип возврата
fn divide(a: i32, b: i32) -> (i32, i32) {
    (a / b, a % b)
}

let (q, r) = divide(10, 3);       // Деструктуризация
println!("{q} remainder {r}");

// Пропуск значений через _
let (_, remainder) = divide(10, 3);

// Единичный тип (), «пустой кортеж», как void в C#
fn greet() {          // неявный тип возврата это ()
    println!("hi");
}
```

### Главные различия

| Свойство | `ValueTuple` в C# | Кортеж в Rust |
|---------|-----------------|------------|
| Именованные элементы | `(int X, int Y)` | Не поддерживаются, нужны структуры |
| Предельное число элементов | Около 8, дальше вложенность | Не ограничено, на практике до 12 |
| Сравнение | Автоматическое | Автоматическое для кортежей до 12 элементов |
| Как ключ словаря | Да | Да, если элементы реализуют `Hash` |
| Возврат из функций | Часто | Часто |
| Изменяемость элементов | Всегда изменяемы | Только при `let mut` |

### Кортежные структуры, newtype
```rust
// Когда обычного кортежа мало для ясности, применяйте кортежную структуру:
struct Meters(f64);     // Обёртка-newtype с одним полем
struct Celsius(f64);
struct Fahrenheit(f64);

// Компилятор считает их РАЗНЫМИ типами:
let distance = Meters(100.0);
let temp = Celsius(36.6);
// distance == temp;  // ❌ ОШИБКА: Meters и Celsius не сравнить

// Приём newtype не даёт перепутать единицы при компиляции!
// В C# для такой же защиты понадобился бы полноценный класс или структура.
```

```csharp
// Эквивалент в C# требует больше обвязки:
public readonly record struct Meters(double Value);
public readonly record struct Celsius(double Value);
// Они не взаимозаменяемы, но записи добавляют накладные расходы
// по сравнению с newtype нулевой стоимости в Rust
```

### Приём newtype подробно: моделирование предметной области без затрат

Newtype даёт гораздо больше, чем защиту от путаницы единиц. Это основной инструмент Rust
для **записи правил предметной области в систему типов** вместо шаблонов «проверка
в начале функции» и «класс проверки», привычных в C#.

#### Подход C#: проверки при работе
```csharp
// C#: проверка выполняется при работе, каждый раз
public class UserService
{
    public User CreateUser(string email, int age)
    {
        if (string.IsNullOrWhiteSpace(email) || !email.Contains('@'))
            throw new ArgumentException("Invalid email");
        if (age < 0 || age > 150)
            throw new ArgumentException("Invalid age");

        return new User { Email = email, Age = age };
    }

    public void SendEmail(string email)
    {
        // Приходится проверять снова или доверять вызывающему?
        if (!email.Contains('@')) throw new ArgumentException("Invalid email");
        // ...
    }
}
```

#### Подход Rust: доказательство при компиляции
```rust
/// Проверенный адрес электронной почты: сам тип И ЕСТЬ доказательство годности.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Email(String);

impl Email {
    /// ЕДИНСТВЕННЫЙ способ создать Email: проверка выполняется один раз при создании.
    pub fn new(raw: &str) -> Result<Self, &'static str> {
        if raw.contains('@') && raw.len() > 3 {
            Ok(Email(raw.to_lowercase()))
        } else {
            Err("invalid email format")
        }
    }

    /// Безопасный доступ к внутреннему значению
    pub fn as_str(&self) -> &str { &self.0 }
}

/// Проверенный возраст: недопустимый создать невозможно.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct Age(u8);

impl Age {
    pub fn new(raw: u8) -> Result<Self, &'static str> {
        if raw <= 150 { Ok(Age(raw)) } else { Err("age out of range") }
    }
    pub fn value(&self) -> u8 { self.0 }
}

// Теперь функции принимают ДОКАЗАННЫЕ типы: повторная проверка не нужна!
fn create_user(email: Email, age: Age) -> User {
    // email ГАРАНТИРОВАННО годен: это инвариант типа
    User { email, age }
}

fn send_email(to: &Email) {
    // Проверка не нужна: тип Email доказывает годность
    println!("Sending to: {}", to.as_str());
}
```

#### Частые применения newtype для разработчика на C#

| Шаблон C# | Newtype в Rust | Что предотвращает |
|------------|-------------|------------------|
| `string` для UserId, Email и подобного | `struct UserId(Uuid)` | Передачу не той строки в не тот параметр |
| `int` для Port, Count, Index | `struct Port(u16)` | Port и Count не взаимозаменяемы |
| Проверки в начале каждой функции | Проверка один раз в конструкторе | Повторные и пропущенные проверки |
| `decimal` для USD, EUR | `struct Usd(Decimal)` | Сложение USD с EUR по ошибке |
| `TimeSpan` для разных смыслов | `struct Timeout(Duration)` | Передачу тайм-аута соединения как тайм-аута запроса |

```rust
// Затрат нет: newtype компилируется в тот же ассемблер, что и внутренний тип.
// Этот код Rust:
struct UserId(u64);
fn lookup(id: UserId) -> Option<User> { /* ... */ }

// Даёт ТОТ ЖЕ машинный код, что и:
fn lookup(id: u64) -> Option<User> { /* ... */ }
// Но с полной типовой безопасностью при компиляции!
```

***

## Массивы и срезы

Понимать различие массивов, срезов и векторов очень важно.

### Массивы в C#
```csharp
// Массивы C#
int[] numbers = new int[5];         // Фиксированный размер, память в куче
int[] initialized = { 1, 2, 3, 4, 5 }; // Литерал массива

// Доступ
numbers[0] = 10;
int first = numbers[0];

// Длина
int length = numbers.Length;

// Массив как параметр, ссылочный тип
void ProcessArray(int[] array)
{
    array[0] = 99;  // Изменяет исходный массив
}
```

### Массивы, срезы и векторы в Rust
```rust
// 1. Массивы: фиксированный размер, память на стеке
let numbers: [i32; 5] = [1, 2, 3, 4, 5];  // Тип: [i32; 5]
let zeros = [0; 10];                       // Десять нулей

// Доступ
let first = numbers[0];
// numbers[0] = 10;  // ❌ Ошибка: массивы неизменяемы по умолчанию

let mut mut_array = [1, 2, 3, 4, 5];
mut_array[0] = 10;  // ✅ Работает при mut

// 2. Срезы: вид на массив или вектор
let slice: &[i32] = &numbers[1..4];  // Элементы 1, 2, 3
let all_slice: &[i32] = &numbers;    // Весь массив как срез

// 3. Векторы: динамический размер, память в куче, разобраны выше
let mut vec = vec![1, 2, 3, 4, 5];
vec.push(6);  // Может расти
```

### Срезы как параметры функций
```csharp
// C#: метод работает с массивами
public void ProcessNumbers(int[] numbers)
{
    for (int i = 0; i < numbers.Length; i++)
    {
        Console.WriteLine(numbers[i]);
    }
}

// Работает только с массивами
ProcessNumbers(new int[] { 1, 2, 3 });
```

```rust
// Rust: функция работает с любой последовательностью
fn process_numbers(numbers: &[i32]) {  // Параметр-срез
    for (i, num) in numbers.iter().enumerate() {
        println!("Index {}: {}", i, num);
    }
}

fn main() {
    let array = [1, 2, 3, 4, 5];
    let vec = vec![1, 2, 3, 4, 5];
    
    // Одна функция работает и с тем, и с другим!
    process_numbers(&array);      // Массив как срез
    process_numbers(&vec);        // Вектор как срез
    process_numbers(&vec[1..4]);  // Часть вектора
}
```

### Срезы строк, &str, ещё раз
```rust
// Связь String и &str
fn string_slice_example() {
    let owned = String::from("Hello, World!");
    let slice: &str = &owned[0..5];      // "Hello"
    let slice2: &str = &owned[7..];      // "World!"
    
    println!("{}", slice);   // "Hello"
    println!("{}", slice2);  // "World!"
    
    // Функция принимает любой строковый тип
    print_string("String literal");      // &str
    print_string(&owned);               // String как &str
    print_string(slice);                // срез &str
}

fn print_string(s: &str) {
    println!("{}", s);
}
```

### Современный C#: Span и встроенные массивы

C# ушёл дальше обычных массивов. `Span<T>` даёт типобезопасные виды на непрерывную
память, которые могут жить на стеке, а встроенные массивы из C# 12 дают буферы
фиксированного размера на стеке.

```csharp
// Span<T> в C#: вид на непрерывную память
Span<int> span = stackalloc int[] { 1, 2, 3, 4, 5 };
span[0] = 10;

ReadOnlySpan<char> text = "Hello".AsSpan();

// Метод принимает любой вид на непрерывную память
void ProcessSpan(ReadOnlySpan<int> data)
{
    for (int i = 0; i < data.Length; i++)
        Console.WriteLine(data[i]);
}

// Встроенные массивы, C# 12: буфер фиксированного размера на стеке
[InlineArray(5)]
struct IntBuffer
{
    private int _element;
}
```

```rust
// &[T] и &mut [T] в Rust: заимствованный вид на непрерывную память
let mut array = [1, 2, 3, 4, 5];
let slice: &mut [i32] = &mut array;
slice[0] = 10;

let slice: &[i32] = &array;
let text: &str = "Hello";

// Функция принимает любые последовательные данные
fn process_slice(data: &[i32]) {
    for (i, num) in data.iter().enumerate() {
        println!("Index {}: {}", i, num);
    }
}

// Массивы фиксированного размера, память на стеке
let buffer: [i32; 5] = [0; 5];
```

| C# | Rust |
|----|------|
| `Span<T>`, структура ref, только на стеке | `&mut [T]` и `&[T]`, заимствованный срез |
| `ReadOnlySpan<T>` | `&[T]`, неизменяемый срез |
| `ReadOnlySpan<char>` и `string.AsSpan()` | `&str`, срез строки |
| Структура `[InlineArray(N)]`, C# 12 | `[T; N]`, массив фиксированного размера |
| `stackalloc T[]` со `Span<T>` | `let arr: [T; N] = ...`, локальный массив |

> **Главное:** `&[T]` в Rust объединяет роли `ArraySegment<T>`, `Span<T>` и
> `ReadOnlySpan<T>` из C#: это «толстый» указатель, то есть указатель и длина, который
> работает с массивами, векторами и их частями. Встроенные массивы C# естественно
> соответствуют массивам `[T; N]` в Rust, которые тоже по умолчанию лежат на стеке.

***

## Структуры и классы

Структуры в Rust похожи на классы в C#, но есть важные различия во владении и методах.

```mermaid
graph TD
    subgraph "Класс C#, куча"
        CObj["Заголовок объекта<br/>и указатель на таблицу методов"] --> CFields["Name: ссылка на string<br/>Age: int<br/>Hobbies: ссылка на List"]
        CFields --> CHeap1["#quot;Alice#quot; в куче"]
        CFields --> CHeap2["List&lt;string&gt; в куче"]
    end
    subgraph "Структура Rust, стек"
        RFields["name: String<br/>  ptr | len | cap<br/>age: i32<br/>hobbies: Vec<br/>  ptr | len | cap"]
        RFields --> RHeap1["буфер #quot;Alice#quot; в куче"]
        RFields --> RHeap2["буфер Vec в куче"]
    end

    style CObj fill:#bbdefb,color:#000
    style RFields fill:#c8e6c9,color:#000
```

> **Главное**: классы C# всегда живут в куче за ссылкой. Структуры Rust по умолчанию
> лежат на стеке, а в кучу уходят только данные динамического размера, например
> содержимое `String`. Так исчезают накладные расходы сборки мусора для маленьких
> часто создаваемых объектов.

### Определение класса в C#
```csharp
// Класс C# со свойствами и методами
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
    public List<string> Hobbies { get; set; }
    
    public Person(string name, int age)
    {
        Name = name;
        Age = age;
        Hobbies = new List<string>();
    }
    
    public void AddHobby(string hobby)
    {
        Hobbies.Add(hobby);
    }
    
    public string GetInfo()
    {
        return $"{Name} is {Age} years old";
    }
}
```

### Определение структуры в Rust
```rust
// Структура Rust со связанными функциями и методами
#[derive(Debug)]  // Автоматически реализует трейт Debug
pub struct Person {
    pub name: String,    // Открытое поле
    pub age: u32,        // Открытое поле
    hobbies: Vec<String>, // Закрытое поле, без pub
}

impl Person {
    // Связанная функция, как статический метод
    pub fn new(name: String, age: u32) -> Person {
        Person {
            name,
            age,
            hobbies: Vec::new(),
        }
    }
    
    // Метод, принимает &self, &mut self или self
    pub fn add_hobby(&mut self, hobby: String) {
        self.hobbies.push(hobby);
    }
    
    // Метод с неизменяемым заимствованием
    pub fn get_info(&self) -> String {
        format!("{} is {} years old", self.name, self.age)
    }
    
    // Чтение закрытого поля
    pub fn hobbies(&self) -> &Vec<String> {
        &self.hobbies
    }
}
```

### Создание и применение экземпляров
```csharp
// Создание и применение объекта в C#
var person = new Person("Alice", 30);
person.AddHobby("Reading");
person.AddHobby("Swimming");

Console.WriteLine(person.GetInfo());
Console.WriteLine($"Hobbies: {string.Join(", ", person.Hobbies)}");

// Прямое изменение свойств
person.Age = 31;
```

```rust
// Создание и применение структуры в Rust
let mut person = Person::new("Alice".to_string(), 30);
person.add_hobby("Reading".to_string());
person.add_hobby("Swimming".to_string());

println!("{}", person.get_info());
println!("Hobbies: {:?}", person.hobbies());

// Прямое изменение открытых полей
person.age = 31;

// Вывод всей структуры в режиме отладки
println!("{:?}", person);
```

### Приёмы инициализации структур
```csharp
// Инициализация объекта в C#
var person = new Person("Bob", 25)
{
    Hobbies = new List<string> { "Gaming", "Coding" }
};

// Анонимные типы
var anonymous = new { Name = "Charlie", Age = 35 };
```

```rust
// Инициализация структуры в Rust
let person = Person {
    name: "Bob".to_string(),
    age: 25,
    hobbies: vec!["Gaming".to_string(), "Coding".to_string()],
};

// Синтаксис обновления структуры
let older_person = Person {
    age: 26,
    ..person  // Остальные поля берутся из person, который перемещается!
};

// Кортежные структуры, как анонимные типы
#[derive(Debug)]
struct Point(i32, i32);

let point = Point(10, 20);
println!("Point: ({}, {})", point.0, point.1);
```

***

## Методы и связанные функции

Понимать различие методов и связанных функций важно.

### Виды методов в C#
```csharp
public class Calculator
{
    private int memory = 0;
    
    // Метод экземпляра
    public int Add(int a, int b)
    {
        return a + b;
    }
    
    // Метод экземпляра, использующий состояние
    public void StoreInMemory(int value)
    {
        memory = value;
    }
    
    // Статический метод
    public static int Multiply(int a, int b)
    {
        return a * b;
    }
    
    // Статический фабричный метод
    public static Calculator CreateWithMemory(int initialMemory)
    {
        var calc = new Calculator();
        calc.memory = initialMemory;
        return calc;
    }
}
```

### Виды методов в Rust
```rust
#[derive(Debug)]
pub struct Calculator {
    memory: i32,
}

impl Calculator {
    // Связанная функция, как статический метод: параметра self нет
    pub fn new() -> Calculator {
        Calculator { memory: 0 }
    }
    
    // Связанная функция с параметрами
    pub fn with_memory(initial_memory: i32) -> Calculator {
        Calculator { memory: initial_memory }
    }
    
    // Метод с неизменяемым заимствованием, &self
    pub fn add(&self, a: i32, b: i32) -> i32 {
        a + b
    }
    
    // Метод с изменяемым заимствованием, &mut self
    pub fn store_in_memory(&mut self, value: i32) {
        self.memory = value;
    }
    
    // Метод, забирающий владение, self
    pub fn into_memory(self) -> i32 {
        self.memory  // Calculator израсходован
    }
    
    // Метод чтения значения
    pub fn memory(&self) -> i32 {
        self.memory
    }
}

fn main() {
    // Связанные функции вызываются через ::
    let mut calc = Calculator::new();
    let calc2 = Calculator::with_memory(42);
    
    // Методы вызываются через .
    let result = calc.add(5, 3);
    calc.store_in_memory(result);
    
    println!("Memory: {}", calc.memory());
    
    // Метод, забирающий владение
    let memory_value = calc.into_memory();  // calc больше неприменим
    println!("Final memory: {}", memory_value);
}
```

### Виды получателя метода
```rust
impl Person {
    // &self: неизменяемое заимствование, самый частый случай
    // Нужно, когда данные только читают
    pub fn get_name(&self) -> &str {
        &self.name
    }
    
    // &mut self: изменяемое заимствование
    // Нужно, когда данные изменяют
    pub fn set_name(&mut self, name: String) {
        self.name = name;
    }
    
    // self: забирает владение, реже
    // Нужно, когда структура расходуется
    pub fn consume(self) -> String {
        self.name  // Person перемещён и больше недоступен
    }
}

fn method_examples() {
    let mut person = Person::new("Alice".to_string(), 30);
    
    // Неизменяемое заимствование
    let name = person.get_name();  // person ещё можно использовать
    println!("Name: {}", name);
    
    // Изменяемое заимствование
    person.set_name("Alice Smith".to_string());  // person ещё можно использовать
    
    // Забираем владение
    let final_name = person.consume();  // person больше неприменим
    println!("Final name: {}", final_name);
}
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: скользящее среднее по срезу</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: напишите функцию, которая принимает срез значений `f64` и размер окна,
а возвращает `Vec<f64>` скользящих средних. Например, `[1.0, 2.0, 3.0, 4.0, 5.0]`
с окном 3 даёт `[2.0, 3.0, 4.0]`.

```rust
fn rolling_average(data: &[f64], window: usize) -> Vec<f64> {
    // Ваша реализация
    todo!()
}

fn main() {
    let data = vec![1.0, 2.0, 3.0, 4.0, 5.0];
    let avgs = rolling_average(&data, 3);
    println!("{avgs:?}"); // [2.0, 3.0, 4.0]
}
```

<details>
<summary>🔑 Решение</summary>

```rust
fn rolling_average(data: &[f64], window: usize) -> Vec<f64> {
    data.windows(window)
        .map(|w| w.iter().sum::<f64>() / w.len() as f64)
        .collect()
}

fn main() {
    let data = vec![1.0, 2.0, 3.0, 4.0, 5.0];
    let avgs = rolling_average(&data, 3);
    assert_eq!(avgs, vec![2.0, 3.0, 4.0]);
    println!("{avgs:?}");
}
```

**Главное**: у срезов есть удобные методы вроде `.windows()`, `.chunks()` и `.split()`,
которые заменяют ручную арифметику индексов. В C# для этого применяют
`Enumerable.Range` или LINQ `.Skip().Take()`.

</details>
</details>

<details>
<summary><strong>🏋️ Упражнение: мини-записная книжка</strong> (нажмите, чтобы раскрыть)</summary>

Соберите небольшую записную книжку на структурах, перечислениях и методах:

1. Объявите перечисление `PhoneType { Mobile, Home, Work }`
2. Объявите структуру `Contact` с полями `name: String` и `phones: Vec<(PhoneType, String)>`
3. Реализуйте `Contact::new(name: impl Into<String>) -> Self`
4. Реализуйте `Contact::add_phone(&mut self, kind: PhoneType, number: impl Into<String>)`
5. Реализуйте `Contact::mobile_numbers(&self) -> Vec<&str>`, возвращающую только мобильные номера
6. В `main` создайте контакт, добавьте два телефона и выведите мобильные номера

<details>
<summary>🔑 Решение</summary>

```rust
#[derive(Debug, PartialEq)]
enum PhoneType { Mobile, Home, Work }

#[derive(Debug)]
struct Contact {
    name: String,
    phones: Vec<(PhoneType, String)>,
}

impl Contact {
    fn new(name: impl Into<String>) -> Self {
        Contact { name: name.into(), phones: Vec::new() }
    }

    fn add_phone(&mut self, kind: PhoneType, number: impl Into<String>) {
        self.phones.push((kind, number.into()));
    }

    fn mobile_numbers(&self) -> Vec<&str> {
        self.phones
            .iter()
            .filter(|(kind, _)| *kind == PhoneType::Mobile)
            .map(|(_, num)| num.as_str())
            .collect()
    }
}

fn main() {
    let mut alice = Contact::new("Alice");
    alice.add_phone(PhoneType::Mobile, "+1-555-0100");
    alice.add_phone(PhoneType::Work, "+1-555-0200");
    alice.add_phone(PhoneType::Mobile, "+1-555-0101");

    println!("{}'s mobile numbers: {:?}", alice.name, alice.mobile_numbers());
}
```

</details>
</details>

***
