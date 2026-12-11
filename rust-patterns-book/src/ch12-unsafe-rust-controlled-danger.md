# 12. Небезопасный Rust — управляемый риск 🔴

> **Что вы изучите:**
> - Пять супервозможностей `unsafe` и когда каждая нужна
> - Корректные абстракции: безопасный API, небезопасная внутренняя часть
> - Приёмы FFI для вызова C из Rust и обратно
> - Частые ловушки неопределённого поведения и приёмы аренных и слэб-аллокаторов

## Пять супервозможностей unsafe

`unsafe` открывает пять операций, которые компилятор проверить не может:

```rust
// БЕЗОПАСНОСТЬ: каждая операция объяснена ниже.
unsafe {
    // 1. Разыменование сырого указателя
    let ptr: *const i32 = &42;
    let value = *ptr; // Указатель может быть висячим или нулевым

    // 2. Вызов небезопасной функции
    let layout = std::alloc::Layout::new::<u64>();
    let mem = std::alloc::alloc(layout);

    // 3. Доступ к изменяемой статической переменной
    static mut COUNTER: u32 = 0;
    COUNTER += 1; // Гонка данных при доступе из нескольких потоков

    // 4. Реализация небезопасного трейта
    // unsafe impl Send for MyType {}

    // 5. Доступ к полям объединения
    // union IntOrFloat { i: i32, f: f32 }
    // let u = IntOrFloat { i: 42 };
    // let f = u.f; // Переинтерпретация битов: может дать мусор
}
```

> **Главный принцип**: `unsafe` не отключает проверку заимствований и систему типов.
> Он открывает только эти пять возможностей. Все остальные правила Rust действуют.

### Корректные абстракции

Смысл `unsafe` — строить **безопасные абстракции** вокруг небезопасных операций:

```rust
/// Буфер фиксированной ёмкости в стеке.
/// Все открытые методы безопасны: unsafe инкапсулирован.
pub struct StackBuf<T, const N: usize> {
    data: [std::mem::MaybeUninit<T>; N],
    len: usize,
}

impl<T, const N: usize> StackBuf<T, N> {
    pub fn new() -> Self {
        StackBuf {
            // Каждый элемент — отдельный MaybeUninit, unsafe не нужен.
            // Блоки `const { ... }` с Rust 1.79 повторяют const-выражение
            // N раз, даже если T не реализует Copy.
            data: [const { std::mem::MaybeUninit::uninit() }; N],
            len: 0,
        }
    }

    pub fn push(&mut self, value: T) -> Result<(), T> {
        if self.len >= N {
            return Err(value); // Буфер полон: возвращаем значение вызывающему
        }
        // БЕЗОПАСНОСТЬ: len < N, поэтому data[len] в границах.
        // В слот MaybeUninit записывается корректное значение T.
        self.data[self.len] = std::mem::MaybeUninit::new(value);
        self.len += 1;
        Ok(())
    }

    pub fn get(&self, index: usize) -> Option<&T> {
        if index < self.len {
            // БЕЗОПАСНОСТЬ: index < len, а все data[0..len] инициализированы.
            Some(unsafe { self.data[index].assume_init_ref() })
        } else {
            None
        }
    }
}

impl<T, const N: usize> Drop for StackBuf<T, N> {
    fn drop(&mut self) {
        // БЕЗОПАСНОСТЬ: data[0..len] инициализированы, уничтожаем их корректно.
        for i in 0..self.len {
            unsafe { self.data[i].assume_init_drop(); }
        }
    }
}
```

**Три правила корректного небезопасного кода**:

1. **Описывайте инварианты**: каждый комментарий `// SAFETY:` объясняет, почему операция допустима
2. **Инкапсулируйте**: `unsafe` находится внутри безопасного API, пользователь не может вызвать неопределённое поведение
3. **Минимизируйте**: `unsafe` занимает как можно меньший блок

### Приёмы FFI: вызов C из Rust

```rust
// Объявляем сигнатуру функции C:
extern "C" {
    fn strlen(s: *const std::ffi::c_char) -> usize;
    fn printf(format: *const std::ffi::c_char, ...) -> std::ffi::c_int;
}

// Безопасная обёртка:
fn safe_strlen(s: &str) -> usize {
    let c_string = std::ffi::CString::new(s).expect("string contains null byte");
    // БЕЗОПАСНОСТЬ: c_string — корректная строка с нулём в конце, живёт на время вызова.
    unsafe { strlen(c_string.as_ptr()) }
}

// Вызов Rust из C: экспортируем функцию
#[no_mangle]
pub extern "C" fn rust_add(a: i32, b: i32) -> i32 {
    a + b
}
```

**Частые типы FFI**:

| Rust | C | Примечание |
|------|---|-------|
| `i32` и `u32` | `int32_t` и `uint32_t` | Фиксированная ширина, безопасно |
| `*const T` и `*mut T` | `const T*` и `T*` | Сырые указатели |
| `std::ffi::CStr` | `const char*`, заимствовано | Строка с нулём в конце, заимствованная |
| `std::ffi::CString` | `char*`, во владении | Строка с нулём в конце, собственная |
| `std::ffi::c_void` | `void` | Цель непрозрачного указателя |
| `Option<fn(...)>` | Указатель на функцию или NULL | `None` соответствует NULL |

### Частые ловушки неопределённого поведения

| Ловушка | Пример | Почему это неопределённое поведение |
|---------|---------|------------|
| Разыменование null | `*std::ptr::null::<i32>()` | Разыменование null всегда неопределённое поведение |
| Висячий указатель | Разыменование после `drop()` | Память может быть переиспользована |
| Гонка данных | Два потока пишут в `static mut` | Несинхронизированные одновременные записи |
| Неверный `assume_init` | `MaybeUninit::<String>::uninit().assume_init()` | Чтение неинициализированной памяти. **Примечание**: `[const { MaybeUninit::uninit() }; N]` с Rust 1.79 — безопасный способ создать массив `MaybeUninit`, без `unsafe` и `assume_init`, см. `StackBuf::new()` выше. |
| Нарушение алиасинга | Две ссылки `&mut` на одни данные | Нарушает модель алиасинга Rust |
| Недопустимое значение перечисления | `std::mem::transmute::<u8, bool>(2)` | `bool` принимает только 0 и 1 |

> **Когда `unsafe` нужен в рабочем коде**:
> - На границах FFI: вызов кода C и C++
> - Во внутренних циклах, критичных по быстродействию: убрать проверки границ
> - В построении примитивов: `Vec` и `HashMap` применяют `unsafe` внутри
> - В прикладной логике `unsafe` не нужен, если его можно избежать

### Свои аллокаторы: арены и слэбы

В C для особых схем выделения пишут свои замены `malloc()`: аренные аллокаторы,
освобождающие всё сразу, слэб-аллокаторы для объектов фиксированного размера,
пуловые аллокаторы для систем с высокой нагрузкой. Rust даёт ту же возможность через
трейт `GlobalAlloc` и крейты аллокаторов. Дополнительно арены с временем жизни
**предотвращают использование после освобождения при компиляции**.

#### Аренные аллокаторы: выделение пакетом, освобождение пакетом

Арена выделяет память сдвигом указателя вперёд. Отдельный элемент освободить нельзя:
освобождается вся арена сразу. Это удобно для выделений на время запроса или кадра:

```rust
use bumpalo::Bump;

fn process_sensor_frame(raw_data: &[u8]) {
    // Создаём арену для выделений этого кадра
    let arena = Bump::new();

    // Выделяем объекты в арене: около 2 нс на объект, только сдвиг указателя
    let header = arena.alloc(parse_header(raw_data));
    let readings: &mut [f32] = arena.alloc_slice_fill_default(header.sensor_count);

    for (i, chunk) in raw_data[header.payload_offset..].chunks(4).enumerate() {
        if i < readings.len() {
            readings[i] = f32::from_le_bytes(chunk.try_into().unwrap());
        }
    }

    // Работаем с readings...
    let avg = readings.iter().sum::<f32>() / readings.len() as f32;
    println!("Frame avg: {avg:.2}");

    // Здесь arena уничтожается: ВСЕ выделения освобождаются сразу за O(1).
    // Деструктор каждого объекта не вызывается, фрагментации нет.
}
# fn parse_header(_: &[u8]) -> Header { Header { sensor_count: 4, payload_offset: 8 } }
# struct Header { sensor_count: usize, payload_offset: usize }
```

**Арена и стандартный аллокатор**:

| Свойство | `Vec::new()` и `Box::new()` | Арена `Bump` |
|--------|---------------------------|--------------|
| Скорость выделения | Около 25 нс, `malloc` | Около 2 нс, сдвиг указателя |
| Скорость освобождения | Деструктор каждого объекта | Пакетное освобождение за O(1) |
| Фрагментация | Есть при долгой работе | Внутри арены нет |
| Безопасность времени жизни | Куча, освобождение при `Drop` | Ссылка на арену, область видимости проверяет компилятор |
| Случай применения | Общего назначения | Обработка запроса, кадра, пакета |

#### `typed-arena`: типобезопасная арена

Когда все объекты арены одного типа, `typed-arena` даёт простой API и возвращает
ссылки со временем жизни арены:

```rust
use typed_arena::Arena;

struct AstNode<'a> {
    value: i32,
    children: Vec<&'a AstNode<'a>>,
}

fn build_tree() {
    let arena: Arena<AstNode<'_>> = Arena::new();

    // Выделяем узлы: возвращается &AstNode со временем жизни арены
    let root = arena.alloc(AstNode { value: 1, children: vec![] });
    let left = arena.alloc(AstNode { value: 2, children: vec![] });
    let right = arena.alloc(AstNode { value: 3, children: vec![] });

    // Строим дерево: все ссылки действительны, пока жива arena.
    // Для действительно изменяемого дерева нужна внутренняя изменяемость.

    println!("Root: {}, Left: {}, Right: {}", root.value, left.value, right.value);

    // Здесь arena уничтожается: все узлы освобождаются сразу
}
```

#### Слэб-аллокаторы: пулы объектов фиксированного размера

Слэб-аллокатор заранее создаёт пул слотов фиксированного размера. Объекты выделяют
и возвращают по одному, но все слоты одного размера: фрагментации нет, выделение
и освобождение идут за O(1):

```rust
use slab::Slab;

struct Connection {
    id: u64,
    buffer: [u8; 1024],
    active: bool,
}

fn connection_pool_example() {
    // Заранее создаём слэб для соединений
    let mut connections: Slab<Connection> = Slab::with_capacity(256);

    // insert возвращает ключ, индекс usize, за O(1)
    let key1 = connections.insert(Connection {
        id: 1001,
        buffer: [0; 1024],
        active: true,
    });

    let key2 = connections.insert(Connection {
        id: 1002,
        buffer: [0; 1024],
        active: true,
    });

    // Доступ по ключу за O(1)
    if let Some(conn) = connections.get_mut(key1) {
        conn.buffer[0..5].copy_from_slice(b"hello");
    }

    // remove возвращает значение за O(1); слот переиспользуется при следующей вставке
    let removed = connections.remove(key2);
    assert_eq!(removed.id, 1002);

    // Следующая вставка занимает освобождённый слот: фрагментации нет
    let key3 = connections.insert(Connection {
        id: 1003,
        buffer: [0; 1024],
        active: true,
    });
    assert_eq!(key3, key2); // Тот же слот переиспользован
}
```

#### Минимальная арена для `no_std`

Для среды без операционной системы, где нельзя подключить `bumpalo`, вот минимальная
арена на `unsafe`:

```rust
#![cfg_attr(not(test), no_std)]

use core::alloc::Layout;
use core::cell::{Cell, UnsafeCell};

/// Простой bump-аллокатор над массивом байт фиксированного размера.
/// Не потокобезопасен: применяйте на ядро или с блокировкой в многопоточной среде.
///
/// **Важно**: как и `bumpalo`, эта арена НЕ вызывает деструкторы выделенных
/// элементов при своём уничтожении. Типы с реализацией `Drop` потеряют свои
/// ресурсы: дескрипторы файлов, сокеты и другое. Выделяйте только типы без
/// значимой реализации `Drop` либо уничтожайте их вручную до уничтожения арены.
pub struct FixedArena<const N: usize> {
    // UnsafeCell здесь ОБЯЗАТЕЛЕН: мы меняем buf через &self.
    // Без UnsafeCell приведение &self.buf к *mut u8 было бы неопределённым
    // поведением: общая ссылка подразумевает неизменяемость.
    buf: UnsafeCell<[u8; N]>,
    offset: Cell<usize>, // Внутренняя изменяемость для выделения через &self
}

impl<const N: usize> FixedArena<N> {
    pub const fn new() -> Self {
        FixedArena {
            buf: UnsafeCell::new([0; N]),
            offset: Cell::new(0),
        }
    }

    /// Выделяет T в арене. Возвращает None, если места нет.
    pub fn alloc<T>(&self, value: T) -> Option<&mut T> {
        let layout = Layout::new::<T>();
        let current = self.offset.get();

        // Выравниваем вверх
        let aligned = (current + layout.align() - 1) & !(layout.align() - 1);
        let new_offset = aligned + layout.size();

        if new_offset > N {
            return None; // Арена заполнена
        }

        self.offset.set(new_offset);

        // БЕЗОПАСНОСТЬ:
        // - aligned в границах buf: проверено выше;
        // - выравнивание верное: по требованию T;
        // - алиасинга нет: каждое выделение даёт уникальную неперекрывающуюся область;
        // - UnsafeCell разрешает изменение через &self;
        // - арена живёт дольше возвращённой ссылки: это обеспечивает вызывающий.
        let ptr = unsafe {
            let base = (self.buf.get() as *mut u8).add(aligned);
            let typed = base as *mut T;
            typed.write(value);
            &mut *typed
        };

        Some(ptr)
    }

    /// Сбрасывает арену: все прежние выделения становятся недействительными.
    ///
    /// # Безопасность
    /// Вызывающий должен убедиться, что ссылок на данные арены больше нет.
    pub unsafe fn reset(&self) {
        self.offset.set(0);
    }

    pub fn used(&self) -> usize {
        self.offset.get()
    }

    pub fn remaining(&self) -> usize {
        N - self.offset.get()
    }
}
```

#### Выбор стратегии аллокатора

> **Примечание**: диаграмма ниже написана на Mermaid. Она отображается на GitHub
> и в инструментах с поддержкой Mermaid: mdBook с расширением `mermaid`, VS Code
> с расширением Mermaid. В обычных просмотрщиках Markdown виден исходный текст.

```mermaid
graph TD
    A["Какая у вас схема выделения?"] --> B{"Все объекты одного типа?"}
    A --> I{"Среда?"}
    B -->|Да| C{"Нужно освобождать по одному?"}
    B -->|Нет| D{"Нужно освобождать по одному?"}
    C -->|Да| E["<b>Слэб</b><br/>крейт slab<br/>выделение и освобождение O(1)<br/>доступ по индексу"]
    C -->|Нет| F["<b>typed-arena</b><br/>пакетное выделение и освобождение<br/>ссылки со временем жизни"]
    D -->|Да| G["<b>Стандартный аллокатор</b><br/>Box, Vec и другие<br/>malloc общего назначения"]
    D -->|Нет| H["<b>Bump-арена</b><br/>крейт bumpalo<br/>около 2 нс на выделение, O(1) на освобождение"]

    I -->|no_std| J["FixedArena своя<br/>или embedded-alloc"]
    I -->|std| K["bumpalo, typed-arena, slab"]

    style E fill:#91e5a3,color:#000
    style F fill:#91e5a3,color:#000
    style G fill:#89CFF0,color:#000
    style H fill:#91e5a3,color:#000
    style J fill:#ffa07a,color:#000
    style K fill:#91e5a3,color:#000
```

| Приём в C | Аналог в Rust | Главное преимущество |
|-----------|----------------|---------------|
| Свой пул `malloc()` | Реализация `#[global_allocator]` | Типобезопасность, отладка |
| `obstack` из GNU | `bumpalo::Bump` | Время жизни проверяет компилятор, нет использования после освобождения |
| Слэб ядра (`kmem_cache`) | `slab::Slab<T>` | Типобезопасность, доступ по индексу |
| Временный буфер в стеке | `FixedArena<N>` выше | Без кучи, создаётся в `const` |
| `alloca()` | `[T; N]` или `SmallVec` | Размер при компиляции, без неопределённого поведения |

> **Ссылка**: о настройке аллокатора для голого железа, то есть `#[global_allocator]`
> с `embedded-alloc`, см. книгу «Rust для программистов на C», глава 15.1
> «Настройка глобального аллокатора».

> **Главное — небезопасный Rust**
> - Описывайте инварианты комментариями `SAFETY:`, инкапсулируйте код за безопасным API, сокращайте область `unsafe`
> - `[const { MaybeUninit::uninit() }; N]` с Rust 1.79 заменяет прежний антипаттерн с `assume_init`
> - FFI требует `extern "C"`, `#[repr(C)]` и аккуратной работы с null и временами жизни
> - Аренные и слэб-аллокаторы меняют универсальность на скорость выделения

> **См. также:** [глава 4 — PhantomData](ch04-phantomdata-types-that-carry-no-data.md) объясняет взаимодействие вариативности и проверки при уничтожении с `unsafe`. [Глава 9 — умные указатели](ch09-smart-pointers-and-interior-mutability.md) разбирает Pin и самоссылающиеся типы.

---

### Упражнение: безопасная обёртка над unsafe ★★★ (около 45 минут)

Напишите `FixedVec<T, const N: usize>`: вектор фиксированной ёмкости в стеке.
Требования:
- `push(&mut self, value: T) -> Result<(), T>` возвращает `Err(value)` при заполнении
- `pop(&mut self) -> Option<T>` возвращает и удаляет последний элемент
- `as_slice(&self) -> &[T]` одалживает инициализированные элементы
- Все открытые методы безопасны, весь `unsafe` инкапсулирован с комментариями `SAFETY:`
- `Drop` уничтожает инициализированные элементы

<details>
<summary>🔑 Решение</summary>

```rust
use std::mem::MaybeUninit;

pub struct FixedVec<T, const N: usize> {
    data: [MaybeUninit<T>; N],
    len: usize,
}

impl<T, const N: usize> FixedVec<T, N> {
    pub fn new() -> Self {
        FixedVec {
            data: [const { MaybeUninit::uninit() }; N],
            len: 0,
        }
    }

    pub fn push(&mut self, value: T) -> Result<(), T> {
        if self.len >= N { return Err(value); }
        // БЕЗОПАСНОСТЬ: len < N, поэтому data[len] в границах.
        self.data[self.len] = MaybeUninit::new(value);
        self.len += 1;
        Ok(())
    }

    pub fn pop(&mut self) -> Option<T> {
        if self.len == 0 { return None; }
        self.len -= 1;
        // БЕЗОПАСНОСТЬ: data[len] была инициализирована: до уменьшения len было больше 0.
        Some(unsafe { self.data[self.len].assume_init_read() })
    }

    pub fn as_slice(&self) -> &[T] {
        // БЕЗОПАСНОСТЬ: все data[0..len] инициализированы, а MaybeUninit<T>
        // имеет ту же раскладку, что T.
        unsafe { std::slice::from_raw_parts(self.data.as_ptr() as *const T, self.len) }
    }

    pub fn len(&self) -> usize { self.len }
    pub fn is_empty(&self) -> bool { self.len == 0 }
}

impl<T, const N: usize> Drop for FixedVec<T, N> {
    fn drop(&mut self) {
        // БЕЗОПАСНОСТЬ: data[0..len] инициализированы, уничтожаем каждый элемент.
        for i in 0..self.len {
            unsafe { self.data[i].assume_init_drop(); }
        }
    }
}

fn main() {
    let mut v = FixedVec::<String, 4>::new();
    v.push("hello".into()).unwrap();
    v.push("world".into()).unwrap();
    assert_eq!(v.as_slice(), &["hello", "world"]);
    assert_eq!(v.pop(), Some("world".into()));
    assert_eq!(v.len(), 1);
}
```

</details>

***
