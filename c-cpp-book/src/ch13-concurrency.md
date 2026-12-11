# Параллелизм в Rust

> **Что вы изучите:** модель параллелизма Rust: потоки, маркерные трейты `Send` и `Sync`, `Mutex<T>`, `Arc<T>`, каналы и то, как компилятор не даёт появиться гонкам данных при компиляции. За безопасность, которую вы не применяете, платить при работе не нужно.

- В Rust есть встроенная поддержка параллелизма, подобная `std::thread` в C++
    - Главное отличие: Rust **не даёт появиться гонкам данных при компиляции** благодаря маркерным трейтам `Send` и `Sync`
    - В C++ совместное применение `std::vector` из нескольких потоков без мьютекса даёт неопределённое поведение, но компилируется. В Rust такой код не скомпилируется.
    - `Mutex<T>` в Rust обёртывает **данные**, а не только доступ: прочитать данные без блокировки буквально нельзя
- ```thread::spawn()``` создаёт отдельный поток, который параллельно выполняет замыкание ```||```
```rust
use std::thread;
use std::time::Duration;
fn main() {
    let handle = thread::spawn(|| {
        for i in 0..10 {
            println!("Count in thread: {i}!");
            thread::sleep(Duration::from_millis(5));
        }
    });

    for i in 0..5 {
        println!("Main thread: {i}");
        thread::sleep(Duration::from_millis(5));
    }

    handle.join().unwrap(); // handle.join() дожидается завершения запущенного потока
}
```

# Параллелизм в Rust
- ```thread::scope()``` нужен там, где требуется заимствовать данные из окружения. Это работает, потому что ```thread::scope``` ждёт возврата внутреннего потока
- Попробуйте выполнить это упражнение без ```thread::scope``` и посмотрите, в чём проблема
```rust
use std::thread;
fn main() {
  let a = [0, 1, 2];
  thread::scope(|scope| {
      scope.spawn(|| {
          for x in &a {
            println!("{x}");
          }
      });
  });
}
```
----
# Параллелизм в Rust
- Ключевое слово ```move``` передаёт владение потоку. Для типов `Copy`, например `[i32; 3]`, слово `move` копирует данные в замыкание, и исходное значение остаётся годным
```rust
use std::thread;
fn main() {
  let mut a = [0, 1, 2];
  let handle = thread::spawn(move || {
      for x in a {
        println!("{x}");
      }
  });
  a[0] = 42;    // На копию, отправленную в поток, не влияет
  handle.join().unwrap();
}
```

# Параллелизм в Rust
- ```Arc<T>``` даёт общий доступ *только на чтение* из нескольких потоков
    - ```Arc``` означает атомарный счётчик ссылок. Ссылка не освобождается, пока счётчик не дойдёт до нуля
    - ```Arc::clone()``` только увеличивает счётчик, данные не копируются
```rust
use std::sync::Arc;
use std::thread;
fn main() {
    let a = Arc::new([0, 1, 2]);
    let mut handles = Vec::new();
    for i in 0..2 {
        let arc = Arc::clone(&a);
        handles.push(thread::spawn(move || {
            println!("Thread: {i} {arc:?}");
        }));
    }
    handles.into_iter().for_each(|h| h.join().unwrap());
}
```

# Параллелизм в Rust
- ```Arc<T>``` складывают с ```Mutex<T>```, чтобы получить изменяемый доступ.
    - ```Mutex``` охраняет защищённые данные и даёт доступ только потоку, который держит блокировку.
    - ```MutexGuard``` снимается автоматически при выходе из области видимости, это RAII. Замечание: `std::mem::forget` всё же может удержать страж, поэтому точнее говорить «забыть снять блокировку почти невозможно», а не «утечка невозможна».
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = Vec::new();

    for _ in 0..5 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
            // Здесь MutexGuard уничтожается: блокировка снимается сама
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Final count: {}", *counter.lock().unwrap());
    // Вывод: Final count: 5
}
```

# Параллелизм в Rust: RwLock
- `RwLock<T>` допускает **несколько читателей одновременно** или **одного эксклюзивного писателя**: это приём блокировки чтения и записи из C++, то есть `std::shared_mutex`
    - Берите `RwLock`, когда чтений заметно больше, чем записей: конфигурация, кэши
    - Берите `Mutex`, когда частота чтений и записей близка или критические участки короткие
```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let config = Arc::new(RwLock::new(String::from("v1.0")));
    let mut handles = Vec::new();

    // Запускаем пять читателей: все работают одновременно
    for i in 0..5 {
        let config = Arc::clone(&config);
        handles.push(thread::spawn(move || {
            let val = config.read().unwrap();  // Несколько читателей допустимы
            println!("Reader {i}: {val}");
        }));
    }

    // Один писатель: ждёт, пока все читатели закончат
    {
        let config = Arc::clone(&config);
        handles.push(thread::spawn(move || {
            let mut val = config.write().unwrap();  // Исключительный доступ
            *val = String::from("v2.0");
            println!("Writer: updated to {val}");
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }
}
```

# Параллелизм в Rust: отравление мьютекса
- Если поток даёт **панику**, держа `Mutex` или `RwLock`, блокировка становится **отравленной**
    - Последующие вызовы `.lock()` возвращают `Err(PoisonError)`: данные могут быть в несогласованном состоянии
    - Данные можно достать через `.into_inner()`, если вы уверены, что они ещё годны
    - В C++ аналога нет: у `std::mutex` нет понятия отравления, поток с паникой просто оставляет блокировку занятой
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let data = Arc::new(Mutex::new(vec![1, 2, 3]));

    let data2 = Arc::clone(&data);
    let handle = thread::spawn(move || {
        let mut guard = data2.lock().unwrap();
        guard.push(4);
        panic!("oops!");  // Блокировка теперь отравлена
    });

    let _ = handle.join();  // Поток дал панику

    // Последующие попытки блокировки возвращают Err(PoisonError)
    match data.lock() {
        Ok(guard) => println!("Data: {guard:?}"),
        Err(poisoned) => {
            println!("Lock was poisoned! Recovering...");
            let guard = poisoned.into_inner();  // Всё равно получаем данные
            println!("Recovered data: {guard:?}");  // [1, 2, 3, 4]: push успел выполниться до паники
        }
    }
}
```

# Параллелизм в Rust: атомарные операции
- Для простых счётчиков и флагов типы `std::sync::atomic` избавляют от накладных расходов `Mutex`
    - `AtomicBool`, `AtomicI32`, `AtomicU64`, `AtomicUsize` и другие
    - Аналог `std::atomic<T>` в C++ с той же моделью упорядочения памяти: `Relaxed`, `Acquire`, `Release`, `SeqCst`
```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(AtomicU64::new(0));
    let mut handles = Vec::new();

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                counter.fetch_add(1, Ordering::Relaxed);
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Counter: {}", counter.load(Ordering::SeqCst));
    // Вывод: Counter: 10000
}
```

| Средство | Когда применять | Аналог в C++ |
|-----------|-------------|----------------|
| `Mutex<T>` | Общее изменяемое состояние | `std::mutex` и ручная связь с данными |
| `RwLock<T>` | Нагрузка с преобладанием чтений | `std::shared_mutex` |
| `Atomic*` | Простые счётчики, флаги, приёмы без блокировок | `std::atomic<T>` |
| `Condvar` | Ожидание выполнения условия | `std::condition_variable` |

# Параллелизм в Rust: Condvar
- `Condvar`, то есть переменная условия, позволяет потоку **спать, пока другой поток не сообщит**, что условие изменилось
    - Всегда применяется вместе с `Mutex`: порядок такой: заблокировать, проверить условие, подождать, если не готово, действовать, когда готово
    - Аналог `std::condition_variable` и `std::condition_variable::wait` в C++
    - Учитывает **ложные пробуждения**: проверяйте условие в цикле или применяйте `wait_while` и `wait_until`
```rust
use std::sync::{Arc, Condvar, Mutex};
use std::thread;

fn main() {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));

    // Запускаем работника, который ждёт сигнала
    let pair2 = Arc::clone(&pair);
    let worker = thread::spawn(move || {
        let (lock, cvar) = &*pair2;
        let mut ready = lock.lock().unwrap();
        // wait: спит до сигнала; условие всегда перепроверяем из-за ложных пробуждений
        while !*ready {
            ready = cvar.wait(ready).unwrap();
        }
        println!("Worker: condition met, proceeding!");
    });

    // Основной поток работает, затем сообщает работнику
    thread::sleep(std::time::Duration::from_millis(100));
    {
        let (lock, cvar) = &*pair;
        let mut ready = lock.lock().unwrap();
        *ready = true;
        cvar.notify_one();  // Будим один ждущий поток; notify_all() будит все
    }

    worker.join().unwrap();
}
```

> **Condvar или каналы:** берите `Condvar`, когда потоки делят изменяемое состояние и ждут выполнения условия на нём, например «буфер не пуст». Берите каналы `mpsc`, когда потоки должны передавать *сообщения*. С каналами обычно проще рассуждать.

# Параллелизм в Rust
- Каналы Rust позволяют обмениваться сообщениями между ```Sender``` и ```Receiver```
    - Здесь работает модель ```mpsc```, то есть много производителей и один потребитель
    - И ```send()```, и ```recv()``` могут блокировать поток
```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();
    
    tx.send(10).unwrap();
    tx.send(20).unwrap();
    
    println!("Received: {:?}", rx.recv());
    println!("Received: {:?}", rx.recv());

    let tx2 = tx.clone();
    tx2.send(30).unwrap();
    println!("Received: {:?}", rx.recv());
}
```

# Параллелизм в Rust
- Каналы складывают с потоками
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();
    for _ in 0..2 {
        let tx2 = tx.clone();
        thread::spawn(move || {
            let thread_id = thread::current().id();
            for i in 0..10 {
                tx2.send(format!("Message {i}")).unwrap();
                println!("{thread_id:?}: sent Message {i}");
            }
            println!("{thread_id:?}: done");
        });
    }

        // Уничтожаем исходный отправитель, чтобы rx.iter() завершился, когда уничтожат все копии
    drop(tx);

    thread::sleep(Duration::from_millis(100));

    for msg in rx.iter() {
        println!("Main: got {msg}");
    }
}
```



## Почему Rust не допускает гонок данных: Send и Sync

- Rust применяет два маркерных трейта, чтобы обеспечить потокобезопасность при компиляции:
    - `Send`: тип является `Send`, если его можно безопасно **передать** в другой поток
    - `Sync`: тип является `Sync`, если его можно безопасно **разделить** между потоками через `&T`
- Большинство типов автоматически `Send + Sync`. Заметные исключения:
    - `Rc<T>` не является ни `Send`, ни `Sync`; для потоков берите `Arc<T>`
    - `Cell<T>` и `RefCell<T>` не являются `Sync`; берите `Mutex<T>` или `RwLock<T>`
    - Сырые указатели `*const T` и `*mut T` не являются ни `Send`, ни `Sync`
- Поэтому компилятор не даёт применить `Rc<T>` в нескольких потоках: этот тип просто не реализует `Send`
- `Arc<Mutex<T>>` это потокобезопасный аналог `Rc<RefCell<T>>`

> **Как это представить** *(Jon Gjengset)*: считайте значения игрушками.
> **`Send`** означает, что **игрушку можно отдать** другому ребёнку, то есть потоку: передача владения безопасна.
> **`Sync`** означает, что **другим можно играть с игрушкой одновременно**: делить ссылку безопасно.
> У `Rc<T>` хрупкий, неатомарный счётчик ссылок: при передаче или разделении счётчик испортится, поэтому тип не является ни `Send`, ни `Sync`.


# Упражнение: подсчёт слов в нескольких потоках

🔴 **Сложный уровень**: сочетает потоки, Arc, Mutex и HashMap

- Дан `Vec<String>` строк текста. Запустите по одному потоку на строку, чтобы посчитать слова в ней
- Для сбора результатов примените `Arc<Mutex<HashMap<String, usize>>>`
- Напечатайте общее число слов по всем строкам
- **Дополнительно**: попробуйте реализовать то же через каналы `mpsc`, а не через общее состояние

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let lines = vec![
        "the quick brown fox".to_string(),
        "jumps over the lazy dog".to_string(),
        "the fox is quick".to_string(),
    ];

    let word_counts: Arc<Mutex<HashMap<String, usize>>> =
        Arc::new(Mutex::new(HashMap::new()));

    let mut handles = vec![];
    for line in &lines {
        let line = line.clone();
        let counts = Arc::clone(&word_counts);
        handles.push(thread::spawn(move || {
            for word in line.split_whitespace() {
                let mut map = counts.lock().unwrap();
                *map.entry(word.to_lowercase()).or_insert(0) += 1;
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    let counts = word_counts.lock().unwrap();
    let total: usize = counts.values().sum();
    println!("Word frequencies: {counts:#?}");
    println!("Total words: {total}");
}
// Вывод, порядок может меняться:
// Word frequencies: {
//     "the": 3,
//     "quick": 2,
//     "brown": 1,
//     "fox": 2,
//     "jumps": 1,
//     "over": 1,
//     "lazy": 1,
//     "dog": 1,
//     "is": 1,
// }
// Total words: 13
```

</details>
