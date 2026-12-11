## `Vec<T>` и `List<T>`

> **Что вы изучите:** `Vec<T>` и `List<T>`, `HashMap` и `Dictionary`, приёмы безопасного доступа
> и смысл владения для коллекций, в том числе почему Rust возвращает `Option`, а не бросает исключение.
>
> **Сложность:** 🟢 Начальный уровень

`Vec<T>` это аналог `List<T>` из C#, но с семантикой владения.

### `List<T>` в C#
```csharp
// List<T> в C#: ссылочный тип, память в куче
var numbers = new List<int>();
numbers.Add(1);
numbers.Add(2);
numbers.Add(3);

// Передача в метод: ссылка копируется
ProcessList(numbers);
Console.WriteLine(numbers.Count);  // Список всё ещё доступен

void ProcessList(List<int> list)
{
    list.Add(4);  // Изменяет исходный список
    Console.WriteLine($"Count in method: {list.Count}");
}
```

### `Vec<T>` в Rust
```rust
// Vec<T> в Rust: владеемый тип, память в куче
let mut numbers = Vec::new();
numbers.push(1);
numbers.push(2);
numbers.push(3);

// Метод, забирающий владение
process_vec(numbers);
// println!("{:?}", numbers);  // ❌ Ошибка: numbers перемещён

// Метод с заимствованием
let mut numbers = vec![1, 2, 3];  // Макрос vec! для удобства
process_vec_borrowed(&mut numbers);
println!("{:?}", numbers);  // ✅ Всё ещё доступен

fn process_vec(mut vec: Vec<i32>) {  // Забирает владение
    vec.push(4);
    println!("Count in method: {}", vec.len());
    // здесь vec уничтожается
}

fn process_vec_borrowed(vec: &mut Vec<i32>) {  // Изменяемое заимствование
    vec.push(4);
    println!("Count in method: {}", vec.len());
}
```

### Создание и инициализация векторов
```csharp
// Инициализация списка в C#
var numbers = new List<int> { 1, 2, 3, 4, 5 };
var empty = new List<int>();
var sized = new List<int>(10);  // Начальная ёмкость

// Из других коллекций
var fromArray = new List<int>(new[] { 1, 2, 3 });
```

```rust
// Инициализация вектора в Rust
let numbers = vec![1, 2, 3, 4, 5];  // Макрос vec!
let empty: Vec<i32> = Vec::new();   // Для пустого нужна аннотация типа
let sized = Vec::with_capacity(10); // Заранее выделенная ёмкость

// Из итератора
let from_range: Vec<i32> = (1..=5).collect();
let from_array = vec![1, 2, 3];
```

### Сравнение частых операций
```csharp
// Операции со списком C#
var list = new List<int> { 1, 2, 3 };

list.Add(4);                    // Добавить элемент
list.Insert(0, 0);              // Вставить по индексу
list.Remove(2);                 // Удалить первое вхождение
list.RemoveAt(1);               // Удалить по индексу
list.Clear();                   // Удалить все

int first = list[0];            // Доступ по индексу
int count = list.Count;         // Число элементов
bool contains = list.Contains(3); // Проверка наличия
```

```rust
// Операции с вектором Rust
let mut vec = vec![1, 2, 3];

vec.push(4);                    // Добавить элемент
vec.insert(0, 0);               // Вставить по индексу
vec.retain(|&x| x != 2);        // Удалить элементы, функциональный стиль
vec.remove(1);                  // Удалить по индексу
vec.clear();                    // Удалить все

let first = vec[0];             // Доступ по индексу, паника при выходе за границы
let safe_first = vec.get(0);    // Безопасный доступ, возвращает Option<&T>
let count = vec.len();          // Число элементов
let contains = vec.contains(&3); // Проверка наличия
```

### Приёмы безопасного доступа
```csharp
// C#: проверка границ через исключения
public int SafeAccess(List<int> list, int index)
{
    try
    {
        return list[index];
    }
    catch (ArgumentOutOfRangeException)
    {
        return -1;  // Значение по умолчанию
    }
}
```

```rust
// Rust: безопасный доступ через Option
fn safe_access(vec: &[i32], index: usize) -> Option<i32> {
    vec.get(index).copied()  // Возвращает Option<i32>
}

fn main() {
    let vec = vec![1, 2, 3];
    
    // Приёмы безопасного доступа
    match vec.get(10) {
        Some(value) => println!("Value: {}", value),
        None => println!("Index out of bounds"),
    }
    
    // Или через unwrap_or
    let value = vec.get(10).copied().unwrap_or(-1);
    println!("Value: {}", value);
}
```

***

## HashMap и Dictionary

HashMap это аналог `Dictionary<K,V>` из C#.

### Dictionary в C#
```csharp
// Dictionary<TKey, TValue> в C#
var scores = new Dictionary<string, int>
{
    ["Alice"] = 100,
    ["Bob"] = 85,
    ["Charlie"] = 92
};

// Добавление и обновление
scores["Dave"] = 78;
scores["Alice"] = 105;  // Обновление существующего

// Безопасный доступ
if (scores.TryGetValue("Eve", out int score))
{
    Console.WriteLine($"Eve's score: {score}");
}
else
{
    Console.WriteLine("Eve not found");
}

// Перебор
foreach (var kvp in scores)
{
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
}
```

### HashMap в Rust
```rust
use std::collections::HashMap;

// Создание и инициализация HashMap
let mut scores = HashMap::new();
scores.insert("Alice".to_string(), 100);
scores.insert("Bob".to_string(), 85);
scores.insert("Charlie".to_string(), 92);

// Или через итератор
let scores: HashMap<String, i32> = [
    ("Alice".to_string(), 100),
    ("Bob".to_string(), 85),
    ("Charlie".to_string(), 92),
].into_iter().collect();

// Добавление и обновление
let mut scores = scores;  // Делаем изменяемым
scores.insert("Dave".to_string(), 78);
scores.insert("Alice".to_string(), 105);  // Обновление существующего

// Безопасный доступ
match scores.get("Eve") {
    Some(score) => println!("Eve's score: {}", score),
    None => println!("Eve not found"),
}

// Перебор
for (name, score) in &scores {
    println!("{}: {}", name, score);
}
```

### Операции с HashMap
```csharp
// Операции со словарём C#
var dict = new Dictionary<string, int>();

dict["key"] = 42;                    // Вставка или обновление
bool exists = dict.ContainsKey("key"); // Проверка наличия
bool removed = dict.Remove("key");    // Удаление
dict.Clear();                        // Очистка

// Получение со значением по умолчанию
int value = dict.GetValueOrDefault("missing", 0);
```

```rust
use std::collections::HashMap;

// Операции с HashMap в Rust
let mut map = HashMap::new();

map.insert("key".to_string(), 42);   // Вставка или обновление
let exists = map.contains_key("key"); // Проверка наличия
let removed = map.remove("key");      // Удаление, возвращает Option<V>
map.clear();                         // Очистка

// API entry для сложных операций
let mut map = HashMap::new();
map.entry("key".to_string()).or_insert(42);  // Вставить, если нет
map.entry("key".to_string()).and_modify(|v| *v += 1); // Изменить, если есть

// Получение со значением по умолчанию
let value = map.get("missing").copied().unwrap_or(0);
```

### Владение ключами и значениями HashMap
```rust
// Разбираемся с владением в HashMap
fn ownership_example() {
    let mut map = HashMap::new();
    
    // Ключ и значение типа String перемещаются в словарь
    let key = String::from("name");
    let value = String::from("Alice");
    
    map.insert(key, value);
    // println!("{}", key);   // ❌ Ошибка: key перемещён
    // println!("{}", value); // ❌ Ошибка: value перемещён
    
    // Доступ через ссылки
    if let Some(name) = map.get("name") {
        println!("Name: {}", name);  // Заимствуем значение
    }
}

// Ключи типа &str, владение не передаётся
fn string_slice_keys() {
    let mut map = HashMap::new();
    
    map.insert("name", "Alice");     // Ключи и значения &str
    map.insert("age", "30");
    
    // Со строковыми литералами проблем владения нет
    println!("Name exists: {}", map.contains_key("name"));
}
```

***

## Работа с коллекциями

### Приёмы перебора
```csharp
// Приёмы перебора в C#
var numbers = new List<int> { 1, 2, 3, 4, 5 };

// Цикл for с индексом
for (int i = 0; i < numbers.Count; i++)
{
    Console.WriteLine($"Index {i}: {numbers[i]}");
}

// Цикл foreach
foreach (int num in numbers)
{
    Console.WriteLine(num);
}

// Методы LINQ
var doubled = numbers.Select(x => x * 2).ToList();
var evens = numbers.Where(x => x % 2 == 0).ToList();
```

```rust
// Приёмы перебора в Rust
let numbers = vec![1, 2, 3, 4, 5];

// Цикл for с индексом
for (i, num) in numbers.iter().enumerate() {
    println!("Index {}: {}", i, num);
}

// Цикл for по значениям
for num in &numbers {  // Заимствуем каждый элемент
    println!("{}", num);
}

// Методы итераторов, как LINQ
let doubled: Vec<i32> = numbers.iter().map(|x| x * 2).collect();
let evens: Vec<i32> = numbers.iter().filter(|&x| x % 2 == 0).cloned().collect();

// Или эффективнее, через расходующий итератор
let doubled: Vec<i32> = numbers.into_iter().map(|x| x * 2).collect();
```

### Iter, IntoIterator и IterMut
```rust
// Разбираем разные способы перебора
fn iteration_methods() {
    let vec = vec![1, 2, 3, 4, 5];
    
    // 1. iter() заимствует элементы, &T
    for item in vec.iter() {
        println!("{}", item);  // item это &i32
    }
    // vec здесь ещё применим
    
    // 2. into_iter() забирает владение, T
    for item in vec.into_iter() {
        println!("{}", item);  // item это i32
    }
    // vec здесь больше неприменим
    
    let mut vec = vec![1, 2, 3, 4, 5];
    
    // 3. iter_mut() даёт изменяемые заимствования, &mut T
    for item in vec.iter_mut() {
        *item *= 2;  // item это &mut i32
    }
    println!("{:?}", vec);  // [2, 4, 6, 8, 10]
}
```

### Сбор результатов
```csharp
// C#: обработка коллекции с возможными ошибками
public List<int> ParseNumbers(List<string> inputs)
{
    var results = new List<int>();
    foreach (string input in inputs)
    {
        if (int.TryParse(input, out int result))
        {
            results.Add(result);
        }
        // Неверный ввод молча пропускается
    }
    return results;
}
```

```rust
// Rust: явная обработка ошибок через collect
fn parse_numbers(inputs: Vec<String>) -> Result<Vec<i32>, std::num::ParseIntError> {
    inputs.into_iter()
        .map(|s| s.parse::<i32>())  // Возвращает Result<i32, ParseIntError>
        .collect()                  // Собирает в Result<Vec<i32>, ParseIntError>
}

// Вариант: отбрасываем ошибки
fn parse_numbers_filter(inputs: Vec<String>) -> Vec<i32> {
    inputs.into_iter()
        .filter_map(|s| s.parse::<i32>().ok())  // Оставляем только Ok
        .collect()
}

fn main() {
    let inputs = vec!["1".to_string(), "2".to_string(), "invalid".to_string(), "4".to_string()];
    
    // Вариант, который падает на первой ошибке
    match parse_numbers(inputs.clone()) {
        Ok(numbers) => println!("All parsed: {:?}", numbers),
        Err(error) => println!("Parse error: {}", error),
    }
    
    // Вариант, который пропускает ошибки
    let numbers = parse_numbers_filter(inputs);
    println!("Successfully parsed: {:?}", numbers);  // [1, 2, 4]
}
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: из LINQ в итераторы</strong> (нажмите, чтобы раскрыть)</summary>

Переведите этот запрос LINQ на C# в идиоматичные итераторы Rust:

```csharp
var result = students
    .Where(s => s.Grade >= 90)
    .OrderByDescending(s => s.Grade)
    .Select(s => $"{s.Name}: {s.Grade}")
    .Take(3)
    .ToList();
```

Используйте эту структуру:
```rust
struct Student { name: String, grade: u32 }
```

Верните `Vec<String>` из трёх лучших студентов с оценкой не ниже 90 в формате `"Name: Grade"`.

<details>
<summary>🔑 Решение</summary>

```rust
#[derive(Debug)]
struct Student { name: String, grade: u32 }

fn top_students(students: &mut [Student]) -> Vec<String> {
    students.sort_by(|a, b| b.grade.cmp(&a.grade)); // сортировка по убыванию
    students.iter()
        .filter(|s| s.grade >= 90)
        .take(3)
        .map(|s| format!("{}: {}", s.name, s.grade))
        .collect()
}

fn main() {
    let mut students = vec![
        Student { name: "Alice".into(), grade: 95 },
        Student { name: "Bob".into(), grade: 88 },
        Student { name: "Carol".into(), grade: 92 },
        Student { name: "Dave".into(), grade: 97 },
        Student { name: "Eve".into(), grade: 91 },
    ];
    let result = top_students(&mut students);
    assert_eq!(result, vec!["Dave: 97", "Alice: 95", "Carol: 92"]);
    println!("{result:?}");
}
```

**Главное отличие от C#**: итераторы Rust ленивы, как LINQ, но `.sort_by()` работает
сразу и на месте: ленивого `OrderBy` нет. Сначала сортируют, затем выстраивают цепочку
ленивых операций.

</details>
</details>

***
