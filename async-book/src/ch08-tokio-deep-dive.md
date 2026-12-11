# 8. tokio подробно 🟡

> **Что вы изучите:**
> - Виды среды: многопоточная и однопоточная, когда какой вид применять
> - `tokio::spawn`, требование `'static` и `JoinHandle`
> - Семантику отмены задач: отмена при уничтожении
> - Примитивы синхронизации: `Mutex`, `RwLock`, `Semaphore` и четыре вида каналов

## Виды среды исполнения

Tokio даёт две конфигурации среды.

```rust
// Многопоточная: по умолчанию для #[tokio::main].
// Применяет пул потоков с перехватом работы. Задачи переходят между потоками.
#[tokio::main]
async fn main() {
    // N рабочих потоков; по умолчанию число ядер процессора.
    // Задачи должны быть Send + 'static.
}

// Однопоточная: всё работает в одном потоке.
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // Задачам не нужен Send.
    // Меньше накладных расходов. Подходит простым утилитам и WASM.
}

// Ручное создание среды:
let rt = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(4)
    .enable_all()
    .build()
    .unwrap();

rt.block_on(async {
    println!("Running on custom runtime");
});
```

```mermaid
graph TB
    subgraph "Многопоточная (по умолчанию)"
        MT_Q1["Поток 1<br/>Задачи A и D"]
        MT_Q2["Поток 2<br/>Задача B"]
        MT_Q3["Поток 3<br/>Задачи C и E"]
        STEAL["Перехват работы:<br/>свободные потоки забирают её у занятых"]
        MT_Q1 <--> STEAL
        MT_Q2 <--> STEAL
        MT_Q3 <--> STEAL
    end

    subgraph "Однопоточная"
        ST_Q["Один поток<br/>Задачи A → B → C → D"]
    end

    style MT_Q1 fill:#c8e6c9,color:#000
    style MT_Q2 fill:#c8e6c9,color:#000
    style MT_Q3 fill:#c8e6c9,color:#000
    style ST_Q fill:#bbdefb,color:#000
```

### tokio::spawn и требование 'static

`tokio::spawn` помещает фьючер в очередь задач среды. Фьючер может выполниться в *любом* рабочем потоке в *любой* момент. Поэтому он должен быть `Send + 'static`:

```rust
use tokio::task;

async fn example() {
    let data = String::from("hello");

    // ✅ Работает: передаём владение в задачу
    let handle = task::spawn(async move {
        println!("{data}");
        data.len()
    });

    let len = handle.await.unwrap();
    println!("Length: {len}");
}

async fn problem() {
    let data = String::from("hello");

    // ❌ Ошибка: data заимствована, а нужен 'static
    // task::spawn(async {
    //     println!("{data}"); // заимствует data, а нужен 'static
    // });

    // ❌ Ошибка: Rc не реализует Send
    // let rc = std::rc::Rc::new(42);
    // task::spawn(async move {
    //     println!("{rc}"); // Rc имеет !Send и не переходит между потоками
    // });
}
```

**Зачем `'static`?** Запущенная задача работает независимо и может пережить область, где её создали. Компилятор не может доказать, что ссылки останутся действительными. Поэтому он требует владения данными.

**Зачем `Send`?** Задачу могут продолжить в другом потоке, не в том, где её приостановили. Все данные, которые живут через точки `.await`, должны безопасно передаваться между потоками.

```rust
// Частый приём: клонируем общие данные в задачу
let shared = Arc::new(config);

for i in 0..10 {
    let shared = Arc::clone(&shared); // Клонируем Arc, а не данные
    tokio::spawn(async move {
        process_item(i, &shared).await;
    });
}
```

### JoinHandle и отмена задачи

```rust
use tokio::task::JoinHandle;
use tokio::time::{sleep, Duration};

async fn cancellation_example() {
    let handle: JoinHandle<String> = tokio::spawn(async {
        sleep(Duration::from_secs(10)).await;
        "completed".to_string()
    });

    // Отменить задачу через уничтожение дескриптора? Нет: задача продолжает работу.
    // drop(handle); // Задача продолжает работу в фоне

    // Для настоящей отмены вызовите abort():
    handle.abort();

    // Ожидание отменённой задачи возвращает JoinError
    match handle.await {
        Ok(val) => println!("Got: {val}"),
        Err(e) if e.is_cancelled() => println!("Task was cancelled"),
        Err(e) => println!("Task panicked: {e}"),
    }
}
```

> **Важно:** уничтожение `JoinHandle` в tokio **не** отменяет задачу. Задача становится *отделённой* и продолжает работу. Для отмены нужен явный вызов `.abort()`. Уничтожение самого `Future` ведёт себя иначе: вычисление действительно отменяют и уничтожают.

### Примитивы синхронизации tokio

Tokio даёт примитивы синхронизации, рассчитанные на асинхронный код. Главное правило: **не применяйте `std::sync::Mutex` через точки `.await`**.

```rust
use tokio::sync::{Mutex, RwLock, Semaphore, mpsc, oneshot, broadcast, watch};

// --- Mutex ---
// Асинхронный мьютекс: метод lock() асинхронный и не блокирует поток
let data = Arc::new(Mutex::new(vec![1, 2, 3]));
{
    let mut guard = data.lock().await; // Блокировка без блокирования потока
    guard.push(4);
} // Здесь guard уничтожают, блокировка снимается

// --- Каналы ---
// mpsc: много отправителей, один получатель
let (tx, mut rx) = mpsc::channel::<String>(100); // Ограниченный буфер

tokio::spawn(async move {
    tx.send("hello".into()).await.unwrap();
});

let msg = rx.recv().await.unwrap();

// oneshot: одно значение, один получатель
let (tx, rx) = oneshot::channel::<i32>();
tx.send(42).unwrap(); // await не нужен: отправка либо проходит, либо нет
let val = rx.await.unwrap();

// broadcast: много отправителей и много получателей; каждый получает все сообщения
let (tx, _) = broadcast::channel::<String>(100);
let mut rx1 = tx.subscribe();
let mut rx2 = tx.subscribe();

// watch: одно значение, много получателей; доступно только последнее значение
let (tx, rx) = watch::channel(0u64);
tx.send(42).unwrap();
println!("Latest: {}", *rx.borrow());
```

> **Примечание:** в примерах с каналами `.unwrap()` применён для краткости. В рабочем коде обрабатывайте ошибки отправки и приёма. Ошибка `.send()` означает, что получатель уничтожен. Ошибка `.recv()` означает, что канал закрыт.

```mermaid
graph LR
    subgraph "Виды каналов"
        direction TB
        MPSC["mpsc<br/>N→1<br/>Очередь с буфером"]
        ONESHOT["oneshot<br/>1→1<br/>Одно значение"]
        BROADCAST["broadcast<br/>N→N<br/>Все получатели получают всё"]
        WATCH["watch<br/>1→N<br/>Только последнее значение"]
    end

    P1["Отправитель 1"] --> MPSC
    P2["Отправитель 2"] --> MPSC
    MPSC --> C1["Получатель"]

    P3["Отправитель"] --> ONESHOT
    ONESHOT --> C2["Получатель"]

    P4["Отправитель"] --> BROADCAST
    BROADCAST --> C3["Получатель 1"]
    BROADCAST --> C4["Получатель 2"]

    P5["Отправитель"] --> WATCH
    WATCH --> C5["Получатель 1"]
    WATCH --> C6["Получатель 2"]
```

## Разбор: выбор каналов для сервиса уведомлений

Вы строите сервис уведомлений. Условия:

- Обработчики API порождают события
- Одна фоновая задача объединяет события в пакеты и отправляет их
- Наблюдатель конфигурации обновляет ограничения частоты во время работы
- Сигнал завершения должен дойти до всех компонентов

**Какой канал выбрать для каждой задачи?**

| Требование | Канал | Причина |
|-------------|---------|-----|
| Обработчики API → пакетировщик | `mpsc` с ограничением | N отправителей, 1 получатель. Ограничение даёт обратное давление: при отставании пакетировщика обработчики замедляются, а память не исчерпывается |
| Наблюдатель конфигурации → ограничитель частоты | `watch` | Важна только последняя конфигурация. Несколько читателей видят текущее значение |
| Сигнал завершения → все компоненты | `broadcast` | Каждый компонент должен получить уведомление независимо |
| Ответ на одну проверку работоспособности | `oneshot` | Схема «запрос — ответ»: одно значение, затем конец |

```mermaid
graph LR
    subgraph "Сервис уведомлений"
        direction TB
        API1["Обработчик API 1"] -->|mpsc| BATCH["Пакетировщик"]
        API2["Обработчик API 2"] -->|mpsc| BATCH
        CONFIG["Наблюдатель конфигурации"] -->|watch| RATE["Ограничитель частоты"]
        CTRL["Ctrl+C"] -->|broadcast| API1
        CTRL -->|broadcast| BATCH
        CTRL -->|broadcast| RATE
    end

    style API1 fill:#d4efdf,stroke:#27ae60,color:#000
    style API2 fill:#d4efdf,stroke:#27ae60,color:#000
    style BATCH fill:#e8f4f8,stroke:#2980b9,color:#000
    style CONFIG fill:#fef9e7,stroke:#f39c12,color:#000
    style RATE fill:#fef9e7,stroke:#f39c12,color:#000
    style CTRL fill:#fadbd8,stroke:#e74c3c,color:#000
```

<details>
<summary><strong>🏋️ Упражнение: пул задач</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите функцию `run_with_limit`. Она принимает список асинхронных замыканий и предел одновременности и выполняет не более N задач одновременно. Примените `tokio::sync::Semaphore`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::future::Future;
use std::sync::Arc;
use tokio::sync::Semaphore;

async fn run_with_limit<F, Fut, T>(tasks: Vec<F>, limit: usize) -> Vec<T>
where
    F: FnOnce() -> Fut + Send + 'static,
    Fut: Future<Output = T> + Send + 'static,
    T: Send + 'static,
{
    let semaphore = Arc::new(Semaphore::new(limit));
    let mut handles = Vec::new();

    for task in tasks {
        let permit = Arc::clone(&semaphore);
        let handle = tokio::spawn(async move {
            let _permit = permit.acquire().await.unwrap();
            // Разрешение удерживается во время работы задачи, затем освобождается
            task().await
        });
        handles.push(handle);
    }

    let mut results = Vec::new();
    for handle in handles {
        results.push(handle.await.unwrap());
    }
    results
}

// Применение:
// let tasks: Vec<_> = urls.into_iter().map(|url| {
//     move || async move { fetch(url).await }
// }).collect();
// let results = run_with_limit(tasks, 10).await; // Не более 10 одновременно
```

**Главное:** `Semaphore` — стандартный способ ограничить одновременность в tokio. Перед началом работы задача запрашивает разрешение. Когда разрешений нет, новые задачи ждут асинхронно, без блокировки потока, до освобождения места.

</details>
</details>

> **Главное — tokio подробно**
> - `multi_thread` — для серверов, это режим по умолчанию. `current_thread` — для утилит командной строки, тестов и типов `!Send`
> - `tokio::spawn` требует фьючеры `'static`. Для общих данных применяйте `Arc` или каналы
> - Уничтожение `JoinHandle` **не** отменяет задачу. Вызывайте `.abort()` явно
> - Выбирайте примитивы по задаче: `Mutex` для общих данных, `Semaphore` для ограничения одновременности, `mpsc`, `oneshot`, `broadcast` и `watch` для обмена сообщениями

> **См. также:** [глава 9 — когда tokio не подходит](ch09-when-tokio-isnt-the-right-fit.md) показывает замены `spawn`. [Глава 12 — типичные ошибки](ch12-common-pitfalls.md) разбирает ошибки с `MutexGuard` через `.await`.

***
