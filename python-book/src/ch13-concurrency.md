## Без GIL: настоящее распараллеливание

> **Что вы изучите:** почему GIL ограничивает одновременность в Python, трейты `Send` и `Sync` в Rust для потокобезопасности при компиляции,
> `Arc<Mutex<T>>` и `threading.Lock` в Python, каналы и `queue.Queue`, различия `async`/`await`.
>
> **Сложность:** 🔴 продвинутый уровень

GIL, глобальная блокировка интерпретатора, — главное ограничение Python на задачах,
ограниченных процессором. В Rust GIL нет: потоки работают действительно параллельно,
а система типов предотвращает гонки данных при компиляции.

```mermaid
gantt
    title Работа на процессоре: GIL в Python и потоки Rust
    dateFormat X
    axisFormat %s
    section Python (GIL)
        Поток 1 :a1, 0, 4
        Поток 2 :a2, 4, 8
        Поток 3 :a3, 8, 12
        Поток 4 :a4, 12, 16
    section Rust (без GIL)
        Поток 1 :b1, 0, 4
        Поток 2 :b2, 0, 4
        Поток 3 :b3, 0, 4
        Поток 4 :b4, 0, 4
```

> **Главное**: потоки Python на задачах процессора работают последовательно: GIL их сериализует. Потоки Rust работают параллельно: 4 потока дают ускорение примерно в 4 раза.
>
> 📌 **Требование**: перед этой главой разберитесь с [главой 7 — владение и заимствование](ch07-ownership-and-borrowing.md). `Arc`, `Mutex` и замыкания с `move` опираются на владение.

### Проблема GIL в Python
```python
# Python: потоки не помогают на задачах процессора
import threading
import time

counter = 0

def increment(n):
    global counter
    for _ in range(n):
        counter += 1  # Не потокобезопасно, но GIL «защищает» простые операции

threads = [threading.Thread(target=increment, args=(1_000_000,)) for _ in range(4)]
start = time.perf_counter()
for t in threads:
    t.start()
for t in threads:
    t.join()
elapsed = time.perf_counter() - start

print(f"Counter: {counter}")    # Может быть не 4 000 000!
print(f"Time: {elapsed:.2f}s")  # Примерно как в одном потоке из-за GIL

# Для настоящей параллельной работы Python требует multiprocessing:
from multiprocessing import Pool
with Pool(4) as pool:
    results = pool.map(cpu_work, data)  # Отдельные процессы и расходы pickle
```

### Rust: настоящая параллельность и безопасность при компиляции
```rust
use std::sync::atomic::{AtomicI64, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(AtomicI64::new(0));

    let handles: Vec<_> = (0..4).map(|_| {
        let counter = Arc::clone(&counter);
        thread::spawn(move || {
            for _ in 0..1_000_000 {
                counter.fetch_add(1, Ordering::Relaxed);
            }
        })
    }).collect();

    for h in handles {
        h.join().unwrap();
    }

    println!("Counter: {}", counter.load(Ordering::Relaxed)); // Всегда 4 000 000
    // Работает на ВСЕХ ядрах: настоящая параллельность, без GIL
}
```

***

## Потокобезопасность: гарантии системы типов

### Python: ошибки во время работы
```python
# Python: гонки данных обнаруживаются во время работы или не обнаруживаются
import threading

shared_list = []

def append_items(items):
    for item in items:
        shared_list.append(item)  # append «безопасен» благодаря GIL
        # Но сложные операции не безопасны:
        # if item not in shared_list:
        #     shared_list.append(item)  # ГОНКА

# Безопасность через Lock:
lock = threading.Lock()
def safe_append(items):
    for item in items:
        with lock:
            if item not in shared_list:
                shared_list.append(item)
# Забыли блокировку? Компилятор не предупредит. Ошибка найдётся в рабочей системе.
```

### Rust: ошибки при компиляции
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // Попытка разделить Vec между потоками без защиты:
    // let shared = vec![];
    // thread::spawn(move || shared.push(1));
    // ❌ Ошибка компиляции: Vec без защиты не является Send и Sync

    // С Mutex, аналогом threading.Lock:
    let shared = Arc::new(Mutex::new(Vec::new()));

    let handles: Vec<_> = (0..4).map(|i| {
        let shared = Arc::clone(&shared);
        thread::spawn(move || {
            let mut data = shared.lock().unwrap(); // Блокировка ОБЯЗАТЕЛЬНА
            data.push(i);
            // Блокировка снимается при уничтожении data.
            // Забыть снять блокировку нельзя: это гарантирует RAII.
        })
    }).collect();

    for h in handles {
        h.join().unwrap();
    }

    println!("{:?}", shared.lock().unwrap()); // [0, 1, 2, 3], порядок может отличаться
}
```

### Трейты Send и Sync
```rust
// Rust применяет два маркерных трейта для потокобезопасности:

// Send: «значение этого типа можно передать в другой поток».
// Большинство типов Send. Rc<T> не Send: для потоков применяйте Arc<T>.

// Sync: «на этот тип можно ссылаться из нескольких потоков».
// Большинство типов Sync. Cell<T> и RefCell<T> не Sync: применяйте Mutex<T>.

// Компилятор проверяет это сам:
// thread::spawn(move || { ... })
//   ↑ захваты замыкания должны быть Send
//   ↑ общие ссылки должны быть Sync
//   ↑ иначе ошибка компиляции

// В Python аналога нет. Ошибки потокобезопасности находятся во время работы.
// Rust находит их при компиляции. Это «одновременность без страха».
```

### Сравнение примитивов одновременности

| Python | Rust | Назначение |
|--------|------|---------|
| `threading.Lock()` | `Mutex<T>` | Взаимное исключение |
| `threading.RLock()` | `Mutex<T>`, без повторного входа | Повторно входимая блокировка, применяют иначе |
| `threading.RWLock`, в Python нет | `RwLock<T>` | Много читателей ИЛИ один писатель |
| `threading.Event()` | `Condvar` | Условная переменная |
| `queue.Queue()` | `mpsc::channel()` | Потокобезопасный канал |
| `multiprocessing.Pool` | `rayon::ThreadPool` | Пул потоков |
| `concurrent.futures` | `rayon`, `tokio::spawn` | Параллельные задачи |
| `threading.local()` | `thread_local!` | Данные, локальные для потока |
| В Python нет | Типы `Atomic*` | Счётчики и флаги без блокировок |

### Отравление мьютекса

Если поток **возбуждает панику**, держа `Mutex`, блокировка становится *отравленной*.
В Python аналога нет: если поток падает, держа `threading.Lock()`, блокировка остаётся занятой.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let data = Arc::new(Mutex::new(vec![1, 2, 3]));
let data2 = Arc::clone(&data);

let _ = thread::spawn(move || {
    let mut guard = data2.lock().unwrap();
    guard.push(4);
    panic!("oops!");  // Блокировка становится отравленной
}).join();

// Следующие попытки блокировки возвращают Err(PoisonError)
match data.lock() {
    Ok(guard) => println!("Data: {guard:?}"),
    Err(poisoned) => {
        println!("Lock was poisoned! Recovering...");
        let guard = poisoned.into_inner();
        println!("Recovered: {guard:?}");  // [1, 2, 3, 4]
    }
}
```

### Порядок атомарных операций (кратко)

Параметр `Ordering` в атомарных операциях задаёт гарантии видимости памяти:

| Порядок | Когда применять |
|----------|-------------|
| `Relaxed` | Простые счётчики, где порядок не важен |
| `Acquire` и `Release` | Обмен «производитель и потребитель»: писатель ставит `Release`, читатель `Acquire` |
| `SeqCst` | Когда сомневаетесь: самый строгий и понятный порядок |

Модуль `threading` в Python скрывает эти детали за GIL. В Rust порядок выбирают явно:
применяйте `SeqCst`, пока профилирование не покажет, что нужен более слабый порядок.

***

## Сравнение async/await

В Python и Rust есть синтаксис `async` и `await`, но внутри они работают по-разному.

### async/await в Python
```python
# Python: asyncio для одновременного ввода-вывода
import asyncio
import aiohttp

async def fetch_url(session, url):
    async with session.get(url) as resp:
        return await resp.text()

async def main():
    urls = ["https://example.com", "https://httpbin.org/get"]

    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks)

    for url, result in zip(urls, results):
        print(f"{url}: {len(result)} bytes")

asyncio.run(main())

# Асинхронность Python однопоточная: GIL остаётся.
# Она помогает только при вводе-выводе, то есть при ожидании сети или диска.
# Работа на процессоре в асинхронном коде всё равно блокирует цикл событий.
```

### async/await в Rust
```rust
// Rust: tokio для одновременного ввода-вывода и работы на процессоре
use reqwest;
use tokio;
use futures::future::join_all;  // добавьте `futures` в Cargo.toml

async fn fetch_url(url: &str) -> Result<String, reqwest::Error> {
    reqwest::get(url).await?.text().await
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let urls = vec!["https://example.com", "https://httpbin.org/get"];

    let tasks: Vec<_> = urls.iter()
        .map(|url| tokio::spawn(fetch_url(url)))  // Ограничения GIL нет
        .collect();                                 // Можно занять все ядра

    let results = futures::future::join_all(tasks).await;

    for (url, result) in urls.iter().zip(results) {
        match result {
            Ok(Ok(body)) => println!("{url}: {} bytes", body.len()),
            Ok(Err(e)) => println!("{url}: error {e}"),
            Err(e) => println!("{url}: task failed {e}"),
        }
    }

    Ok(())
}
```

### Главные различия

| Свойство | asyncio в Python | tokio в Rust |
|--------|---------------|------------|
| GIL | Действует | Отсутствует |
| Работа на процессоре | ❌ Один поток | ✅ Много потоков |
| Среда | Встроена, `asyncio` | Внешний крейт `tokio` |
| Экосистема | aiohttp, asyncpg и другие | reqwest, sqlx и другие |
| Быстродействие | Хорошо для ввода-вывода | Отлично для ввода-вывода и процессора |
| Обработка ошибок | Исключения | `Result<T, E>` |
| Отмена | `task.cancel()` | Уничтожение фьючера |
| Раскраска функций | Граница «синхронно — асинхронно» | Та же проблема есть |

### Простая параллельность с Rayon
```python
# Python: multiprocessing для работы на процессоре
from multiprocessing import Pool

def process_item(item):
    return heavy_computation(item)

with Pool(8) as pool:
    results = pool.map(process_item, items)
```

```rust
// Rust: rayon для простой работы на процессоре. Меняется одна строка.
use rayon::prelude::*;

// Последовательно:
let results: Vec<_> = items.iter().map(|item| heavy_computation(item)).collect();

// Параллельно: замените .iter() на .par_iter(), больше ничего не нужно
let results: Vec<_> = items.par_iter().map(|item| heavy_computation(item)).collect();

// Никакого pickle, накладных расходов процессов и сериализации.
// Rayon сам распределяет работу по ядрам.
```

---

## 💼 Разбор: конвейер параллельной обработки изображений

Команда обработки данных обрабатывает 50 000 спутниковых снимков за ночь. Их конвейер
на Python применяет `multiprocessing.Pool`:

```python
# Python: multiprocessing для работы с изображениями на процессоре
import multiprocessing
from PIL import Image
import numpy as np

def process_image(path: str) -> dict:
    img = np.array(Image.open(path))
    # Тяжёлые вычисления: выравнивание гистограммы, поиск границ, классификация
    histogram = np.histogram(img, bins=256)[0]
    edges = detect_edges(img)       # около 200 мс на изображение
    label = classify(edges)          # около 100 мс на изображение
    return {"path": path, "label": label, "edge_count": len(edges)}

# Проблема: каждый подпроцесс копирует весь интерпретатор Python.
# Память: 50 МБ на работника × 16 работников = 800 МБ накладных расходов.
# Запуск: 2–3 секунды на создание процессов и pickle аргументов.
with multiprocessing.Pool(16) as pool:
    results = pool.map(process_image, image_paths)  # около 4,5 часа на 50 тысяч снимков
```

**Что мешает**: 800 МБ накладных расходов от создания процессов, сериализация аргументов
и результатов через pickle, GIL не даёт применять потоки, ошибки обработки непрозрачны:
исключения в работниках трудно отлаживать.

```rust
use rayon::prelude::*;
use image::GenericImageView;

struct ImageResult {
    path: String,
    label: String,
    edge_count: usize,
}

fn process_image(path: &str) -> Result<ImageResult, image::ImageError> {
    let img = image::open(path)?;
    // Функции приложения: реализуйте под свою задачу
    let histogram = compute_histogram(&img);       // около 50 мс, без накладных расходов numpy
    let edges = detect_edges(&img);                // около 40 мс, с оптимизацией SIMD
    let label = classify(&edges);                  // около 20 мс
    Ok(ImageResult {
        path: path.to_string(),
        label,
        edge_count: edges.len(),
    })
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let paths: Vec<String> = load_image_paths()?;

    // Rayon сам использует все ядра: без процессов, pickle и GIL
    let results: Vec<ImageResult> = paths
        .par_iter()                                // Параллельный итератор
        .filter_map(|p| process_image(p).ok())     // Ошибки пропускаются
        .collect();                                // Сбор параллельно

    println!("Processed {} images", results.len());
    Ok(())
}
// 50 тысяч снимков за 35 минут вместо 4,5 часа в Python.
// Память: около 50 МБ, потоки общие, процессов нет.
```

**Результаты**:
| Метрика | Python, multiprocessing | Rust, rayon |
|--------|------------------------|--------------|
| Время на 50 тысяч снимков | Около 4,5 часа | Около 35 минут |
| Накладные расходы памяти | 800 МБ на 16 работников | Около 50 МБ общих |
| Обработка ошибок | Непрозрачные ошибки pickle | `Result<T, E>` на каждом шаге |
| Стоимость запуска | 2–3 с на процессы и pickle | Нет, потоки |

> **Главный вывод**: для параллельной работы на процессоре потоки Rust и rayon заменяют
> `multiprocessing` в Python без сериализации, с общей памятью и проверкой при компиляции.

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: потокобезопасный счётчик</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** в Python вы бы применили `threading.Lock` для защиты общего счётчика. Переведите это на Rust: запустите 10 потоков, каждый увеличивает общий счётчик 1000 раз. Напечатайте итоговое значение, оно должно быть 10 000. Примените `Arc<Mutex<u64>>`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u64));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                let mut num = counter.lock().unwrap();
                *num += 1;
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Final count: {}", *counter.lock().unwrap());
}
```

**Главное**: `Arc<Mutex<T>>` заменяет `lock = threading.Lock()` и общую переменную в Python. Но Rust **не скомпилирует** код, если забыть `Arc` или `Mutex`. Python спокойно выполнит программу с гонкой и молча даст неверный ответ.

</details>
</details>

***
