# 6. Одновременность, параллелизм и потоки 🟡

> **Что вы изучите:**
> - Точное различие между одновременностью и параллелизмом
> - Потоки операционной системы, потоки с областью видимости и rayon для параллельной обработки данных
> - Примитивы общего состояния: Arc, Mutex, RwLock, атомарные операции, Condvar
> - Ленивую инициализацию через OnceLock и LazyLock и структуры без блокировок

## Термины: одновременность не равна параллелизму

Эти термины часто путают. Вот точное различие:

| | Одновременность | Параллелизм |
|---|---|---|
| **Определение** | Управление несколькими задачами, каждая может продвигаться | Одновременное выполнение нескольких задач |
| **Требование к оборудованию** | Достаточно одного ядра | Нужно несколько ядер |
| **Аналогия** | Один повар готовит несколько блюд, переключаясь | Несколько поваров, каждый со своим блюдом |
| **Инструменты Rust** | `async/await`, каналы, `select!` | `rayon`, `thread::spawn`, `par_iter()` |

```text
Одновременность (одно ядро):         Параллелизм (много ядер):

Задача A: ██░░██░░██                 Задача A: ██████████
Задача B: ░░██░░██░░                 Задача B: ██████████
─────────────────→ время             ─────────────────→ время
(чередование на одном ядре)          (одновременно на двух ядрах)
```

### std::thread — потоки операционной системы

Потоки Rust отображаются на потоки ОС один к одному. Каждый получает свой стек, обычно 2–8 МБ:

```rust
use std::thread;
use std::time::Duration;

fn main() {
    // Запускаем поток: он принимает замыкание
    let handle = thread::spawn(|| {
        for i in 0..5 {
            println!("spawned thread: {i}");
            thread::sleep(Duration::from_millis(100));
        }
        42 // Возвращаемое значение
    });

    // Одновременно работаем в главном потоке
    for i in 0..3 {
        println!("main thread: {i}");
        thread::sleep(Duration::from_millis(150));
    }

    // Ждём завершения потока и получаем его результат
    let result = handle.join().unwrap(); // unwrap возбудит панику, если поток упал
    println!("Thread returned: {result}");
}
```

**Требования к типам в thread::spawn**:

```rust
// Замыкание должно быть:
// 1. Send: его можно передать в другой поток
// 2. 'static: нельзя заимствовать данные из области вызова
// 3. FnOnce: оно забирает захваченные переменные во владение

let data = vec![1, 2, 3];

// ❌ Заимствует data: не 'static
// thread::spawn(|| println!("{data:?}"));

// ✅ Передаём владение в поток
thread::spawn(move || println!("{data:?}"));
// Здесь data уже недоступен
```

### Потоки с областью видимости (std::thread::scope)

С Rust 1.63 потоки с областью видимости снимают требование `'static`: поток может заимствовать данные родительской области:

```rust
use std::thread;

fn main() {
    let mut data = vec![1, 2, 3, 4, 5];

    thread::scope(|s| {
        // Поток 1: заимствует общую ссылку
        s.spawn(|| {
            let sum: i32 = data.iter().sum();
            println!("Sum: {sum}");
        });

        // Поток 2: тоже заимствует общую ссылку, читателей может быть много
        s.spawn(|| {
            let max = data.iter().max().unwrap();
            println!("Max: {max}");
        });

        // ❌ Изменяемо заимствовать нельзя, пока есть общие заимствования:
        // s.spawn(|| data.push(6));
    });
    // Здесь ВСЕ потоки области завершены: это гарантировано до выхода из области

    // Теперь изменение безопасно: все потоки закончили
    data.push(6);
    println!("Updated: {data:?}");
}
```

> **Это важно**: до потоков с областью видимости приходилось делать `Arc::clone()`
> для всего, что нужно потокам. Теперь можно заимствовать напрямую, а компилятор
> доказывает, что все потоки завершаются до выхода данных из области видимости.

### rayon — параллельная обработка данных

`rayon` даёт параллельные итераторы и сам распределяет работу по пулу потоков:

```rust,ignore
// Cargo.toml: rayon = "1"
use rayon::prelude::*;

fn main() {
    let data: Vec<u64> = (0..1_000_000).collect();

    // Последовательно:
    let sum_seq: u64 = data.iter().map(|x| x * x).sum();

    // Параллельно: меняем .iter() на .par_iter()
    let sum_par: u64 = data.par_iter().map(|x| x * x).sum();

    assert_eq!(sum_seq, sum_par);

    // Параллельная сортировка:
    let mut numbers = vec![5, 2, 8, 1, 9, 3];
    numbers.par_sort();

    // Параллельная обработка через map, filter и collect:
    let results: Vec<_> = data
        .par_iter()
        .filter(|&&x| x % 2 == 0)
        .map(|&x| expensive_computation(x))
        .collect();
}

fn expensive_computation(x: u64) -> u64 {
    // Имитируем нагрузку на процессор
    (0..1000).fold(x, |acc, _| acc.wrapping_mul(7).wrapping_add(13))
}
```

**Когда rayon, а когда потоки**:

| Инструмент | Когда применять |
|-----|------|
| `rayon::par_iter()` | Параллельная обработка коллекций: map, filter, reduce |
| `thread::spawn` | Долгие фоновые задачи, обработчики ввода-вывода |
| `thread::scope` | Короткие параллельные задачи с заимствованием локальных данных |
| `async` и `tokio` | Одновременная работа с вводом-выводом: сеть, файлы |

### Общее состояние: Arc, Mutex, RwLock, атомарные операции

Когда потокам нужно общее изменяемое состояние, Rust даёт безопасные абстракции:

> **Примечание:** `.unwrap()` у `.lock()`, `.read()` и `.write()` применён для краткости
> во всех примерах. Эти вызовы отказывают, только если другой поток возбудил панику,
> держа блокировку: это «отравление». В рабочем коде решите заранее, восстанавливаться
> после отравленной блокировки или передавать ошибку.

```rust
use std::sync::{Arc, Mutex, RwLock};
use std::sync::atomic::{AtomicU64, Ordering};
use std::thread;

// --- Arc<Mutex<T>>: общий и исключительный доступ ---
fn mutex_example() {
    let counter = Arc::new(Mutex::new(0u64));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                let mut guard = counter.lock().unwrap();
                *guard += 1;
            } // guard уничтожается, блокировка снимается
        }));
    }

    for h in handles { h.join().unwrap(); }
    println!("Counter: {}", counter.lock().unwrap()); // 10000
}

// --- Arc<RwLock<T>>: много читателей ИЛИ один писатель ---
fn rwlock_example() {
    let config = Arc::new(RwLock::new(String::from("initial")));

    // Много читателей: они не блокируют друг друга
    let readers: Vec<_> = (0..5).map(|id| {
        let config = Arc::clone(&config);
        thread::spawn(move || {
            let guard = config.read().unwrap();
            println!("Reader {id}: {guard}");
        })
    }).collect();

    // Писатель: ждёт завершения всех читателей
    {
        let mut guard = config.write().unwrap();
        *guard = "updated".to_string();
    }

    for r in readers { r.join().unwrap(); }
}

// --- Атомарные операции: без блокировок для простых значений ---
fn atomic_example() {
    let counter = Arc::new(AtomicU64::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                counter.fetch_add(1, Ordering::Relaxed);
                // Без мьютекса: одна атомарная инструкция процессора
            }
        }));
    }

    for h in handles { h.join().unwrap(); }
    println!("Atomic counter: {}", counter.load(Ordering::Relaxed)); // 10000
}
```

### Краткое сравнение

| Примитив | Случай применения | Цена | Конкуренция |
|-----------|----------|------|------------|
| `Mutex<T>` | Короткие критические секции | Блокировка и разблокировка | Потоки ждут в очереди |
| `RwLock<T>` | Много чтений, редкие записи | Блокировка чтения и записи | Читатели одновременно, писатель исключительно |
| `AtomicU64` и другие | Счётчики, флаги | Аппаратная операция CAS | Без блокировок, без ожидания |
| Каналы | Передача сообщений | Операции с очередью | Отправитель и получатель независимы |

### Условные переменные (`Condvar`)

`Condvar` даёт потоку **ждать**, пока другой поток не сообщит об истинности условия,
без активного цикла. Он всегда работает вместе с `Mutex`:

```rust
use std::sync::{Arc, Mutex, Condvar};
use std::thread;

let pair = Arc::new((Mutex::new(false), Condvar::new()));
let pair2 = Arc::clone(&pair);

// Запущенный поток: ждёт, пока ready станет true
let handle = thread::spawn(move || {
    let (lock, cvar) = &*pair2;
    let mut ready = lock.lock().unwrap();
    while !*ready {
        ready = cvar.wait(ready).unwrap(); // атомарно снимает блокировку и спит
    }
    println!("Worker: condition met, proceeding");
});

// Главный поток: ставит ready = true и подаёт сигнал
{
    let (lock, cvar) = &*pair;
    let mut ready = lock.lock().unwrap();
    *ready = true;
    cvar.notify_one(); // Будим один ждущий поток; для многих notify_all
}
handle.join().unwrap();
```

> **Приём**: после возврата из `wait()` всегда проверяйте условие в цикле `while`:
> операционная система допускает ложные пробуждения.

### Ленивая инициализация: OnceLock и LazyLock

До Rust 1.80 для глобального статического значения, которое нужно вычислить при работе
(разбор конфигурации, компиляция регулярного выражения), требовался макрос `lazy_static!`
или крейт `once_cell`. Теперь стандартная библиотека даёт два типа для этих задач:

```rust
use std::sync::{OnceLock, LazyLock};
use std::collections::HashMap;

// OnceLock: инициализация при первом обращении через get_or_init.
// Удобно, когда значение зависит от аргументов времени работы.
static CONFIG: OnceLock<HashMap<String, String>> = OnceLock::new();

fn get_config() -> &'static HashMap<String, String> {
    CONFIG.get_or_init(|| {
        // Дорого: читаем и разбираем файл конфигурации. Происходит ровно один раз.
        let mut m = HashMap::new();
        m.insert("log_level".into(), "info".into());
        m
    })
}

// LazyLock: инициализация при первом доступе, замыкание задано при объявлении.
// Заменяет lazy_static! без макроса.
static REGEX: LazyLock<regex::Regex> = LazyLock::new(|| {
    regex::Regex::new(r"^[a-zA-Z0-9_]+$").unwrap()
});

fn is_valid_identifier(s: &str) -> bool {
    REGEX.is_match(s) // Первый вызов компилирует выражение, следующие его переиспользуют
}
```

| Тип | Стабилизирован | Когда инициализация | Когда применять |
|------|-----------|-------------|----------|
| `OnceLock<T>` | Rust 1.70 | В месте вызова (`get_or_init`) | Значение зависит от аргументов времени работы |
| `LazyLock<T>` | Rust 1.80 | В месте объявления (замыкание) | Значение самодостаточно |
| `lazy_static!` | — | В месте объявления (макрос) | Код до 1.80: переходите на новые типы |
| `const fn` и `static` | Всегда | При компиляции | Значение вычислимо при компиляции |

> **Совет по переходу**: замените `lazy_static! { static ref X: T = expr; }` на
> `static X: LazyLock<T> = LazyLock::new(|| expr);`. Смысл тот же, макроса и внешней
> зависимости нет.

### Структуры без блокировок

В коде с высокими требованиями к быстродействию блокировки убирают совсем:

```rust
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;

// Приём 1. Спин-блокировка. Учебный пример: в рабочем коде применяйте std::sync::Mutex.
// ⚠️ ВНИМАНИЕ: это только учебный пример. Настоящей спин-блокировке нужны:
//   - RAII-guard, чтобы паника при удержании не давала вечную взаимную блокировку;
//   - гарантии справедливости: этот вариант морит голодом при конкуренции;
//   - стратегии отступления: экспоненциальная задержка, уступка планировщику.
// В рабочем коде применяйте std::sync::Mutex или parking_lot::Mutex.
struct SpinLock {
    locked: AtomicBool,
}

impl SpinLock {
    fn new() -> Self { SpinLock { locked: AtomicBool::new(false) } }

    fn lock(&self) {
        while self.locked
            .compare_exchange_weak(false, true, Ordering::Acquire, Ordering::Relaxed)
            .is_err()
        {
            std::hint::spin_loop(); // Подсказка процессору: мы ждём в цикле
        }
    }

    fn unlock(&self) {
        self.locked.store(false, Ordering::Release);
    }
}

// Приём 2. Очередь SPSC без блокировок: один отправитель, один получатель.
// В рабочем коде применяйте crossbeam::queue::ArrayQueue или подобное.
// Свою реализацию пишите только для обучения.

// Приём 3. Счётчик последовательности для чтения без ожидания.
// ⚠️ Подходит для типов размером в одно машинное слово (u64, f64):
// более широкие T могут читаться частично.
struct SeqLock<T: Copy> {
    seq: AtomicUsize,
    data: std::cell::UnsafeCell<T>,
}

unsafe impl<T: Copy + Send> Sync for SeqLock<T> {}

impl<T: Copy> SeqLock<T> {
    fn new(val: T) -> Self {
        SeqLock {
            seq: AtomicUsize::new(0),
            data: std::cell::UnsafeCell::new(val),
        }
    }

    fn read(&self) -> T {
        loop {
            let s1 = self.seq.load(Ordering::Acquire);
            if s1 & 1 != 0 { continue; } // Идёт запись: повторяем

            // БЕЗОПАСНОСТЬ: ptr::read_volatile не даёт компилятору переставить
            // или закэшировать чтение. Протокол SeqLock, то есть сравнение s1 == s2
            // после чтения, заставляет повторить попытку, если писатель был активен.
            // Так же устроен SeqLock в C: чтение данных идёт с семантикой
            // volatile или relaxed, чтобы не читать частично.
            let value = unsafe { core::ptr::read_volatile(self.data.get() as *const T) };

            // Барьер Acquire: прочитанные данные упорядочены до повторной
            // проверки счётчика последовательности.
            std::sync::atomic::fence(Ordering::Acquire);
            let s2 = self.seq.load(Ordering::Relaxed);

            if s1 == s2 { return value; } // Писатель не вмешался
            // иначе повторяем
        }
    }

    /// # Контракт безопасности
    /// Только ОДИН поток может вызывать `write()` одновременно. Если писателей
    /// несколько, оберните вызов `write()` во внешний `Mutex`.
    fn write(&self, val: T) {
        // Делаем счётчик нечётным: сигнал идущей записи.
        // AcqRel: сторона Acquire не даёт записи данных переставиться
        // до этого увеличения, чтобы читатели увидели нечётное значение
        // раньше частичной записи. Сторона Release для одного писателя
        // не обязательна, но безвредна и согласована.
        self.seq.fetch_add(1, Ordering::AcqRel);
        // БЕЗОПАСНОСТЬ: один писатель гарантирован вызывающим, см. описание выше.
        // UnsafeCell разрешает внутреннее изменение, счётчик защищает читателей.
        unsafe { *self.data.get() = val; }
        // Делаем счётчик чётным: сигнал завершённой записи.
        // Release: запись данных видна до того, как читатели увидят чётный счётчик.
        self.seq.fetch_add(1, Ordering::Release);
    }
}
```

> **⚠️ Оговорка о модели памяти Rust**: неатомарная запись через `UnsafeCell` в `write()`
> одновременно с неатомарным `ptr::read_volatile` в `read()` формально считается гонкой
> данных в абстрактной машине Rust, хотя протокол SeqLock заставляет читателей повторять
> попытку при устаревших данных. Так же устроен SeqLock в ядре C, и на всём современном
> оборудовании это корректно для типа `T`, помещающегося в одно машинное слово, например
> `u64`. Для более широких типов применяйте `AtomicU64` для данных или оберните доступ
> в `Mutex`. Текущее состояние вопроса описано в
> [правилах небезопасного кода Rust](https://rust-lang.github.io/unsafe-code-guidelines/).

> **Практический совет**: код без блокировок трудно писать правильно. Применяйте `Mutex`
> или `RwLock`, пока профилирование не покажет, что конкуренция за блокировку стала
> ограничением. Если код без блокировок действительно нужен, берите проверенные крейты
> (`crossbeam`, `arc-swap`, `dashmap`), а не пишите свой.

> **Главное — одновременность**
> - Потоки с областью видимости (`thread::scope`) позволяют заимствовать данные стека без `Arc`
> - `rayon::par_iter()` распараллеливает итераторы одним вызовом
> - Применяйте `OnceLock` и `LazyLock` вместо `lazy_static!`; атомарным операциям предпочитайте `Mutex`
> - Код без блокировок труден: берите проверенные крейты, а не собственные реализации

> **См. также:** [глава 5 — каналы](ch05-channels-and-message-passing.md) разбирает одновременность через сообщения. [Глава 9 — умные указатели](ch09-smart-pointers-and-interior-mutability.md) объясняет детали Arc и Rc.

```mermaid
flowchart TD
    A["Нужно общее<br>изменяемое состояние?"] -->|Да| B{"Насколько велика<br>конкуренция?"}
    A -->|Нет| C["Применяйте каналы<br>(глава 5)"]

    B -->|"Много чтений"| D["RwLock"]
    B -->|"Короткая<br>критическая секция"| E["Mutex"]
    B -->|"Простой счётчик<br>или флаг"| F["Атомарные операции"]
    B -->|"Сложное состояние"| G["Актор и каналы"]

    H["Нужен параллелизм?"] -->|"Обработка<br>коллекции"| I["rayon::par_iter"]
    H -->|"Фоновая задача"| J["thread::spawn"]
    H -->|"Заимствование локальных данных"| K["thread::scope"]

    style A fill:#e8f4f8,stroke:#2980b9,color:#000
    style B fill:#fef9e7,stroke:#f1c40f,color:#000
    style C fill:#d4efdf,stroke:#27ae60,color:#000
    style D fill:#fdebd0,stroke:#e67e22,color:#000
    style E fill:#fdebd0,stroke:#e67e22,color:#000
    style F fill:#fdebd0,stroke:#e67e22,color:#000
    style G fill:#fdebd0,stroke:#e67e22,color:#000
    style H fill:#e8f4f8,stroke:#2980b9,color:#000
    style I fill:#d4efdf,stroke:#27ae60,color:#000
    style J fill:#d4efdf,stroke:#27ae60,color:#000
    style K fill:#d4efdf,stroke:#27ae60,color:#000
```

---

### Упражнение: параллельная обработка через потоки с областью видимости ★★ (около 25 минут)

Напишите функцию `parallel_map<T, R>(data: &[T], f: fn(&T) -> R, num_threads: usize) -> Vec<R>`.
Она делит `data` на `num_threads` частей и обрабатывает каждую в потоке с областью видимости.
Не применяйте `rayon`: только `std::thread::scope`.

<details>
<summary>🔑 Решение</summary>

```rust
fn parallel_map<T: Sync, R: Send>(data: &[T], f: fn(&T) -> R, num_threads: usize) -> Vec<R> {
    let chunk_size = (data.len() + num_threads - 1) / num_threads;
    let mut results = Vec::with_capacity(data.len());

    std::thread::scope(|s| {
        let mut handles = Vec::new();
        for chunk in data.chunks(chunk_size) {
            handles.push(s.spawn(move || {
                chunk.iter().map(f).collect::<Vec<_>>()
            }));
        }
        for h in handles {
            results.extend(h.join().unwrap());
        }
    });

    results
}

fn main() {
    let data: Vec<u64> = (1..=20).collect();
    let squares = parallel_map(&data, |x| x * x, 4);
    assert_eq!(squares, (1..=20).map(|x: u64| x * x).collect::<Vec<_>>());
    println!("Parallel squares: {squares:?}");
}
```

</details>

***
