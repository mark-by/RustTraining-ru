## Трейты: интерфейсы Rust

> **Что вы изучите:** трейты и интерфейсы C#, реализации методов по умолчанию, объекты трейтов (`dyn Trait`)
> и границы обобщённых типов (`impl Trait`), выводимые трейты, основные трейты стандартной библиотеки,
> ассоциированные типы и перегрузку операторов через трейты.
>
> **Сложность:** 🟡 Средний уровень

Трейты задают общее поведение, как интерфейсы в C#, но дают больше возможностей.

### Сравнение с интерфейсами C#
```csharp
// Объявление интерфейса в C#
public interface IAnimal
{
    string Name { get; }
    void MakeSound();
    
    // Реализация по умолчанию, C# 8+
    string Describe()
    {
        return $"{Name} makes a sound";
    }
}

// Реализация интерфейса в C#
public class Dog : IAnimal
{
    public string Name { get; }
    
    public Dog(string name)
    {
        Name = name;
    }
    
    public void MakeSound()
    {
        Console.WriteLine("Woof!");
    }
    
    // Можно переопределить реализацию по умолчанию
    public string Describe()
    {
        return $"{Name} is a loyal dog";
    }
}

// Ограничения обобщённых типов
public void ProcessAnimal<T>(T animal) where T : IAnimal
{
    animal.MakeSound();
    Console.WriteLine(animal.Describe());
}
```

### Объявление и реализация трейта в Rust
```rust
// Объявление трейта
trait Animal {
    fn name(&self) -> &str;
    fn make_sound(&self);
    
    // Реализация по умолчанию
    fn describe(&self) -> String {
        format!("{} makes a sound", self.name())
    }
    
    // Реализация по умолчанию через другие методы трейта
    fn introduce(&self) {
        println!("Hi, I'm {}", self.name());
        self.make_sound();
    }
}

// Объявление структуры
#[derive(Debug)]
struct Dog {
    name: String,
    breed: String,
}

impl Dog {
    fn new(name: String, breed: String) -> Dog {
        Dog { name, breed }
    }
}

// Реализация трейта
impl Animal for Dog {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) {
        println!("Woof!");
    }
    
    // Переопределяем реализацию по умолчанию
    fn describe(&self) -> String {
        format!("{} is a loyal {} dog", self.name, self.breed)
    }
}

// Ещё одна реализация
#[derive(Debug)]
struct Cat {
    name: String,
    indoor: bool,
}

impl Animal for Cat {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn make_sound(&self) {
        println!("Meow!");
    }
    
    // Используем describe() по умолчанию
}

// Обобщённая функция с границей трейта
fn process_animal<T: Animal>(animal: &T) {
    animal.make_sound();
    println!("{}", animal.describe());
    animal.introduce();
}

// Несколько границ трейтов
fn process_animal_debug<T: Animal + std::fmt::Debug>(animal: &T) {
    println!("Debug: {:?}", animal);
    process_animal(animal);
}

fn main() {
    let dog = Dog::new("Buddy".to_string(), "Golden Retriever".to_string());
    let cat = Cat { name: "Whiskers".to_string(), indoor: true };
    
    process_animal(&dog);
    process_animal(&cat);
    
    process_animal_debug(&dog);
}
```

### Объекты трейтов и динамическая диспетчеризация
```csharp
// Динамический полиморфизм в C#
public void ProcessAnimals(List<IAnimal> animals)
{
    foreach (var animal in animals)
    {
        animal.MakeSound(); // Динамическая диспетчеризация
        Console.WriteLine(animal.Describe());
    }
}

// Применение
var animals = new List<IAnimal>
{
    new Dog("Buddy"),
    new Cat("Whiskers"),
    new Dog("Rex")
};

ProcessAnimals(animals);
```

```rust
// Объекты трейтов в Rust для динамической диспетчеризации
fn process_animals(animals: &[Box<dyn Animal>]) {
    for animal in animals {
        animal.make_sound(); // Динамическая диспетчеризация
        println!("{}", animal.describe());
    }
}

// Вариант через ссылки
fn process_animal_refs(animals: &[&dyn Animal]) {
    for animal in animals {
        animal.make_sound();
        println!("{}", animal.describe());
    }
}

fn main() {
    // Через Box<dyn Trait>
    let animals: Vec<Box<dyn Animal>> = vec![
        Box::new(Dog::new("Buddy".to_string(), "Golden Retriever".to_string())),
        Box::new(Cat { name: "Whiskers".to_string(), indoor: true }),
        Box::new(Dog::new("Rex".to_string(), "German Shepherd".to_string())),
    ];
    
    process_animals(&animals);
    
    // Через ссылки
    let dog = Dog::new("Buddy".to_string(), "Golden Retriever".to_string());
    let cat = Cat { name: "Whiskers".to_string(), indoor: true };
    
    let animal_refs: Vec<&dyn Animal> = vec![&dog, &cat];
    process_animal_refs(&animal_refs);
}
```

### Выводимые трейты
```rust
// Автоматически выводим частые трейты
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct Person {
    name: String,
    age: u32,
}

// Что при этом создаётся, упрощённо:
impl std::fmt::Debug for Person {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("Person")
            .field("name", &self.name)
            .field("age", &self.age)
            .finish()
    }
}

impl Clone for Person {
    fn clone(&self) -> Self {
        Person {
            name: self.name.clone(),
            age: self.age,
        }
    }
}

impl PartialEq for Person {
    fn eq(&self, other: &Self) -> bool {
        self.name == other.name && self.age == other.age
    }
}

// Применение
fn main() {
    let person1 = Person {
        name: "Alice".to_string(),
        age: 30,
    };
    
    let person2 = person1.clone(); // Трейт Clone
    
    println!("{:?}", person1); // Трейт Debug
    println!("Equal: {}", person1 == person2); // Трейт PartialEq
}
```

### Основные трейты стандартной библиотеки
```rust
use std::collections::HashMap;

// Трейт Display для вывода пользователю
impl std::fmt::Display for Person {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{} (age {})", self.name, self.age)
    }
}

// Трейт From для преобразований
impl From<(String, u32)> for Person {
    fn from((name, age): (String, u32)) -> Self {
        Person { name, age }
    }
}

// Трейт Into реализуется автоматически, когда реализован From
fn create_person() {
    let person: Person = ("Alice".to_string(), 30).into();
    println!("{}", person);
}

// Реализация трейта Iterator
struct PersonIterator {
    people: Vec<Person>,
    index: usize,
}

impl Iterator for PersonIterator {
    type Item = Person;
    
    fn next(&mut self) -> Option<Self::Item> {
        if self.index < self.people.len() {
            let person = self.people[self.index].clone();
            self.index += 1;
            Some(person)
        } else {
            None
        }
    }
}

impl Person {
    fn iterator(people: Vec<Person>) -> PersonIterator {
        PersonIterator { people, index: 0 }
    }
}

fn main() {
    let people = vec![
        Person::from(("Alice".to_string(), 30)),
        Person::from(("Bob".to_string(), 25)),
        Person::from(("Charlie".to_string(), 35)),
    ];
    
    // Применяем свой итератор
    for person in Person::iterator(people.clone()) {
        println!("{}", person); // Использует трейт Display
    }
}
```

***

<details>
<summary><strong>🏋️ Упражнение: система рисования на трейтах</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: реализуйте трейт `Drawable` с методом `area()` и методом `draw()` по умолчанию.
Создайте структуры `Circle` и `Rect`. Напишите функцию, принимающую `&[Box<dyn Drawable>]`
и печатающую суммарную площадь.

<details>
<summary>🔑 Решение</summary>

```rust
use std::f64::consts::PI;

trait Drawable {
    fn area(&self) -> f64;

    fn draw(&self) {
        println!("Drawing shape with area {:.2}", self.area());
    }
}

struct Circle { radius: f64 }
struct Rect   { w: f64, h: f64 }

impl Drawable for Circle {
    fn area(&self) -> f64 { PI * self.radius * self.radius }
}

impl Drawable for Rect {
    fn area(&self) -> f64 { self.w * self.h }
}

fn total_area(shapes: &[Box<dyn Drawable>]) -> f64 {
    shapes.iter().map(|s| s.area()).sum()
}

fn main() {
    let shapes: Vec<Box<dyn Drawable>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Rect { w: 4.0, h: 6.0 }),
        Box::new(Circle { radius: 2.0 }),
    ];
    for s in &shapes { s.draw(); }
    println!("Total area: {:.2}", total_area(&shapes));
}
```

**Главное**:
- `dyn Trait` даёт полиморфизм при работе, как `IDrawable` в C#
- `Box<dyn Trait>` лежит в куче и нужен для коллекций разнородных значений
- Методы по умолчанию работают так же, как методы интерфейса по умолчанию в C# 8 и новее

</details>
</details>

### Ассоциированные типы: трейты с типами-членами

В интерфейсах C# ассоциированных типов нет, а в трейтах Rust есть. Так устроен `Iterator`:

```rust
// У трейта Iterator есть ассоциированный тип Item
trait Iterator {
    type Item;                         // Каждый реализующий задаёт, что такое Item
    fn next(&mut self) -> Option<Self::Item>;
}

struct Counter { max: u32, current: u32 }

impl Iterator for Counter {
    type Item = u32;                   // Этот Counter выдаёт значения u32
    fn next(&mut self) -> Option<u32> {
        if self.current < self.max {
            self.current += 1;
            Some(self.current)
        } else {
            None
        }
    }
}
```

В C# для этого у `IEnumerator<T>` есть параметр типа `T`. Ассоциированные типы Rust
устроены иначе: у `Iterator` *один* тип `Item` на реализацию, а не параметр типа
на уровне трейта. Поэтому границы трейтов проще: `impl Iterator<Item = u32>` против
`IEnumerable<int>` в C#.

### Перегрузка операторов через трейты

В C# вы объявляете `public static MyType operator+(MyType a, MyType b)`. В Rust каждый
оператор соответствует трейту из `std::ops`:

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct Vec2 { x: f64, y: f64 }

impl Add for Vec2 {
    type Output = Vec2;
    fn add(self, rhs: Vec2) -> Vec2 {
        Vec2 { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

let a = Vec2 { x: 1.0, y: 2.0 };
let b = Vec2 { x: 3.0, y: 4.0 };
let c = a + b;  // вызывает <Vec2 as Add>::add(a, b)
```

| C# | Rust | Замечания |
|----|------|-------|
| `operator+` | `impl Add` | `self` по значению, для типов без `Copy` расходуется |
| `operator==` | `impl PartialEq` | Обычно `#[derive(PartialEq)]` |
| `operator<` | `impl PartialOrd` | Обычно `#[derive(PartialOrd)]` |
| `ToString()` | `impl fmt::Display` | Используется в `println!("{}", x)` |
| Неявное преобразование | Аналога нет | В Rust неявных преобразований нет, применяйте `From` и `Into` |

### Согласованность: правило сироты

Реализовать трейт можно, только если вы владеете либо трейтом, либо типом. Это не даёт
появиться конфликтующим реализациям в разных крейтах:

```rust
// ✅ Можно: MyType ваш
impl Display for MyType { ... }

// ✅ Можно: MyTrait ваш
impl MyTrait for String { ... }

// ❌ ОШИБКА: ни Display, ни String вам не принадлежат
impl Display for String { ... }
```

В C# такого ограничения нет: любой код может добавить методы расширения к любому типу,
и это приводит к неоднозначности.

<!-- ch10.0a: impl Trait и стратегии диспетчеризации -->
## `impl Trait`: возврат трейта без упаковки

Интерфейс C# можно всегда использовать как тип возврата. В Rust возврат трейта требует
решения: статическая диспетчеризация через `impl Trait` или динамическая через `dyn Trait`.

### `impl Trait` в позиции аргумента, краткая форма обобщённого типа
```rust
// Эти две записи равносильны:
fn print_animal(animal: &impl Animal) { animal.make_sound(); }
fn print_animal<T: Animal>(animal: &T)  { animal.make_sound(); }

// impl Trait это просто синтаксический сахар для параметра обобщённого типа
// Компилятор создаёт отдельную копию для каждого конкретного типа, мономорфизация
```

### `impl Trait` в позиции возврата, главное отличие
```rust
// Возвращаем итератор, не раскрывая конкретный тип
fn even_squares(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit)
        .filter(|n| n % 2 == 0)
        .map(|n| n * n)
}
// Вызывающий видит «некоторый тип, реализующий Iterator<Item = u32>»
// Настоящий тип (Filter<Map<Range<u32>, ...>>) не имеет имени, и impl Trait это решает.

fn main() {
    for n in even_squares(20) {
        print!("{n} ");
    }
    // Вывод: 0 4 16 36 64 100 144 196 256 324
}
```

```csharp
// C#: возврат интерфейса, всегда динамическая диспетчеризация и объект итератора в куче
public IEnumerable<int> EvenSquares(int limit) =>
    Enumerable.Range(0, limit)
        .Where(n => n % 2 == 0)
        .Select(n => n * n);
// Тип возврата скрывает конкретный итератор за интерфейсом IEnumerable
// В отличие от Box<dyn Trait> в Rust, C# не упаковывает явно: выделение делает среда выполнения
```

### Возврат замыканий: `impl Fn` и `Box<dyn Fn>`
```rust
// Возвращаем замыкание: назвать его тип НЕЛЬЗЯ, поэтому impl Fn необходим
fn make_adder(x: i32) -> impl Fn(i32) -> i32 {
    move |y| x + y
}

let add5 = make_adder(5);
println!("{}", add5(3)); // 8

// Если нужно условно возвращать РАЗНЫЕ замыкания, нужен Box:
fn choose_op(add: bool) -> Box<dyn Fn(i32, i32) -> i32> {
    if add {
        Box::new(|a, b| a + b)
    } else {
        Box::new(|a, b| a * b)
    }
}
// impl Trait требует ОДИН конкретный тип, а разные замыкания это разные типы
```

```csharp
// C#: делегаты справляются естественно, всегда с выделением в куче
Func<int, int> MakeAdder(int x) => y => x + y;
Func<int, int, int> ChooseOp(bool add) => add ? (a, b) => a + b : (a, b) => a * b;
```

### Выбор диспетчеризации: `impl Trait`, `dyn Trait` и обобщённые типы

Это архитектурное решение, с которым разработчик на C# в Rust сталкивается сразу.
Полное руководство:

```mermaid
graph TD
    START["Функция принимает или возвращает<br/>тип на основе трейта?"]
    POSITION["Это аргумент или возврат?"]
    ARG_SAME["Все вызовы передают<br/>один и тот же тип?"]
    RET_SINGLE["Всегда возвращается<br/>один конкретный тип?"]
    COLLECTION["Хранится в коллекции<br/>или в поле структуры?"]

    GENERIC["Берите обобщённые типы<br/><code>fn foo&lt;T: Trait&gt;(x: T)</code>"]
    IMPL_ARG["Берите impl Trait<br/><code>fn foo(x: impl Trait)</code>"]
    IMPL_RET["Берите impl Trait<br/><code>fn foo() -> impl Trait</code>"]
    DYN_BOX["Берите Box&lt;dyn Trait&gt;<br/>динамическая диспетчеризация"]
    DYN_REF["Берите &dyn Trait<br/>заимствованная динамическая диспетчеризация"]

    START --> POSITION
    POSITION -->|Аргумент| ARG_SAME
    POSITION -->|Возврат| RET_SINGLE
    ARG_SAME -->|"Да, синтаксический сахар"| IMPL_ARG
    ARG_SAME -->|"Сложные границы или несколько применений"| GENERIC
    RET_SINGLE -->|Да| IMPL_RET
    RET_SINGLE -->|"Нет, типы зависят от условий"| DYN_BOX
    RET_SINGLE -->|"Разнородная коллекция"| COLLECTION
    COLLECTION -->|"Во владении"| DYN_BOX
    COLLECTION -->|"Заимствованные"| DYN_REF

    style GENERIC fill:#c8e6c9,color:#000
    style IMPL_ARG fill:#c8e6c9,color:#000
    style IMPL_RET fill:#c8e6c9,color:#000
    style DYN_BOX fill:#fff3e0,color:#000
    style DYN_REF fill:#fff3e0,color:#000
```

| Подход | Диспетчеризация | Выделение памяти | Когда применять |
|----------|----------|------------|-------------|
| `fn foo<T: Trait>(x: T)` | Статическая, мономорфизация | Стек | Несколько границ, нужен турбо-синтаксис, тип применяется повторно |
| `fn foo(x: impl Trait)` | Статическая, мономорфизация | Стек | Простые границы, чище синтаксис, разовые параметры |
| `fn foo() -> impl Trait` | Статическая | Стек | Один конкретный тип возврата, итераторы, замыкания |
| `fn foo() -> Box<dyn Trait>` | Динамическая, таблица методов | **Куча** | Разные типы возврата, объекты трейтов в коллекциях |
| `&dyn Trait` и `&mut dyn Trait` | Динамическая, таблица методов | Без выделения | Заимствованные разнородные ссылки, параметры функций |

```rust
// Итог: от самого быстрого к самому гибкому
fn static_dispatch(x: impl Display)             { /* быстрее всех, без выделения */ }
fn generic_dispatch<T: Display + Clone>(x: T)    { /* быстрее всех, несколько границ */ }
fn dynamic_dispatch(x: &dyn Display)             { /* поиск в таблице методов, без выделения */ }
fn boxed_dispatch(x: Box<dyn Display>)           { /* поиск в таблице методов и выделение в куче */ }
```

***
