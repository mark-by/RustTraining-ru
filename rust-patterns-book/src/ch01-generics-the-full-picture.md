# 1. Обобщения — полная картина 🟢

> **Что вы изучите:**
> - Как мономорфизация даёт обобщения без затрат и когда она увеличивает размер кода
> - Схему выбора: обобщения, перечисления или трейт-объекты
> - const-обобщения для размеров массивов при компиляции и `const fn` для вычислений при компиляции
> - Когда на редких путях статическую диспетчеризацию меняют на динамическую

## Мономорфизация и отсутствие затрат

Обобщения в Rust **мономорфизируются**: компилятор порождает отдельную копию обобщённой функции для каждого конкретного типа. Это противоположность Java и C#, где обобщения стираются во время работы.

```rust
fn max_of<T: PartialOrd>(a: T, b: T) -> T {
    if a >= b { a } else { b }
}

fn main() {
    max_of(3_i32, 5_i32);     // Компилятор порождает max_of_i32
    max_of(2.0_f64, 7.0_f64); // Компилятор порождает max_of_f64
    max_of("a", "z");         // Компилятор порождает max_of_str
}
```

**Что компилятор порождает на самом деле** (условно):

```rust
// Три отдельные функции: без диспетчеризации во время работы и без vtable
fn max_of_i32(a: i32, b: i32) -> i32 { if a >= b { a } else { b } }
fn max_of_f64(a: f64, b: f64) -> f64 { if a >= b { a } else { b } }
fn max_of_str<'a>(a: &'a str, b: &'a str) -> &'a str { if a >= b { a } else { b } }
```

> **Почему `max_of_str` нужна `<'a>`, а `max_of_i32` нет?** Типы `i32` и `f64` реализуют `Copy`:
> функция возвращает собственное значение. Но `&str` — ссылка, поэтому компилятор должен знать
> время жизни возвращаемой ссылки. Аннотация `<'a>` говорит: «возвращённая `&str` живёт
> не меньше, чем оба входа».

**Преимущества**: затрат во время работы нет. Код совпадает с написанным вручную. Оптимизатор встраивает, векторизует и специализирует каждую копию отдельно.

**Сравнение с C++**: обобщения Rust работают как шаблоны C++, но с важным отличием. **Ограничения проверяются при объявлении, а не при подстановке.** В C++ шаблон компилируется только при использовании с конкретным типом, поэтому ошибки всплывают глубоко в библиотечном коде. В Rust `T: PartialOrd` проверяется при объявлении функции: ошибка находится рано, сообщение понятно.

```rust,compile_fail
// Rust: ошибка при объявлении: T не реализует Display
fn broken<T>(val: T) {
    println!("{val}"); // ❌ Ошибка: T не реализует Display
}
```

```rust
// Исправление: добавляем ограничение
fn fixed<T: std::fmt::Display>(val: T) {
    println!("{val}"); // ✅
}
```

### Когда обобщения вредят: рост кода

Мономорфизация имеет цену: размер двоичного файла. Каждая подстановка дублирует тело функции:

```rust,ignore
// Эта безобидная функция...
fn serialize<T: serde::Serialize>(value: &T) -> Vec<u8> {
    serde_json::to_vec(value).unwrap()
}

// ...с 50 разными типами даёт 50 копий в двоичном файле.
```

**Как уменьшить рост:**

```rust,ignore
// 1. Выделяем необобщённую основу: приём «вынесения»
fn serialize<T: serde::Serialize>(value: &T) -> Result<Vec<u8>, serde_json::Error> {
    // Обобщённая часть: только вызов сериализации
    let json_value = serde_json::to_value(value)?;
    // Необобщённая часть: вынесена в отдельную функцию
    serialize_value(json_value)
}

fn serialize_value(value: serde_json::Value) -> Result<Vec<u8>, serde_json::Error> {
    // Эта функция есть в двоичном файле РОВНО ОДИН раз
    serde_json::to_vec(&value)
}

// 2. Применяем трейт-объекты (динамическую диспетчеризацию), когда встраивание не важно
fn log_item(item: &dyn std::fmt::Display) {
    // Одна копия: диспетчеризация через vtable
    println!("[LOG] {item}");
}
```

> **Правило**: обобщения применяйте на горячих путях, где важно встраивание. `dyn Trait` применяйте
> на редких путях (обработка ошибок, журналирование, конфигурация), где вызов через vtable незаметен.

### Обобщения, перечисления и трейт-объекты: как выбрать

Три способа работать с «разными типами, один интерфейс» в Rust:

| Подход | Диспетчеризация | Известна при | Расширяемость | Накладные расходы |
|----------|----------|----------|-------------|----------|
| **Обобщения** (`impl Trait` и `<T: Trait>`) | Статическая, мономорфизация | Компиляции | ✅ Открытый набор | Нет: встраивание |
| **Перечисление** | Ветвь `match` | Компиляции | ❌ Закрытый набор | Нет: без vtable |
| **Трейт-объект** (`dyn Trait`) | Динамическая, vtable | Работы | ✅ Открытый набор | Указатель на vtable и косвенный вызов |

```rust,ignore
// --- ОБОБЩЕНИЯ: открытый набор, без затрат, при компиляции ---
fn process<H: Handler>(handler: H, request: Request) -> Response {
    handler.handle(request) // Мономорфизация: одна копия на каждый H
}

// --- ПЕРЕЧИСЛЕНИЕ: закрытый набор, без затрат, полное сопоставление ---
enum Shape {
    Circle(f64),
    Rect(f64, f64),
    Triangle(f64, f64, f64),
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Rect(w, h) => w * h,
            Shape::Triangle(a, b, c) => {
                let s = (a + b + c) / 2.0;
                (s * (s - a) * (s - b) * (s - c)).sqrt()
            }
        }
    }
}
// Новый вариант обязывает обновить ВСЕ ветви match: компилятор проверяет
// полноту. Подходит, когда набор вариантов под вашим контролем.

// --- ТРЕЙТ-ОБЪЕКТ: открытый набор, затраты при работе, расширяемость ---
fn log_all(items: &[Box<dyn std::fmt::Display>]) {
    for item in items {
        println!("{item}"); // Диспетчеризация через vtable
    }
}
```

**Схема выбора**:

```mermaid
flowchart TD
    A["Все возможные типы<br>известны при<br>компиляции?"]
    A -->|"Да, закрытый<br>набор"| B["Перечисление"]
    A -->|"Да, но набор<br>открыт"| C["Обобщения<br>(мономорфизация)"]
    A -->|"Нет, типы<br>выбираются при работе"| D["dyn Trait"]

    C --> E{"Горячий путь?<br>(миллионы вызовов)"}
    E -->|Да| F["Обобщения<br>(встраивание)"]
    E -->|Нет| G["dyn Trait<br>подходит"]

    D --> H{"Нужны разные типы<br>в одной коллекции?"}
    H -->|Да| I["Vec&lt;Box&lt;dyn Trait&gt;&gt;"]
    H -->|Нет| C

    style A fill:#e8f4f8,stroke:#2980b9,color:#000
    style B fill:#d4efdf,stroke:#27ae60,color:#000
    style C fill:#d4efdf,stroke:#27ae60,color:#000
    style D fill:#fdebd0,stroke:#e67e22,color:#000
    style F fill:#d4efdf,stroke:#27ae60,color:#000
    style G fill:#fdebd0,stroke:#e67e22,color:#000
    style I fill:#fdebd0,stroke:#e67e22,color:#000
    style E fill:#fef9e7,stroke:#f1c40f,color:#000
    style H fill:#fef9e7,stroke:#f1c40f,color:#000
```

### const-обобщения

С Rust 1.51 типы и функции можно параметризовать *константными значениями*, а не только типами:

```rust
// Обёртка массива, параметризованная размером
struct Matrix<const ROWS: usize, const COLS: usize> {
    data: [[f64; COLS]; ROWS],
}

impl<const ROWS: usize, const COLS: usize> Matrix<ROWS, COLS> {
    fn new() -> Self {
        Matrix { data: [[0.0; COLS]; ROWS] }
    }

    fn transpose(&self) -> Matrix<COLS, ROWS> {
        let mut result = Matrix::<COLS, ROWS>::new();
        for r in 0..ROWS {
            for c in 0..COLS {
                result.data[c][r] = self.data[r][c];
            }
        }
        result
    }
}

// Компилятор проверяет согласованность размеров:
fn multiply<const M: usize, const N: usize, const P: usize>(
    a: &Matrix<M, N>,
    b: &Matrix<N, P>, // N должно совпадать
) -> Matrix<M, P> {
    let mut result = Matrix::<M, P>::new();
    for i in 0..M {
        for j in 0..P {
            for k in 0..N {
                result.data[i][j] += a.data[i][k] * b.data[k][j];
            }
        }
    }
    result
}

// Применение:
let a = Matrix::<2, 3>::new(); // 2×3
let b = Matrix::<3, 4>::new(); // 3×4
let c = multiply(&a, &b);      // 2×4 ✅

// let d = Matrix::<5, 5>::new();
// multiply(&a, &d); // ❌ Ошибка компиляции: нужен Matrix<3, _>, получен Matrix<5, 5>
```

> **Сравнение с C++**: это похоже на `template<int N>` в C++, но const-обобщения Rust
> проверяются сразу и не страдают от сложности SFINAE.

### const-функции (const fn)

`const fn` помечает функцию как вычислимую при компиляции: аналог `constexpr` в C++. Результат можно применять в контекстах `const` и `static`:

```rust
// Простая const fn: вычисляется при компиляции в const-контексте
const fn celsius_to_fahrenheit(c: f64) -> f64 {
    c * 9.0 / 5.0 + 32.0
}

const BOILING_F: f64 = celsius_to_fahrenheit(100.0); // Вычислено при компиляции
const FREEZING_F: f64 = celsius_to_fahrenheit(0.0);  // 32.0

// const-конструкторы: статические значения без lazy_static!
struct BitMask(u32);

impl BitMask {
    const fn new(bit: u32) -> Self {
        BitMask(1 << bit)
    }

    const fn or(self, other: BitMask) -> Self {
        BitMask(self.0 | other.0)
    }

    const fn contains(&self, bit: u32) -> bool {
        self.0 & (1 << bit) != 0
    }
}

// Статическая таблица: без затрат при работе и без ленивой инициализации
const GPIO_INPUT:  BitMask = BitMask::new(0);
const GPIO_OUTPUT: BitMask = BitMask::new(1);
const GPIO_IRQ:    BitMask = BitMask::new(2);
const GPIO_IO:     BitMask = GPIO_INPUT.or(GPIO_OUTPUT);

// Карты регистров как const-массивы:
const SENSOR_THRESHOLDS: [u16; 4] = {
    let mut table = [0u16; 4];
    table[0] = 50;   // Предупреждение
    table[1] = 70;   // Высокая
    table[2] = 85;   // Критическая
    table[3] = 100;  // Отключение
    table
};
// Вся таблица находится в двоичном файле: без кучи и инициализации при работе.
```

**Что МОЖНО делать в `const fn`** (с Rust 1.79 и новее):

- Арифметика, битовые операции, сравнения
- `if`, `else`, `match`, `loop`, `while`: управление ходом выполнения
- Создание и изменение локальных переменных (`let mut`)
- Вызов других `const fn`
- Ссылки (`&`, `&mut`) внутри const-контекста
- `panic!()`: при срабатывании при компиляции даёт ошибку компиляции
- Простая арифметика с плавающей точкой (`+`, `-`, `*`, `/`); сложные операции вроде `sqrt` и `sin` в const-контексте недоступны

**Что ПОКА нельзя**:

- Выделение памяти в куче (`Box`, `Vec`, `String`)
- Вызовы методов трейтов: только собственные методы типа
- Ввод-вывод и побочные эффекты

```rust
// const fn с panic: при срабатывании при компиляции даёт ошибку
const fn checked_div(a: u32, b: u32) -> u32 {
    if b == 0 {
        panic!("division by zero"); // Ошибка компиляции, если b равно 0 при компиляции
    }
    a / b
}

const RESULT: u32 = checked_div(100, 4);  // ✅ 25
// const BAD: u32 = checked_div(100, 0);  // ❌ Ошибка компиляции: "division by zero"
```

> **Сравнение с C++**: `const fn` — это `constexpr` в Rust. Главное отличие: версия Rust
> включается явно, и компилятор строго проверяет, что применяются только const-совместимые
> операции. В C++ функция `constexpr` может незаметно перейти к вычислению при работе.
> В Rust const-контекст *требует* вычисления при компиляции, иначе это ошибка.

> **Практический совет**: делайте конструкторы и простые служебные функции `const fn`, когда
> это возможно. Это ничего не стоит и позволяет вызывающему коду применять их в const-контексте.
> Для диагностики оборудования `const fn` идеален для описаний регистров, построения битовых масок
> и таблиц порогов.

> **Главное — обобщения**
> - Мономорфизация даёт абстракции без затрат, но увеличивает размер кода. На редких путях применяйте `dyn Trait`
> - Const-обобщения (`[T; N]`) заменяют трюки шаблонов C++ размерами массивов, проверяемыми при компиляции
> - `const fn` убирает `lazy_static!` для значений, вычислимых при компиляции

> **См. также:** [глава 2 — трейты подробно](ch02-traits-in-depth.md) разбирает границы трейтов, связанные типы и трейт-объекты. [Глава 4 — PhantomData](ch04-phantomdata-types-that-carry-no-data.md) объясняет маркеры обобщений нулевого размера.

---

### Упражнение: обобщённый кэш с вытеснением ★★ (около 30 минут)

Постройте обобщённую структуру `Cache<K, V>`, которая хранит пары ключ-значение и имеет настраиваемую максимальную ёмкость. При заполнении вытесняется самая старая запись (FIFO). Требования:

- `fn new(capacity: usize) -> Self`
- `fn insert(&mut self, key: K, value: V)` вытесняет самую старую запись при заполнении
- `fn get(&self, key: &K) -> Option<&V>`
- `fn len(&self) -> usize`
- Ограничение `K: Eq + Hash + Clone`

<details>
<summary>🔑 Решение</summary>

```rust
use std::collections::{HashMap, VecDeque};
use std::hash::Hash;

struct Cache<K, V> {
    map: HashMap<K, V>,
    order: VecDeque<K>,
    capacity: usize,
}

impl<K: Eq + Hash + Clone, V> Cache<K, V> {
    fn new(capacity: usize) -> Self {
        Cache {
            map: HashMap::with_capacity(capacity),
            order: VecDeque::with_capacity(capacity),
            capacity,
        }
    }

    fn insert(&mut self, key: K, value: V) {
        if self.capacity == 0 {
            // Места нет: вставка ничего не делает
            return;
        }
        if self.map.contains_key(&key) {
            self.map.insert(key, value);
            return;
        }
        if self.map.len() >= self.capacity {
            if let Some(oldest) = self.order.pop_front() {
                self.map.remove(&oldest);
            }
        }
        self.order.push_back(key.clone());
        self.map.insert(key, value);
    }

    fn get(&self, key: &K) -> Option<&V> {
        self.map.get(key)
    }

    fn len(&self) -> usize {
        self.map.len()
    }
}

fn main() {
    // Проверка простого кэша
    let mut cache = Cache::new(3);
    cache.insert("a", 1);
    cache.insert("b", 2);
    cache.insert("c", 3);
    assert_eq!(cache.len(), 3);

    cache.insert("d", 4); // Вытесняет "a"
    assert_eq!(cache.get(&"a"), None);
    assert_eq!(cache.get(&"d"), Some(&4));

    // Задача читателю: какой тип должен иметь атрибут capacity,
    // чтобы нельзя было создать бесполезный кэш?
    let mut empty_cache = Cache::new(0);
    empty_cache.insert("0", 0);
    assert_eq!(empty_cache.get(&"0"), None);
    assert_eq!(empty_cache.len(), 0);

    println!("Cache works! len = {}", cache.len());
}
```

</details>

***
