# Трейты в Rust

> **Что вы изучите:** трейты: ответ Rust на интерфейсы, абстрактные базовые классы и перегрузку операторов. Вы научитесь объявлять трейты, реализовывать их для своих типов и выбирать между динамической диспетчеризацией (`dyn Trait`) и статической через обобщённые типы. Разработчику на C++: трейты заменяют виртуальные функции, CRTP и концепты. Разработчику на C: трейты это структурированный способ полиморфизма в Rust.

- Трейты Rust похожи на интерфейсы других языков
    - Трейты объявляют методы, которые обязаны определить реализующие их типы.
```rust
fn main() {
    trait Pet {
        fn speak(&self);
    }
    struct Cat;
    struct Dog;
    impl Pet for Cat {
        fn speak(&self) {
            println!("Meow");
        }
    }
    impl Pet for Dog {
        fn speak(&self) {
            println!("Woof!")
        }
    }
    let c = Cat{};
    let d = Dog{};
    c.speak();  // Между Cat и Dog нет отношения «является»
    d.speak(); // Между Cat и Dog нет отношения «является»
}
```

## Трейты, концепты и интерфейсы C++

### Наследование в C++ и трейты в Rust

```cpp
// C++: полиморфизм через наследование
class Animal {
public:
    virtual void speak() = 0;  // Чистая виртуальная функция
    virtual ~Animal() = default;
};

class Cat : public Animal {  // «Cat ЯВЛЯЕТСЯ Animal»
public:
    void speak() override {
        std::cout << "Meow" << std::endl;
    }
};

void make_sound(Animal* animal) {  // Полиморфизм при работе
    animal->speak();  // Вызов виртуальной функции
}
```

```rust
// Rust: композиция вместо наследования, через трейты
trait Animal {
    fn speak(&self);
}

struct Cat;  // Cat НЕ Animal, но РЕАЛИЗУЕТ поведение Animal

impl Animal for Cat {  // «Cat МОЖЕТ вести себя как Animal»
    fn speak(&self) {
        println!("Meow");
    }
}

fn make_sound<T: Animal>(animal: &T) {  // Полиморфизм при компиляции
    animal.speak();  // Прямой вызов функции, без затрат
}
```

```mermaid
graph TD
    subgraph "Иерархия объектов C++"
        CPP_ANIMAL["Animal<br/>(абстрактный базовый класс)"]
        CPP_CAT["Cat : public Animal<br/>(отношение «является»)"]
        CPP_DOG["Dog : public Animal<br/>(отношение «является»)"]
        
        CPP_ANIMAL --> CPP_CAT
        CPP_ANIMAL --> CPP_DOG
        
        CPP_VTABLE["Таблица виртуальных функций<br/>(диспетчеризация при работе)"]
        CPP_HEAP["Часто требует<br/>выделения в куче"]
        CPP_ISSUES["[ERROR] Глубокие деревья наследования<br/>[ERROR] Ромбовидная проблема<br/>[ERROR] Накладные расходы при работе<br/>[ERROR] Жёсткая связанность"]
    end
    
    subgraph "Композиция на трейтах в Rust"
        RUST_TRAIT["trait Animal<br/>(описание поведения)"]
        RUST_CAT["struct Cat<br/>(только данные)"]
        RUST_DOG["struct Dog<br/>(только данные)"]
        
        RUST_CAT -.->|"impl Animal for Cat<br/>(поведение «может»)"| RUST_TRAIT
        RUST_DOG -.->|"impl Animal for Dog<br/>(поведение «может»)"| RUST_TRAIT
        
        RUST_STATIC["Статическая диспетчеризация<br/>(при компиляции)"]
        RUST_STACK["Возможно размещение<br/>на стеке"]
        RUST_BENEFITS["[OK] Иерархии наследования нет<br/>[OK] Несколько реализаций трейтов<br/>[OK] Нет затрат при работе<br/>[OK] Слабая связанность"]
    end
    
    style CPP_ISSUES fill:#ff6b6b,color:#000
    style RUST_BENEFITS fill:#91e5a3,color:#000
    style CPP_VTABLE fill:#ffa07a,color:#000
    style RUST_STATIC fill:#91e5a3,color:#000
```

### Границы трейтов и ограничения обобщённых типов

```rust
use std::fmt::Display;
use std::ops::Add;

// Аналог шаблона C++, но менее ограниченный
// template<typename T>
// T add_and_print(T a, T b) {
//     // Нет гарантии, что T поддерживает + и вывод
//     return a + b;  // Может отказать при компиляции
// }

// Rust: явные границы трейтов
fn add_and_print<T>(a: T, b: T) -> T 
where 
    T: Display + Add<Output = T> + Copy,
{
    println!("Adding {} + {}", a, b);  // Трейт Display
    a + b  // Трейт Add
}
```

```mermaid
graph TD
    subgraph "Развитие ограничений обобщённых типов"
        UNCONSTRAINED["fn process&lt;T&gt;(data: T)<br/>[ERROR] T может быть чем угодно"]
        SINGLE_BOUND["fn process&lt;T: Display&gt;(data: T)<br/>[OK] T обязан реализовать Display"]
        MULTI_BOUND["fn process&lt;T&gt;(data: T)<br/>where T: Display + Clone + Debug<br/>[OK] Несколько требований"]
        
        UNCONSTRAINED --> SINGLE_BOUND
        SINGLE_BOUND --> MULTI_BOUND
    end
    
    subgraph "Синтаксис границ трейтов"
        INLINE["fn func&lt;T: Trait&gt;(param: T)"]
        WHERE_CLAUSE["fn func&lt;T&gt;(param: T)<br/>where T: Trait"]
        IMPL_PARAM["fn func(param: impl Trait)"]
        
        COMPARISON["Inline: простые случаи<br/>Where: сложные границы<br/>impl: короткий синтаксис"]
    end
    
    subgraph "Что делает компилятор"
        GENERIC_FUNC["Обобщённая функция<br/>с границами трейтов"]
        TYPE_CHECK["Компилятор проверяет<br/>реализации трейтов"]
        MONOMORPH["Мономорфизация<br/>(создание отдельных версий)"]
        OPTIMIZED["Полностью оптимизированный<br/>машинный код"]
        
        GENERIC_FUNC --> TYPE_CHECK
        TYPE_CHECK --> MONOMORPH
        MONOMORPH --> OPTIMIZED
        
        EXAMPLE["add_and_print::&lt;i32&gt;<br/>add_and_print::&lt;f64&gt;<br/>(создаются отдельные функции)"]
        MONOMORPH --> EXAMPLE
    end
    
    style UNCONSTRAINED fill:#ff6b6b,color:#000
    style SINGLE_BOUND fill:#ffa07a,color:#000
    style MULTI_BOUND fill:#91e5a3,color:#000
    style OPTIMIZED fill:#91e5a3,color:#000
```

### Перегрузка операторов в C++ и трейты `std::ops` в Rust

В C++ операторы перегружают свободными функциями или методами со специальными именами:
`operator+`, `operator<<`, `operator[]` и так далее. В Rust каждый оператор соответствует
трейту из `std::ops`, а вывод использует `std::fmt`. Вы **реализуете трейт** вместо функции
с магическим именем.

#### Рядом: оператор `+`

```cpp
// C++: перегрузка оператора методом или свободной функцией
struct Vec2 {
    double x, y;
    Vec2 operator+(const Vec2& rhs) const {
        return {x + rhs.x, y + rhs.y};
    }
};

Vec2 a{1.0, 2.0}, b{3.0, 4.0};
Vec2 c = a + b;  // вызывает a.operator+(b)
```

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct Vec2 { x: f64, y: f64 }

impl Add for Vec2 {
    type Output = Vec2;                     // Ассоциированный тип: результат сложения
    fn add(self, rhs: Vec2) -> Vec2 {
        Vec2 { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

let a = Vec2 { x: 1.0, y: 2.0 };
let b = Vec2 { x: 3.0, y: 4.0 };
let c = a + b;  // вызывает <Vec2 as Add>::add(a, b)
println!("{c:?}"); // Vec2 { x: 4.0, y: 6.0 }
```

#### Главные отличия от C++

| Свойство | C++ | Rust |
|--------|-----|------|
| **Механизм** | Функции с магическими именами, `operator+` | Реализация трейта, `impl Add for T` |
| **Как найти** | Поиск по `operator+` или чтение заголовка | Реализации трейтов видны в среде разработки |
| **Тип результата** | Свободный выбор | Задан ассоциированным типом `Output` |
| **Получатель** | Обычно `const T&`, то есть заимствование | По умолчанию `self` по значению, то есть перемещение |
| **Симметрия** | Можно написать `impl operator+(int, Vec2)` | Нужно `impl Add<Vec2> for i32`, действуют правила согласованности |
| **Вывод через `<<`** | `operator<<(ostream&, T)` для любого потока | `impl fmt::Display for T`: одна каноническая форма |

#### Особенность передачи `self` по значению

В Rust `Add::add(self, rhs)` принимает `self` **по значению**. Для типов `Copy`, как `Vec2`
выше, это нормально: компилятор копирует. Но для типов без `Copy` оператор `+` **расходует**
операнды:

```rust
let s1 = String::from("hello ");
let s2 = String::from("world");
let s3 = s1 + &s2;  // s1 ПЕРЕМЕЩЁН в s3!
// println!("{s1}");  // ❌ Ошибка компиляции: значение применено после перемещения
println!("{s2}");     // ✅ s2 было только заимствовано через &s2
```

Поэтому `String + &str` работает, а `&str + &str` нет: `Add` реализован только для
`String + &str`, где левая `String` расходуется, чтобы использовать её буфер. В C++ аналога
нет: `std::string::operator+` всегда создаёт новую строку.

#### Полное соответствие операторов C++ и трейтов Rust

| Оператор C++ | Трейт Rust | Замечания |
|-------------|-----------|-------|
| `operator+` | `std::ops::Add` | Ассоциированный тип `Output` |
| `operator-` | `std::ops::Sub` | |
| `operator*` | `std::ops::Mul` | Не разыменование, за него отвечает `Deref` |
| `operator/` | `std::ops::Div` | |
| `operator%` | `std::ops::Rem` | |
| `operator-`, унарный | `std::ops::Neg` | |
| `operator!` и `operator~` | `std::ops::Not` | Rust применяет `!` и для логического, и для побитового НЕ; оператора `~` нет |
| `operator&`, `\|`, `^` | `BitAnd`, `BitOr`, `BitXor` | |
| `operator<<` и `>>`, сдвиг | `Shl`, `Shr` | Не потоковый вывод! |
| `operator+=` | `std::ops::AddAssign` | Принимает `&mut self`, а не `self` |
| `operator[]` | `std::ops::Index` и `IndexMut` | Возвращает `&Output` и `&mut Output` |
| `operator()` | `Fn`, `FnMut`, `FnOnce` | Их реализуют замыкания; `impl Fn` напрямую писать нельзя |
| `operator==` | `PartialEq` и `Eq` | В `std::cmp`, не в `std::ops` |
| `operator<` | `PartialOrd` и `Ord` | В `std::cmp` |
| `operator<<`, поток | `fmt::Display` | `println!("{}", x)` |
| `operator<<`, отладка | `fmt::Debug` | `println!("{:?}", x)` |
| `operator bool` | Прямого аналога нет | Применяйте `impl From<T> for bool` или метод `.is_empty()` |
| `operator T()`, неявное преобразование | Неявных преобразований нет | Применяйте трейты `From` и `Into`, явно |

#### Ограничения: что Rust не даёт

1. **Неявных преобразований нет**: `operator int()` в C++ даёт молчаливые и неожиданные приведения. В Rust неявных операторов преобразования нет: применяйте `From` и `Into` и вызывайте `.into()` явно.
2. **Перегрузки `&&` и `||` нет**: в C++ она разрешена и ломает семантику сокращённого вычисления. В Rust её нет.
3. **Перегрузки `=` нет**: присваивание всегда перемещение или копирование, его нельзя определить самому. Составное присваивание вроде `+=` перегружается через `AddAssign` и подобные.
4. **Перегрузки `,` нет**: в C++ есть `operator,()`, одна из самых известных ловушек. В Rust её нет.
5. **Перегрузки `&` нет**: ещё одна ловушка C++, ради которой существует `std::addressof`. В Rust `&` всегда означает заимствование.
6. **Правила согласованности**: реализовать `Add<Чужой>` можно только для своего типа, а `Add<Свой>` для чужого. Реализовать `Add<Чужой>` для чужого нельзя. Так не бывает конфликтующих определений операторов в разных крейтах.

> **Итог**: в C++ перегрузка операторов мощна, но почти не ограничена: перегрузить можно почти всё, включая запятую и взятие адреса, а неявные преобразования срабатывают молча. Rust даёт ту же выразительность для арифметики и сравнений через трейты, но **не позволяет исторически опасные перегрузки** и требует явных преобразований.

----
# Трейты в Rust
- Реализовать свой трейт можно даже для встроенных типов, например u32. Но либо трейт, либо тип должен принадлежать крейту
```rust
trait IsSecret {
  fn is_secret(&self);
}
// Трейт IsSecret принадлежит крейту, поэтому можно
impl IsSecret for u32 {
  fn is_secret(&self) {
      if *self == 42 {
          println!("Is secret of life");
      }
  }
}

fn main() {
  42u32.is_secret();
  43u32.is_secret();
}
```


# Трейты в Rust
- Трейты поддерживают наследование интерфейсов и реализации по умолчанию
```rust
trait Animal {
  // Реализация по умолчанию
  fn is_mammal(&self) -> bool {
    true
  }
}
trait Feline : Animal {
  // Реализация по умолчанию
  fn is_feline(&self) -> bool {
    true
  }
}

struct Cat;
// Применяем реализации по умолчанию. Заметьте: каждый трейт надтрейта реализуют отдельно
impl Feline for Cat {}
impl Animal for Cat {}
fn main() {
  let c = Cat{};
  println!("{} {}", c.is_mammal(), c.is_feline());
}
```
----
# Упражнение: реализация трейта Logger

🟡 **Средний уровень**

- Реализуйте трейт ```Log``` с единственным методом log(), принимающим u64
    - Реализуйте два разных журнала, ```SimpleLogger``` и ```ComplexLogger```, оба с трейтом ```Log```. Один должен печатать «Simple logger» и значение ```u64```, второй «Complex logger» и значение ```u64```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
trait Log {
    fn log(&self, value: u64);
}

struct SimpleLogger;
struct ComplexLogger;

impl Log for SimpleLogger {
    fn log(&self, value: u64) {
        println!("Simple logger: {value}");
    }
}

impl Log for ComplexLogger {
    fn log(&self, value: u64) {
        println!("Complex logger: {value} (hex: 0x{value:x}, binary: {value:b})");
    }
}

fn main() {
    let simple = SimpleLogger;
    let complex = ComplexLogger;
    simple.log(42);
    complex.log(42);
}
// Вывод:
// Simple logger: 42
// Complex logger: 42 (hex: 0x2a, binary: 101010)
```

</details>

----
# Ассоциированные типы трейтов в Rust
```rust
#[derive(Debug)]
struct Small(u32);
#[derive(Debug)]
struct Big(u32);
trait Double {
    type T;
    fn double(&self) -> Self::T;
}

impl Double for Small {
    type T = Big;
    fn double(&self) -> Self::T {
        Big(self.0 * 2)
    }
}
fn main() {
    let a = Small(42);
    println!("{:?}", a.double());
}
```

# Реализация трейтов в Rust
- Запись ```impl``` вместе с трейтом принимает любой тип, реализующий трейт
```rust
trait Pet {
    fn speak(&self);
}
struct Dog {}
struct Cat {}
impl Pet for Dog {
    fn speak(&self) {println!("Woof!")}
}
impl Pet for Cat {
    fn speak(&self) {println!("Meow")}
}
fn pet_speak(p: &impl Pet) {
    p.speak();
}
fn main() {
    let c = Cat {};
    let d = Dog {};
    pet_speak(&c);
    pet_speak(&d);
}
```

# Реализация трейтов в Rust
- Запись ```impl``` можно применять и в типе возврата
```rust
trait Pet {}
struct Dog;
struct Cat;
impl Pet for Cat {}
impl Pet for Dog {}
fn cat_as_pet() -> impl Pet {
    let c = Cat {};
    c
}
fn dog_as_pet() -> impl Pet {
    let d = Dog {};
    d
}
fn main() {
    let p = cat_as_pet();
    let d = dog_as_pet();
}
```
----
# Динамические трейты в Rust
- Динамические трейты позволяют вызывать поведение трейта, не зная конкретный тип. Это называется ```стиранием типов```
```rust
trait Pet {
    fn speak(&self);
}
struct Dog {}
struct Cat {x: u32}
impl Pet for Dog {
    fn speak(&self) {println!("Woof!")}
}
impl Pet for Cat {
    fn speak(&self) {println!("Meow")}
}
fn pet_speak(p: &dyn Pet) {
    p.speak();
}
fn main() {
    let c = Cat {x: 42};
    let d = Dog {};
    pet_speak(&c);
    pet_speak(&d);
}
```
----

## Что выбирать: `impl Trait`, `dyn Trait` или перечисление

Все три подхода дают полиморфизм, но с разными издержками:

| Подход | Диспетчеризация | Производительность | Разнородные коллекции? | Когда применять |
|----------|----------|-------------|---------------------------|-------------|
| `impl Trait` и обобщённые типы | Статическая, мономорфизация | Без затрат: встраивается при компиляции | Нет: на каждое место свой конкретный тип | Выбор по умолчанию: аргументы функций и типы возврата |
| `dyn Trait` | Динамическая, таблица методов | Небольшие расходы на вызов, около одного разыменования | Да: `Vec<Box<dyn Trait>>` | Смешанные типы в одной коллекции, расширяемость по образцу расширений |
| `enum` | `match` | Без затрат: варианты известны при компиляции | Да, но только известные варианты | Когда набор вариантов **закрыт** и известен при компиляции |

```rust
trait Shape {
    fn area(&self) -> f64;
}
struct Circle { radius: f64 }
struct Rect { w: f64, h: f64 }
impl Shape for Circle { fn area(&self) -> f64 { std::f64::consts::PI * self.radius * self.radius } }
impl Shape for Rect   { fn area(&self) -> f64 { self.w * self.h } }

// Статическая диспетчеризация: компилятор создаёт отдельный код для каждого типа
fn print_area(s: &impl Shape) { println!("{}", s.area()); }

// Динамическая диспетчеризация: одна функция работает с любым Shape за указателем
fn print_area_dyn(s: &dyn Shape) { println!("{}", s.area()); }

// Перечисление: закрытый набор, трейт не нужен
enum ShapeEnum { Circle(f64), Rect(f64, f64) }
impl ShapeEnum {
    fn area(&self) -> f64 {
        match self {
            ShapeEnum::Circle(r) => std::f64::consts::PI * r * r,
            ShapeEnum::Rect(w, h) => w * h,
        }
    }
}
```

> **Разработчику на C++:** `impl Trait` похож на шаблоны C++ (мономорфизация, без затрат). `dyn Trait` похож на виртуальные функции C++ (диспетчеризация через таблицу методов). Перечисления Rust с `match` похожи на `std::variant` с `std::visit`, но полное сопоставление проверяет компилятор.

> **Практическое правило**: начинайте с `impl Trait`, то есть со статической диспетчеризации. `dyn Trait` берите только для разнородных коллекций или когда конкретный тип при компиляции неизвестен. Перечисление берите, когда все варианты принадлежат вам.
