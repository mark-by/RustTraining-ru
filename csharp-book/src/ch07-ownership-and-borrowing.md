## Как устроено владение

> **Что вы изучите:** систему владения Rust: почему `let s2 = s1` делает `s1` недействительным, в отличие от копирования ссылок в C#,
> три правила владения, типы `Copy` и `Move`, заимствование через `&` и `&mut`,
> а также как проверка заимствований заменяет сборку мусора.
>
> **Сложность:** 🟡 Средний уровень

Владение это самая необычная особенность Rust и главный сдвиг понятий для разработчика
на C#. Разберём его шаг за шагом.

### Модель памяти C#, повторение
```csharp
// C#: автоматическое управление памятью
public void ProcessData()
{
    var data = new List<int> { 1, 2, 3, 4, 5 };
    ProcessList(data);
    // data здесь всё ещё доступен
    Console.WriteLine(data.Count);  // Работает
    
    // Сборщик мусора всё уберёт, когда ссылок не останется
}

public void ProcessList(List<int> list)
{
    list.Add(6);  // Изменяет исходный список
}
```

### Правила владения в Rust
1. **У каждого значения ровно один владелец**, если вы не перешли к общему владению через `Rc<T>` или `Arc<T>`, см. [Умные указатели](ch07-3-smart-pointers-beyond-single-ownership.md)
2. **Когда владелец выходит из области видимости, значение уничтожается**, очистка детерминирована, см. [Drop](ch07-3-smart-pointers-beyond-single-ownership.md#drop-аналог-idisposable)
3. **Владение можно передать, то есть переместить**

```rust
// Rust: явное управление владением
fn process_data() {
    let data = vec![1, 2, 3, 4, 5];  // data владеет вектором
    process_list(data);              // Владение перемещено в функцию
    // println!("{:?}", data);       // ❌ Ошибка: data здесь больше не владелец
}

fn process_list(mut list: Vec<i32>) {  // теперь list владеет вектором
    list.push(6);
    // здесь list уничтожается при выходе из функции
}
```

### Что значит «перемещение» для разработчика на C#
```csharp
// C#: ссылки копируются, объекты остаются на месте
// Так работают только ссылочные типы, то есть классы;
// значимые типы вроде struct ведут себя иначе
var original = new List<int> { 1, 2, 3 };
var reference = original;  // Обе переменные указывают на один объект
original.Add(4);
Console.WriteLine(reference.Count);  // 4: тот же объект
```

```rust
// Rust: владение передаётся
let original = vec![1, 2, 3];
let moved = original;       // Владение передано
// println!("{:?}", original);  // ❌ Ошибка: original больше не владеет данными
println!("{:?}", moved);    // ✅ Работает: moved теперь владелец
```

### Типы Copy и типы перемещения
```rust
// Типы Copy, как значимые типы в C#, копируются, а не перемещаются
let x = 5;        // i32 реализует Copy
let y = x;        // x скопирован в y
println!("{}", x); // ✅ Работает: x остаётся годным

// Типы перемещения, как ссылочные типы в C#, перемещаются, а не копируются
let s1 = String::from("hello");  // String не реализует Copy
let s2 = s1;                     // s1 перемещён в s2
// println!("{}", s1);           // ❌ Ошибка: s1 больше не годен
```

### Практический пример: обмен значениями
```csharp
// C#: простой обмен ссылками
public void SwapLists(ref List<int> a, ref List<int> b)
{
    var temp = a;
    a = b;
    b = temp;
}
```

```rust
// Rust: обмен с учётом владения
fn swap_vectors(a: &mut Vec<i32>, b: &mut Vec<i32>) {
    std::mem::swap(a, b);  // Встроенная функция обмена
}

// Или вручную
fn manual_swap() {
    let mut a = vec![1, 2, 3];
    let mut b = vec![4, 5, 6];
    
    let temp = a;  // Перемещаем a в temp
    a = b;         // Перемещаем b в a
    b = temp;      // Перемещаем temp в b
    
    println!("a: {:?}, b: {:?}", a, b);
}
```

***

## Основы заимствования

Заимствование похоже на получение ссылки в C#, но с гарантиями безопасности
при компиляции.

### Ссылочные параметры в C#
```csharp
// C#: параметры ref и out
public void ModifyValue(ref int value)
{
    value += 10;
}

public void ReadValue(in int value)  // ссылка только для чтения
{
    Console.WriteLine(value);
}

public bool TryParse(string input, out int result)
{
    return int.TryParse(input, out result);
}
```

### Заимствование в Rust
```rust
// Rust: заимствование через & и &mut
fn modify_value(value: &mut i32) {  // Изменяемое заимствование
    *value += 10;
}

fn read_value(value: &i32) {        // Неизменяемое заимствование
    println!("{}", value);
}

fn main() {
    let mut x = 5;
    
    read_value(&x);      // Заимствуем неизменяемо
    modify_value(&mut x); // Заимствуем изменяемо
    
    println!("{}", x);   // x всё ещё здесь владелец
}
```

### Правила заимствования, проверяются при компиляции
```rust
fn borrowing_rules() {
    let mut data = vec![1, 2, 3];
    
    // Правило 1. Несколько неизменяемых заимствований допустимы
    let r1 = &data;
    let r2 = &data;
    println!("{:?} {:?}", r1, r2);  // ✅ Работает
    
    // Правило 2. Одновременно только одно изменяемое заимствование
    let r3 = &mut data;
    // let r4 = &mut data;  // ❌ Ошибка: дважды изменяемо заимствовать нельзя
    // let r5 = &data;      // ❌ Ошибка: неизменяемо заимствовать при изменяемом нельзя
    
    r3.push(4);  // Применяем изменяемое заимствование
    // здесь r3 выходит из области видимости
    
    // Правило 3. После окончания заимствований можно заимствовать снова
    let r6 = &data;  // ✅ Теперь работает
    println!("{:?}", r6);
}
```

### C# и Rust: безопасность ссылок
```csharp
// C#: возможны ошибки при работе
public class ReferenceSafety
{
    private List<int> data = new List<int>();
    
    public List<int> GetData() => data;  // Возвращает ссылку на внутренние данные
    
    public void UnsafeExample()
    {
        var reference = GetData();
        
        // Здесь другой поток может изменить data!
        Thread.Sleep(1000);
        
        // reference может стать негодной или изменённой
        reference.Add(42);  // Возможна гонка
    }
}
```

```rust
// Rust: безопасность при компиляции
pub struct SafeContainer {
    data: Vec<i32>,
}

impl SafeContainer {
    // Возвращаем неизменяемое заимствование: вызывающий не может изменить
    // Лучше &[i32], чем &Vec<i32>: принимайте самый широкий тип
    pub fn get_data(&self) -> &[i32] {
        &self.data
    }
    
    // Возвращаем изменяемое заимствование: исключительный доступ гарантирован
    pub fn get_data_mut(&mut self) -> &mut Vec<i32> {
        &mut self.data
    }
}

fn safe_example() {
    let mut container = SafeContainer { data: vec![1, 2, 3] };
    
    let reference = container.get_data();
    // container.get_data_mut();  // ❌ Ошибка: изменяемо заимствовать при неизменяемом нельзя
    
    println!("{:?}", reference);  // Применяем неизменяемую ссылку
    // здесь reference выходит из области видимости
    
    let mut_reference = container.get_data_mut();  // ✅ Теперь можно
    mut_reference.push(4);
}
```

***

## Семантика перемещения

### Значимые и ссылочные типы в C#
```csharp
// C#: значимые типы копируются
struct Point
{
    public int X { get; set; }
    public int Y { get; set; }
}

var p1 = new Point { X = 1, Y = 2 };
var p2 = p1;  // Копия
p2.X = 10;
Console.WriteLine(p1.X);  // Всё ещё 1

// C#: ссылочные типы делят объект
var list1 = new List<int> { 1, 2, 3 };
var list2 = list1;  // Копия ссылки
list2.Add(4);
Console.WriteLine(list1.Count);  // 4: тот же объект
```

### Семантика перемещения в Rust
```rust
// Rust: перемещение по умолчанию для типов без Copy
#[derive(Debug)]
struct Point {
    x: i32,
    y: i32,
}

fn move_example() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1;  // Перемещение, не копия
    // println!("{:?}", p1);  // ❌ Ошибка: p1 перемещён
    println!("{:?}", p2);    // ✅ Работает
}

// Чтобы разрешить копирование, реализуйте трейт Copy
#[derive(Debug, Copy, Clone)]
struct CopyablePoint {
    x: i32,
    y: i32,
}

fn copy_example() {
    let p1 = CopyablePoint { x: 1, y: 2 };
    let p2 = p1;  // Копия, потому что реализован Copy
    println!("{:?}", p1);  // ✅ Работает
    println!("{:?}", p2);  // ✅ Работает
}
```

### Когда значения перемещаются
```rust
fn demonstrate_moves() {
    let s = String::from("hello");
    
    // 1. Перемещение при присваивании
    let s2 = s;  // s перемещён в s2
    
    // 2. Перемещение при вызове функции
    take_ownership(s2);  // s2 перемещён в функцию
    
    // 3. Перемещение при возврате из функции
    let s3 = give_ownership();  // Значение возврата перемещено в s3
    
    println!("{}", s3);  // s3 годен
}

fn take_ownership(s: String) {
    println!("{}", s);
    // здесь s уничтожается
}

fn give_ownership() -> String {
    String::from("yours")  // Владение перемещено вызывающему
}
```

### Как избежать перемещений через заимствование
```rust
fn demonstrate_borrowing() {
    let s = String::from("hello");
    
    // Заимствуем вместо перемещения
    let len = calculate_length(&s);  // s заимствован
    println!("'{}' has length {}", s, len);  // s всё ещё годен
}

fn calculate_length(s: &String) -> usize {
    s.len()  // s не во владении, поэтому не уничтожается
}
```

***

## Управление памятью: сборка мусора и RAII

### Сборка мусора в C#
```csharp
// C#: автоматическое управление памятью
public class Person
{
    public string Name { get; set; }
    public List<string> Hobbies { get; set; } = new List<string>();
    
    public void AddHobby(string hobby)
    {
        Hobbies.Add(hobby);  // Память выделяется автоматически
    }
    
    // Явная очистка не нужна: этим занят сборщик мусора,
    // но для ресурсов есть шаблон IDisposable
}

using var file = new FileStream("data.txt", FileMode.Open);
// 'using' гарантирует вызов Dispose()
```

### Владение и RAII в Rust
```rust
// Rust: управление памятью при компиляции
pub struct Person {
    name: String,
    hobbies: Vec<String>,
}

impl Person {
    pub fn add_hobby(&mut self, hobby: String) {
        self.hobbies.push(hobby);  // Управление памятью отслеживается при компиляции
    }
    
        // Трейт Drop реализуется автоматически: очистка гарантирована
    // Сравните с IDisposable в C#:
    //   C#:   using var file = new FileStream(...)    // Dispose() вызывается в конце using
    //   Rust: let file = File::open(...)?             // drop() вызывается в конце области, 'using' не нужен
}

// RAII: получение ресурса есть инициализация
{
    let file = std::fs::File::open("data.txt")?;
    // Файл закрывается автоматически, когда 'file' выходит из области видимости
    // Оператор 'using' не нужен: это делает система типов
}
```

```mermaid
graph TD
    subgraph "Управление памятью в C#"
        CS_ALLOC["Выделение объекта<br/>new Person()"]
        CS_HEAP["Управляемая куча"]
        CS_REF["Ссылки указывают в кучу"]
        CS_GC_CHECK["Сборщик мусора периодически ищет<br/>недостижимые объекты"]
        CS_SWEEP["Сборка с отметкой<br/>и очисткой"]
        CS_PAUSE["[ERROR] Паузы сборщика мусора"]
        
        CS_ALLOC --> CS_HEAP
        CS_HEAP --> CS_REF
        CS_REF --> CS_GC_CHECK
        CS_GC_CHECK --> CS_SWEEP
        CS_SWEEP --> CS_PAUSE
        
        CS_ISSUES["[ERROR] Неопределённое время очистки<br/>[ERROR] Давление на память<br/>[ERROR] Сложность финализации<br/>[OK] Просто применять"]
    end
    
    subgraph "Система владения Rust"
        RUST_ALLOC["Создание значения<br/>Person { ... }"]
        RUST_OWNER["Один владелец<br/>на стеке или в куче"]
        RUST_BORROW["Система заимствования<br/>&T, &mut T"]
        RUST_SCOPE["Очистка по области видимости<br/>трейт Drop"]
        RUST_COMPILE["Проверка при компиляции"]
        
        RUST_ALLOC --> RUST_OWNER
        RUST_OWNER --> RUST_BORROW
        RUST_BORROW --> RUST_SCOPE
        RUST_SCOPE --> RUST_COMPILE
        
        RUST_BENEFITS["[OK] Детерминированная очистка<br/>[OK] Ноль затрат при работе<br/>[OK] Утечек памяти нет<br/>[ERROR] Кривая обучения"]
    end
    
    style CS_ISSUES fill:#ffebee,color:#000
    style RUST_BENEFITS fill:#e8f5e8,color:#000
    style CS_PAUSE fill:#ffcdd2,color:#000
    style RUST_COMPILE fill:#c8e6c9,color:#000
```

***

<details>
<summary><strong>🏋️ Упражнение: исправьте ошибки проверки заимствований</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: в каждом отрывке ниже есть ошибка проверки заимствований. Исправьте их,
не меняя вывод.

```rust
// 1. Перемещение перед применением
fn problem_1() {
    let name = String::from("Alice");
    let greeting = format!("Hello, {name}!");
    let upper = name.to_uppercase();  // подсказка: заимствуйте, а не перемещайте
    println!("{greeting} — {upper}");
}

// 2. Пересечение изменяемого и неизменяемого заимствований
fn problem_2() {
    let mut numbers = vec![1, 2, 3];
    let first = &numbers[0];
    numbers.push(4);            // подсказка: измените порядок операций
    println!("first = {first}");
}

// 3. Возврат ссылки на локальное значение
fn problem_3() -> String {
    let s = String::from("hello");
    s   // подсказка: возвращайте значение во владении, а не &str
}
```

<details>
<summary>🔑 Решение</summary>

```rust
// 1. format! уже заимствует аргументы, поэтому исправление в том,
//    что format! принимает ссылку. Исходный код на самом деле компилируется!
//    Но если было бы `let greeting = name;`, то исправление такое:
fn solution_1() {
    let name = String::from("Alice");
    let greeting = format!("Hello, {}!", &name); // заимствование
    let upper = name.to_uppercase();             // name всё ещё годен
    println!("{greeting} — {upper}");
}

// 2. Примените неизменяемое заимствование до изменяемой операции:
fn solution_2() {
    let mut numbers = vec![1, 2, 3];
    let first = numbers[0]; // копируем значение i32, тип Copy
    numbers.push(4);
    println!("first = {first}");
}

// 3. Возвращаем String во владении, это уже правильный приём:
fn solution_3() -> String {
    let s = String::from("hello");
    s // владение передано вызывающему, приём верный
}
```

**Главное**:
- `format!()` заимствует аргументы и не перемещает их
- Примитивные типы вроде `i32` реализуют `Copy`, поэтому индексный доступ копирует значение
- Возврат значения во владении передаёт владение вызывающему: проблем с временами жизни нет

</details>
</details>
