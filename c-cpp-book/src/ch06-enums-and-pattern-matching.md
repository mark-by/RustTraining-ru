# Типы перечислений в Rust

> **Что вы изучите:** перечисления Rust как размеченные объединения, то есть правильную реализацию объединений с меткой, `match` для полного сопоставления с образцом и то, как перечисления заменяют иерархии классов C++ и объединения с меткой в C, обеспечивая проверки компилятором.

- Перечисления это размеченные объединения: сумма нескольких возможных разных типов с меткой, указывающей конкретный вариант
    - Разработчику на C: перечисления Rust могут нести данные, это правильные объединения с меткой, и компилятор отслеживает, какой вариант активен
    - Разработчику на C++: перечисления Rust похожи на `std::variant`, но с полным сопоставлением, без исключений `std::get` и без обвязки `std::visit`
    - Размер `enum` равен размеру наибольшего возможного типа. Отдельные варианты между собой не связаны и могут иметь совершенно разные типы
    - Типы `enum` это одна из самых мощных возможностей языка: они заменяют целые иерархии классов C++, подробнее в разборах случаев
```rust
fn main() {
    enum Numbers {
        Zero,
        SmallNumber(u8),
        BiggerNumber(u32),
        EvenBiggerNumber(u64),
    }
    let a = Numbers::Zero;
    let b = Numbers::SmallNumber(42);
    let c : Numbers = a; // Можно: тип a это Numbers
    let d : Numbers = b; // Можно: тип b это Numbers
}
```
----
# Оператор match в Rust
- ```match``` в Rust это аналог switch в C, но гораздо мощнее
    - ```match``` служит для сопоставления с образцом по простым типам, ```struct``` и ```enum```
    - Сопоставление обязано быть полным, то есть покрывать все возможные случаи для данного типа. Знак ```_``` служит образцом по умолчанию для всех остальных случаев
    - ```match``` может давать значение, но все ветви ```=>``` должны возвращать значение одного типа

```rust
fn main() {
    let x = 42;
    // Здесь _ покрывает все числа, кроме перечисленных явно
    let is_secret_of_life = match x {
        42 => true, // тип результата логический
        _ => false, // тип результата логический
        // Не скомпилируется: тип результата не логический
        // _ => 0  
    };
    println!("{is_secret_of_life}");
}
```

# Оператор match в Rust
- ```match``` поддерживает диапазоны, логические условия и проверки ```if```
```rust
fn main() {
    let x = 42;
    match x {
        // Запись =41 делает диапазон включающим правый конец
        0..=41 => println!("Less than the secret of life"),
        42 => println!("Secret of life"),
        _ => println!("More than the secret of life"),
    }
    let y = 100;
    match y {
        100 if x == 43 => println!("y is 100% not secret of life"),
        100 if x == 42 => println!("y is 100% secret of life"),
        _ => (),    // Ничего не делаем
    }
}
```

# Оператор match в Rust
- ```match``` и ```enums``` часто применяют вместе
    - Сопоставление может «связать» содержащееся значение с переменной. Если значение не важно, ставьте ```_```
    - Макрос ```matches!``` проверяет конкретный вариант
```rust
fn main() {
    enum Numbers {
        Zero,
        SmallNumber(u8),
        BiggerNumber(u32),
        EvenBiggerNumber(u64),
    }
    let b = Numbers::SmallNumber(42);
    match b {
        Numbers::Zero => println!("Zero"),
        Numbers::SmallNumber(value) => println!("Small number {value}"),
        Numbers::BiggerNumber(_) | Numbers::EvenBiggerNumber(_) => println!("Some BiggerNumber or EvenBiggerNumber"),
    }
    
    // Логическая проверка конкретных вариантов
    if matches!(b, Numbers::Zero | Numbers::SmallNumber(_)) {
        println!("Matched Zero or small number");
    }
}
```

# Оператор match в Rust
- ```match``` умеет сопоставлять с деструктуризацией и со срезами
```rust
fn main() {
    struct Foo {
        x: (u32, bool),
        y: u32
    }
    let f = Foo {x: (42, true), y: 100};
    match f {
        // Значение x связывается с переменной tuple
        Foo{y: 100, x : tuple} => println!("Matched x: {tuple:?}"),
        _ => ()
    }
    let a = [40, 41, 42];
    match a {
        // Последний элемент среза обязан быть 42. Знак @ связывает остаток
        [rest @ .., 42] => println!("{rest:?}"),
        // Первый элемент среза обязан быть 42. Знак @ связывает остаток
        [42, rest @ ..] => println!("{rest:?}"),
        _ => (),
    }
}
```

# Упражнение: сложение и вычитание через match и enum

🟢 **Для начала**

- Напишите функцию, выполняющую арифметические операции над беззнаковыми 64-битными числами
- **Шаг 1**. Объявите перечисление операций:
```rust
enum Operation {
    Add(u64, u64),
    Subtract(u64, u64),
}
```
- **Шаг 2**. Объявите перечисление результата:
```rust
enum CalcResult {
    Ok(u64),                    // Успешный результат
    Invalid(String),            // Сообщение об ошибке для недопустимой операции
}
```
- **Шаг 3**. Реализуйте `calculate(op: Operation) -> CalcResult`
    - Для Add: вернуть Ok(сумма)
    - Для Subtract: вернуть Ok(разность), если первое не меньше второго, иначе Invalid("Underflow")
- **Подсказка**. Примените сопоставление с образцом:
```rust
match op {
    Operation::Add(a, b) => { /* ваш код */ },
    Operation::Subtract(a, b) => { /* ваш код */ },
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
enum Operation {
    Add(u64, u64),
    Subtract(u64, u64),
}

enum CalcResult {
    Ok(u64),
    Invalid(String),
}

fn calculate(op: Operation) -> CalcResult {
    match op {
        Operation::Add(a, b) => CalcResult::Ok(a + b),
        Operation::Subtract(a, b) => {
            if a >= b {
                CalcResult::Ok(a - b)
            } else {
                CalcResult::Invalid("Underflow".to_string())
            }
        }
    }
}

fn main() {
    match calculate(Operation::Add(10, 20)) {
        CalcResult::Ok(result) => println!("10 + 20 = {result}"),
        CalcResult::Invalid(msg) => println!("Error: {msg}"),
    }
    match calculate(Operation::Subtract(5, 10)) {
        CalcResult::Ok(result) => println!("5 - 10 = {result}"),
        CalcResult::Invalid(msg) => println!("Error: {msg}"),
    }
}
// Вывод:
// 10 + 20 = 30
// Error: Underflow
```

</details>

# Связанные методы в Rust
- Блок ```impl``` объявляет методы, связанные с типами вроде ```struct``` и ```enum```
    - Методы могут принимать ```self``` как параметр. По смыслу ```self``` похож на передачу указателя на структуру первым параметром в C или на ```this``` в C++
    - Ссылка на ```self``` бывает неизменяемой по умолчанию, то есть ```&self```, изменяемой ```&mut self``` и передающей владение, то есть ```self```
    - Ключевое слово ```Self``` служит сокращением для самого типа
```rust
struct Point {x: u32, y: u32}
impl Point {
    fn new(x: u32, y: u32) -> Self {
        Point {x, y}
    }
    fn increment_x(&mut self) {
        self.x += 1;
    }
}
fn main() {
    let mut p = Point::new(10, 20);
    p.increment_x();
}
```

# Упражнение: сложение и преобразование точки

🟡 **Средний уровень**: нужно понимать различие перемещения и заимствования по сигнатуре метода
- Реализуйте для ```Point``` такие связанные методы
    - ```add()``` принимает другую ```Point``` и увеличивает x и y на месте, подсказка: применяйте ```&mut self```
    - ```transform()``` расходует существующую ```Point```, подсказка: применяйте ```self```, и возвращает новую ```Point```, возводя x и y в квадрат

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
struct Point { x: u32, y: u32 }

impl Point {
    fn new(x: u32, y: u32) -> Self {
        Point { x, y }
    }
    fn add(&mut self, other: &Point) {
        self.x += other.x;
        self.y += other.y;
    }
    fn transform(self) -> Point {
        Point { x: self.x * self.x, y: self.y * self.y }
    }
}

fn main() {
    let mut p1 = Point::new(2, 3);
    let p2 = Point::new(10, 20);
    p1.add(&p2);
    println!("After add: x={}, y={}", p1.x, p1.y);           // x=12, y=23
    let p3 = p1.transform();
    println!("After transform: x={}, y={}", p3.x, p3.y);     // x=144, y=529
    // p1 больше недоступна: transform() её израсходовал
}
```

</details>

----
