## Потокобезопасность: соглашение и гарантии системы типов

> **Что вы изучите:** как Rust обеспечивает потокобезопасность при компиляции в отличие от подхода C#, основанного на соглашениях,
> `Arc<Mutex<T>>` и `lock`, каналы и `ConcurrentQueue`, трейты `Send` и `Sync`,
> потоки с областью видимости и переход к async/await.
>
> **Сложность:** 🔴 Продвинутый уровень

> **Подробный разбор**: рабочие асинхронные приёмы (потоковая обработка, корректное завершение, пул соединений, безопасность отмены) смотрите в парном курсе [Async Rust Training](../../async-book/src/summary.md).
>
> **Что нужно знать заранее**: [владение и заимствование](ch07-ownership-and-borrowing.md) и [умные указатели](ch07-3-smart-pointers-beyond-single-ownership.md), дерево решений для Rc и Arc.

### C#: потокобезопасность по соглашению
```csharp
// Коллекции C# по умолчанию не потокобезопасны
public class UserService
{
    private readonly List<string> items = new();
    private readonly Dictionary<int, User> cache = new();

    // Здесь возможны гонки данных:
    public void AddItem(string item)
    {
        items.Add(item);  // Не потокобезопасно!
    }

    // Приходится блокировать вручную:
    private readonly object lockObject = new();

    public void SafeAddItem(string item)
    {
        lock (lockObject)
        {
            items.Add(item);  // Безопасно, но с затратами при работе
        }
        // В другом месте блокировку легко забыть
    }

    // Потокобезопасные коллекции помогают, но возможности ограничены:
    private readonly ConcurrentBag<string> safeItems = new();
    
    public void ConcurrentAdd(string item)
    {
        safeItems.Add(item);  // Потокобезопасно, но набор операций ограничен
    }

    // Сложное управление общим состоянием
    private readonly ConcurrentDictionary<int, User> threadSafeCache = new();
    private volatile bool isShutdown = false;
    
    public async Task ProcessUser(int userId)
    {
        if (isShutdown) return;  // Возможна гонка!
        
        var user = await GetUser(userId);
        threadSafeCache.TryAdd(userId, user);  // Нужно помнить, какие коллекции безопасны
    }

    // Локальное для потока хранилище требует аккуратной работы
    private static readonly ThreadLocal<Random> threadLocalRandom = 
        new ThreadLocal<Random>(() => new Random());
        
    public int GetRandomNumber()
    {
        return threadLocalRandom.Value.Next();  // Безопасно, но управление вручную
    }
}

// Обработка событий с возможными гонками
public class EventProcessor
{
    public event Action<string> DataReceived;
    private readonly List<string> eventLog = new();
    
    public void OnDataReceived(string data)
    {
        // Гонка: событие может стать null между проверкой и вызовом
        if (DataReceived != null)
        {
            DataReceived(data);
        }
        // В современном C#, начиная с 6, гонку с null снимает запись DataReceived?.Invoke(data),
        // но модель событий и делегатов всё равно допускает гонки при работе со списком ниже
        
        // Ещё одна гонка: список не потокобезопасен
        eventLog.Add($"Processed: {data}");
    }
}
```

### Rust: потокобезопасность обеспечивает система типов
```rust
use std::sync::{Arc, Mutex, RwLock};
use std::thread;
use std::collections::HashMap;
use tokio::sync::{mpsc, broadcast};

// Rust не допускает гонок данных при компиляции
pub struct UserService {
    items: Arc<Mutex<Vec<String>>>,
    cache: Arc<RwLock<HashMap<i32, User>>>,
}

impl UserService {
    pub fn new() -> Self {
        UserService {
            items: Arc::new(Mutex::new(Vec::new())),
            cache: Arc::new(RwLock::new(HashMap::new())),
        }
    }
    
    pub fn add_item(&self, item: String) {
        let mut items = self.items.lock().unwrap();
        items.push(item);
        // Блокировка снимается автоматически, когда `items` выходит из области видимости
    }
    
    // Много читателей, один писатель: обеспечивается автоматически
    pub async fn get_user(&self, user_id: i32) -> Option<User> {
        let cache = self.cache.read().unwrap();
        cache.get(&user_id).cloned()
    }
    
    pub async fn cache_user(&self, user_id: i32, user: User) {
        let mut cache = self.cache.write().unwrap();
        cache.insert(user_id, user);
    }
    
    // Клонируем Arc для передачи в поток
    pub fn process_in_background(&self) {
        let items = Arc::clone(&self.items);
        
        thread::spawn(move || {
            let items = items.lock().unwrap();
            for item in items.iter() {
                println!("Processing: {}", item);
            }
        });
    }
}

// Обмен через каналы: общее состояние не нужно
pub struct MessageProcessor {
    sender: mpsc::UnboundedSender<String>,
}

impl MessageProcessor {
    pub fn new() -> (Self, mpsc::UnboundedReceiver<String>) {
        let (tx, rx) = mpsc::unbounded_channel();
        (MessageProcessor { sender: tx }, rx)
    }
    
    pub fn send_message(&self, message: String) -> Result<(), mpsc::error::SendError<String>> {
        self.sender.send(message)
    }
}

// Это не скомпилируется: Rust не даёт небезопасно делить изменяемые данные
fn impossible_data_race() {
    let mut items = vec![1, 2, 3];
    
    // Не скомпилируется: `items` нельзя переместить в два замыкания
    /*
    thread::spawn(move || {
        items.push(4);  // ОШИБКА: применение перемещённого значения
    });
    
    thread::spawn(move || {
        items.push(5);  // ОШИБКА: применение перемещённого значения
    });
    */
}

// Безопасная параллельная обработка данных
use rayon::prelude::*;

fn parallel_processing() {
    let data = vec![1, 2, 3, 4, 5];
    
    // Параллельный перебор: потокобезопасность гарантирована
    let results: Vec<i32> = data
        .par_iter()
        .map(|&x| x * x)
        .collect();
        
    println!("{:?}", results);
}

// Асинхронный параллелизм с передачей сообщений
async fn async_message_passing() {
    let (tx, mut rx) = mpsc::channel(100);
    
    // Задача-производитель
    let producer = tokio::spawn(async move {
        for i in 0..10 {
            if tx.send(i).await.is_err() {
                break;
            }
        }
    });
    
    // Задача-потребитель
    let consumer = tokio::spawn(async move {
        while let Some(value) = rx.recv().await {
            println!("Received: {}", value);
        }
    });
    
    // Ждём обе задачи
    let (producer_result, consumer_result) = tokio::join!(producer, consumer);
    producer_result.unwrap();
    consumer_result.unwrap();
}

#[derive(Clone)]
struct User {
    id: i32,
    name: String,
}
```

```mermaid
graph TD
    subgraph "Трудности потокобезопасности в C#"
        CS_MANUAL["Синхронизация вручную"]
        CS_LOCKS["Операторы lock"]
        CS_CONCURRENT["Потокобезопасные коллекции"]
        CS_VOLATILE["Поля volatile"]
        CS_FORGET["😰 Блокировки легко забыть"]
        CS_DEADLOCK["💀 Возможна взаимная блокировка"]
        CS_RACE["🏃 Гонки данных"]
        CS_OVERHEAD["⚡ Затраты при работе"]
        
        CS_MANUAL --> CS_LOCKS
        CS_MANUAL --> CS_CONCURRENT
        CS_MANUAL --> CS_VOLATILE
        CS_LOCKS --> CS_FORGET
        CS_LOCKS --> CS_DEADLOCK
        CS_FORGET --> CS_RACE
        CS_LOCKS --> CS_OVERHEAD
    end
    
    subgraph "Гарантии системы типов Rust"
        RUST_OWNERSHIP["Система владения"]
        RUST_BORROWING["Проверка заимствований"]
        RUST_SEND["Трейт Send"]
        RUST_SYNC["Трейт Sync"]
        RUST_ARC["Arc<Mutex<T>>"]
        RUST_CHANNELS["Передача сообщений"]
        RUST_SAFE["✅ Гонки данных невозможны"]
        RUST_FAST["⚡ Абстракции нулевой стоимости"]
        
        RUST_OWNERSHIP --> RUST_BORROWING
        RUST_BORROWING --> RUST_SEND
        RUST_SEND --> RUST_SYNC
        RUST_SYNC --> RUST_ARC
        RUST_ARC --> RUST_CHANNELS
        RUST_CHANNELS --> RUST_SAFE
        RUST_SAFE --> RUST_FAST
    end
    
    style CS_FORGET fill:#ffcdd2,color:#000
    style CS_DEADLOCK fill:#ffcdd2,color:#000
    style CS_RACE fill:#ffcdd2,color:#000
    style RUST_SAFE fill:#c8e6c9,color:#000
    style RUST_FAST fill:#c8e6c9,color:#000
```

***

<details>
<summary><strong>🏋️ Упражнение: потокобезопасный счётчик</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: реализуйте потокобезопасный счётчик, который увеличивают 10 потоков одновременно.
Каждый поток делает 1000 увеличений. Итоговое значение должно быть ровно 10 000.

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
                let mut count = counter.lock().unwrap();
                *count += 1;
            }
        }));
    }

    for h in handles { h.join().unwrap(); }
    assert_eq!(*counter.lock().unwrap(), 10_000);
    println!("Final count: {}", counter.lock().unwrap());
}
```

**Или через атомарные операции: быстрее, без блокировок:**
```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(AtomicU64::new(0));
    let handles: Vec<_> = (0..10).map(|_| {
        let counter = Arc::clone(&counter);
        thread::spawn(move || {
            for _ in 0..1000 {
                counter.fetch_add(1, Ordering::Relaxed);
            }
        })
    }).collect();

    for h in handles { h.join().unwrap(); }
    assert_eq!(counter.load(Ordering::SeqCst), 10_000);
}
```

**Главное**: `Arc<Mutex<T>>` это общий приём. Для простых счётчиков `AtomicU64` вообще
обходится без затрат на блокировку.

</details>
</details>

### Почему Rust не допускает гонок данных: Send и Sync

Rust применяет два маркерных трейта, чтобы обеспечить потокобезопасность **при компиляции**.
В C# аналога нет.

- `Send`: значение типа можно безопасно **передать** в другой поток, например переместить в замыкание для `thread::spawn`
- `Sync`: значение типа можно безопасно **разделить** между потоками через `&T`

Большинство типов автоматически `Send + Sync`. Заметные исключения:
- `Rc<T>` не является ни `Send`, ни `Sync`: компилятор не даст передать его в `thread::spawn`, берите `Arc<T>`
- `Cell<T>` и `RefCell<T>` не являются `Sync`: для потокобезопасной внутренней изменяемости берите `Mutex<T>` или `RwLock<T>`
- Сырые указатели `*const T` и `*mut T` не являются ни `Send`, ни `Sync`

В C# `List<T>` не потокобезопасен, но компилятор не мешает делиться им между потоками.
В Rust такая же ошибка даёт **ошибку компиляции**, а не гонку при работе.

### Потоки с областью видимости: заимствование со стека

`thread::scope()` позволяет запущенным потокам заимствовать локальные переменные, `Arc` не нужен:

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3, 4, 5];
    
    // Потоки с областью видимости могут заимствовать 'data': область ждёт все потоки
    thread::scope(|s| {
        s.spawn(|| println!("Thread 1: {data:?}"));
        s.spawn(|| println!("Thread 2: sum = {}", data.iter().sum::<i32>()));
    });
    // 'data' здесь ещё годна: потоки гарантированно завершились
}
```

Это похоже на `Parallel.ForEach` в C# тем, что вызывающий код ждёт завершения, но проверка
заимствований Rust **доказывает** отсутствие гонок данных при компиляции.

### Переход к async/await

Разработчик на C# обычно берёт `Task` и `async/await`, а не потоки напрямую. В Rust есть
обе модели:

| C# | Rust | Когда применять |
|----|------|-------------|
| `Thread` | `std::thread::spawn` | Работа, нагружающая процессор, поток операционной системы на задачу |
| `Task.Run` | `tokio::spawn` | Асинхронная задача в среде выполнения |
| `async/await` | `async/await` | Параллелизм с преобладанием ввода-вывода |
| `lock` | `Mutex<T>` | Синхронное взаимное исключение |
| `SemaphoreSlim` | `tokio::sync::Semaphore` | Асинхронное ограничение параллелизма |
| `Interlocked` | `std::sync::atomic` | Атомарные операции без блокировок |
| `CancellationToken` | `tokio_util::sync::CancellationToken` | Кооперативная отмена |

> Следующая глава, [подробный разбор async/await](ch13-1-asyncawait-deep-dive.md), описывает
> асинхронную модель Rust подробно, в том числе её отличия от модели на `Task` в C#.
