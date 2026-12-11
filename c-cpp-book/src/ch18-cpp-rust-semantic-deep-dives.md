## Глубокое сравнение семантики C++ и Rust

> **Что вы изучите:** подробные соответствия для понятий C++, у которых нет очевидного аналога в Rust: четыре именованных приведения типов, SFINAE и ограничения трейтов, CRTP и связанные типы, а также другие частые места трения при переводе.

Разделы ниже сопоставляют понятия C++, у которых нет очевидного соответствия один к одному
в Rust. Именно на этих различиях программисты C++ часто спотыкаются при переводе.

### Иерархия приведения типов: четыре приведения C++ и их аналоги в Rust

В C++ четыре именованных приведения типов. Rust заменяет их другими, более явными механизмами:

```cpp
// Иерархия приведений в C++
int i = static_cast<int>(3.14);            // 1. Числовое приведение, вверх по иерархии
Derived* d = dynamic_cast<Derived*>(base); // 2. Приведение вниз при работе
int* p = const_cast<int*>(cp);              // 3. Снятие const
auto* raw = reinterpret_cast<char*>(&obj); // 4. Переинтерпретация битов
```

| Приведение в C++ | Аналог в Rust | Безопасность | Замечания |
|----------|----------------|--------|-------|
| `static_cast`, числовое | Ключевое слово `as` | Безопасно, но может усечь или обернуть | `let i = 3.14_f64 as i32;` даёт 3, дробная часть отброшена |
| `static_cast`, числовое с проверкой | `From` и `Into` | Безопасно, проверяется при компиляции | `let i: i32 = 42_u8.into();` только расширяет |
| `static_cast`, числовое с возможной ошибкой | `TryFrom` и `TryInto` | Безопасно, возвращает `Result` | `let i: u8 = 300_u16.try_into()?;` вернёт Err |
| `dynamic_cast`, приведение вниз | `match` по перечислению или `Any::downcast_ref` | Безопасно | Сопоставление с образцом для перечислений, `Any` для трейт-объектов |
| `const_cast` | Аналога нет | | В безопасном коде Rust нельзя превратить `&` в `&mut`. Для внутренней изменяемости применяйте `Cell` и `RefCell` |
| `reinterpret_cast` | `std::mem::transmute` | **Требует `unsafe`** | Переинтерпретирует биты. Почти всегда это ошибка: берите `from_le_bytes()` и подобное |

```rust
// Аналоги в Rust:

// 1. Числовые приведения: предпочитайте From и Into вместо `as`
let widened: u32 = 42_u8.into();             // Расширение без ошибок, всегда предпочтительно
let truncated = 300_u16 as u8;                // ⚠ Даёт 44! Потеря данных без предупреждения
let checked: Result<u8, _> = 300_u16.try_into(); // Err: безопасное преобразование с проверкой

// 2. Приведение вниз: перечисление, предпочтительно, или Any при стирании типа
use std::any::Any;

fn handle_any(val: &dyn Any) {
    if let Some(s) = val.downcast_ref::<String>() {
        println!("Got string: {s}");
    } else if let Some(n) = val.downcast_ref::<i32>() {
        println!("Got int: {n}");
    }
}

// 3. Вместо const_cast: внутренняя изменяемость, без unsafe
use std::cell::Cell;
struct Sensor {
    read_count: Cell<u32>,  // Изменяем через &self
}
impl Sensor {
    fn read(&self) -> f64 {
        self.read_count.set(self.read_count.get() + 1); // &self, а не &mut self
        42.0
    }
}

// 4. Вместо reinterpret_cast: transmute, нужен почти никогда
// Берите безопасные варианты:
let bytes: [u8; 4] = 0x12345678_u32.to_ne_bytes();  // ✅ Безопасно
let val = u32::from_ne_bytes(bytes);                   // ✅ Безопасно
// unsafe { std::mem::transmute::<u32, [u8; 4]>(val) } // ❌ Не делайте так
```

> **Правило**: в идиоматичном Rust `as` встречается редко: для расширения берите `From` и `Into`,
> для сужения `TryFrom` и `TryInto`. `transmute` применяйте в исключительных случаях.
> У `const_cast` аналога нет, потому что типы внутренней изменяемости делают его ненужным.

---

### Препроцессор: `cfg`, возможности и `macro_rules!`

C++ сильно опирается на препроцессор для условной компиляции, констант и генерации кода.
Rust заменяет всё это полноценными средствами языка.

#### Константы `#define` вместо `const` и `const fn`

```cpp
// C++
#define MAX_RETRIES 5
#define BUFFER_SIZE (1024 * 64)
#define SQUARE(x) ((x) * (x))  // Макрос: текстовая подстановка без проверки типов
```

```rust
// Rust: типы проверяются, область видимости есть, текстовой подстановки нет
const MAX_RETRIES: u32 = 5;
const BUFFER_SIZE: usize = 1024 * 64;
const fn square(x: u32) -> u32 { x * x }  // Вычисляется при компиляции

// Применимо в контекстах констант:
const AREA: u32 = square(12);  // Вычислено при компиляции
static BUFFER: [u8; BUFFER_SIZE] = [0; BUFFER_SIZE];
```

#### `#ifdef` и `#if` вместо `#[cfg()]` и `cfg!()`

```cpp
// C++
#ifdef DEBUG
    log_verbose("Step 1 complete");
#endif

#if defined(LINUX) && !defined(ARM)
    use_x86_path();
#else
    use_generic_path();
#endif
```

```rust
// Rust: условная компиляция через атрибуты
#[cfg(debug_assertions)]
fn log_verbose(msg: &str) { eprintln!("[VERBOSE] {msg}"); }

#[cfg(not(debug_assertions))]
fn log_verbose(_msg: &str) { /* в готовой сборке этот код отбрасывается */ }

// Сочетание условий:
#[cfg(all(target_os = "linux", target_arch = "x86_64"))]
fn use_x86_path() { /* ... */ }

#[cfg(not(all(target_os = "linux", target_arch = "x86_64")))]
fn use_generic_path() { /* ... */ }

// Проверка при работе: условие всё равно известно при компиляции, но применимо в выражениях
if cfg!(target_os = "windows") {
    println!("Running on Windows");
}
```

#### Возможности в `Cargo.toml`

```toml
# Cargo.toml: заменяет #ifdef FEATURE_FOO
[features]
default = ["json"]
json = ["dep:serde_json"]       # Необязательная зависимость
verbose-logging = []            # Флаг без дополнительной зависимости
gpu-support = ["dep:cuda-sys"]  # Необязательная поддержка GPU
```

```rust
// Условный код по возможностям:
#[cfg(feature = "json")]
pub fn parse_config(data: &str) -> Result<Config, Error> {
    serde_json::from_str(data).map_err(Error::from)
}

#[cfg(feature = "verbose-logging")]
macro_rules! verbose {
    ($($arg:tt)*) => { eprintln!("[VERBOSE] {}", format!($($arg)*)); }
}
#[cfg(not(feature = "verbose-logging"))]
macro_rules! verbose {
    ($($arg:tt)*) => { }; // Не даёт ничего
}
```

#### `#define MACRO(x)` вместо `macro_rules!`

```cpp
// C++: текстовая подстановка, в ней легко ошибиться
#define DIAG_CHECK(cond, msg) \
    do { if (!(cond)) { log_error(msg); return false; } } while(0)
```

```rust
// Rust: гигиенично, типы проверяются, работа идёт с деревом синтаксиса
macro_rules! diag_check {
    ($cond:expr, $msg:expr) => {
        if !($cond) {
            log_error($msg);
            return Err(DiagError::CheckFailed($msg.to_string()));
        }
    };
}

fn run_test() -> Result<(), DiagError> {
    diag_check!(temperature < 85.0, "GPU too hot");
    diag_check!(voltage > 0.8, "Rail voltage too low");
    Ok(())
}
```

| Препроцессор C++ | Аналог в Rust | Преимущество |
|-----------------|----------------|-----------|
| `#define PI 3.14` | `const PI: f64 = 3.14;` | Тип известен, область видимости есть, видно в отладчике |
| `#define MAX(a,b) ((a)>(b)?(a):(b))` | `macro_rules!` или обобщённая `fn max<T: Ord>` | Нет ошибок двойного вычисления |
| `#ifdef DEBUG` | `#[cfg(debug_assertions)]` | Проверяет компилятор, опечатка не пройдёт |
| `#ifdef FEATURE_X` | `#[cfg(feature = "x")]` | Возможностями управляет Cargo, он учитывает зависимости |
| `#include "header.h"` | `mod module;` и `use module::Item;` | Нет защиты от повторного включения и циклических включений |
| `#pragma once` | Не нужен | Каждый файл `.rs` это модуль, он включается ровно один раз |

---

### Заголовочные файлы и `#include` вместо модулей и `use`

В C++ модель компиляции строится на текстовом включении:

```cpp
// widget.h: каждая единица трансляции, которая применяет Widget, включает этот файл
#pragma once
#include <string>
#include <vector>

class Widget {
public:
    Widget(std::string name);
    void activate();
private:
    std::string name_;
    std::vector<int> data_;
};
```

```cpp
// widget.cpp: отдельное определение
#include "widget.h"
Widget::Widget(std::string name) : name_(std::move(name)) {}
void Widget::activate() { /* ... */ }
```

В Rust **нет заголовочных файлов, предварительных объявлений и защиты от повторного включения**:

```rust
// src/widget.rs: объявление и определение в одном файле
pub struct Widget {
    name: String,         // По умолчанию закрыто
    data: Vec<i32>,
}

impl Widget {
    pub fn new(name: String) -> Self {
        Widget { name, data: Vec::new() }
    }
    pub fn activate(&self) { /* ... */ }
}
```

```rust
// src/main.rs: подключаем по пути модуля
mod widget;  // Указываем компилятору включить src/widget.rs
use widget::Widget;

fn main() {
    let w = Widget::new("sensor".to_string());
    w.activate();
}
```

| C++ | Rust | Чем лучше |
|-----|------|-----------------|
| `#include "foo.h"` | `mod foo;` в родителе и `use foo::Item;` | Нет текстового включения, нет нарушений правила одного определения |
| `#pragma once` и защита от повторного включения | Не нужны | Каждый файл `.rs` это модуль, он компилируется один раз |
| Предварительные объявления | Не нужны | Компилятор видит весь крейт, порядок не важен |
| `class Foo;`, неполный тип | Не нужен | Нет разделения на объявление и определение |
| Файлы `.h` и `.cpp` для каждого класса | Один файл `.rs` | Нет расхождений между объявлением и определением |
| `using namespace std;` | `use std::collections::HashMap;` | Всегда явно, глобальное пространство имён не засоряется |
| Вложенное `namespace a::b` | Вложенные `mod a { mod b { } }` или файл `a/b.rs` | Дерево модулей повторяет дерево файлов |

---

### `friend` и управление доступом вместо видимости модулей

В C++ ключевое слово `friend` открывает конкретным классам или функциям доступ к закрытым
членам. В Rust слова `friend` нет: **видимость задаётся на уровне модуля**:

```cpp
// C++
class Engine {
    friend class Car;   // Car видит закрытые члены
    int rpm_;
    void set_rpm(int r) { rpm_ = r; }
public:
    int rpm() const { return rpm_; }
};
```

```rust
// Rust: элементы одного модуля видят все поля, friend не нужен
mod vehicle {
    pub struct Engine {
        rpm: u32,  // Закрыто для модуля, а не для структуры
    }

    impl Engine {
        pub fn new() -> Self { Engine { rpm: 0 } }
        pub fn rpm(&self) -> u32 { self.rpm }
    }

    pub struct Car {
        engine: Engine,
    }

    impl Car {
        pub fn new() -> Self { Car { engine: Engine::new() } }
        pub fn accelerate(&mut self) {
            self.engine.rpm = 3000; // ✅ Тот же модуль: прямой доступ к полю
        }
        pub fn rpm(&self) -> u32 {
            self.engine.rpm  // ✅ Тот же модуль: закрытое поле читается
        }
    }
}

fn main() {
    let mut car = vehicle::Car::new();
    car.accelerate();
    // car.engine.rpm = 9000;  // ❌ Ошибка компиляции: поле `engine` закрыто
    println!("RPM: {}", car.rpm()); // ✅ Открытый метод Car
}
```

| Доступ в C++ | Аналог в Rust | Область |
|-----------|----------------|-------|
| `private` | По умолчанию, без слова | Только внутри того же модуля |
| `protected` | Прямого аналога нет | Берите `pub(super)` для доступа из родительского модуля |
| `public` | `pub` | Доступно везде |
| `friend class Foo` | Поместить `Foo` в тот же модуль | Видимость на уровне модуля заменяет friend |
| — | `pub(crate)` | Видно внутри крейта, но не внешним зависимостям |
| — | `pub(super)` | Видно только родительскому модулю |
| — | `pub(in crate::path)` | Видно внутри указанного поддерева модулей |

> **Главное**: в C++ закрытость задаётся для класса, в Rust для модуля. Значит доступом
> управляет выбор модуля: типы в одном модуле свободно видят закрытые поля друг друга.

---

### `volatile` вместо атомарных операций и `read_volatile`/`write_volatile`

В C++ `volatile` запрещает компилятору убирать чтения и записи. Обычно его применяют для
регистров оборудования в отображённой памяти. **В Rust ключевого слова `volatile` нет.**

```cpp
// C++: volatile для регистров оборудования
volatile uint32_t* const GPIO_REG = reinterpret_cast<volatile uint32_t*>(0x4002'0000);
*GPIO_REG = 0x01;              // Запись не убирается оптимизатором
uint32_t val = *GPIO_REG;     // Чтение не убирается оптимизатором
```

```rust
// Rust: явные операции volatile, только в небезопасном коде
use std::ptr;

const GPIO_REG: *mut u32 = 0x4002_0000 as *mut u32;

// Безопасность: GPIO_REG это годный адрес ввода-вывода в отображённой памяти
unsafe {
    ptr::write_volatile(GPIO_REG, 0x01);   // Запись не убирается оптимизатором
    let val = ptr::read_volatile(GPIO_REG); // Чтение не убирается оптимизатором
}
```

Для **общего изменяемого состояния**, второго частого применения `volatile` в C++, Rust
использует атомарные операции:

```cpp
// C++: volatile НЕ даёт потокобезопасности, хотя так делают часто и напрасно
volatile bool stop_flag = false;  // ❌ Гонка данных: неопределённое поведение с C++11

// Правильно на C++:
std::atomic<bool> stop_flag{false};
```

```rust
// Rust: атомарные операции это единственный способ делить изменяемое состояние между потоками
use std::sync::atomic::{AtomicBool, Ordering};

static STOP_FLAG: AtomicBool = AtomicBool::new(false);

// Из другого потока:
STOP_FLAG.store(true, Ordering::Release);

// Проверка:
if STOP_FLAG.load(Ordering::Acquire) {
    println!("Stopping");
}
```

| Применение в C++ | Аналог в Rust | Замечания |
|-----------|----------------|-------|
| `volatile` для регистров оборудования | `ptr::read_volatile` и `ptr::write_volatile` | Требует `unsafe`, это верный приём для MMIO |
| `volatile` для сигнала между потоками | `AtomicBool`, `AtomicU32` и подобное | В C++ `volatile` для этого тоже неверен |
| `std::atomic<T>` | `std::sync::atomic::AtomicT` | Семантика и порядки те же |
| `std::atomic<T>::load(memory_order_acquire)` | `AtomicT::load(Ordering::Acquire)` | Соответствие один к одному |

---

### Статические переменные: `static`, `const`, `LazyLock`, `OnceLock`

#### Основы `static` и `const`

```cpp
// C++
const int MAX_RETRIES = 5;                    // Константа, известная при компиляции
static std::string CONFIG_PATH = "/etc/app";  // Статическая инициализация, порядок не определён!
```

```rust
// Rust
const MAX_RETRIES: u32 = 5;                   // Константа компиляции, подставляется на месте
static CONFIG_PATH: &str = "/etc/app";         // Время жизни 'static, адрес фиксирован
```

#### Проблема порядка статической инициализации

В C++ есть известная проблема: глобальные конструкторы в разных единицах трансляции
выполняются в **неопределённом порядке**. Rust обходит её полностью: значения `static`
обязаны быть константами компиляции, конструкторов нет.

Для глобальных значений, которые инициализируются при работе, применяйте `LazyLock`, начиная
с Rust 1.80, или `OnceLock`:

```rust
use std::sync::LazyLock;

// Аналог `static std::regex` в C++: инициализация при первом обращении, потокобезопасно
static CONFIG_REGEX: LazyLock<regex::Regex> = LazyLock::new(|| {
    regex::Regex::new(r"^[a-z]+_diag$").expect("invalid regex")
});

fn is_valid_diag(name: &str) -> bool {
    CONFIG_REGEX.is_match(name)  // Первый вызов инициализирует, дальше работает быстро
}
```

```rust
use std::sync::OnceLock;

// OnceLock: инициализируется один раз, значение можно задать при работе
static DB_CONN: OnceLock<String> = OnceLock::new();

fn init_db(connection_string: &str) {
    DB_CONN.set(connection_string.to_string())
        .expect("DB_CONN already initialized");
}

fn get_db() -> &'static str {
    DB_CONN.get().expect("DB not initialized")
}
```

| C++ | Rust | Замечания |
|-----|------|-------|
| `const int X = 5;` | `const X: i32 = 5;` | Оба известны при компиляции. В Rust тип указывают обязательно |
| `constexpr int X = 5;` | `const X: i32 = 5;` | `const` в Rust всегда вычисляется при компиляции |
| `static int count = 0;` в области файла | `static COUNT: AtomicI32 = AtomicI32::new(0);` | Изменяемые статические значения требуют `unsafe` или атомарных операций |
| `static std::string s = "hi";` | `static S: &str = "hi";` или `LazyLock<String>` | В простых случаях конструктора при работе нет |
| `static MyObj obj;` со сложной инициализацией | `static OBJ: LazyLock<MyObj> = LazyLock::new(\|\| { ... });` | Потокобезопасно, лениво, без проблемы порядка |
| `thread_local` | `thread_local! { static X: Cell<u32> = Cell::new(0); }` | Семантика та же |

---

### `constexpr` вместо `const fn`

В C++ `constexpr` помечает функции и переменные для вычисления при компиляции. В Rust для
этого служат `const fn` и `const`:

```cpp
// C++
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
constexpr int val = factorial(5);  // Вычислено при компиляции, получаем 120
```

```rust
// Rust
const fn factorial(n: u32) -> u32 {
    if n <= 1 { 1 } else { n * factorial(n - 1) }
}
const VAL: u32 = factorial(5);  // Вычислено при компиляции, получаем 120

// Применимо также в размерах массивов и образцах match:
const LOOKUP: [u32; 5] = [factorial(1), factorial(2), factorial(3),
                           factorial(4), factorial(5)];
```

| C++ | Rust | Замечания |
|-----|------|-------|
| `constexpr int f()` | `const fn f() -> i32` | Смысл тот же: вычисляется при компиляции |
| Переменная `constexpr` | Переменная `const` | `const` в Rust всегда вычисляется при компиляции |
| `consteval` из C++20 | Аналога нет | `const fn` может работать и при выполнении |
| `if constexpr` из C++17 | Аналога нет, берите `cfg!` или обобщения | Часть случаев закрывает специализация трейтов |
| `constinit` из C++20 | `static` с константным инициализатором | Значение `static` в Rust по умолчанию обязано быть константой |

> **Текущие ограничения `const fn`**, стабилизированные к Rust 1.82:
> - Нет методов трейтов: в контексте констант нельзя вызвать `.len()` у `Vec`
> - Нет выделения памяти в куче: `Box::new` и `Vec::new` не константны
> - ~~Нет арифметики с плавающей точкой~~ — **стабилизирована в Rust 1.82**
> - Нельзя применять циклы `for`: берите рекурсию или `while` с ручным индексом

---

### SFINAE и `enable_if` вместо ограничений трейтов и `where`

В C++ механизм SFINAE, то есть «ошибка подстановки не является ошибкой», лежит в основе
условного обобщённого программирования. Он мощен, но читать его тяжело. Rust полностью
заменяет его **ограничениями трейтов**:

```cpp
// C++: условная функция на SFINAE, до C++20
template<typename T,
         std::enable_if_t<std::is_integral_v<T>, int> = 0>
T double_it(T val) { return val * 2; }

template<typename T,
         std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
T double_it(T val) { return val * 2.0; }

// Концепции C++20 яснее, но всё ещё многословны:
template<std::integral T>
T double_it(T val) { return val * 2; }
```

```rust
// Rust: ограничения трейтов читаются легко, сочетаются и дают понятные ошибки
use std::ops::Mul;

fn double_it<T: Mul<Output = T> + From<u8>>(val: T) -> T {
    val * T::from(2)
}

// Или с where для сложных ограничений:
fn process<T>(val: T) -> String
where
    T: std::fmt::Display + Clone + Send,
{
    format!("Processing: {}", val)
}

// Условное поведение через отдельные реализации, вместо перегрузок на SFINAE:
trait Describable {
    fn describe(&self) -> String;
}

impl Describable for u32 {
    fn describe(&self) -> String { format!("integer: {self}") }
}

impl Describable for f64 {
    fn describe(&self) -> String { format!("float: {self:.2}") }
}
```

| Метапрограммирование шаблонов C++ | Аналог в Rust | Читаемость |
|-----------------------------|----------------|-------------|
| `std::enable_if_t<cond>` | `where T: Trait` | 🟢 Понятно как обычный текст |
| `std::is_integral_v<T>` | Ограничение числовым трейтом или конкретные типы | 🟢 Без суффиксов `_v` и `_t` |
| Наборы перегрузок на SFINAE | Отдельные блоки `impl Trait for ConcreteType` | 🟢 Каждая реализация сама по себе |
| `if constexpr (std::is_same_v<T, int>)` | Специализация через реализации трейтов | 🟢 Выбор происходит при компиляции |
| `concept` из C++20 | `trait` | 🟢 Смысл почти тот же |
| Предложение `requires` | Предложение `where` | 🟢 То же место, похожий синтаксис |
| Ошибка компиляции глубоко в шаблоне | Ошибка в месте вызова с указанием несовпадения трейта | 🟢 Нет каскадов ошибок на 200 строк |

> **Главное**: концепции C++20 ближе всего к трейтам Rust. Если вы знаете концепции C++20,
> считайте трейты Rust концепциями, которые с версии 1.0 встроены в язык и имеют целостную
> модель реализации, реализации трейтов, а не утиную типизацию.

---

### `std::function` вместо указателей на функции, `impl Fn` и `Box<dyn Fn>`

`std::function<R(Args...)>` в C++ это вызываемый объект со стёртым типом. В Rust есть три
варианта, у каждого свои компромиссы:

```cpp
// C++: один тип на все случаи, память в куче, тип стёрт
#include <functional>
std::function<int(int)> make_adder(int n) {
    return [n](int x) { return x + n; };
}
```

```rust
// Rust, вариант 1: указатель на функцию, просто, без захвата и без выделения
fn add_one(x: i32) -> i32 { x + 1 }
let f: fn(i32) -> i32 = add_one;
println!("{}", f(5)); // 6

// Rust, вариант 2: impl Fn, мономорфизация, затрат нет, захват разрешён
fn apply(val: i32, f: impl Fn(i32) -> i32) -> i32 { f(val) }
let n = 10;
let result = apply(5, |x| x + n);  // Замыкание захватывает `n`

// Rust, вариант 3: Box<dyn Fn>, тип стёрт, память в куче, как std::function
fn make_adder(n: i32) -> Box<dyn Fn(i32) -> i32> {
    Box::new(move |x| x + n)
}
let adder = make_adder(10);
println!("{}", adder(5));  // 15

// Хранение разных вызываемых объектов, как vector<function<int(int)>>:
let callbacks: Vec<Box<dyn Fn(i32) -> i32>> = vec![
    Box::new(|x| x + 1),
    Box::new(|x| x * 2),
    Box::new(make_adder(100)),
];
for cb in &callbacks {
    println!("{}", cb(5));  // 6, 10, 105
}
```

| Когда применять | Аналог в C++ | Выбор в Rust |
|------------|---------------|-------------|
| Функция верхнего уровня без захвата | Указатель на функцию | `fn(Args) -> Ret` |
| Обобщённая функция, принимающая вызываемые объекты | Параметр шаблона | `impl Fn(Args) -> Ret`, статическая диспетчеризация |
| Ограничение трейта в обобщениях | `template<typename F>` | `F: Fn(Args) -> Ret` |
| Хранимый вызываемый объект со стёртым типом | `std::function<R(Args)>` | `Box<dyn Fn(Args) -> Ret>` |
| Обратный вызов, меняющий состояние | `std::function` с изменяемой лямбдой | `Box<dyn FnMut(Args) -> Ret>` |
| Обратный вызов на один раз, с потреблением | `std::function`, перемещённая | `Box<dyn FnOnce(Args) -> Ret>` |

> **О производительности**: `impl Fn` не даёт затрат: код мономорфизируется, как шаблон C++.
> `Box<dyn Fn>` даёт те же затраты, что `std::function`: таблица виртуальных методов и
> выделение в куче. Берите `impl Fn`, если не нужно хранить разные вызываемые объекты вместе.

---

### Соответствие контейнеров: STL в C++ и `std::collections` в Rust

| Контейнер STL в C++ | Аналог в Rust | Замечания |
|------------------|----------------|-------|
| `std::vector<T>` | `Vec<T>` | Применение почти то же. Rust по умолчанию проверяет границы |
| `std::array<T, N>` | `[T; N]` | Массив фиксированного размера в стеке |
| `std::deque<T>` | `std::collections::VecDeque<T>` | Кольцевой буфер. Добавление и изъятие с обоих концов дешёвы |
| `std::list<T>` | `std::collections::LinkedList<T>` | В Rust применяется редко: `Vec` почти всегда быстрее |
| `std::forward_list<T>` | Аналога нет | Берите `Vec` или `VecDeque` |
| `std::unordered_map<K, V>` | `std::collections::HashMap<K, V>` | По умолчанию `SipHash`, устойчив к подбору коллизий |
| `std::map<K, V>` | `std::collections::BTreeMap<K, V>` | B-дерево, ключи упорядочены, нужен `K: Ord` |
| `std::unordered_set<T>` | `std::collections::HashSet<T>` | Нужен `T: Hash + Eq` |
| `std::set<T>` | `std::collections::BTreeSet<T>` | Упорядоченное множество, нужен `T: Ord` |
| `std::priority_queue<T>` | `std::collections::BinaryHeap<T>` | По умолчанию куча максимумов, как в C++ |
| `std::stack<T>` | `Vec<T>` с `.push()` и `.pop()` | Отдельный тип стека не нужен |
| `std::queue<T>` | `VecDeque<T>` с `.push_back()` и `.pop_front()` | Отдельный тип очереди не нужен |
| `std::string` | `String` | Гарантирован UTF-8, без завершающего нуля |
| `std::string_view` | `&str` | Заимствованный срез UTF-8 |
| `std::span<T>` из C++20 | `&[T]` и `&mut [T]` | Срезы в Rust полноценный тип с версии 1.0 |
| `std::tuple<A, B, C>` | `(A, B, C)` | Полноценный синтаксис, можно разобрать по частям |
| `std::pair<A, B>` | `(A, B)` | Просто кортеж из двух элементов |
| `std::bitset<N>` | Аналога в std нет | Берите крейт `bitvec` или массив `[u8; N/8]` |

**Главные различия**:
- `HashMap` и `HashSet` в Rust требуют `K: Hash + Eq`, и компилятор проверяет это на уровне типов. В C++ ключ без хеша даёт ошибку шаблона глубоко в STL
- Обращение по индексу `v[i]` у `Vec` по умолчанию паникует при выходе за границы. Берите `.get(i)` для `Option<&T>` или итераторы, чтобы проверок границ не было вовсе
- `std::multimap` и `std::multiset` аналогов нет: берите `HashMap<K, Vec<V>>` или `BTreeMap<K, Vec<V>>`

---

### Гарантии исключений и гарантии паники

В C++ три уровня гарантий исключений, гарантии Абрахамса:

| Уровень в C++ | Смысл | Аналог в Rust |
|----------|---------|----------------|
| **Без выброса** | Функция не выбрасывает исключений | Функция не паникует, возвращает `Result` |
| **Строгая**, фиксация или откат | При исключении состояние не меняется | Модель владения даёт это естественно: если `?` выходит раньше, недостроенные значения уничтожаются |
| **Базовая** | При исключении инварианты сохраняются | Поведение Rust по умолчанию: `Drop` работает, утечек нет |

#### Чем помогает модель владения Rust

```rust
// Строгая гарантия бесплатно: если file.write() вернёт ошибку, config не изменится
fn update_config(config: &mut Config, path: &str) -> Result<(), Error> {
    let new_data = fetch_from_network()?; // Err, ранний выход, config не тронут
    let validated = validate(new_data)?;   // Err, ранний выход, config не тронут
    *config = validated;                   // Доходим только при успехе, фиксируем
    Ok(())
}
```

В C++ для строгой гарантии нужен ручной откат или приём копирования с обменом. В Rust
распространение через `?` даёт строгую гарантию по умолчанию в большинстве кода.

#### `catch_unwind` вместо `catch(...)`

```rust
use std::panic;

// Перехват паники, как catch(...) в C++, нужен редко
let result = panic::catch_unwind(|| {
    // Код, который может запаниковать
    let v = vec![1, 2, 3];
    v[10]  // Паника: индекс за границами
});

match result {
    Ok(val) => println!("Got: {val}"),
    Err(_) => eprintln!("Caught a panic — cleaned up"),
}
```

#### `UnwindSafe`: пометка типов как безопасных при панике

```rust
use std::panic::UnwindSafe;

// Типы за &mut по умолчанию НЕ являются UnwindSafe: паника могла
// оставить их в частично изменённом состоянии
fn safe_execute<F: FnOnce() + UnwindSafe>(f: F) {
    let _ = std::panic::catch_unwind(f);
}

// AssertUnwindSafe снимает ограничение, когда код проверен вручную:
use std::panic::AssertUnwindSafe;
let mut data = vec![1, 2, 3];
let _ = std::panic::catch_unwind(AssertUnwindSafe(|| {
    data.push(4);
}));
```

| Приём с исключениями в C++ | Аналог в Rust |
|-----------------------|-----------------|
| `throw MyException()` | `return Err(MyError::...)`, предпочтительно, или `panic!("...")` |
| `try { } catch (const E& e)` | `match result { Ok(v) => ..., Err(e) => ... }` или `?` |
| `catch (...)` | `std::panic::catch_unwind(...)` |
| `noexcept` | `-> Result<T, E>`: ошибки это значения, а не исключения |
| Очистка RAII при разворачивании стека | `Drop::drop()` работает при разворачивании из-за паники |
| `std::uncaught_exceptions()` | `std::thread::panicking()` |
| Ключ компиляции `-fno-exceptions` | `panic = "abort"` в разделе `[profile]` файла `Cargo.toml` |

> **Главное**: в Rust почти весь код применяет `Result<T, E>` вместо исключений, поэтому
> пути ошибок явные и сочетаемые. `panic!` оставлена для ошибок в коде, как неудачный
> `assert!`, а не для обычных сбоев. Значит «безопасность исключений» почти не требует
> внимания: система владения сама выполняет очистку.

---

## Приёмы перехода с C++ на Rust

### Краткий справочник: соответствие приёмов C++ и Rust

| **Приём C++** | **Приём Rust** | **Замечания** |
|----------------|---------------|----------|
| `class Derived : public Base` | `enum Variant { A {...}, B {...} }` | Для закрытых наборов берите перечисления |
| `virtual void method() = 0` | `trait MyTrait { fn method(&self); }` | Для открытых и расширяемых интерфейсов |
| `dynamic_cast<Derived*>(ptr)` | `match value { Variant::A(data) => ..., }` | Полный разбор, сбоя при работе нет |
| `vector<unique_ptr<Base>>` | `Vec<Box<dyn Trait>>` | Только когда полиморфизм действительно нужен |
| `shared_ptr<T>` | `Rc<T>` или `Arc<T>` | Сначала рассмотрите `Box<T>` или владение значением |
| `enable_shared_from_this<T>` | Приём арены: `Vec<T>` и индексы | Полностью убирает циклические ссылки |
| `Base* m_pFramework` в каждом классе | `fn execute(&mut self, ctx: &mut Context)` | Передавайте контекст, не храните указатели |
| `try { } catch (...) { }` | `match result { Ok(v) => ..., Err(e) => ... }` | Или применяйте `?` для распространения |
| `std::optional<T>` | `Option<T>` | Нужен `match`, забыть про None нельзя |
| Параметр `const std::string&` | Параметр `&str` | Принимает и `String`, и `&str` |
| `enum class Foo { A, B, C }` | `enum Foo { A, B, C }` | Перечисления Rust могут нести данные |
| `auto x = std::move(obj)` | `let x = obj;` | Перемещение по умолчанию, `std::move` не нужен |
| CMake, make и линтер | `cargo build`, `test`, `clippy`, `fmt` | Один инструмент на всё |

### Порядок перехода
1. **Начните с типов данных**: сначала переведите структуры и перечисления, это заставит продумать владение
2. **Замените фабрики перечислениями**: если фабрика создаёт разные производные типы, скорее всего нужны `enum` и `match`
3. **Разделите крупные объекты на составные структуры**: сгруппируйте связанные поля в небольшие структуры
4. **Замените указатели заимствованиями**: хранимые указатели `Base*` превратите в заимствования `&'a T`, ограниченные временем жизни
5. **Применяйте `Box<dyn Trait>` умеренно**: только для систем расширений и подмены в тестах
6. **Идите за компилятором**: сообщения Rust подробны, читайте их внимательно
