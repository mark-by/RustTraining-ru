# 9. Умные указатели и внутренняя изменяемость 🟡

> **Что вы изучите:**
> - Box, Rc, Arc для выделения в куче и общего владения
> - Слабые ссылки для разрыва циклов Rc и Arc
> - Cell, RefCell и Cow для внутренней изменяемости
> - Pin для самоссылающихся типов и ManuallyDrop для управления временем жизни

## Box, Rc, Arc: выделение в куче и общее владение

```rust
// --- Box<T>: один владелец, выделение в куче ---
// Когда применять: рекурсивные типы, большие значения, трейт-объекты
let boxed: Box<i32> = Box::new(42);
println!("{}", *boxed); // Разыменование до i32

// Рекурсивный тип требует Box, иначе размер бесконечен:
enum List<T> {
    Cons(T, Box<List<T>>),
    Nil,
}

// Трейт-объект: динамическая диспетчеризация
let writer: Box<dyn std::io::Write> = Box::new(std::io::stdout());

// --- Rc<T>: несколько владельцев, один поток ---
// Когда применять: общее владение в одном потоке, без Send и Sync
use std::rc::Rc;

let a = Rc::new(vec![1, 2, 3]);
let b = Rc::clone(&a); // Увеличивает счётчик ссылок, глубокой копии НЕТ
let c = Rc::clone(&a);
println!("Ref count: {}", Rc::strong_count(&a)); // 3

// Все три указывают на один Vec. Когда уничтожат последний Rc,
// Vec освободится.

// --- Arc<T>: несколько владельцев, потокобезопасно ---
// Когда применять: общее владение между потоками
use std::sync::Arc;

let shared = Arc::new(String::from("shared data"));
let handles: Vec<_> = (0..5).map(|_| {
    let shared = Arc::clone(&shared);
    std::thread::spawn(move || println!("{shared}"))
}).collect();
for h in handles { h.join().unwrap(); }
```

### Слабые ссылки: разрыв циклов

`Rc` и `Arc` применяют подсчёт ссылок, который не освобождает циклы (A → B → A).
`Weak<T>` — дескриптор без владения: он **не** увеличивает число сильных ссылок:

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,   // НЕ держит родителя живым
    children: RefCell<Vec<Rc<Node>>>,
}

let parent = Rc::new(Node {
    value: 0, parent: RefCell::new(Weak::new()), children: RefCell::new(vec![]),
});
let child = Rc::new(Node {
    value: 1, parent: RefCell::new(Rc::downgrade(&parent)), children: RefCell::new(vec![]),
});
parent.children.borrow_mut().push(Rc::clone(&child));

// Обращаемся к родителю из ребёнка: возвращается Option<Rc<Node>>
if let Some(p) = child.parent.borrow().upgrade() {
    println!("Child's parent value: {}", p.value); // 0
}
// Когда parent уничтожат, strong_count станет 0 и память освободится.
// Тогда child.parent.upgrade() вернёт None.
```

**Правило**: `Rc` и `Arc` применяйте для рёбер владения, `Weak` — для обратных ссылок
и кэшей. В потокобезопасном коде берите `Arc<T>` с `sync::Weak<T>`.

### Cell и RefCell: внутренняя изменяемость

Иногда нужно изменять данные через общую ссылку `&`. Rust даёт *внутреннюю изменяемость*
с проверкой заимствований при работе:

```rust
use std::cell::{Cell, RefCell};

// --- Cell<T>: внутренняя изменяемость через копирование ---
// Только для типов Copy или для значений, которые можно подменить целиком
struct Counter {
    count: Cell<u32>,
}

impl Counter {
    fn new() -> Self { Counter { count: Cell::new(0) } }

    fn increment(&self) { // &self, а не &mut self
        self.count.set(self.count.get() + 1);
    }

    fn value(&self) -> u32 { self.count.get() }
}

// --- RefCell<T>: проверка заимствований при работе ---
// Возбуждает панику при нарушении правил заимствования во время работы
struct Cache {
    data: RefCell<Vec<String>>,
}

impl Cache {
    fn new() -> Self { Cache { data: RefCell::new(Vec::new()) } }

    fn add(&self, item: String) { // &self: снаружи выглядит неизменяемым
        self.data.borrow_mut().push(item); // &mut с проверкой при работе
    }

    fn get_all(&self) -> Vec<String> {
        self.data.borrow().clone() // & с проверкой при работе
    }

    fn bad_example(&self) {
        let _guard1 = self.data.borrow();
        // let _guard2 = self.data.borrow_mut();
        // ❌ ПАНИКА во время работы: нельзя &mut, пока жива &
    }
}
```

> **Cell и RefCell**: `Cell` не возбуждает панику: он копирует или подменяет значения,
> но работает только с типами `Copy` либо через `swap()` и `replace()`. `RefCell`
> работает с любым типом, но возбуждает панику при двойном изменяемом заимствовании.
> Ни тот, ни другой не реализует `Sync`: для потоков см. `Mutex` и `RwLock`.

### Cow: клонирование при записи

`Cow` (Clone on Write) хранит либо заимствованное, либо собственное значение.
Он клонирует данные *только* при необходимости изменения:

```rust
use std::borrow::Cow;

// Не выделяет память, когда изменение не нужно:
fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains('\t') {
        // Выделяем, только если нужно заменить табуляции
        Cow::Owned(input.replace('\t', "    "))
    } else {
        // Без выделения: возвращаем ссылку
        Cow::Borrowed(input)
    }
}

fn main() {
    let clean = "no tabs here";
    let dirty = "tabs\there";

    let r1 = normalize(clean); // Cow::Borrowed: выделения нет
    let r2 = normalize(dirty); // Cow::Owned: выделена новая String

    println!("{r1}");
    println!("{r2}");
}

// Полезно для параметров функций, которым владение МОЖЕТ понадобиться:
fn process(data: Cow<'_, [u8]>) {
    // Читаем данные без копирования
    println!("Length: {}", data.len());
    // Если нужно изменить, Cow сам клонирует:
    let mut owned = data.into_owned(); // Клонирует, только если было Borrowed
    owned.push(0xFF);
}
```

#### `Cow<'_, [u8]>` для двоичных данных

`Cow` особенно полезен в API для байт, где данные могут требовать преобразования:
вставка контрольной суммы, дополнение, экранирование. Это убирает выделение `Vec<u8>`
на частом быстром пути:

```rust
use std::borrow::Cow;

/// Дополняет кадр до минимальной длины, заимствуя данные, когда дополнение не нужно.
fn pad_frame(frame: &[u8], min_len: usize) -> Cow<'_, [u8]> {
    if frame.len() >= min_len {
        Cow::Borrowed(frame)  // Длина уже достаточна: выделения нет
    } else {
        let mut padded = frame.to_vec();
        padded.resize(min_len, 0x00);
        Cow::Owned(padded)    // Выделяем, только когда дополнение нужно
    }
}

let short = pad_frame(&[0xDE, 0xAD], 8);    // Owned: дополнено до 8 байт
let long  = pad_frame(&[0; 64], 8);          // Borrowed: уже не меньше 8
```

> **Совет**: сочетайте `Cow<[u8]>` с `bytes::Bytes` (глава 11), когда нужен общий доступ
> с подсчётом ссылок к буферам, которые могут преобразовываться.

### Какой указатель выбрать

| Указатель | Владельцев | Потокобезопасность | Изменяемость | Когда применять |
|---------|:-----------:|:-----------:|:----------:|----------|
| `Box<T>` | 1 | ✅ если T реализует Send | Через `&mut` | Выделение в куче, трейт-объекты, рекурсивные типы |
| `Rc<T>` | N | ❌ | Нет, оберните в Cell или RefCell | Общее владение в одном потоке, графы и деревья |
| `Arc<T>` | N | ✅ | Нет, оберните в Mutex или RwLock | Общее владение между потоками |
| `Cell<T>` | — | ❌ | `.get()` и `.set()` | Внутренняя изменяемость для типов Copy |
| `RefCell<T>` | — | ❌ | `.borrow()` и `.borrow_mut()` | Внутренняя изменяемость любого типа в одном потоке |
| `Cow<'_, T>` | 0 или 1 | ✅ если T реализует Send | Клонирование при записи | Когда данные часто не меняются |

### Pin и самоссылающиеся типы

`Pin<P>` запрещает перемещение значения в памяти. Это важно для **самоссылающихся типов**
(структур с указателем на собственные данные) и для `Future`, которые могут хранить
ссылки через точки `.await`.

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;

// Самоссылающаяся структура, упрощённо:
struct SelfRef {
    data: String,
    ptr: *const String, // Указывает на data выше
    _pin: PhantomPinned, // Отключает Unpin: перемещать нельзя
}

impl SelfRef {
    fn new(s: &str) -> Pin<Box<Self>> {
        let val = SelfRef {
            data: s.to_string(),
            ptr: std::ptr::null(),
            _pin: PhantomPinned,
        };
        let mut boxed = Box::pin(val);

        // БЕЗОПАСНОСТЬ: после установки указателя данные не перемещаются
        let self_ptr: *const String = &boxed.data;
        unsafe {
            let mut_ref = Pin::as_mut(&mut boxed);
            Pin::get_unchecked_mut(mut_ref).ptr = self_ptr;
        }
        boxed
    }

    fn data(&self) -> &str {
        &self.data
    }

    fn ptr_data(&self) -> &str {
        // БЕЗОПАСНОСТЬ: ptr установлен на self.data, пока значение закреплено
        unsafe { &*self.ptr }
    }
}

fn main() {
    let pinned = SelfRef::new("hello");
    assert_eq!(pinned.data(), pinned.ptr_data()); // Оба "hello"
    // std::mem::swap сделал бы ptr недействительным, но Pin это запрещает
}
```

**Ключевые понятия**:

| Понятие | Значение |
|---------|--------|
| `Unpin`, автоматический трейт | «Перемещать этот тип безопасно». Большинство типов реализуют `Unpin` по умолчанию |
| `!Unpin` и `PhantomPinned` | «У меня внутренние указатели, не перемещайте» |
| `Pin<&mut T>` | Изменяемая ссылка, гарантирующая, что `T` не переместится |
| `Pin<Box<T>>` | Значение с владением, закреплённое в куче |

**Почему это важно для асинхронности**: каждая `async fn` разворачивается в `Future`.
Такой фьючер может хранить ссылки через точки `.await`, то есть становится самоссылающимся.
Среда исполнения применяет `Pin<&mut Future>`, чтобы гарантировать, что после первого
опроса фьючер не переместится.

```rust
// Когда вы пишете:
async fn fetch(url: &str) -> String {
    let response = http_get(url).await; // ссылка живёт через await
    response.text().await
}

// Компилятор порождает структуру автомата с !Unpin,
// а среда исполнения закрепляет её до вызова Future::poll().
```

> **Когда думать о Pin**: при ручной реализации `Future`, при написании асинхронных
> сред и комбинаторов, в любой структуре с самоссылающимися указателями. В обычном
> прикладном коде `async/await` скрывает закрепление. Подробнее см. книгу
> «Асинхронный Rust».
>
> **Готовые крейты**: для самоссылающихся структур без ручного `Pin` рассмотрите
> [`ouroboros`](https://crates.io/crates/ouroboros) или
> [`self_cell`](https://crates.io/crates/self_cell). Они порождают безопасные обёртки
> с верным закреплением и уничтожением.

### Проекции Pin — структурное закрепление

Когда у вас есть `Pin<&mut MyStruct>`, часто нужен доступ к отдельным полям.
Приём **проекция Pin** даёт безопасный переход от `Pin<&mut Struct>` к `Pin<&mut Field>`
для закреплённых полей. Для незакреплённых полей она даёт `&mut Field`.

#### Проблема: доступ к полям закреплённого типа

```rust
use std::pin::Pin;
use std::marker::PhantomPinned;

struct MyFuture {
    data: String,              // Обычное поле: перемещать безопасно
    state: InternalState,      // Самоссылающееся: должно оставаться закреплённым
    _pin: PhantomPinned,
}

enum InternalState {
    Waiting { ptr: *const String }, // Указывает на data: самоссылка
    Done,
}

// Дан Pin<&mut MyFuture>. Как получить доступ к data и state?
// Просто написать pinned.data НЕЛЬЗЯ: компилятор не даст &mut
// на поле закреплённого значения без unsafe.
```

#### Ручная проекция Pin (unsafe)

```rust
impl MyFuture {
    // Проекция на data: поле структурно не закреплено, перемещать безопасно
    fn data(self: Pin<&mut Self>) -> &mut String {
        // БЕЗОПАСНОСТЬ: data структурно не закреплено. Перемещение одного
        // data не перемещает всю структуру, гарантия Pin сохраняется.
        unsafe { &mut self.get_unchecked_mut().data }
    }

    // Проекция на state: поле структурно ЗАКРЕПЛЕНО
    fn state(self: Pin<&mut Self>) -> Pin<&mut InternalState> {
        // БЕЗОПАСНОСТЬ: state структурно закреплено. Инвариант Pin
        // сохраняется, потому что возвращается Pin<&mut InternalState>.
        unsafe { Pin::new_unchecked(&mut self.get_unchecked_mut().state) }
    }
}
```

**Правила структурного закрепления**. Поле считается структурно закреплённым, если:
1. Перемещение или подмена этого поля может нарушить самоссылку
2. Реализация `Drop` структуры не перемещает это поле
3. Структура имеет `!Unpin`: это обеспечивает `PhantomPinned` или поле с `!Unpin`

#### `pin-project` — безопасные проекции без unsafe

Крейт `pin-project` порождает доказуемо верные проекции при компиляции и убирает
ручной `unsafe`:

```rust
use pin_project::pin_project;
use std::pin::Pin;
use std::future::Future;
use std::task::{Context, Poll};

#[pin_project]                   // <-- Порождает методы проекции
struct TimedFuture<F: Future> {
    #[pin]                       // <-- Структурно закреплено: это Future
    inner: F,
    started_at: std::time::Instant, // НЕ закреплено: обычные данные
}

impl<F: Future> Future for TimedFuture<F> {
    type Output = (F::Output, std::time::Duration);

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();  // Безопасно: метод порождён pin_project
        //   this.inner      : Pin<&mut F>              — закреплённое поле
        //   this.started_at : &mut std::time::Instant — незакреплённое поле

        match this.inner.poll(cx) {
            Poll::Ready(output) => {
                let elapsed = this.started_at.elapsed();
                Poll::Ready((output, elapsed))
            }
            Poll::Pending => Poll::Pending,
        }
    }
}
```

#### `pin-project` и ручная проекция

| Свойство | Вручную (`unsafe`) | `pin-project` |
|--------|-------------------|---------------|
| Безопасность | Инварианты доказывает автор | Проверяет компилятор |
| Шаблонный код | Мало, но легко ошибиться | Нет: макрос derive |
| Взаимодействие с `Drop` | Поля нельзя перемещать | Проверяется через `#[pinned_drop]` |
| Стоимость компиляции | Нет | Разворачивание процедурного макроса |
| Случай применения | Примитивы, `no_std` | Прикладной и библиотечный код |

#### `#[pinned_drop]` — Drop для закреплённых типов

Когда у типа есть поля `#[pin]`, `pin-project` требует `#[pinned_drop]` вместо
обычной реализации `Drop`. Так исключается случайное перемещение закреплённых полей:

```rust
use pin_project::{pin_project, pinned_drop};
use std::pin::Pin;

#[pin_project(PinnedDrop)]
struct Connection<F> {
    #[pin]
    future: F,
    buffer: Vec<u8>,  // Не закреплено: в drop перемещать можно
}

#[pinned_drop]
impl<F> PinnedDrop for Connection<F> {
    fn drop(self: Pin<&mut Self>) {
        let this = self.project();
        // this.future — Pin<&mut F>: перемещать нельзя, только уничтожить на месте
        // this.buffer — &mut Vec<u8>: можно очистить и так далее
        this.buffer.clear();
        println!("Connection dropped, buffer cleared");
    }
}
```

#### Когда проекции Pin нужны на практике

> **Примечание**: диаграмма ниже написана на Mermaid. Она отображается на GitHub
> и в инструментах с поддержкой Mermaid: mdBook с расширением `mermaid`, VS Code
> с расширением Mermaid. В обычных просмотрщиках виден исходный текст.

```mermaid
graph TD
    A["Реализуете Future вручную?"] -->|Да| B["Фьючер хранит ссылки<br/>через точки .await?"]
    A -->|Нет| C["async/await сам управляет Pin<br/>✅ Проекции не нужны"]
    B -->|Да| D["Примените #[pin_project]<br/>к структуре фьючера"]
    B -->|Нет| E["Фьючер реализует Unpin<br/>✅ Проекции не нужны"]
    D --> F["Помечайте фьючеры и потоки #[pin]<br/>Поля данных оставляйте без #[pin]"]

    style C fill:#91e5a3,color:#000
    style E fill:#91e5a3,color:#000
    style D fill:#ffa07a,color:#000
    style F fill:#ffa07a,color:#000
```

> **Правило**: если вы оборачиваете другой `Future` или `Stream`, применяйте `pin-project`.
> В прикладном коде на `async/await` проекции Pin не нужны. Приёмы комбинаторов
> с проекциями Pin разобраны в книге «Асинхронный Rust».

### Порядок уничтожения и ManuallyDrop

Порядок уничтожения в Rust определён, но у него есть правила, которые стоит знать.

#### Правила порядка уничтожения

```rust
struct Label(&'static str);

impl Drop for Label {
    fn drop(&mut self) { println!("Dropping {}", self.0); }
}

fn main() {
    let a = Label("first");   // Объявлена первой
    let b = Label("second");  // Объявлена второй
    let c = Label("third");   // Объявлена третьей
}
// Вывод:
//   Dropping third    ← локальные переменные уничтожаются в ОБРАТНОМ порядке объявления
//   Dropping second
//   Dropping first
```

**Три правила**:

| Что | Порядок уничтожения | Причина |
|------|-----------|----------|
| **Локальные переменные** | Обратный порядок объявления | Поздние переменные могут ссылаться на ранние |
| **Поля структуры** | Порядок объявления, сверху вниз | Совпадает с порядком создания: стабильно с Rust 1.0, закреплено [RFC 1857](https://rust-lang.github.io/rfcs/1857-stabilize-drop-order.html) |
| **Элементы кортежа** | Порядок объявления, слева направо | `(a, b, c)`: сначала `a`, затем `b`, затем `c` |

```rust
struct Server {
    listener: Label,  // Уничтожается первым
    handler: Label,   // Уничтожается вторым
    logger: Label,    // Уничтожается третьим
}
// Поля уничтожаются сверху вниз, в порядке объявления.
// Это важно, когда поля ссылаются друг на друга или держат ресурсы.
```

> **Практическое следствие**: если в структуре есть `JoinHandle` и `Sender`,
> порядок полей определяет, что уничтожится первым. Если поток читает из канала,
> сначала уничтожьте `Sender`, чтобы закрыть канал и дать потоку выйти, затем
> дождитесь дескриптора. Разместите `Sender` выше `JoinHandle`.

#### `ManuallyDrop<T>` — отключение автоматического уничтожения

`ManuallyDrop<T>` оборачивает значение и не даёт деструктору выполниться автоматически.
Ответственность за уничтожение или намеренную утечку берёт на себя автор кода:

```rust
use std::mem::ManuallyDrop;

// Случай 1. Не допускаем двойного освобождения в unsafe-коде
struct TwoPhaseBuffer {
    // Vec нужно уничтожить самим, чтобы управлять моментом
    data: ManuallyDrop<Vec<u8>>,
    committed: bool,
}

impl TwoPhaseBuffer {
    fn new(capacity: usize) -> Self {
        TwoPhaseBuffer {
            data: ManuallyDrop::new(Vec::with_capacity(capacity)),
            committed: false,
        }
    }

    fn write(&mut self, bytes: &[u8]) {
        self.data.extend_from_slice(bytes);
    }

    fn commit(&mut self) {
        self.committed = true;
        println!("Committed {} bytes", self.data.len());
    }
}

impl Drop for TwoPhaseBuffer {
    fn drop(&mut self) {
        if !self.committed {
            println!("Rolling back — dropping uncommitted data");
        }
        // БЕЗОПАСНОСТЬ: data всегда корректно; уничтожаем ровно один раз.
        unsafe { ManuallyDrop::drop(&mut self.data); }
    }
}
```

```rust
// Случай 2. Намеренная утечка: например, глобальные единственные экземпляры
fn leaked_string() -> &'static str {
    // Box::leak() — идиоматичный способ создать ссылку &'static:
    let s = String::from("lives forever");
    Box::leak(s.into_boxed_str())
    // ⚠️ Это управляемая утечка памяти. Выделение String в куче
    // не освобождается никогда. Применяйте только для долгоживущих
    // единственных экземпляров.
}

// Вариант через ManuallyDrop, требует unsafe:
// ⚠️ Предпочитайте Box::leak() выше. Этот код показывает только семантику
// ManuallyDrop: отключение Drop при живых данных в куче.
fn leaked_string_manual() -> &'static str {
    use std::mem::ManuallyDrop;
    let md = ManuallyDrop::new(String::from("lives forever"));
    // БЕЗОПАСНОСТЬ: ManuallyDrop запрещает освобождение, данные в куче
    // живут вечно, поэтому ссылка 'static корректна.
    unsafe { &*(md.as_str() as *const str) }
}
```

```rust
// Случай 3. Поля объединения: в каждый момент активно только одно
use std::mem::ManuallyDrop;

union IntOrString {
    i: u64,
    s: ManuallyDrop<String>,
    // У String есть Drop, поэтому в объединении её ОБЯЗАТЕЛЬНО
    // оборачивают в ManuallyDrop: компилятор не знает, какое поле активно.
}

// Автоматического Drop нет: код, создавший IntOrString, отвечает и за очистку.
// Если активно поле String, вызовите:
//   unsafe { ManuallyDrop::drop(&mut value.s); }
// без реализации Drop объединение просто утекает: неопределённого поведения нет,
// только утечка.
```

**ManuallyDrop и `mem::forget`**:

| | `ManuallyDrop<T>` | `mem::forget(value)` |
|---|---|---|
| Когда | Оборачивают при создании | Расходуют позже |
| Доступ к значению | `&*md` и `&mut *md` | Значения больше нет |
| Уничтожение позже | `ManuallyDrop::drop(&mut md)` | Невозможно |
| Случай применения | Точное управление временем жизни | Утечка без управления |

> **Правило**: `ManuallyDrop` применяйте в небезопасных абстракциях, где нужно управлять
> *точным* моментом вызова деструктора. В безопасном прикладном коде он почти не нужен:
> автоматический порядок уничтожения работает верно.

> **Главное — умные указатели**
> - `Box` для единственного владельца в куче; `Rc` и `Arc` для общего владения в одном потоке и между потоками
> - `Cell` и `RefCell` дают внутреннюю изменяемость; `RefCell` возбуждает панику при нарушении правил
> - `Cow` избегает выделения на частом пути; `Pin` запрещает перемещение самоссылающихся типов
> - Порядок уничтожения: поля уничтожаются в порядке объявления (RFC 1857), локальные переменные в обратном порядке

> **См. также:** [глава 6 — одновременность](ch06-concurrency-vs-parallelism-vs-threads.md) разбирает приёмы Arc и Mutex. [Глава 4 — PhantomData](ch04-phantomdata-types-that-carry-no-data.md) объясняет PhantomData рядом с умными указателями.

```mermaid
graph TD
    Box["Box&lt;T&gt;<br>Один владелец, куча"] --> Heap["Память в куче"]
    Rc["Rc&lt;T&gt;<br>Общий, один поток"] --> Heap
    Arc["Arc&lt;T&gt;<br>Общий, много потоков"] --> Heap

    Rc --> Weak1["Weak&lt;T&gt;<br>Без владения"]
    Arc --> Weak2["Weak&lt;T&gt;<br>Без владения"]

    Cell["Cell&lt;T&gt;<br>Изменяемость для Copy"] --> Stack["Стек и внутренние данные"]
    RefCell["RefCell&lt;T&gt;<br>Проверка при работе"] --> Stack
    Cow["Cow&lt;T&gt;<br>Клонирование при записи"] --> Stack

    style Box fill:#d4efdf,stroke:#27ae60,color:#000
    style Rc fill:#e8f4f8,stroke:#2980b9,color:#000
    style Arc fill:#e8f4f8,stroke:#2980b9,color:#000
    style Weak1 fill:#fef9e7,stroke:#f1c40f,color:#000
    style Weak2 fill:#fef9e7,stroke:#f1c40f,color:#000
    style Cell fill:#fdebd0,stroke:#e67e22,color:#000
    style RefCell fill:#fdebd0,stroke:#e67e22,color:#000
    style Cow fill:#fdebd0,stroke:#e67e22,color:#000
    style Heap fill:#f5f5f5,stroke:#999,color:#000
    style Stack fill:#f5f5f5,stroke:#999,color:#000
```

---

### Упражнение: граф с подсчётом ссылок ★★ (около 30 минут)

Постройте ориентированный граф на `Rc<RefCell<Node>>`. У каждого узла есть имя и список детей.
Создайте цикл A → B → C → A, где `Weak` разрывает обратное ребро. Убедитесь, что утечки памяти нет, через `Rc::strong_count`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    name: String,
    children: Vec<Rc<RefCell<Node>>>,
    back_ref: Option<Weak<RefCell<Node>>>,
}

impl Node {
    fn new(name: &str) -> Rc<RefCell<Self>> {
        Rc::new(RefCell::new(Node {
            name: name.to_string(),
            children: Vec::new(),
            back_ref: None,
        }))
    }
}

impl Drop for Node {
    fn drop(&mut self) {
        println!("Dropping {}", self.name);
    }
}

fn main() {
    let a = Node::new("A");
    let b = Node::new("B");
    let c = Node::new("C");

    // A → B → C, а C ссылается обратно на A через Weak
    a.borrow_mut().children.push(Rc::clone(&b));
    b.borrow_mut().children.push(Rc::clone(&c));
    c.borrow_mut().back_ref = Some(Rc::downgrade(&a)); // Слабая ссылка

    println!("A strong count: {}", Rc::strong_count(&a)); // 1: только привязка a
    println!("B strong count: {}", Rc::strong_count(&b)); // 2: b и ребёнок A
    println!("C strong count: {}", Rc::strong_count(&c)); // 2: c и ребёнок B

    // Поднимаем слабую ссылку, чтобы проверить работу:
    let c_ref = c.borrow();
    if let Some(back) = &c_ref.back_ref {
        if let Some(a_ref) = back.upgrade() {
            println!("C points back to: {}", a_ref.borrow().name);
        }
    }
    // Когда a, b и c выйдут из области видимости, все Node уничтожатся:
    // цикл не держит память.
}
```

</details>

***
