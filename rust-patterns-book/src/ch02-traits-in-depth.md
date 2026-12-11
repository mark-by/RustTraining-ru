# 2. Трейты подробно 🟡

> **Что вы изучите:**
> - Связанные типы и обобщённые параметры: когда что применять
> - GAT, бланкетные реализации, маркерные трейты и правила совместимости с `dyn`
> - Как устроены vtable и «толстые» указатели
> - Расширяющие трейты, диспетчеризация через перечисление и типизированные команды

## Связанные типы и обобщённые параметры

И то, и другое позволяет трейту работать с разными типами, но задачи у них разные:

```rust
// --- СВЯЗАННЫЙ ТИП: одна реализация на тип ---
trait Iterator {
    type Item; // Каждый итератор выдаёт РОВНО ОДИН вид элемента

    fn next(&mut self) -> Option<Self::Item>;
}

// Свой итератор, который всегда выдаёт i32: выбора нет
struct Counter { max: i32, current: i32 }

impl Iterator for Counter {
    type Item = i32; // Ровно один тип Item на реализацию
    fn next(&mut self) -> Option<i32> {
        if self.current < self.max {
            self.current += 1;
            Some(self.current)
        } else {
            None
        }
    }
}

// --- ОБОБЩЁННЫЙ ПАРАМЕТР: несколько реализаций на тип ---
trait Convert<T> {
    fn convert(&self) -> T;
}

// Один тип может реализовать Convert для МНОГИХ целевых типов:
impl Convert<f64> for i32 {
    fn convert(&self) -> f64 { *self as f64 }
}
impl Convert<String> for i32 {
    fn convert(&self) -> String { self.to_string() }
}
```

**Когда что применять**:

| Приём | Когда |
|-----|------|
| **Связанный тип** | У реализующего типа ровно ОДИН естественный результат. `Iterator::Item`, `Deref::Target`, `Add::Output` |
| **Обобщённый параметр** | Тип осмысленно реализует трейт для МНОГИХ разных типов. `From<T>`, `AsRef<T>`, `PartialEq<Rhs>` |

**Как понять**: если вопрос «какой `Item` у этого итератора?» имеет смысл, берите
связанный тип. Если имеет смысл вопрос «это преобразуется в `f64`? в `String`? в `bool`?»,
берите обобщённый параметр.

```rust
// Пример из стандартной библиотеки: std::ops::Add
trait Add<Rhs = Self> {
    type Output; // Связанный тип: у сложения ОДИН тип результата
    fn add(self, rhs: Rhs) -> Self::Output;
}

// Rhs — обобщённый параметр: к Meters можно прибавлять разные типы:
struct Meters(f64);
struct Centimeters(f64);

impl Add<Meters> for Meters {
    type Output = Meters;
    fn add(self, rhs: Meters) -> Meters { Meters(self.0 + rhs.0) }
}
impl Add<Centimeters> for Meters {
    type Output = Meters;
    fn add(self, rhs: Centimeters) -> Meters { Meters(self.0 + rhs.0 / 100.0) }
}
```

### Обобщённые связанные типы (GAT)

С Rust 1.65 у связанных типов могут быть свои обобщённые параметры. Это позволяет
**заимствующие итераторы**: итераторы, которые возвращают ссылки, связанные с самим
итератором, а не с исходной коллекцией:

```rust
// Без GAT заимствующий итератор выразить нельзя:
// trait LendingIterator {
//     type Item<'a>;  // ← до 1.65 это отклонялось
// }

// С GAT, Rust 1.65+:
trait LendingIterator {
    type Item<'a> where Self: 'a;

    fn next(&mut self) -> Option<Self::Item<'_>>;
}

// Пример: итератор по перекрывающимся окнам
struct WindowIter<'data> {
    data: &'data [u8],
    pos: usize,
    window_size: usize,
}

impl<'data> LendingIterator for WindowIter<'data> {
    type Item<'a> = &'a [u8] where Self: 'a;

    fn next(&mut self) -> Option<&[u8]> {
        if self.pos + self.window_size <= self.data.len() {
            let window = &self.data[self.pos..self.pos + self.window_size];
            self.pos += 1;
            Some(window)
        } else {
            None
        }
    }
}
```

> **Когда нужны GAT**: заимствующие итераторы, потоковые разборщики и любой трейт, где
> время жизни связанного типа зависит от заимствования `&self`. В большинстве кода
> хватает обычных связанных типов.

### Надтрейты и иерархии трейтов

Трейты могут требовать другие трейты как предпосылки, образуя иерархии:

```mermaid
graph BT
    Display["Display"]
    Debug["Debug"]
    Error["Error"]
    Clone["Clone"]
    Copy["Copy"]
    PartialEq["PartialEq"]
    Eq["Eq"]
    PartialOrd["PartialOrd"]
    Ord["Ord"]

    Error --> Display
    Error --> Debug
    Copy --> Clone
    Eq --> PartialEq
    Ord --> Eq
    Ord --> PartialOrd
    PartialOrd --> PartialEq

    style Display fill:#e8f4f8,stroke:#2980b9,color:#000
    style Debug fill:#e8f4f8,stroke:#2980b9,color:#000
    style Error fill:#fdebd0,stroke:#e67e22,color:#000
    style Clone fill:#d4efdf,stroke:#27ae60,color:#000
    style Copy fill:#d4efdf,stroke:#27ae60,color:#000
    style PartialEq fill:#fef9e7,stroke:#f1c40f,color:#000
    style Eq fill:#fef9e7,stroke:#f1c40f,color:#000
    style PartialOrd fill:#fef9e7,stroke:#f1c40f,color:#000
    style Ord fill:#fef9e7,stroke:#f1c40f,color:#000
```

> Стрелка идёт от подтрейта к надтрейте: реализация `Error` требует `Display` и `Debug`.

Трейт может требовать, чтобы реализующий тип реализовал и другие трейты:

```rust
use std::fmt;

// Display — надтрейт Error
trait Error: fmt::Display + fmt::Debug {
    fn source(&self) -> Option<&(dyn Error + 'static)> { None }
}
// Любой тип с Error ОБЯЗАН реализовать Display и Debug

// Своя иерархия:
trait Identifiable {
    fn id(&self) -> u64;
}

trait Timestamped {
    fn created_at(&self) -> chrono::DateTime<chrono::Utc>;
}

// Entity требует оба:
trait Entity: Identifiable + Timestamped {
    fn is_active(&self) -> bool;
}

// Реализация Entity обязывает реализовать все три:
struct User { id: u64, name: String, created: chrono::DateTime<chrono::Utc> }

impl Identifiable for User {
    fn id(&self) -> u64 { self.id }
}
impl Timestamped for User {
    fn created_at(&self) -> chrono::DateTime<chrono::Utc> { self.created }
}
impl Entity for User {
    fn is_active(&self) -> bool { true }
}
```

### Бланкетные реализации

Реализуйте трейт для ВСЕХ типов, удовлетворяющих ограничению:

```rust
// Так делает std: любой тип с Display автоматически получает ToString
impl<T: fmt::Display> ToString for T {
    fn to_string(&self) -> String {
        format!("{self}")
    }
}
// Теперь i32, &str и ваши типы с Display получают to_string() бесплатно.

// Своя бланкетная реализация:
trait Loggable {
    fn log(&self);
}

// Каждый тип с Debug автоматически реализует Loggable:
impl<T: std::fmt::Debug> Loggable for T {
    fn log(&self) {
        eprintln!("[LOG] {self:?}");
    }
}

// Теперь у ЛЮБОГО типа с Debug есть .log():
// 42.log();              // [LOG] 42
// "hello".log();         // [LOG] "hello"
// vec![1, 2, 3].log();   // [LOG] [1, 2, 3]
```

> **Осторожно**: бланкетные реализации мощны, но необратимы. Добавить более конкретную
> реализацию для типа, уже покрытого бланкетной, нельзя: мешают правила сироты
> и согласованности. Проектируйте их обдуманно.

### Маркерные трейты

Трейты без методов: они помечают тип как обладающий свойством:

```rust
// Маркерные трейты стандартной библиотеки:
// Send    — можно передавать между потоками
// Sync    — можно разделять (&T) между потоками
// Unpin   — можно перемещать после закрепления
// Sized   — размер известен при компиляции
// Copy    — можно дублировать через memcpy

// Свой маркерный трейт:
/// Маркер: датчик прошёл заводскую калибровку
trait Calibrated {}

struct RawSensor { reading: f64 }
struct CalibratedSensor { reading: f64 }

impl Calibrated for CalibratedSensor {}

// В рабочем коде можно применять только откалиброванные датчики:
fn record_measurement<S: Calibrated>(sensor: &S) {
    // ...
}
// record_measurement(&RawSensor { reading: 0.0 }); // ❌ Ошибка компиляции
// record_measurement(&CalibratedSensor { reading: 0.0 }); // ✅
```

Этот приём прямо связан с **типовым состоянием** из главы 3.

### Совместимость с dyn (ранее «безопасность объектов»)

> **О названии**: до Rust 1.84 это называлось *object safety*. Название вводило в заблуждение
> в обеих частях: «объектов» в смысле ООП в Rust нет, и к безопасности памяти это отношения
> не имеет. Вопрос простой: «можно ли применять этот трейт как `dyn Trait`?». Компилятор
> теперь пишет `the trait 'X' is not dyn compatible` (по-прежнему ошибка `E0038`), но в статьях,
> документации крейтов и ответах на Stack Overflow вы встретите «object safe»: это то же понятие.

Не каждый трейт можно применять как `dyn Trait`. Трейт **совместим с dyn**, только если:

1. **`Sized` не является надтрейтом**: трейт не требует `Self: Sized`
2. **У методов нет обобщённых параметров-типов**; параметры времени жизни *допустимы*: они стираются до генерации кода и не занимают слот vtable
3. **`Self` не применяется** в сигнатуре метода нигде, кроме типа получателя: это касается и параметров, и типа возврата
4. **Каждая связанная функция либо диспетчеризуема, либо исключена.** Диспетчеризуемому методу нужен получатель `&self`, `&mut self`, `self: Box<Self>`, `self: Rc<Self>`, `self: Arc<Self>` или `self: Pin<P>`, где `P` — один из них. Всё остальное, включая `fn create() -> Self`, обязано иметь `where Self: Sized`, чтобы не попасть в vtable
5. **Все надтрейты сами совместимы с dyn**: свойство наследуется
6. **Нет связанных констант** и **нет связанных типов с обобщениями** (GAT). Обычные связанные типы допустимы, но должны быть заданы в месте применения: `dyn Iterator<Item = u32>`, а не голый `dyn Iterator`
7. **Нет непрозрачных типов возврата** у диспетчеризуемых методов: ни `async fn`, который скрывает тип `Future`, ни `impl Trait` в позиции возврата

```rust
// ✅ Совместим с dyn: можно применять как dyn Drawable
trait Drawable {
    fn draw(&self);
    fn bounding_box(&self) -> (f64, f64, f64, f64);
}

let shapes: Vec<Box<dyn Drawable>> = vec![/* ... */]; // ✅ Работает

// ❌ НЕ совместим с dyn: Self упомянут вне получателя
trait Cloneable {
    fn clone_self(&self) -> Self;
    //                      ^^^^ «...потому что метод clone_self упоминает тип Self
    //                            в типе возврата»
}
// let items: Vec<Box<dyn Cloneable>> = ...; // ❌ Ошибка компиляции

// ❌ То же правило в позиции аргумента: поэтому PartialEq не совместим с dyn
trait Comparable {
    fn equals(&self, other: &Self) -> bool;
    //                       ^^^^ «...упоминает тип Self в этом параметре»
}

// ⚠️ Обёртка в Box НЕ помогает: Box<Self> всё равно называет Self
trait Spawner {
    fn spawn(&self) -> Box<Self>; // ❌ Всё ещё не совместим с dyn
}

// ✅ Возвращайте Box<dyn Trait>: это конкретный тип, а не Self.
// Это стандартный приём «клонирование через трейт-объект»:
trait CloneableDyn {
    fn clone_box(&self) -> Box<dyn CloneableDyn>;
}

// ❌ НЕ совместим с dyn: обобщённый метод
trait Converter {
    fn convert<T>(&self) -> T;
    //        ^^^ vtable не может содержать бесконечное число мономорфизаций
}

// ✅ Совместим с dyn: обобщённое ВРЕМЯ ЖИЗНИ допустимо, запрещены только параметры-типы
trait Tokenizer {
    fn first_token<'a>(&self, input: &'a str) -> &'a str;
    //            ^^^^ Достаточно одного слота vtable: времена жизни стираются
}

// ❌ НЕ совместим с dyn: связанная функция без получателя
trait Factory {
    fn create() -> Self;
    // «...потому что у связанной функции create нет параметра self»
}

// ✅ Та же функция исключена из vtable: трейт снова совместим с dyn
trait FactoryFixed {
    fn describe(&self) -> String;      // диспетчеризуем
    fn create() -> Self where Self: Sized; // исключён из vtable
}

// ❌ НЕ совместим с dyn: унаследовано от несовместимого надтрейта.
//    С самим Derived всё в порядке, компилятор указывает на Base::make.
trait Base {
    fn make() -> Self;
}
trait Derived: Base {
    fn show(&self);
}
// let d: &dyn Derived = ...; // ❌ Ошибка компиляции, виноват Base::make

// ❌ НЕ совместим с dyn: у связанной константы нет представления в vtable
trait Sensor {
    const MAX: f64;
    //    ^^^ «...потому что трейт содержит связанную константу MAX»
    fn read(&self) -> f64;
}
// Обход: сделайте её методом: fn max_reading(&self) -> f64. Здесь НЕТ
// исключения where Self: Sized: const MAX: f64 where Self: Sized
// в стабильном Rust даже не разбирается, обобщённые const-элементы нестабильны.

// ❌ НЕ совместим с dyn: GAT — семейство типов, а не один тип
trait LendingIterator {
    type Item<'a> where Self: 'a;
    //   ^^^^ «...потому что трейт содержит обобщённый связанный тип Item»
    fn next(&mut self) -> Option<Self::Item<'_>>;
}
// Это тот же LendingIterator из раздела о GAT: цена заимствующего итератора
// в том, что dyn LendingIterator существовать не может.

// ❌ НЕ совместим с dyn: непрозрачный тип возврата (RPITIT)
trait Container {
    fn items(&self) -> impl Iterator<Item = u32>;
    //                 ^^^^ «...упоминает тип impl Trait в типе возврата»
}

// ❌ НЕ совместим с dyn: async fn — та же проблема с синтаксическим сахаром
trait DataStore {
    async fn get(&self, key: &str) -> Option<String>;
    // «...потому что метод get объявлен как async»
}
// Обход для обоих случаев: сотрите тип сами и верните конкретный упакованный
// трейт-объект. Box<dyn Iterator<Item = u32> + '_> и
// Pin<Box<dyn Future<Output = Option<String>> + '_>> — обычные типы,
// поэтому получают обычные слоты vtable.

// ⚠️ self по значению НЕ диспетчеризуемый получатель: он подразумевает
//    where Self: Sized. Трейт остаётся совместимым с dyn, но метод
//    не попадает в vtable и через dyn Trait вызван быть не может:
trait Consume {
    fn describe(&self) -> String; // в vtable
    fn consume(self) -> String;   // неявно where Self: Sized
}
// let t: &dyn Consume = &token;  // ✅ трейт-объект корректен
// boxed.consume();               // ❌ error[E0161]: нельзя переместить значение
//                                //    типа dyn Consume
```

**Обходы**:

```rust
// Добавьте where Self: Sized, чтобы исключить метод из vtable:
trait MyTrait {
    fn regular_method(&self); // Попадает в vtable

    fn generic_method<T>(&self) -> T
    where
        Self: Sized; // Исключён из vtable: через dyn MyTrait не вызывается
}

// Теперь dyn MyTrait допустим, но generic_method вызывается,
// только когда конкретный тип известен.
```

> **Правило**: если планируете применять `dyn Trait`, держите методы простыми: без обобщённых
> параметров-типов, без `Self` вне получателя и без `Sized` **в надтрейтах**. Обратите
> внимание на асимметрию: `trait Widget: Sized` смертельно, а `where Self: Sized`
> на отдельном методе — разрешённое исключение из примера выше. Если сомневаетесь,
> попробуйте `let _: Box<dyn YourTrait>;` и дайте компилятору сказать.

> **Почему `AsyncFn` не совместим с dyn**: справочник перечисляет `AsyncFn`, `AsyncFnMut`
> и `AsyncFnOnce` отдельным правилом, но компилятор показывает, что это следствие правила
> о GAT: он указывает на `AsyncFnMut::CallRefFuture<'a>`, обобщённый связанный тип
> в определении стандартной библиотеки. У простых `Fn`, `FnMut` и `FnOnce` такого члена
> нет, и они совместимы с dyn. Поэтому `Box<dyn Fn(u32) -> u32>` работает.

> **См. также**: раздел о RPITIT ниже применяет `-> impl Trait` в объявлении трейта. Это удобно,
> но лишает трейт совместимости с dyn. [Книга «Асинхронный Rust» — глава 10](../async-book/ch10-async-traits.html)
> подробно разбирает половину с `async fn` и обход `Pin<Box<dyn Future>>`.


### Трейт-объекты внутри: vtable и «толстые» указатели

`&dyn Trait` или `Box<dyn Trait>` — **толстый указатель**: два машинных слова.

```text
┌──────────────────────────────────────────────────┐
│  &dyn Drawable: на 64 битах всего 16 байт        │
├──────────────┬───────────────────────────────────┤
│  data_ptr    │  vtable_ptr                       │
│  (8 байт)    │  (8 байт)                         │
│  ↓           │  ↓                                │
│  ┌─────────┐ │  ┌──────────────────────────────┐ │
│  │ Circle  │ │  │ vtable для <Circle as        │ │
│  │ {       │ │  │           Drawable>          │ │
│  │  r: 5.0 │ │  │                              │ │
│  │ }       │ │  │  drop_in_place: 0x7f...a0    │ │
│  └─────────┘ │  │  size:           8           │ │
│              │  │  align:          8           │ │
│              │  │  draw:          0x7f...b4    │ │
│              │  │  bounding_box:  0x7f...c8    │ │
│              │  └──────────────────────────────┘ │
└──────────────┴───────────────────────────────────┘
```

**Как работает вызов через vtable** (например, `shape.draw()`):

1. Загрузить `vtable_ptr` из толстого указателя: это второе слово
2. Взять из vtable указатель на функцию `draw`
3. Вызвать её, передав `data_ptr` как аргумент `self`

По цене это похоже на виртуальный вызов в C++: одно косвенное обращение на вызов.
Но Rust хранит указатель на vtable в толстом указателе, а не внутри объекта. Поэтому
простой `Circle` в стеке указателя на vtable не содержит вовсе.

```rust
trait Drawable {
    fn draw(&self);
    fn area(&self) -> f64;
}

struct Circle { radius: f64 }

impl Drawable for Circle {
    fn draw(&self) { println!("Drawing circle r={}", self.radius); }
    fn area(&self) -> f64 { std::f64::consts::PI * self.radius * self.radius }
}

struct Square { side: f64 }

impl Drawable for Square {
    fn draw(&self) { println!("Drawing square s={}", self.side); }
    fn area(&self) -> f64 { self.side * self.side }
}

fn main() {
    let shapes: Vec<Box<dyn Drawable>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Square { side: 3.0 }),
    ];

    // Каждый элемент — толстый указатель: data_ptr и vtable_ptr.
    // Vtable для Circle и Square РАЗНЫЕ.
    for shape in &shapes {
        shape.draw();  // Диспетчеризация через vtable: Circle::draw или Square::draw
        println!("  area = {:.2}", shape.area());
    }

    // Сравнение размеров:
    println!("size_of::<&Circle>()        = {}", size_of::<&Circle>());
    // → 8 байт: один указатель, тип известен компилятору
    println!("size_of::<&dyn Drawable>()  = {}", size_of::<&dyn Drawable>());
    // → 16 байт: data_ptr и vtable_ptr
}
```

**Модель затрат**:

| Свойство | Статическая диспетчеризация (`impl Trait`, обобщения) | Динамическая (`dyn Trait`) |
|--------|------------------------------------------|-------------------------------|
| Накладные расходы вызова | Нет: встраивание LLVM | Одно косвенное обращение на вызов |
| Встраивание | ✅ Компилятор может встроить | ❌ Указатель на функцию непрозрачен |
| Размер двоичного файла | Больше: копия на каждый тип | Меньше: одна общая функция |
| Размер указателя | Тонкий: одно слово | Толстый: два слова |
| Неоднородные коллекции | ❌ | ✅ `Vec<Box<dyn Trait>>` |

> **Когда затраты vtable важны**: в плотных циклах с миллионами вызовов метода трейта
> косвенное обращение и невозможность встраивания дают заметное замедление, в 2–10 раз.
> На редких путях, в конфигурации и архитектуре расширений гибкость `dyn Trait` стоит
> этой небольшой цены.

### Ограничения трейтов высшего ранга (HRTB)

Иногда нужна функция, работающая со ссылками *любого* времени жизни, а не одного
конкретного. Тогда появляется синтаксис `for<'a>`:

```rust
// Задача: функции нужно замыкание, которое обрабатывает
// ссылки с ЛЮБЫМ временем жизни, а не с одним конкретным.

// ❌ Слишком строго: 'a фиксирует вызывающий:
// fn apply<'a, F: Fn(&'a str) -> &'a str>(f: F, data: &'a str) -> &'a str

// ✅ HRTB: F должен работать для ВСЕХ возможных времён жизни:
fn apply<F>(f: F, data: &str) -> &str
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    f(data)
}

fn main() {
    let result = apply(|s| s.trim(), "  hello  ");
    println!("{result}"); // "hello"
}
```

**Когда вы встретите HRTB**:

- Трейты `Fn(&T) -> &U`: компилятор в большинстве случаев выводит `for<'a>` сам
- Свои реализации трейтов, которые должны работать с разными заимствованиями
- Десериализация через `serde`: `for<'de> Deserialize<'de>`

```rust,ignore
// DeserializeOwned в serde определён так:
// trait DeserializeOwned: for<'de> Deserialize<'de> {}
// Смысл: «разбирается из данных с ЛЮБЫМ временем жизни»,
// то есть результат не заимствует вход.

use serde::de::DeserializeOwned;

fn parse_json<T: DeserializeOwned>(input: &str) -> T {
    serde_json::from_str(input).unwrap()
}
```

> **Практический совет**: самому писать `for<'a>` приходится редко. Оно встречается
> в границах трейтов на параметрах-замыканиях, где компилятор обрабатывает его неявно.
> Но узнавать его в сообщениях об ошибках («expected a `for<'a> Fn(&'a ...)` bound»)
> полезно: так вы понимаете, что просит компилятор.

### `impl Trait`: позиция аргумента и позиция возврата

`impl Trait` встречается в двух позициях с **разной семантикой**:

```rust
// --- impl Trait в позиции аргумента (APIT) ---
// «Тип выбирает вызывающий»: синтаксический сахар для обобщённого параметра
fn print_all(items: impl Iterator<Item = i32>) {
    for item in items { println!("{item}"); }
}
// Эквивалентно:
fn print_all_verbose<I: Iterator<Item = i32>>(items: I) {
    for item in items { println!("{item}"); }
}
// Выбирает вызывающий: print_all(vec![1,2,3].into_iter())
//                     print_all(0..10)

// --- impl Trait в позиции возврата (RPIT) ---
// «Тип выбирает вызываемый»: функция выбирает один конкретный тип
fn evens(limit: i32) -> impl Iterator<Item = i32> {
    (0..limit).filter(|x| x % 2 == 0)
    // Конкретный тип: Filter<Range<i32>, Closure>,
    // но вызывающий видит только «некоторый Iterator<Item = i32>»
}
```

**Главное различие**:

| | APIT (`fn foo(x: impl T)`) | RPIT (`fn foo() -> impl T`) |
|---|---|---|
| Кто выбирает тип? | Вызывающий | Вызываемый, то есть тело функции |
| Мономорфизация? | Да: копия на каждый тип | Да: один конкретный тип |
| Турбофиш? | Нет, `foo::<X>()` не допускается | Не применим |
| Эквивалент | `fn foo<X: T>(x: X)` | Экзистенциальный тип |

#### RPIT в объявлениях трейтов (RPITIT)

С Rust 1.75 `-> impl Trait` можно писать прямо в объявлении трейта:

```rust
trait Container {
    fn items(&self) -> impl Iterator<Item = &str>;
    //                 ^^^^ Каждый реализующий тип возвращает свой конкретный тип
}

struct CsvRow {
    fields: Vec<String>,
}

impl Container for CsvRow {
    fn items(&self) -> impl Iterator<Item = &str> {
        self.fields.iter().map(String::as_str)
    }
}

struct FixedFields;

impl Container for FixedFields {
    fn items(&self) -> impl Iterator<Item = &str> {
        ["host", "port", "timeout"].into_iter()
    }
}
```

> **До Rust 1.75** для этого в трейтах приходилось применять `Box<dyn Iterator>` или
> связанный тип. RPITIT убирает выделение памяти.
>
> **Но он лишает трейт совместимости с dyn**: `-> impl Trait` — непрозрачный тип возврата,
> поэтому `dyn Container` отклоняется, см. [совместимость с dyn](#совместимость-с-dyn-ранее-безопасность-объектов),
> правило 7. Если нужен трейт-объект, возвращайте `Box<dyn Iterator<Item = &str> + '_>`
> и платите за выделение памяти.

#### `impl Trait` и `dyn Trait`: как выбрать

```text
Конкретный тип известен при компиляции?
├── ДА → применяйте impl Trait или обобщения: без затрат, встраивание
└── НЕТ → нужна неоднородная коллекция?
     ├── ДА → применяйте dyn Trait: Box<dyn T>, &dyn T
     └── НЕТ → нужен ОДИН трейт-объект через границу API?
          ├── ДА → применяйте dyn Trait
          └── НЕТ → применяйте обобщения или impl Trait
```

| Свойство | `impl Trait` | `dyn Trait` |
|---------|-------------|------------|
| Диспетчеризация | Статическая, мономорфизация | Динамическая, vtable |
| Быстродействие | Лучшее: встраивание | Одно косвенное обращение на вызов |
| Неоднородные коллекции | ❌ | ✅ |
| Размер двоичного файла | Копия на каждый тип | Общий код |
| Трейт должен быть совместим с dyn? | Нет | Да |
| Работает в объявлениях трейтов | ✅ Rust 1.75+ | Всегда |

***

## Стирание типов через `Any` и `TypeId`

Иногда нужно хранить значения *неизвестных* типов и позже приводить их к конкретному типу.
Приём знаком по `void*` в C и `object` в C#. Rust даёт его через `std::any::Any`:

```rust
use std::any::Any;

// Храним разнородные значения:
fn log_value(value: &dyn Any) {
    if let Some(s) = value.downcast_ref::<String>() {
        println!("String: {s}");
    } else if let Some(n) = value.downcast_ref::<i32>() {
        println!("i32: {n}");
    } else {
        // TypeId позволяет посмотреть тип при работе:
        println!("Unknown type: {:?}", value.type_id());
    }
}

// Полезно для систем расширений, шин событий и архитектур в стиле ECS:
struct AnyMap(std::collections::HashMap<std::any::TypeId, Box<dyn Any + Send>>);

impl AnyMap {
    fn new() -> Self { AnyMap(std::collections::HashMap::new()) }

    fn insert<T: Any + Send + 'static>(&mut self, value: T) {
        self.0.insert(std::any::TypeId::of::<T>(), Box::new(value));
    }

    fn get<T: Any + Send + 'static>(&self) -> Option<&T> {
        self.0.get(&std::any::TypeId::of::<T>())?
            .downcast_ref()
    }
}

fn main() {
    let mut map = AnyMap::new();
    map.insert(42_i32);
    map.insert(String::from("hello"));

    assert_eq!(map.get::<i32>(), Some(&42));
    assert_eq!(map.get::<String>().map(|s| s.as_str()), Some("hello"));
    assert_eq!(map.get::<f64>(), None); // Не вставляли
}
```

> **Когда нужен `Any`**: системы расширений, карты с индексом по типу (`typemap`),
> приведение ошибок (`anyhow::Error::downcast_ref`). Предпочитайте обобщения и трейт-объекты,
> когда набор типов известен при компиляции. `Any` — крайний случай: он меняет
> безопасность компиляции на гибкость.

***

## Расширяющие трейты: методы для чужих типов

Правило сироты запрещает реализовать чужой трейт на чужом типе. Стандартный обход —
расширяющий трейт: объявите **свой трейт**, методы которого имеют бланкетную реализацию
для любого типа с нужным ограничением. Вызывающий импортирует трейт, и новые методы
появляются у существующих типов.

Приём распространён в экосистеме Rust: `itertools::Itertools`, `futures::StreamExt`,
`tokio::io::AsyncReadExt`, `tower::ServiceExt`.

### Проблема

```rust
// Нужно добавить метод .mean() всем итераторам по f64.
// Но Iterator определён в std, а f64 — примитив. Правило сироты запрещает:
//
// impl<I: Iterator<Item = f64>> I {   // ❌ Нельзя добавить собственные методы чужому типу
//     fn mean(self) -> f64 { ... }
// }
```

### Решение: расширяющий трейт

```rust
/// Расширяющие методы для итераторов по числам.
pub trait IteratorExt: Iterator {
    /// Вычисляет среднее арифметическое. Для пустого итератора возвращает None.
    fn mean(self) -> Option<f64>
    where
        Self: Sized,
        Self::Item: Into<f64>;
}

// Бланкетная реализация: автоматически применяется ко ВСЕМ итераторам
impl<I: Iterator> IteratorExt for I {
    fn mean(self) -> Option<f64>
    where
        Self: Sized,
        Self::Item: Into<f64>,
    {
        let mut sum: f64 = 0.0;
        let mut count: u64 = 0;
        for item in self {
            sum += item.into();
            count += 1;
        }
        if count == 0 { None } else { Some(sum / count as f64) }
    }
}

// Применение: достаточно импортировать трейт:
use crate::IteratorExt;  // Один импорт, и метод есть у всех итераторов

fn analyze_temperatures(readings: &[f64]) -> Option<f64> {
    readings.iter().copied().mean()  // .mean() теперь доступен
}

fn analyze_sensor_data(data: &[i32]) -> Option<f64> {
    data.iter().copied().mean()  // Работает и с i32, он реализует Into<f64>
}
```

### Реальный пример: расширения результатов диагностики

```rust
use std::collections::HashMap;

struct DiagResult {
    component: String,
    passed: bool,
    message: String,
}

/// Расширяющий трейт для Vec<DiagResult>: добавляет методы анализа предметной области.
pub trait DiagResultsExt {
    fn passed_count(&self) -> usize;
    fn failed_count(&self) -> usize;
    fn overall_pass(&self) -> bool;
    fn failures_by_component(&self) -> HashMap<String, Vec<&DiagResult>>;
}

impl DiagResultsExt for Vec<DiagResult> {
    fn passed_count(&self) -> usize {
        self.iter().filter(|r| r.passed).count()
    }

    fn failed_count(&self) -> usize {
        self.iter().filter(|r| !r.passed).count()
    }

    fn overall_pass(&self) -> bool {
        self.iter().all(|r| r.passed)
    }

    fn failures_by_component(&self) -> HashMap<String, Vec<&DiagResult>> {
        let mut map = HashMap::new();
        for r in self.iter().filter(|r| !r.passed) {
            map.entry(r.component.clone()).or_default().push(r);
        }
        map
    }
}

// Теперь у любого Vec<DiagResult> есть эти методы:
fn report(results: Vec<DiagResult>) {
    if !results.overall_pass() {
        let failures = results.failures_by_component();
        for (component, fails) in &failures {
            eprintln!("{component}: {} failures", fails.len());
        }
    }
}
```

### Соглашение об именах

Экосистема Rust применяет единый суффикс `Ext`:

| Крейт | Расширяющий трейт | Расширяет |
|-------|----------------|---------|
| `itertools` | `Itertools` | `Iterator` |
| `futures` | `StreamExt`, `FutureExt` | `Stream`, `Future` |
| `tokio` | `AsyncReadExt`, `AsyncWriteExt` | `AsyncRead`, `AsyncWrite` |
| `tower` | `ServiceExt` | `Service` |
| `bytes` | `BufMut`, частично | `&mut [u8]` |
| Ваш крейт | `DiagResultsExt` | `Vec<DiagResult>` |

### Когда применять

| Ситуация | Расширяющий трейт? |
|-----------|:---:|
| Нужны удобные методы для чужого типа | ✅ |
| Нужно собрать логику предметной области на обобщённых коллекциях | ✅ |
| Методу нужен доступ к закрытым полям | ❌ применяйте обёртку и newtype |
| Метод логически принадлежит вашему новому типу | ❌ просто добавьте его в свой тип |
| Метод должен быть доступен без импорта | ❌ так бывает только у собственных методов типа |

***

## Диспетчеризация через перечисление: статический полиморфизм без `dyn`

Когда набор типов, реализующих трейт, **закрыт**, `dyn Trait` можно заменить перечислением,
варианты которого хранят конкретные типы. Так исчезает косвенное обращение через vtable
и выделение памяти в куче, а интерфейс для вызывающего остаётся тем же.

### Проблема `dyn Trait`

```rust
trait Sensor {
    fn read(&self) -> f64;
    fn name(&self) -> &str;
}

struct Gps { lat: f64, lon: f64 }
struct Thermometer { temp_c: f64 }
struct Accelerometer { g_force: f64 }

impl Sensor for Gps {
    fn read(&self) -> f64 { self.lat }
    fn name(&self) -> &str { "GPS" }
}
impl Sensor for Thermometer {
    fn read(&self) -> f64 { self.temp_c }
    fn name(&self) -> &str { "Thermometer" }
}
impl Sensor for Accelerometer {
    fn read(&self) -> f64 { self.g_force }
    fn name(&self) -> &str { "Accelerometer" }
}

// Неоднородная коллекция через dyn: работает, но с затратами
fn read_all_dyn(sensors: &[Box<dyn Sensor>]) -> Vec<f64> {
    sensors.iter().map(|s| s.read()).collect()
    // Каждый .read() проходит через косвенное обращение vtable,
    // каждый Box выделяет память в куче
}
```

### Решение с перечислением

```rust
// Заменяем трейт-объект перечислением:
enum AnySensor {
    Gps(Gps),
    Thermometer(Thermometer),
    Accelerometer(Accelerometer),
}

impl AnySensor {
    fn read(&self) -> f64 {
        match self {
            AnySensor::Gps(s) => s.read(),
            AnySensor::Thermometer(s) => s.read(),
            AnySensor::Accelerometer(s) => s.read(),
        }
    }

    fn name(&self) -> &str {
        match self {
            AnySensor::Gps(s) => s.name(),
            AnySensor::Thermometer(s) => s.name(),
            AnySensor::Accelerometer(s) => s.name(),
        }
    }
}

// Теперь без выделения в куче и без vtable: значения хранятся внутри
fn read_all(sensors: &[AnySensor]) -> Vec<f64> {
    sensors.iter().map(|s| s.read()).collect()
    // Каждый .read() — ветвь match, компилятор встраивает всё
}

fn main() {
    let sensors = vec![
        AnySensor::Gps(Gps { lat: 47.6, lon: -122.3 }),
        AnySensor::Thermometer(Thermometer { temp_c: 72.5 }),
        AnySensor::Accelerometer(Accelerometer { g_force: 1.02 }),
    ];

    for sensor in &sensors {
        println!("{}: {:.2}", sensor.name(), sensor.read());
    }
}
```

### Реализация трейта на перечислении

Для совместимости можно реализовать исходный трейт на самом перечислении:

```rust
impl Sensor for AnySensor {
    fn read(&self) -> f64 {
        match self {
            AnySensor::Gps(s) => s.read(),
            AnySensor::Thermometer(s) => s.read(),
            AnySensor::Accelerometer(s) => s.read(),
        }
    }

    fn name(&self) -> &str {
        match self {
            AnySensor::Gps(s) => s.name(),
            AnySensor::Thermometer(s) => s.name(),
            AnySensor::Accelerometer(s) => s.name(),
        }
    }
}

// Теперь AnySensor подходит туда, где через обобщения ждут Sensor:
fn report<S: Sensor>(s: &S) {
    println!("{}: {:.2}", s.name(), s.read());
}
```

### Сокращение шаблонного кода макросом

Делегирование в ветвях повторяется. Макрос его убирает:

```rust
macro_rules! dispatch_sensor {
    ($self:expr, $method:ident $(, $arg:expr)*) => {
        match $self {
            AnySensor::Gps(s) => s.$method($($arg),*),
            AnySensor::Thermometer(s) => s.$method($($arg),*),
            AnySensor::Accelerometer(s) => s.$method($($arg),*),
        }
    };
}

impl Sensor for AnySensor {
    fn read(&self) -> f64     { dispatch_sensor!(self, read) }
    fn name(&self) -> &str    { dispatch_sensor!(self, name) }
}
```

В больших проектах это делает автоматически крейт `enum_dispatch`:

```rust
use enum_dispatch::enum_dispatch;

#[enum_dispatch]
trait Sensor {
    fn read(&self) -> f64;
    fn name(&self) -> &str;
}

#[enum_dispatch(Sensor)]
enum AnySensor {
    Gps,
    Thermometer,
    Accelerometer,
}
// Весь код делегирования порождается автоматически.
```

### `dyn Trait` и перечисление: как выбрать

```text
Набор типов закрыт, известен при компиляции?
├── ДА → предпочитайте перечисление: быстрее, без выделения в куче
│         ├── Мало вариантов, меньше примерно 20 → перечисление вручную
│         └── Много вариантов или набор растёт → крейт enum_dispatch
└── НЕТ → нужен dyn Trait: расширения, типы от пользователя
```

| Свойство | `dyn Trait` | Перечисление |
|----------|:-----------:|:-------------:|
| Цена диспетчеризации | Косвенное обращение vtable, около 2 нс | Предсказание ветвления, около 0,3 нс |
| Выделение в куче | Обычно да, Box | Нет, значение внутри |
| Дружелюбность к кэшу | Нет: переходы по указателям | Да: данные подряд |
| Открытость новым типам | ✅ реализовать может кто угодно | ❌ набор закрыт |
| Размер кода | Общий | Копия на каждый вариант |
| Требование совместимости с dyn | Да | Нет |
| Добавление варианта | Правок нет | Нужно обновить перечисление и ветви |

### Когда применять перечисление

| Сценарий | Рекомендация |
|----------|---------------|
| Типы диагностических тестов: CPU, GPU, NIC, память и другие | ✅ Перечисление: набор закрыт и известен при компиляции |
| Протоколы шин: SPI, I2C, UART и другие | ✅ Перечисление или конфигурационный трейт |
| Система расширений: пользователь загружает .so при работе | ❌ Нужен `dyn Trait` |
| Два-три варианта | ✅ Перечисление вручную |
| Более 10 вариантов с многими методами | ✅ Крейт `enum_dispatch` |
| Внутренний цикл, критичный по быстродействию | ✅ Перечисление: убирает vtable |

***

## Примеси возможностей: связанные типы как композиция без затрат

В Ruby поведение собирают **примесями**: `include SomeModule` добавляет классу методы.
Трейты Rust со **связанными типами, методами по умолчанию и бланкетными реализациями**
дают тот же результат, но:

- Всё разрешается **при компиляции**: сюрпризов с отсутствующим методом нет
- Каждый связанный тип — **переключатель**, меняющий результат методов по умолчанию
- Компилятор **мономорфизирует** каждую комбинацию: накладных расходов vtable нет

### Проблема: сквозные зависимости от шин

Подпрограммы диагностики оборудования делят общие операции: прочитать датчик IPMI,
переключить питание GPIO, снять температуру через SPI. Но разным проверкам нужны разные
комбинации. Иерархий наследования в Rust нет. Передача каждого дескриптора шины параметром
раздувает сигнатуры. Нужен способ **подмешивать** возможности шин по выбору.

### Шаг 1. Объявляем трейты-«ингредиенты»

Каждый ингредиент даёт одну возможность оборудования через связанный тип:

```rust
use std::io;

// ── Абстракции шин: трейты от команды оборудования ──────────
pub trait SpiBus {
    fn spi_transfer(&self, tx: &[u8], rx: &mut [u8]) -> io::Result<()>;
}

pub trait I2cBus {
    fn i2c_read(&self, addr: u8, reg: u8, buf: &mut [u8]) -> io::Result<()>;
    fn i2c_write(&self, addr: u8, reg: u8, data: &[u8]) -> io::Result<()>;
}

pub trait GpioPin {
    fn set_high(&self) -> io::Result<()>;
    fn set_low(&self) -> io::Result<()>;
    fn read_level(&self) -> io::Result<bool>;
}

pub trait IpmiBmc {
    fn raw_command(&self, net_fn: u8, cmd: u8, data: &[u8]) -> io::Result<Vec<u8>>;
    fn read_sensor(&self, sensor_id: u8) -> io::Result<f64>;
}

// ── Трейты-ингредиенты: по одному на шину, каждый со связанным типом ───
pub trait HasSpi {
    type Spi: SpiBus;
    fn spi(&self) -> &Self::Spi;
}

pub trait HasI2c {
    type I2c: I2cBus;
    fn i2c(&self) -> &Self::I2c;
}

pub trait HasGpio {
    type Gpio: GpioPin;
    fn gpio(&self) -> &Self::Gpio;
}

pub trait HasIpmi {
    type Ipmi: IpmiBmc;
    fn ipmi(&self) -> &Self::Ipmi;
}
```

Каждый ингредиент мал, обобщён и проверяется отдельно.

### Шаг 2. Объявляем трейты-«примеси»

Трейт-примесь объявляет нужные ингредиенты надтрейтами и даёт все свои методы
**по умолчанию**: реализующий тип получает их бесплатно:

```rust
/// Примесь: диагностика вентиляторов. Нужны I2C, тахометр, и GPIO, включение ШИМ.
pub trait FanDiagMixin: HasI2c + HasGpio {
    /// Читает обороты вентилятора с микросхемы тахометра по I2C.
    fn read_fan_rpm(&self, fan_id: u8) -> io::Result<u32> {
        let mut buf = [0u8; 2];
        self.i2c().i2c_read(0x48 + fan_id, 0x00, &mut buf)?;
        Ok(u16::from_be_bytes(buf) as u32 * 60) // импульсы тахометра дают обороты
    }

    /// Включает или выключает выход ШИМ вентилятора через GPIO.
    fn set_fan_pwm(&self, enable: bool) -> io::Result<()> {
        if enable { self.gpio().set_high() }
        else      { self.gpio().set_low() }
    }

    /// Полная проверка вентилятора: читаем обороты и сравниваем с порогом.
    fn check_fan_health(&self, fan_id: u8, min_rpm: u32) -> io::Result<bool> {
        let rpm = self.read_fan_rpm(fan_id)?;
        Ok(rpm >= min_rpm)
    }
}

/// Примесь: контроль температуры. Нужны SPI, АЦП термопары, и IPMI, датчики BMC.
pub trait TempMonitorMixin: HasSpi + HasIpmi {
    /// Читает термопару через АЦП SPI, например MAX31855.
    fn read_thermocouple(&self) -> io::Result<f64> {
        let mut rx = [0u8; 4];
        self.spi().spi_transfer(&[0x00; 4], &mut rx)?;
        let raw = i32::from_be_bytes(rx) >> 18; // 14 бит со знаком
        Ok(raw as f64 * 0.25)
    }

    /// Читает датчик температуры BMC через IPMI.
    fn read_bmc_temp(&self, sensor_id: u8) -> io::Result<f64> {
        self.ipmi().read_sensor(sensor_id)
    }

    /// Сверяет показания: термопара и BMC должны совпасть в пределах дельты.
    fn validate_temps(&self, sensor_id: u8, max_delta: f64) -> io::Result<bool> {
        let tc = self.read_thermocouple()?;
        let bmc = self.read_bmc_temp(sensor_id)?;
        Ok((tc - bmc).abs() <= max_delta)
    }
}

/// Примесь: управление питанием. Нужны GPIO, включение питания, и IPMI, журнал событий.
pub trait PowerSeqMixin: HasGpio + HasIpmi {
    /// Включает питание, проверяет напряжение через датчик IPMI.
    fn enable_power_rail(&self, sensor_id: u8) -> io::Result<bool> {
        self.gpio().set_high()?;
        std::thread::sleep(std::time::Duration::from_millis(50));
        let voltage = self.ipmi().read_sensor(sensor_id)?;
        Ok(voltage > 0.8) // выше 80 % от номинала: годно
    }

    /// Выключает питание и записывает событие выключения командой OEM IPMI.
    fn disable_power_rail(&self) -> io::Result<()> {
        self.gpio().set_low()?;
        // Пишем в BMC OEM-событие «питание отключено»
        self.ipmi().raw_command(0x2E, 0x01, &[0x00, 0x01])?;
        Ok(())
    }
}
```

### Шаг 3. Бланкетные реализации делают приём настоящей примесью

Главная строка: дайте ингредиенты и получите методы.

```rust
impl<T: HasI2c + HasGpio>  FanDiagMixin    for T {}
impl<T: HasSpi  + HasIpmi>  TempMonitorMixin for T {}
impl<T: HasGpio + HasIpmi>  PowerSeqMixin   for T {}
```

Любая структура с нужными трейтами ингредиентов **автоматически** получает все методы
примеси: без шаблонного кода, делегирования и наследования.

### Шаг 4. Сборка для рабочей системы

```rust
// ── Конкретные реализации шин для Linux ────────────────
struct LinuxSpi  { dev: String }
struct LinuxI2c  { dev: String }
struct SysfsGpio { pin: u32 }
struct IpmiTool  { timeout_secs: u32 }

impl SpiBus for LinuxSpi {
    fn spi_transfer(&self, _tx: &[u8], _rx: &mut [u8]) -> io::Result<()> {
        // ioctl для spidev: для краткости опущено
        Ok(())
    }
}
impl I2cBus for LinuxI2c {
    fn i2c_read(&self, _addr: u8, _reg: u8, _buf: &mut [u8]) -> io::Result<()> {
        // ioctl для i2c-dev: для краткости опущено
        Ok(())
    }
    fn i2c_write(&self, _addr: u8, _reg: u8, _data: &[u8]) -> io::Result<()> { Ok(()) }
}
impl GpioPin for SysfsGpio {
    fn set_high(&self) -> io::Result<()>  { /* /sys/class/gpio */ Ok(()) }
    fn set_low(&self) -> io::Result<()>   { Ok(()) }
    fn read_level(&self) -> io::Result<bool> { Ok(true) }
}
impl IpmiBmc for IpmiTool {
    fn raw_command(&self, _nf: u8, _cmd: u8, _data: &[u8]) -> io::Result<Vec<u8>> {
        // вызов ipmitool: для краткости опущено
        Ok(vec![])
    }
    fn read_sensor(&self, _id: u8) -> io::Result<f64> { Ok(25.0) }
}

// ── Рабочая платформа: все четыре шины ─────────────────────────
struct DiagPlatform {
    spi:  LinuxSpi,
    i2c:  LinuxI2c,
    gpio: SysfsGpio,
    ipmi: IpmiTool,
}

impl HasSpi  for DiagPlatform { type Spi  = LinuxSpi;  fn spi(&self)  -> &LinuxSpi  { &self.spi  } }
impl HasI2c  for DiagPlatform { type I2c  = LinuxI2c;  fn i2c(&self)  -> &LinuxI2c  { &self.i2c  } }
impl HasGpio for DiagPlatform { type Gpio = SysfsGpio; fn gpio(&self) -> &SysfsGpio { &self.gpio } }
impl HasIpmi for DiagPlatform { type Ipmi = IpmiTool;  fn ipmi(&self) -> &IpmiTool  { &self.ipmi } }

// Теперь у DiagPlatform есть ВСЕ методы примесей:
fn production_diagnostics(platform: &DiagPlatform) -> io::Result<()> {
    let rpm = platform.read_fan_rpm(0)?;       // из FanDiagMixin
    let tc  = platform.read_thermocouple()?;   // из TempMonitorMixin
    let ok  = platform.enable_power_rail(42)?;  // из PowerSeqMixin
    println!("Fan: {rpm} RPM, Temp: {tc}°C, Power: {ok}");
    Ok(())
}
```

### Шаг 5. Тесты с подменой, без оборудования

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::cell::Cell;

    struct MockSpi  { temp: Cell<f64> }
    struct MockI2c  { rpm: Cell<u32> }
    struct MockGpio { level: Cell<bool> }
    struct MockIpmi { sensor_val: Cell<f64> }

    impl SpiBus for MockSpi {
        fn spi_transfer(&self, _tx: &[u8], rx: &mut [u8]) -> io::Result<()> {
            // Кодируем температуру в формате MAX31855
            let raw = ((self.temp.get() / 0.25) as i32) << 18;
            rx.copy_from_slice(&raw.to_be_bytes());
            Ok(())
        }
    }
    impl I2cBus for MockI2c {
        fn i2c_read(&self, _addr: u8, _reg: u8, buf: &mut [u8]) -> io::Result<()> {
            let tach = (self.rpm.get() / 60) as u16;
            buf.copy_from_slice(&tach.to_be_bytes());
            Ok(())
        }
        fn i2c_write(&self, _: u8, _: u8, _: &[u8]) -> io::Result<()> { Ok(()) }
    }
    impl GpioPin for MockGpio {
        fn set_high(&self)  -> io::Result<()>   { self.level.set(true);  Ok(()) }
        fn set_low(&self)   -> io::Result<()>   { self.level.set(false); Ok(()) }
        fn read_level(&self) -> io::Result<bool> { Ok(self.level.get()) }
    }
    impl IpmiBmc for MockIpmi {
        fn raw_command(&self, _: u8, _: u8, _: &[u8]) -> io::Result<Vec<u8>> { Ok(vec![]) }
        fn read_sensor(&self, _: u8) -> io::Result<f64> { Ok(self.sensor_val.get()) }
    }

    // ── Частичная платформа: только шины для вентиляторов ─────────────────
    struct FanTestRig {
        i2c:  MockI2c,
        gpio: MockGpio,
    }
    impl HasI2c  for FanTestRig { type I2c  = MockI2c;  fn i2c(&self)  -> &MockI2c  { &self.i2c  } }
    impl HasGpio for FanTestRig { type Gpio = MockGpio; fn gpio(&self) -> &MockGpio { &self.gpio } }
    // FanTestRig получает FanDiagMixin, но НЕ TempMonitorMixin и НЕ PowerSeqMixin

    #[test]
    fn fan_health_check_passes_above_threshold() {
        let rig = FanTestRig {
            i2c:  MockI2c  { rpm: Cell::new(6000) },
            gpio: MockGpio { level: Cell::new(false) },
        };
        assert!(rig.check_fan_health(0, 4000).unwrap());
    }

    #[test]
    fn fan_health_check_fails_below_threshold() {
        let rig = FanTestRig {
            i2c:  MockI2c  { rpm: Cell::new(2000) },
            gpio: MockGpio { level: Cell::new(false) },
        };
        assert!(!rig.check_fan_health(0, 4000).unwrap());
    }
}
```

Заметьте: `FanTestRig` реализует только `HasI2c + HasGpio`, поэтому получает `FanDiagMixin`
автоматически. Но компилятор **откажет** в `rig.read_thermocouple()`: ограничение
`HasSpi` не выполнено. Это ограничение области примеси, проверяемое при компиляции.

### Условные методы: то, чего Ruby не умеет

Добавьте границы `where` отдельным методам по умолчанию. Метод **существует**, только
когда связанный тип удовлетворяет дополнительному ограничению:

```rust
/// Маркер: контроллер SPI поддерживает DMA
pub trait DmaCapable: SpiBus {
    fn dma_transfer(&self, tx: &[u8], rx: &mut [u8]) -> io::Result<()>;
}

/// Маркер: вывод GPIO поддерживает прерывания
pub trait InterruptCapable: GpioPin {
    fn wait_for_edge(&self, timeout_ms: u32) -> io::Result<bool>;
}

pub trait AdvancedDiagMixin: HasSpi + HasGpio {
    // Доступен всегда
    fn basic_probe(&self) -> io::Result<bool> {
        let mut rx = [0u8; 1];
        self.spi().spi_transfer(&[0xFF], &mut rx)?;
        Ok(rx[0] != 0x00)
    }

    // Существует, только когда контроллер SPI поддерживает DMA
    fn bulk_sensor_read(&self, buf: &mut [u8]) -> io::Result<()>
    where
        Self::Spi: DmaCapable,
    {
        self.spi().dma_transfer(&vec![0x00; buf.len()], buf)
    }

    // Существует, только когда вывод GPIO поддерживает прерывания
    fn wait_for_fault_signal(&self, timeout_ms: u32) -> io::Result<bool>
    where
        Self::Gpio: InterruptCapable,
    {
        self.gpio().wait_for_edge(timeout_ms)
    }
}

impl<T: HasSpi + HasGpio> AdvancedDiagMixin for T {}
```

Если SPI вашей платформы не поддерживает DMA, вызов `bulk_sensor_read()` даёт
**ошибку компиляции**, а не падение при работе. Ближайший аналог в Ruby — проверка
`respond_to?`, но она выполняется при развёртывании, а не при компиляции.

### Сочетание примесей

Несколько примесей могут делить один ингредиент: проблемы ромба нет.

```text
┌─────────────┐    ┌───────────┐    ┌──────────────┐
│ FanDiagMixin│    │TempMonitor│    │ PowerSeqMixin│
│  (I2C+GPIO) │    │ (SPI+IPMI)│    │  (GPIO+IPMI) │
└──────┬──────┘    └─────┬─────┘    └──────┬───────┘
       │                 │                 │
       │   ┌─────────────┴─────────────┐   │
       └──►│      DiagPlatform         │◄──┘
           │ HasSpi+HasI2c+HasGpio     │
           │        +HasIpmi           │
           └───────────────────────────┘
```

`DiagPlatform` реализует `HasGpio` **один раз**, и обе примеси `FanDiagMixin`
и `PowerSeqMixin` применяют один и тот же `self.gpio()`. В Ruby это были бы два модуля,
каждый со своим `self.gpio_pin`. Если бы они ждали разные номера выводов, конфликт
обнаружился бы при работе. В Rust его снимают на уровне типов.

### Сравнение: примеси Ruby и примеси возможностей Rust

| Критерий | Примеси Ruby | Примеси возможностей Rust |
|-----------|-------------|------------------------|
| Диспетчеризация | При работе, поиск в таблице методов | При компиляции, мономорфизация |
| Безопасное сочетание | Линеаризация MRO скрывает конфликты | Компилятор отклоняет неоднозначность |
| Условные методы | `respond_to?` при работе | Границы `where` при компиляции |
| Накладные расходы | Диспетчеризация и сборка мусора | Нет, встраивание |
| Тестируемость | Подмена метапрограммированием | Обобщение по типам-подменам |
| Новая шина | `include` при работе | Новый трейт ингредиента и пересборка |
| Гибкость при работе | `extend`, `prepend`, открытые классы | Нет, всё статически |

### Когда применять примеси возможностей

| Сценарий | Примеси? |
|----------|:-----------:|
| Несколько проверок делят логику чтения шин | ✅ |
| Испытательному стенду нужны разные наборы шин | ✅ частичные структуры ингредиентов |
| Методы верны только для части возможностей шины: DMA, IRQ | ✅ условные границы `where` |
| Нужна загрузка модулей при работе, расширения | ❌ применяйте `dyn Trait` или перечисление |
| Одна структура с одной шиной: делиться нечем | ❌ оставьте проще |
| Ингредиенты из разных крейтов с проблемами согласованности | ⚠️ применяйте обёртки newtype |

> **Главное — примеси возможностей**
>
> 1. **Трейт-ингредиент** — связанный тип и метод доступа, например `HasSpi`
> 2. **Трейт-примесь** — границы надтрейтов на ингредиенты и тела методов по умолчанию
> 3. **Бланкетная реализация** — `impl<T: HasX + HasY> Mixin for T {}`: методы добавляются сами
> 4. **Условные методы** — `where Self::Spi: DmaCapable` на отдельных методах по умолчанию
> 5. **Частичные платформы** — тестовые структуры только с нужными ингредиентами
> 6. **Затрат при работе нет**: компилятор порождает отдельный код для каждого типа платформы

***

## Типизированные команды: безопасность типа возврата в стиле GADT

В Haskell **обобщённые алгебраические типы данных (GADT)** позволяют каждому конструктору
уточнять параметр типа: проверяющий типы отличает `Expr Int` от `Expr Bool`. В Rust нет
прямого синтаксиса GADT, но **трейты со связанными типами** дают ту же гарантию: тип
команды **определяет** тип ответа, а их смешение — ошибка компиляции.

Приём особенно полезен в диагностике оборудования: команды IPMI, чтение регистров
и запросы датчиков возвращают разные физические величины, которые нельзя путать.

### Проблема: болото нетипизированных `Vec<u8>`

Большинство стеков IPMI на C и C++, как и наивные переносы на Rust, применяют сырые байты:

```rust
use std::io;

struct BmcConnectionUntyped { timeout_secs: u32 }

impl BmcConnectionUntyped {
    fn raw_command(&self, net_fn: u8, cmd: u8, data: &[u8]) -> io::Result<Vec<u8>> {
        // ... вызывает ipmitool ...
        Ok(vec![0x00, 0x19, 0x00]) // заглушка
    }
}

fn diagnose_thermal_untyped(bmc: &BmcConnectionUntyped) -> io::Result<()> {
    // Читаем температуру процессора: идентификатор датчика 0x20
    let raw = bmc.raw_command(0x04, 0x2D, &[0x20])?;
    let cpu_temp = raw[0] as f64;  // 🤞 надеемся, что байт 0 это значение

    // Читаем скорость вентилятора: идентификатор датчика 0x30
    let raw = bmc.raw_command(0x04, 0x2D, &[0x30])?;
    let fan_rpm = raw[0] as u32;  // 🐛 ОШИБКА: скорость вентилятора занимает 2 байта LE

    // Читаем напряжение на входе: идентификатор датчика 0x40
    let raw = bmc.raw_command(0x04, 0x2D, &[0x40])?;
    let voltage = raw[0] as f64;  // 🐛 ОШИБКА: нужно делить на 1000

    // 🐛 Сравниваем °C с оборотами: компилируется, но бессмысленно
    if cpu_temp > fan_rpm as f64 {
        println!("uh oh");
    }

    // 🐛 Передаём вольты как температуру: компилируется
    log_temp_untyped(voltage);
    log_volts_untyped(cpu_temp);

    Ok(())
}

fn log_temp_untyped(t: f64)  { println!("Temp: {t}°C"); }
fn log_volts_untyped(v: f64) { println!("Voltage: {v}V"); }
```

**Каждое показание имеет тип f64**, и компилятор не знает, что одно из них температура,
другое обороты, третье напряжение. Четыре разные ошибки компилируются без предупреждений:

| № | Ошибка | Последствие | Когда найдена |
|---|-----|-------------|------------|
| 1 | Обороты разобраны как 1 байт вместо 2 | Прочитано 25 RPM вместо 6400 | В рабочей системе, ночью, поток отказов вентиляторов |
| 2 | Напряжение не разделено на 1000 | 12 000 В вместо 12,0 В | Проверка порогов отмечает каждый блок питания |
| 3 | Сравнение °C с оборотами | Бессмысленный результат | Возможно, никогда |
| 4 | Вольты переданы в `log_temp_untyped()` | Тихое искажение данных в журналах | Через 6 месяцев при чтении истории |

### Решение: типизированные команды через связанные типы

#### Шаг 1. Доменные newtype

```rust
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Celsius(f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Rpm(u32);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Volts(f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Watts(f64);
```

#### Шаг 2. Трейт команды: аналог GADT

Ключ — связанный тип `Response`: он связывает команду с её типом возврата.

```rust
trait IpmiCmd {
    /// «Индекс» GADT: определяет, что вернёт execute().
    type Response;

    fn net_fn(&self) -> u8;
    fn cmd_byte(&self) -> u8;
    fn payload(&self) -> Vec<u8>;

    /// Разбор инкапсулирован ЗДЕСЬ: каждая команда знает раскладку своих байт.
    fn parse_response(&self, raw: &[u8]) -> io::Result<Self::Response>;
}
```

#### Шаг 3. Структура на команду, разбор написан один раз

```rust
struct ReadTemp { sensor_id: u8 }
impl IpmiCmd for ReadTemp {
    type Response = Celsius;  // ← «эта команда возвращает температуру»
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.sensor_id] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Celsius> {
        // Знаковый байт по спецификации SDR IPMI: написан и проверен один раз
        Ok(Celsius(raw[0] as i8 as f64))
    }
}

struct ReadFanSpeed { fan_id: u8 }
impl IpmiCmd for ReadFanSpeed {
    type Response = Rpm;     // ← «эта команда возвращает обороты»
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.fan_id] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Rpm> {
        // 2 байта LE: правильная раскладка, задана один раз
        Ok(Rpm(u16::from_le_bytes([raw[0], raw[1]]) as u32))
    }
}

struct ReadVoltage { rail: u8 }
impl IpmiCmd for ReadVoltage {
    type Response = Volts;   // ← «эта команда возвращает напряжение»
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.rail] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Volts> {
        // Милливольты в вольты: всегда верно
        Ok(Volts(u16::from_le_bytes([raw[0], raw[1]]) as f64 / 1000.0))
    }
}

struct ReadFru { fru_id: u8 }
impl IpmiCmd for ReadFru {
    type Response = String;
    fn net_fn(&self) -> u8 { 0x0A }
    fn cmd_byte(&self) -> u8 { 0x11 }
    fn payload(&self) -> Vec<u8> { vec![self.fru_id, 0x00, 0x00, 0xFF] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<String> {
        Ok(String::from_utf8_lossy(raw).to_string())
    }
}
```

#### Шаг 4. Исполнитель: без dyn, с мономорфизацией

```rust
struct BmcConnection { timeout_secs: u32 }

impl BmcConnection {
    /// Обобщённо по любой команде: компилятор порождает версию на каждый тип.
    fn execute<C: IpmiCmd>(&self, cmd: &C) -> io::Result<C::Response> {
        let raw = self.raw_send(cmd.net_fn(), cmd.cmd_byte(), &cmd.payload())?;
        cmd.parse_response(&raw)
    }

    fn raw_send(&self, _nf: u8, _cmd: u8, _data: &[u8]) -> io::Result<Vec<u8>> {
        Ok(vec![0x19, 0x00]) // заглушка: в рабочем коде вызывает ipmitool
    }
}
```

#### Шаг 5. Код вызывающего: все четыре ошибки стали ошибками компиляции

```rust
fn diagnose_thermal(bmc: &BmcConnection) -> io::Result<()> {
    let cpu_temp: Celsius = bmc.execute(&ReadTemp { sensor_id: 0x20 })?;
    let fan_rpm:  Rpm     = bmc.execute(&ReadFanSpeed { fan_id: 0x30 })?;
    let voltage:  Volts   = bmc.execute(&ReadVoltage { rail: 0x40 })?;

    // Ошибка 1 НЕВОЗМОЖНА: разбор живёт в ReadFanSpeed::parse_response
    // Ошибка 2 НЕВОЗМОЖНА: пересчёт живёт в ReadVoltage::parse_response

    // Ошибка 3 даёт ОШИБКУ КОМПИЛЯЦИИ:
    // if cpu_temp > fan_rpm { }
    //    ^^^^^^^^   ^^^^^^^
    //    Celsius    Rpm      → «mismatched types» ❌

    // Ошибка 4 даёт ОШИБКУ КОМПИЛЯЦИИ:
    // log_temperature(voltage);
    //                 ^^^^^^^  Volts, а нужен Celsius ❌

    // Компилируются только верные сравнения:
    if cpu_temp > Celsius(85.0) {
        println!("CPU overheating: {:?}", cpu_temp);
    }
    if fan_rpm < Rpm(4000) {
        println!("Fan too slow: {:?}", fan_rpm);
    }

    Ok(())
}

fn log_temperature(t: Celsius) { println!("Temp: {:?}", t); }
fn log_voltage(v: Volts)       { println!("Voltage: {:?}", v); }
```

### Макрос-DSL для диагностических сценариев

Для больших подпрограмм, где команды идут одна за другой, макрос даёт краткий
декларативный синтаксис и сохраняет полную типобезопасность:

```rust
/// Выполняет серию типизированных команд IPMI и возвращает кортеж результатов.
/// У каждого элемента кортежа тип Response своей команды.
macro_rules! diag_script {
    ($bmc:expr; $($cmd:expr),+ $(,)?) => {{
        ( $( $bmc.execute(&$cmd)?, )+ )
    }};
}

fn full_pre_flight(bmc: &BmcConnection) -> io::Result<()> {
    // Разворачивается в (Celsius, Rpm, Volts, String): каждый тип отслеживается
    let (temp, rpm, volts, board_pn) = diag_script!(bmc;
        ReadTemp     { sensor_id: 0x20 },
        ReadFanSpeed { fan_id:    0x30 },
        ReadVoltage  { rail:      0x40 },
        ReadFru      { fru_id:    0x00 },
    );

    println!("Board: {:?}", board_pn);
    println!("CPU: {:?}, Fan: {:?}, 12V: {:?}", temp, rpm, volts);

    // Проверки порогов без путаницы типов:
    assert!(temp  < Celsius(95.0), "CPU too hot");
    assert!(rpm   > Rpm(3000),     "Fan too slow");
    assert!(volts > Volts(11.4),   "12V rail sagging");

    Ok(())
}
```

Макрос — только синтаксический сахар: тип кортежа `(Celsius, Rpm, Volts, String)`
полностью выводит компилятор. Поменяйте две команды местами, и деструктуризация
сломается при компиляции, а не при работе.

### Перечисление для разнородного списка команд

Когда нужен `Vec` из разных команд, например настраиваемый сценарий из JSON,
применяйте перечисление и оставайтесь без `dyn`:

```rust
enum AnyReading {
    Temp(Celsius),
    Rpm(Rpm),
    Volt(Volts),
    Text(String),
}

enum AnyCmd {
    Temp(ReadTemp),
    Fan(ReadFanSpeed),
    Voltage(ReadVoltage),
    Fru(ReadFru),
}

impl AnyCmd {
    fn execute(&self, bmc: &BmcConnection) -> io::Result<AnyReading> {
        match self {
            AnyCmd::Temp(c)    => Ok(AnyReading::Temp(bmc.execute(c)?)),
            AnyCmd::Fan(c)     => Ok(AnyReading::Rpm(bmc.execute(c)?)),
            AnyCmd::Voltage(c) => Ok(AnyReading::Volt(bmc.execute(c)?)),
            AnyCmd::Fru(c)     => Ok(AnyReading::Text(bmc.execute(c)?)),
        }
    }
}

/// Динамический диагностический сценарий: команды загружаются при работе
fn run_script(bmc: &BmcConnection, script: &[AnyCmd]) -> io::Result<Vec<AnyReading>> {
    script.iter().map(|cmd| cmd.execute(bmc)).collect()
}
```

Вы теряете отслеживание типа каждого элемента, всё становится `AnyReading`, но получаете
гибкость при работе. Разбор при этом остаётся инкапсулированным в каждой реализации `IpmiCmd`.

### Тесты типизированных команд

```rust
#[cfg(test)]
mod tests {
    use super::*;

    struct StubBmc {
        responses: std::collections::HashMap<u8, Vec<u8>>,
    }

    impl StubBmc {
        fn execute<C: IpmiCmd>(&self, cmd: &C) -> io::Result<C::Response> {
            let key = cmd.payload()[0]; // идентификатор датчика как ключ
            let raw = self.responses.get(&key)
                .ok_or_else(|| io::Error::new(io::ErrorKind::NotFound, "no stub"))?;
            cmd.parse_response(raw)
        }
    }

    #[test]
    fn read_temp_parses_signed_byte() {
        let bmc = StubBmc {
            responses: [( 0x20, vec![0xE7] )].into() // -25 как i8 = 0xE7
        };
        let temp = bmc.execute(&ReadTemp { sensor_id: 0x20 }).unwrap();
        assert_eq!(temp, Celsius(-25.0));
    }

    #[test]
    fn read_fan_parses_two_byte_le() {
        let bmc = StubBmc {
            responses: [( 0x30, vec![0x00, 0x19] )].into() // 0x1900 = 6400
        };
        let rpm = bmc.execute(&ReadFanSpeed { fan_id: 0x30 }).unwrap();
        assert_eq!(rpm, Rpm(6400));
    }

    #[test]
    fn read_voltage_scales_millivolts() {
        let bmc = StubBmc {
            responses: [( 0x40, vec![0xE8, 0x2E] )].into() // 0x2EE8 = 12008 мВ
        };
        let v = bmc.execute(&ReadVoltage { rail: 0x40 }).unwrap();
        assert!((v.0 - 12.008).abs() < 0.001);
    }
}
```

Разбор каждой команды проверяется отдельно. Если `ReadFanSpeed` в новой редакции
спецификации IPMI перейдёт с 2 байт LE на 4 байта BE, вы поправите **один**
`parse_response`, а тест поймает регрессию.

### Соответствие GADT в Haskell

```text
GADT в Haskell                       Аналог в Rust
────────────────                     ───────────────────────
data Cmd a where                     trait IpmiCmd {
  ReadTemp :: SensorId -> Cmd Temp       type Response;
  ReadFan  :: FanId    -> Cmd Rpm        ...
                                     }

eval :: Cmd a -> IO a                fn execute<C: IpmiCmd>(&self, cmd: &C)
                                         -> io::Result<C::Response>

Уточнение типа в ветвях case         Мономорфизация: компилятор порождает
                                     execute::<ReadTemp>() → возвращает Celsius
                                     execute::<ReadFanSpeed>() → возвращает Rpm
```

Оба подхода гарантируют: **тип команды определяет тип возврата**. Rust достигает этого
мономорфизацией обобщений вместо анализа типов в ветвях: та же безопасность, без затрат
при работе.

### Было и стало

| Критерий | Без типов (`Vec<u8>`) | Типизированные команды |
|-----------|:---:|:---:|
| Строк на датчик | Около 3, повторяются в каждом месте вызова | Около 15, написаны и проверены один раз |
| Возможные ошибки разбора | В каждом месте вызова | В одной реализации `parse_response` |
| Путаница единиц | Без ограничений | Ноль: ошибка компиляции |
| Новый датчик | Правка N файлов и копирование разбора | Одна структура и одна реализация |
| Затраты при работе | — | Те же: мономорфизация |
| Автодополнение среды | Везде `f64` | `Celsius`, `Rpm`, `Volts`: самодокументируемо |
| Проверка кода | Нужно проверять каждый разбор байт | Один `parse_response` на датчик |
| Макрос-DSL | Не применим | `diag_script!(bmc; ReadTemp{..}, ReadFan{..})` даёт `(Celsius, Rpm)` |
| Динамические сценарии | Ручная диспетчеризация | Перечисление `AnyCmd`, всё ещё без `dyn` |

### Когда применять типизированные команды

| Сценарий | Рекомендация |
|----------|:--------------:|
| Чтение датчиков IPMI с разными физическими единицами | ✅ Типизированные команды |
| Карта регистров с полями разной ширины | ✅ Типизированные команды |
| Сообщения сетевого протокола «запрос и ответ» | ✅ Типизированные команды |
| Один тип команды с одним форматом ответа | ❌ Избыточно: возвращайте тип напрямую |
| Прототип, изучение неизвестного устройства | ❌ Сначала сырые байты, типы потом |
| Система расширений, где команды неизвестны при компиляции | ⚠️ Перечисление `AnyCmd` |

> **Главное — трейты**
> - Связанный тип даёт одну реализацию на тип; обобщённый параметр — много реализаций на тип
> - GAT открывают заимствующие итераторы и асинхронность в трейтах
> - Для закрытых наборов применяйте перечисление, оно быстрее; для открытых — `dyn Trait`, он гибче
> - `Any` и `TypeId` — крайний случай, когда типы неизвестны при компиляции

> **См. также:** [глава 1 — обобщения](ch01-generics-the-full-picture.md) разбирает мономорфизацию и рост кода. [Глава 3 — newtype и типовое состояние](ch03-the-newtype-and-type-state-patterns.md) применяет трейты с конфигурационным трейтом.

---

### Упражнение: хранилище со связанными типами ★★★ (около 40 минут)

Спроектируйте трейт `Repository` со связанными типами `Error`, `Id` и `Item`.
Реализуйте его для хранилища в памяти и покажите типобезопасность при компиляции.

<details>
<summary>🔑 Решение</summary>

```rust
use std::collections::HashMap;

trait Repository {
    type Item;
    type Id;
    type Error;

    fn get(&self, id: &Self::Id) -> Result<Option<&Self::Item>, Self::Error>;
    fn insert(&mut self, item: Self::Item) -> Result<Self::Id, Self::Error>;
    fn delete(&mut self, id: &Self::Id) -> Result<bool, Self::Error>;
}

#[derive(Debug, Clone)]
struct User {
    name: String,
    email: String,
}

struct InMemoryUserRepo {
    data: HashMap<u64, User>,
    next_id: u64,
}

impl InMemoryUserRepo {
    fn new() -> Self {
        InMemoryUserRepo { data: HashMap::new(), next_id: 1 }
    }
}

impl Repository for InMemoryUserRepo {
    type Item = User;
    type Id = u64;
    type Error = std::convert::Infallible;

    fn get(&self, id: &u64) -> Result<Option<&User>, Self::Error> {
        Ok(self.data.get(id))
    }

    fn insert(&mut self, item: User) -> Result<u64, Self::Error> {
        let id = self.next_id;
        self.next_id += 1;
        self.data.insert(id, item);
        Ok(id)
    }

    fn delete(&mut self, id: &u64) -> Result<bool, Self::Error> {
        Ok(self.data.remove(id).is_some())
    }
}

fn create_and_fetch<R: Repository>(repo: &mut R, item: R::Item) -> Result<(), R::Error>
where
    R::Item: std::fmt::Debug,
    R::Id: std::fmt::Debug,
{
    let id = repo.insert(item)?;
    println!("Inserted with id: {id:?}");
    let retrieved = repo.get(&id)?;
    println!("Retrieved: {retrieved:?}");
    Ok(())
}

fn main() {
    let mut repo = InMemoryUserRepo::new();
    create_and_fetch(&mut repo, User {
        name: "Alice".into(),
        email: "alice@example.com".into(),
    }).unwrap();
}
```

</details>

***
