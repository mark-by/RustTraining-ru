# 4. PhantomData — типы без данных 🔴

> **Что вы изучите:**
> - Зачем нужен `PhantomData<T>` и какие три задачи он решает
> - Маркировку времён жизни для проверки области видимости при компиляции
> - Приём единиц измерения для арифметики с проверкой размерности
> - Вариативность (ковариантность, контравариантность, инвариантность) и управление ею через PhantomData

## Что решает PhantomData

`PhantomData<T>` — тип нулевого размера. Он говорит компилятору: «эта структура логически
связана с `T`, хотя не содержит `T`». Он влияет на вариативность, проверку при уничтожении
и вывод автоматических трейтов, не занимая памяти.

```rust
use std::marker::PhantomData;

// Без PhantomData:
struct Slice<'a, T> {
    ptr: *const T,
    len: usize,
    // Проблема: компилятор не знает, что структура заимствует данные с временем 'a
    // и что она связана с T для проверки при уничтожении
}

// С PhantomData:
struct Slice<'a, T> {
    ptr: *const T,
    len: usize,
    _marker: PhantomData<&'a T>,
    // Теперь компилятор знает:
    // 1. Структура заимствует данные с временем жизни 'a
    // 2. Она ковариантна по 'a: времена жизни можно сокращать
    // 3. Проверка при уничтожении учитывает T
}
```

**Три задачи PhantomData**:

| Задача | Пример | Что делает |
|-----|---------|-------------|
| **Привязка времён жизни** | `PhantomData<&'a T>` | Структура считается заимствующей `'a` |
| **Имитация владения** | `PhantomData<T>` | Проверка при уничтожении считает, что структура владеет `T` |
| **Управление вариативностью** | `PhantomData<fn(T)>` | Делает структуру контравариантной по `T` |

### Маркировка времён жизни

Применяйте `PhantomData`, чтобы запретить смешивание значений из разных «сессий» или «контекстов».

Пример намеренно не компилируется при обращении к чужой арене, даже если дескриптор
создан во внутреннем замыкании:

```rust,compile_fail,E0521
use std::cell::RefCell;
use std::marker::PhantomData;

/// Дескриптор, помеченный конкретным экземпляром арены.
struct ArenaHandle<'arena> {
    index: usize,
    _phantom: PhantomData<&'arena ()>,
}

/// Арена, которая помечает каждый дескриптор своим временем жизни.
/// Инвариантна по 'arena: не даёт сократить метку под другую арену.
struct Arena<'arena> {
    data: RefCell<Vec<String>>,
    _brand: PhantomData<*mut &'arena ()>,
}

/// Создаёт арену и передаёт её в замыкание.
/// Каждый вызов получает уникальное непрозрачное время жизни, подделать которое нельзя.
fn with_arena<R>(f: impl for<'arena> FnOnce(&Arena<'arena>) -> R) -> R {
    let arena = Arena {
        data: RefCell::new(Vec::new()),
        _brand: PhantomData,
    };
    f(&arena)
}

impl<'arena> Arena<'arena> {
    /// Выделяет строку и возвращает помеченный дескриптор
    fn alloc(&self, value: String) -> ArenaHandle<'arena> {
        let mut data = self.data.borrow_mut();
        let index = data.len();
        data.push(value);
        ArenaHandle { index, _phantom: PhantomData }
    }

    /// Ищет по дескриптору: принимает только дескрипторы ЭТОЙ арены
    fn get(&self, handle: &ArenaHandle<'arena>) -> String {
        let data = self.data.borrow();
        data[handle.index].clone()
    }
}

fn main() {
    with_arena(|arena1| {
        with_arena(|arena2| {
            let handle1 = arena1.alloc("hello".to_string());
            println!("{}", arena1.get(&handle1)); // ✅

            // С другой ареной handle1 применять нельзя: ошибка компиляции
            arena2.get(&handle1); // ❌ заимствованные данные выходят за пределы замыкания
        });
    });
}
```

Арена должна быть **инвариантна** по `'arena`. Иначе разделяемая ссылка на внешнюю арену
сократится до метки внутренней арены. Делать инвариантным только дескриптор недостаточно:
выделение из внешней арены внутри внутреннего замыкания даст дескриптор с внутренней
меткой. `PhantomData<*mut &'arena ()>` фиксирует метку арены, а дескриптор может оставаться
ковариантным.

### Приём единиц измерения

Запрещайте смешивание несовместимых единиц при компиляции без затрат при работе:

```rust
use std::marker::PhantomData;
use std::ops::{Add, Mul};

// Маркерные типы единиц: нулевого размера
struct Meters;
struct Seconds;
struct MetersPerSecond;

#[derive(Debug, Clone, Copy)]
struct Quantity<Unit> {
    value: f64,
    _unit: PhantomData<Unit>,
}

impl<U> Quantity<U> {
    fn new(value: f64) -> Self {
        Quantity { value, _unit: PhantomData }
    }
}

// Складывать можно только одинаковые единицы:
impl<U> Add for Quantity<U> {
    type Output = Quantity<U>;
    fn add(self, rhs: Self) -> Self::Output {
        Quantity::new(self.value + rhs.value)
    }
}

// Метры / секунды = метры в секунду (свой трейт)
impl std::ops::Div<Quantity<Seconds>> for Quantity<Meters> {
    type Output = Quantity<MetersPerSecond>;
    fn div(self, rhs: Quantity<Seconds>) -> Quantity<MetersPerSecond> {
        Quantity::new(self.value / rhs.value)
    }
}

fn main() {
    let dist = Quantity::<Meters>::new(100.0);
    let time = Quantity::<Seconds>::new(9.58);
    let speed = dist / time; // Quantity<MetersPerSecond>
    println!("Speed: {:.2} m/s", speed.value); // 10.44 m/s

    // let nonsense = dist + time; // ❌ Ошибка компиляции: нельзя складывать метры и секунды
}
```

> **Это чистая работа системы типов**: `PhantomData<Meters>` имеет нулевой размер,
> поэтому `Quantity<Meters>` имеет ту же раскладку, что `f64`. Накладных расходов нет,
> а безопасность единиц полная.

### PhantomData и проверка при уничтожении

Когда компилятор проверяет, может ли деструктор структуры обратиться к просроченным данным,
он применяет `PhantomData`:

```rust
use std::marker::PhantomData;

// PhantomData<T>: компилятор считает, что мы МОЖЕМ уничтожить T.
// Значит, T должно жить дольше нашей структуры.
struct OwningSemantic<T> {
    ptr: *const T,
    _marker: PhantomData<T>,  // «Я логически владею T»
}

// PhantomData<*const T>: компилятор считает, что T нам НЕ принадлежит.
// Правила мягче: T не обязано жить дольше нас.
struct NonOwningSemantic<T> {
    ptr: *const T,
    _marker: PhantomData<*const T>,  // «Я только указываю на T»
}
```

**Практическое правило**: оборачивая сырые указатели, выбирайте PhantomData осознанно:

- Контейнер владеет данными → `PhantomData<T>`
- Тип-вид или тип-ссылка → `PhantomData<&'a T>` или `PhantomData<*const T>`

### Вариативность: почему параметр типа PhantomData важен

**Вариативность** определяет, можно ли подставить в обобщённый тип подтип или надтип.
В Rust «подтип» означает «более длинное время жизни». Неверная вариативность приводит
к двум ошибкам: отклоняется корректный код или принимается некорректный.

```mermaid
graph LR
    subgraph Covariant
        direction TB
        A1["&'long T"] -->|"можно заменить на"| A2["&'short T"]
    end

    subgraph Contravariant
        direction TB
        B1["fn(&'short T)"] -->|"можно заменить на"| B2["fn(&'long T)"]
    end

    subgraph Invariant
        direction TB
        C1["&'a mut T"] ---|"замена НЕЛЬЗЯ"| C2["&'b mut T"]
    end

    style A1 fill:#d4efdf,stroke:#27ae60,color:#000
    style A2 fill:#d4efdf,stroke:#27ae60,color:#000
    style B1 fill:#e8daef,stroke:#8e44ad,color:#000
    style B2 fill:#e8daef,stroke:#8e44ad,color:#000
    style C1 fill:#fadbd8,stroke:#e74c3c,color:#000
    style C2 fill:#fadbd8,stroke:#e74c3c,color:#000
```

#### Три вида вариативности

| Вариативность | Значение | «Можно ли подставить…» | Пример в Rust |
|----------|---------|---------------------|--------------|
| **Ковариантность** | Подтип передаётся напрямую | `'long` вместо `'short` ✅ | `&'a T`, `Vec<T>`, `Box<T>` |
| **Контравариантность** | Подтип передаётся *навстречу* | `'short` вместо `'long` ✅ | `fn(T)` в позиции параметра |
| **Инвариантность** | Подстановка запрещена | Ни в одну сторону ✅ | `&mut T`, `Cell<T>`, `UnsafeCell<T>` |

#### Почему `&'a T` ковариантна по `'a`

```rust
fn print_str(s: &str) {
    println!("{s}");
}

fn main() {
    let owned = String::from("hello");
    // owned живёт всю функцию: это 'long
    // print_str ожидает &'_ str: 'short, только на время вызова
    print_str(&owned); // ✅ Ковариантность: 'long → 'short безопасно
    // Ссылку с большим временем жизни всегда можно применить там, где нужно меньшее.
}
```

#### Почему `&mut T` инвариантна по `T`

```rust
// Если бы &mut T была ковариантна по T, этот код компилировался бы:
fn evil(s: &mut &'static str) {
    // Мы могли бы записать короткоживущую &str в ячейку &'static str
    let local = String::from("temporary");
    // *s = &local; // ← создало бы висячую &'static str
}

// Инвариантность это запрещает: при изменении &'static str ≠ &'a str.
// Компилятор вообще отказывает в подстановке.
```

#### Как PhantomData управляет вариативностью

`PhantomData<X>` даёт структуре **ту же вариативность, что у `X`**:

```rust
use std::marker::PhantomData;

// Ковариантна по 'a: Ref<'long> можно применять как Ref<'short>
struct Ref<'a, T> {
    ptr: *const T,
    _marker: PhantomData<&'a T>,  // Ковариантна по 'a и по T
}

// Инвариантна по T: запрещает некорректное сокращение времени жизни T
struct MutRef<'a, T> {
    ptr: *mut T,
    _marker: PhantomData<&'a mut T>,  // Ковариантна по 'a, ИНВАРИАНТНА по T
}

// Контравариантна по T: полезна для контейнеров обратных вызовов
struct CallbackSlot<T> {
    _marker: PhantomData<fn(T)>,  // Контравариантна по T
}
```

**Шпаргалка вариативности PhantomData**:

| Тип PhantomData | Вариативность по `T` | Вариативность по `'a` | Когда применять |
|------------------|--------------------|--------------------|-----------|
| `PhantomData<T>` | Ковариантна | — | Логически владеете `T` |
| `PhantomData<&'a T>` | Ковариантна | Ковариантна | Заимствуете `T` со временем `'a` |
| `PhantomData<&'a mut T>` | **Инвариантна** | Ковариантна | Изменяемо заимствуете `T` |
| `PhantomData<*const T>` | Ковариантна | — | Указатель на `T` без владения |
| `PhantomData<*mut T>` | **Инвариантна** | — | Изменяемый указатель без владения |
| `PhantomData<fn(T)>` | **Контравариантна** | — | `T` стоит в позиции аргумента |
| `PhantomData<fn() -> T>` | Ковариантна | — | `T` стоит в позиции возврата |
| `PhantomData<fn(T) -> T>` | **Инвариантна** | — | `T` в обеих позициях гасит вариативность |

#### Пример: зачем это на практике

```rust
use std::marker::PhantomData;

// Маркер, помечающий значения временем жизни сессии.
// ДОЛЖЕН быть ковариантен по 'a. Иначе вызывающий код не сможет сократить
// время жизни при передаче в функции, которым нужно короткое заимствование.
struct SessionToken<'a> {
    id: u64,
    _brand: PhantomData<&'a ()>,  // ✅ Ковариантна: вызывающий может сократить 'a
    // _brand: PhantomData<fn(&'a ())>,  // ❌ Контравариантна: ломает удобство
    // _brand: PhantomData<&'a mut ()>;  // Ковариантна по 'a: инвариантность по T,
                                        // но T здесь фиксирован как ()
}

fn use_token(token: &SessionToken<'_>) {
    println!("Using token {}", token.id);
}

fn main() {
    let token = SessionToken { id: 42, _brand: PhantomData };
    use_token(&token); // ✅ Работает: SessionToken ковариантна по 'a
}
```

> **Правило выбора**: начинайте с `PhantomData<&'a T>` (ковариантность). Переходите
> на `PhantomData<&'a mut T>` (инвариантность), только если абстракция выдаёт изменяемый
> доступ к `T`. `PhantomData<fn(T)>` (контравариантность) нужен почти никогда: он верен
> только для хранения обратных вызовов.

> **Главное — PhantomData**
> - `PhantomData<T>` передаёт сведения о типе и времени жизни без затрат при работе
> - Его применяют для маркировки времён жизни, управления вариативностью и единиц измерения
> - Проверка при уничтожении: `PhantomData<T>` сообщает компилятору, что тип логически владеет `T`

> **См. также:** [глава 3 — newtype и типовое состояние](ch03-the-newtype-and-type-state-patterns.md) разбирает приёмы типового состояния, которые применяют PhantomData. [Глава 12 — небезопасный Rust](ch12-unsafe-rust-controlled-danger.md) объясняет, как PhantomData взаимодействует с сырыми указателями.

---

### Упражнение: единицы измерения через PhantomData ★★ (около 30 минут)

Расширьте приём единиц измерения, добавив:
- `Meters`, `Seconds`, `Kilograms`
- Сложение одинаковых единиц
- Умножение: `Meters * Meters = SquareMeters`
- Деление: `Meters / Seconds = MetersPerSecond`

<details>
<summary>🔑 Решение</summary>

```rust
use std::marker::PhantomData;
use std::ops::{Add, Mul, Div};

#[derive(Clone, Copy)]
struct Meters;
#[derive(Clone, Copy)]
struct Seconds;
#[derive(Clone, Copy)]
struct Kilograms;
#[derive(Clone, Copy)]
struct SquareMeters;
#[derive(Clone, Copy)]
struct MetersPerSecond;

#[derive(Debug, Clone, Copy)]
struct Qty<U> {
    value: f64,
    _unit: PhantomData<U>,
}

impl<U> Qty<U> {
    fn new(v: f64) -> Self { Qty { value: v, _unit: PhantomData } }
}

impl<U> Add for Qty<U> {
    type Output = Qty<U>;
    fn add(self, rhs: Self) -> Self::Output { Qty::new(self.value + rhs.value) }
}

impl Mul<Qty<Meters>> for Qty<Meters> {
    type Output = Qty<SquareMeters>;
    fn mul(self, rhs: Qty<Meters>) -> Qty<SquareMeters> {
        Qty::new(self.value * rhs.value)
    }
}

impl Div<Qty<Seconds>> for Qty<Meters> {
    type Output = Qty<MetersPerSecond>;
    fn div(self, rhs: Qty<Seconds>) -> Qty<MetersPerSecond> {
        Qty::new(self.value / rhs.value)
    }
}

fn main() {
    let width = Qty::<Meters>::new(5.0);
    let height = Qty::<Meters>::new(3.0);
    let area = width * height; // Qty<SquareMeters>
    println!("Area: {:.1} m²", area.value);

    let dist = Qty::<Meters>::new(100.0);
    let time = Qty::<Seconds>::new(9.58);
    let speed = dist / time;
    println!("Speed: {:.2} m/s", speed.value);

    let sum = width + height; // Одинаковые единицы ✅
    println!("Sum: {:.1} m", sum.value);

    // let bad = width + time; // ❌ Ошибка компиляции: нельзя складывать метры и секунды
}
```

</details>

***
