# 13. Промышленные приёмы 🔴

> **Что вы изучите:**
> - Корректное завершение через каналы `watch` и `select!`
> - Обратное давление: ограниченные каналы защищают память
> - Структурированную многозадачность: `JoinSet` и `TaskTracker`
> - Таймауты, повторы и растущие задержки
> - Обработку ошибок: `thiserror` и `anyhow`, приём двойного `?`
> - Tower: шаблон промежуточных слоёв в axum, tonic и hyper

## Корректное завершение

Рабочие серверы должны завершаться аккуратно: доделать текущие запросы, сбросить буферы, закрыть соединения:

```rust
use tokio::signal;
use tokio::sync::watch;

async fn main_server() {
    // Создаём канал сигнала завершения
    let (shutdown_tx, shutdown_rx) = watch::channel(false);

    // Запускаем сервер
    let server_handle = tokio::spawn(run_server(shutdown_rx.clone()));

    // Ждём Ctrl+C
    signal::ctrl_c().await.expect("Failed to listen for Ctrl+C");
    println!("Shutdown signal received, finishing in-flight requests...");

    // Уведомляем все задачи о завершении.
    // Примечание: .unwrap() применён для краткости. Рабочий код должен
    // обрабатывать случай, когда все получатели уничтожены.
    shutdown_tx.send(true).unwrap();

    // Ждём завершения сервера с ограничением времени
    match tokio::time::timeout(
        std::time::Duration::from_secs(30),
        server_handle,
    ).await {
        Ok(Ok(())) => println!("Server shut down gracefully"),
        Ok(Err(e)) => eprintln!("Server error: {e}"),
        Err(_) => eprintln!("Server shutdown timed out — forcing exit"),
    }
}

async fn run_server(mut shutdown: watch::Receiver<bool>) {
    loop {
        tokio::select! {
            // Принимаем новые соединения
            conn = accept_connection() => {
                let shutdown = shutdown.clone();
                tokio::spawn(handle_connection(conn, shutdown));
            }
            // Сигнал завершения
            _ = shutdown.changed() => {
                if *shutdown.borrow() {
                    println!("Stopping accepting new connections");
                    break;
                }
            }
        }
    }
    // Текущие соединения завершатся сами: у каждого свой клон shutdown_rx
}

async fn handle_connection(conn: Connection, mut shutdown: watch::Receiver<bool>) {
    loop {
        tokio::select! {
            request = conn.next_request() => {
                // Обрабатываем запрос полностью: не бросаем его на середине
                process_request(request).await;
            }
            _ = shutdown.changed() => {
                if *shutdown.borrow() {
                    // Завершаем текущий запрос и выходим
                    break;
                }
            }
        }
    }
}
```

```mermaid
sequenceDiagram
    participant OS as Сигнал ОС
    participant Main as Главная задача
    participant WCH as Канал watch
    participant W1 as Работник 1
    participant W2 as Работник 2

    OS->>Main: SIGINT (Ctrl+C)
    Main->>WCH: send(true)
    WCH-->>W1: changed()
    WCH-->>W2: changed()

    Note over W1: Завершает текущий запрос
    Note over W2: Завершает текущий запрос

    W1-->>Main: Задача завершена
    W2-->>Main: Задача завершена
    Main->>Main: Все работники завершены, выход
```

### Обратное давление с ограниченными каналами

Неограниченные каналы могут исчерпать память, если отправитель быстрее получателя. В рабочем коде применяйте ограниченные каналы:

```rust
use tokio::sync::mpsc;

async fn backpressure_example() {
    // Ограниченный канал: в буфере не более 100 элементов
    let (tx, mut rx) = mpsc::channel::<WorkItem>(100);

    // Отправитель замедляется сам, когда буфер полон
    let producer = tokio::spawn(async move {
        for i in 0..1_000_000 {
            // send() асинхронный и ждёт, когда буфер полон.
            // Так возникает обратное давление.
            tx.send(WorkItem { id: i }).await.unwrap();
        }
    });

    // Получатель обрабатывает элементы в своём темпе
    let consumer = tokio::spawn(async move {
        while let Some(item) = rx.recv().await {
            process(item).await; // Медленная обработка допустима: отправитель ждёт
        }
    });

    let _ = tokio::join!(producer, consumer);
}

// Для сравнения: неограниченный канал опасен.
// let (tx, rx) = mpsc::unbounded_channel(); // Обратного давления нет
// Отправитель может занять всю память.
```

### Структурированная многозадачность: JoinSet и TaskTracker

`JoinSet` объединяет связанные задачи и ждёт их завершения:

```rust
use tokio::task::JoinSet;
use tokio::time::{sleep, Duration};

async fn structured_concurrency() {
    let mut set = JoinSet::new();

    // Запускаем группу задач
    for url in get_urls() {
        set.spawn(async move {
            fetch_and_process(url).await
        });
    }

    // Собираем результаты: порядок не гарантирован
    let mut results = Vec::new();
    while let Some(result) = set.join_next().await {
        match result {
            Ok(Ok(data)) => results.push(data),
            Ok(Err(e)) => eprintln!("Task error: {e}"),
            Err(e) => eprintln!("Task panicked: {e}"),
        }
    }

    // Здесь все задачи завершены: фоновой работы не осталось
    println!("Processed {} items", results.len());
}

// TaskTracker из tokio-util 0.7.9+: ждём все запущенные задачи
use tokio_util::task::TaskTracker;

async fn with_tracker() {
    let tracker = TaskTracker::new();

    for i in 0..10 {
        tracker.spawn(async move {
            sleep(Duration::from_millis(100 * i)).await;
            println!("Task {i} done");
        });
    }

    tracker.close(); // Новые задачи больше не добавляют
    tracker.wait().await; // Ждём все учтённые задачи
    println!("All tasks finished");
}
```

### Таймауты и повторы

```rust
use tokio::time::{timeout, sleep, Duration};

// Простой таймаут
async fn with_timeout() -> Result<Response, Error> {
    match timeout(Duration::from_secs(5), fetch_data()).await {
        Ok(Ok(response)) => Ok(response),
        Ok(Err(e)) => Err(Error::Fetch(e)),
        Err(_) => Err(Error::Timeout),
    }
}

// Повтор с растущей задержкой
async fn retry_with_backoff<F, Fut, T, E>(
    max_attempts: u32,
    base_delay_ms: u64,
    operation: F,
) -> Result<T, E>
where
    F: Fn() -> Fut,
    Fut: std::future::Future<Output = Result<T, E>>,
    E: std::fmt::Display,
{
    let mut delay = Duration::from_millis(base_delay_ms);

    for attempt in 1..=max_attempts {
        match operation().await {
            Ok(result) => return Ok(result),
            Err(e) => {
                if attempt == max_attempts {
                    eprintln!("Final attempt {attempt} failed: {e}");
                    return Err(e);
                }
                eprintln!("Attempt {attempt} failed: {e}, retrying in {delay:?}");
                sleep(delay).await;
                delay *= 2; // Задержка растёт в два раза
            }
        }
    }
    unreachable!()
}

// Применение:
// let result = retry_with_backoff(3, 100, || async {
//     reqwest::get("https://api.example.com/data").await
// }).await?;
```

> **Совет для рабочего кода: добавьте разброс.** Функция выше применяет чистую экспоненциальную задержку. В рабочей системе много клиентов откажут одновременно и повторят попытки в одни и те же моменты. Возникает лавина повторов. Добавьте случайный *разброс*: `sleep(delay + rand_jitter)`, где `rand_jitter` лежит в `0..delay/4`. Тогда повторы распределятся во времени.

### Обработка ошибок в асинхронном коде

Асинхронность усложняет передачу ошибок. Запущенные задачи создают границы ошибок. Ошибка таймаута содержит внутреннюю ошибку. Оператор `?` работает иначе, когда фьючеры пересекают границы задач.

**`thiserror` и `anyhow`.** Как выбрать:

```rust
// thiserror: типизированные ошибки для библиотек и открытых API.
// Каждый вариант явный, вызывающий код может сопоставить конкретную ошибку.
use thiserror::Error;

#[derive(Error, Debug)]
enum DiagError {
    #[error("IPMI command failed: {0}")]
    Ipmi(#[from] IpmiError),

    #[error("Sensor {sensor} out of range: {value}°C (max {max}°C)")]
    OverTemp { sensor: String, value: f64, max: f64 },

    #[error("Operation timed out after {0:?}")]
    Timeout(std::time::Duration),

    #[error("Task panicked: {0}")]
    TaskPanic(#[from] tokio::task::JoinError),
}

// anyhow: быстрая обработка ошибок в приложениях и прототипах.
// Оборачивает любую ошибку: типы для каждого случая не нужны.
use anyhow::{Context, Result};

async fn run_diagnostics() -> Result<()> {
    let config = load_config()
        .await
        .context("Failed to load diagnostic config")?;  // Добавляем контекст

    let result = run_gpu_test(&config)
        .await
        .context("GPU diagnostic failed")?;              // Добавляем следующий контекст

    Ok(())
}
// anyhow напечатает: "GPU diagnostic failed: IPMI command failed: timeout"
```

| Крейт | Когда применять | Тип ошибки | Сопоставление |
|-------|----------|-----------|----------|
| `thiserror` | Код библиотеки, открытые API | `enum MyError { ... }` | `match err { MyError::Timeout => ... }` |
| `anyhow` | Приложения, утилиты, сценарии | `anyhow::Error` без конкретного типа | `err.downcast_ref::<MyError>()` |
| Оба вместе | Библиотека даёт `thiserror`, приложение оборачивает через `anyhow` | Лучшее из двух | Ошибки библиотеки типизированы, приложению это не важно |

**Приём двойного `?`** с `tokio::spawn`:

```rust
use thiserror::Error;
use tokio::task::JoinError;

#[derive(Error, Debug)]
enum AppError {
    #[error("HTTP error: {0}")]
    Http(#[from] reqwest::Error),

    #[error("Task panicked: {0}")]
    TaskPanic(#[from] JoinError),
}

async fn spawn_with_errors() -> Result<String, AppError> {
    let handle = tokio::spawn(async {
        let resp = reqwest::get("https://example.com").await?;
        Ok::<_, reqwest::Error>(resp.text().await?)
    });

    // Двойной ?: первый снимает JoinError (паника задачи),
    // второй — внутренний Result
    let result = handle.await??;
    Ok(result)
}
```

**Граница ошибок.** `tokio::spawn` стирает контекст:

```rust
// ❌ Контекст ошибки теряется на границе spawn:
async fn bad_error_handling() -> Result<()> {
    let handle = tokio::spawn(async {
        some_fallible_work().await  // Возвращает Result<T, SomeError>
    });

    // handle.await возвращает Result<Result<T, SomeError>, JoinError>.
    // У внутренней ошибки нет данных о том, какая задача отказала.
    let result = handle.await??;
    Ok(())
}

// ✅ Добавляем контекст на границе spawn:
async fn good_error_handling() -> Result<()> {
    let handle = tokio::spawn(async {
        some_fallible_work()
            .await
            .context("worker task failed")  // Контекст до пересечения границы
    });

    let result = handle.await
        .context("worker task panicked")??;  // Контекст и для JoinError
    Ok(())
}
```

**Ошибки таймаута.** Обёртка или замена:

```rust
use tokio::time::{timeout, Duration};

async fn with_timeout_context() -> Result<String, DiagError> {
    let dur = Duration::from_secs(30);
    match timeout(dur, fetch_sensor_data()).await {
        Ok(Ok(data)) => Ok(data),
        Ok(Err(e)) => Err(e),                      // Внутренняя ошибка сохранена
        Err(_) => Err(DiagError::Timeout(dur)),     // Таймаут превращаем в типизированную ошибку
    }
}
```

### Tower: шаблон промежуточных слоёв

Крейт [Tower](https://docs.rs/tower) задаёт трейт `Service`, из которого складываются слои. На нём держатся промежуточные слои в `axum`, `tonic` и `hyper`:

```rust
// Основной трейт Tower, упрощённо:
pub trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>>;
    fn call(&mut self, req: Request) -> Self::Future;
}
```

Промежуточный слой оборачивает `Service` и добавляет сквозное поведение: журналирование, таймауты, ограничение частоты. Внутреннюю логику менять не нужно:

```rust
use tower::{ServiceBuilder, timeout::TimeoutLayer, limit::RateLimitLayer};
use std::time::Duration;

let service = ServiceBuilder::new()
    .layer(TimeoutLayer::new(Duration::from_secs(10)))       // Внешний слой: таймаут
    .layer(RateLimitLayer::new(100, Duration::from_secs(1))) // Затем ограничение частоты
    .service(my_handler);                                     // Внутренний слой: ваш код
```

**Зачем это нужно:** если вы применяли промежуточные слои ASP.NET или Express.js, Tower — их аналог в Rust. Так рабочие сервисы добавляют сквозные функции без копирования кода.

### Упражнение: корректное завершение с пулом работников

<details>
<summary>🏋️ Упражнение (нажмите, чтобы раскрыть)</summary>

**Задача:** постройте обработчик задач. Нужны очередь на канале, N задач-работников и корректное завершение по Ctrl+C. Работники должны доделать текущую работу перед выходом.

<details>
<summary>🔑 Решение</summary>

```rust
use tokio::sync::{mpsc, watch};
use tokio::time::{sleep, Duration};

struct WorkItem { id: u64, payload: String }

#[tokio::main]
async fn main() {
    let (work_tx, work_rx) = mpsc::channel::<WorkItem>(100);
    let (shutdown_tx, shutdown_rx) = watch::channel(false);
    let work_rx = std::sync::Arc::new(tokio::sync::Mutex::new(work_rx));

    let mut handles = Vec::new();
    for id in 0..4 {
        let rx = work_rx.clone();
        let mut shutdown = shutdown_rx.clone();
        handles.push(tokio::spawn(async move {
            loop {
                let item = {
                    let mut rx = rx.lock().await;
                    tokio::select! {
                        item = rx.recv() => item,
                        _ = shutdown.changed() => {
                            if *shutdown.borrow() { None } else { continue }
                        }
                    }
                };
                match item {
                    Some(work) => {
                        println!("Worker {id}: processing {}", work.id);
                        sleep(Duration::from_millis(200)).await;
                    }
                    None => break,
                }
            }
        }));
    }

    // Отправляем работу
    for i in 0..20 {
        let _ = work_tx.send(WorkItem { id: i, payload: format!("task-{i}") }).await;
        sleep(Duration::from_millis(50)).await;
    }

    // По Ctrl+C: подаём сигнал завершения и ждём работников.
    // Примечание: .unwrap() применён для краткости. В рабочем коде
    // обрабатывайте ошибки.
    tokio::signal::ctrl_c().await.unwrap();
    shutdown_tx.send(true).unwrap();
    for h in handles { let _ = h.await; }
    println!("Shut down cleanly.");
}
```

</details>
</details>

> **Главное — промышленные приёмы**
> - Для согласованного завершения применяйте канал `watch` и `select!`
> - Ограниченные каналы `mpsc::channel(N)` дают **обратное давление**: отправитель ждёт, когда буфер полон
> - `JoinSet` и `TaskTracker` дают **структурированную многозадачность**: отслеживание, отмена и ожидание групп задач
> - Всегда ограничивайте время сетевых операций: `tokio::time::timeout(dur, fut)`
> - Трейт `Service` из Tower — стандартный шаблон промежуточных слоёв в рабочих сервисах на Rust

> **См. также:** [глава 8 — tokio подробно](ch08-tokio-deep-dive.md) разбирает каналы и примитивы синхронизации. [Глава 12 — типичные ошибки](ch12-common-pitfalls.md) объясняет риски отмены при завершении.

***
