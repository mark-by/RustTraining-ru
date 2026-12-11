# Обобщённые типы в Rust

> **Что вы изучите:** параметры обобщённых типов, мономорфизацию, то есть обобщения без затрат, границы трейтов и сравнение обобщений Rust с шаблонами C++: сообщения об ошибках понятнее, а SFINAE нет.

- Обобщения позволяют повторно применять один алгоритм или структуру данных к разным типам
    - Параметр обобщения записывают идентификатором в ```<>```, например ```<T>```. Имя может быть любым допустимым, но ради краткости его обычно делают коротким
    - Компилятор выполняет мономорфизацию при компиляции: для каждого встречающегося ```T``` создаётся отдельный тип
```rust
// Возвращает кортеж типа <T> из left и right типа <T>
fn pick<T>(x: u32, left: T, right: T) -> (T, T) {
   if x == 42 {
    (left, right) 
   } else {
    (right, left)
   }
}
fn main() {
    let a = pick(42, true, false);
    let b = pick(42, "hello", "world");
    println!("{a:?}, {b:?}");
}
```

# Обобщённые типы в Rust
- Обобщения применимы и к типам данных, и к связанным методам. Реализацию можно специализировать под конкретный ```<T>```, например ```f32``` вместо ```u32```
```rust
#[derive(Debug)] // Обсудим позже
struct Point<T> {
    x : T,
    y : T,
}
impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point {x, y}
    }
    fn set_x(&mut self, x: T) {
         self.x = x;       
    }
    fn set_y(&mut self, y: T) {
         self.y = y;       
    }
}
impl Point<f32> {
    fn is_secret(&self) -> bool {
        self.x == 42.0
    }    
}
fn main() {
    let mut p = Point::new(2, 4); // i32
    let q = Point::new(2.0, 4.0); // f32
    p.set_x(42);
    p.set_y(43);
    println!("{p:?} {q:?} {}", q.is_secret());
}
```

# Упражнение: обобщённые типы

🟢 **Для начала**
- Измените тип ```Point``` так, чтобы у x и y были разные типы, ```T``` и ```U```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
#[derive(Debug)]
struct Point<T, U> {
    x: T,
    y: U,
}

impl<T, U> Point<T, U> {
    fn new(x: T, y: U) -> Self {
        Point { x, y }
    }
}

fn main() {
    let p1 = Point::new(42, 3.14);        // Point<i32, f64>
    let p2 = Point::new("hello", true);   // Point<&str, bool>
    let p3 = Point::new(1u8, 1000u64);    // Point<u8, u64>
    println!("{p1:?}");
    println!("{p2:?}");
    println!("{p3:?}");
}
// Вывод:
// Point { x: 42, y: 3.14 }
// Point { x: "hello", y: true }
// Point { x: 1, y: 1000 }
```

</details>

### Сочетание трейтов и обобщённых типов
- Трейты задают ограничения на обобщённые типы
- Ограничение записывают через ```:``` после параметра обобщения или через ```where```. Пример ниже объявляет обобщённую функцию ```get_area```, которая принимает любой тип ```T```, если он реализует трейт ```ComputeArea```
```rust
    trait ComputeArea {
        fn area(&self) -> u64;
    }
    fn get_area<T: ComputeArea>(t: &T) -> u64 {
        t.area()
    }
```
- [▶ Попробуйте в Rust Playground](https://play.rust-lang.org/)

### Сочетание трейтов и обобщённых типов
- Ограничений трейтов может быть несколько
```rust
trait Fish {}
trait Mammal {}
struct Shark;
struct Whale;
impl Fish for Shark {}
impl Fish for Whale {}
impl Mammal for Whale {}
fn only_fish_and_mammals<T: Fish + Mammal>(_t: &T) {}
fn main() {
    let w = Whale {};
    only_fish_and_mammals(&w);
    let _s = Shark {};
    // Не скомпилируется
    only_fish_and_mammals(&_s);
}
```

### Ограничения трейтов в типах данных
- Ограничения трейтов сочетаются с обобщениями в типах данных
- В примере ниже объявлен трейт ```PrintDescription``` и обобщённая ```struct``` ```Shape``` с полем, ограниченным этим трейтом
```rust
trait PrintDescription {
    fn print_description(&self);
}
struct Shape<S: PrintDescription> {
    shape: S,
}
// Обобщённая реализация Shape для любого типа с трейтом PrintDescription
impl<S: PrintDescription> Shape<S> {
    fn print(&self) {
        self.shape.print_description();
    }
}
```
- [▶ Попробуйте в Rust Playground](https://play.rust-lang.org/)

# Упражнение: ограничения трейтов и обобщённые типы

🟡 **Средний уровень**
- Реализуйте ```struct``` с обобщённым полем ```cipher```, реализующим ```CipherText```
```rust
trait CipherText {
    fn encrypt(&self);
}
// СДЕЛАТЬ
//struct Cipher<>

```
- Затем реализуйте метод ```encrypt``` в блоке ```impl``` структуры, который вызывает ```encrypt``` у ```cipher```
```rust
// СДЕЛАТЬ
impl for Cipher<> {}
```
- Затем реализуйте ```CipherText``` у двух структур, ```CipherOne``` и ```CipherTwo```; хватит ```println()```. Создайте ```CipherOne``` и ```CipherTwo``` и вызовите их через ```Cipher```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
trait CipherText {
    fn encrypt(&self);
}

struct Cipher<T: CipherText> {
    cipher: T,
}

impl<T: CipherText> Cipher<T> {
    fn encrypt(&self) {
        self.cipher.encrypt();
    }
}

struct CipherOne;
struct CipherTwo;

impl CipherText for CipherOne {
    fn encrypt(&self) {
        println!("CipherOne encryption applied");
    }
}

impl CipherText for CipherTwo {
    fn encrypt(&self) {
        println!("CipherTwo encryption applied");
    }
}

fn main() {
    let c1 = Cipher { cipher: CipherOne };
    let c2 = Cipher { cipher: CipherTwo };
    c1.encrypt();
    c2.encrypt();
}
// Вывод:
// CipherOne encryption applied
// CipherTwo encryption applied
```

</details>

### Типовое состояние и обобщённые типы в Rust
- Типы Rust позволяют проверять переходы конечного автомата при *компиляции*
    - Рассмотрим ```Drone``` с двумя состояниями, ```Idle``` и ```Flying```. В состоянии ```Idle``` разрешён только метод ```takeoff()```. В состоянии ```Flying``` разрешён ```land()```
    
- Один подход: смоделировать автомат так
```rust
enum DroneState {
    Idle,
    Flying
}
struct Drone {x: u64, y: u64, z: u64, state: DroneState}  // x, y, z это координаты
```
- Это требует множества проверок при работе, чтобы обеспечить семантику автомата; [▶ попробуйте](https://play.rust-lang.org/), чтобы понять почему

### Типовое состояние и обобщённые типы
- Обобщения позволяют проверять автомат при *компиляции*. Для этого нужен особый обобщённый тип ```PhantomData<T>```
- ```PhantomData<T>``` это маркерный тип ```нулевого размера```. Здесь он представляет состояния ```Idle``` и ```Flying```, но при работе занимает ```ноль``` байт
- Заметьте, что методы ```takeoff``` и ```land``` принимают ```self```. Это называется ```расходованием``` значения, в отличие от ```&self```, то есть заимствования. После вызова ```takeoff()``` у ```Drone<Idle>``` можно получить только ```Drone<Flying>```, и наоборот
```rust
struct Drone<T> {x: u64, y: u64, z: u64, state: PhantomData<T> }
impl Drone<Idle> {
    fn takeoff(self) -> Drone<Flying> {...}
}
impl Drone<Flying> {
    fn land(self) -> Drone<Idle> { ...}
}
```
    - [▶ Попробуйте в Rust Playground](https://play.rust-lang.org/)

### Типовое состояние и обобщённые типы
- Главное:
    - Состояния задают структурами нулевого размера
    - Состояние ```T``` складывают с ```PhantomData<T>```, тоже нулевого размера
    - Реализовать методы для конкретного шага автомата теперь просто: блок ```impl State<T>```
    - Для перехода между состояниями применяйте метод, расходующий ```self```
    - Так получаются абстракции ```нулевой стоимости```. Компилятор проверяет автомат при компиляции, и вызвать методы не в том состоянии невозможно

### Приём сборщика в Rust
- Расходование ```self``` удобно в приёме сборщика
- Рассмотрим конфигурацию GPIO с несколькими десятками выводов. Вывод можно настроить на высокий или низкий уровень, по умолчанию низкий
```rust
#[derive(default)]
enum PinState {
    #[default]
    Low,
    High,
} 
#[derive(default)]
struct GPIOConfig {
    pin0: PinState,
    pin1: PinState
    ... 
}
```
- Приём сборщика позволяет собирать конфигурацию GPIO цепочкой вызовов; [▶ попробуйте](https://play.rust-lang.org/)
