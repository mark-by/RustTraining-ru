## Упражнения

### Упражнение 1: асинхронный эхо-сервер

Постройте TCP-сервер, который отвечает эхом и обслуживает несколько клиентов одновременно.

**Требования**:
- Слушать `127.0.0.1:8080`
- Принимать соединения и возвращать каждую строку обратно
- Корректно обрабатывать отключение клиента
- Печатать запись в журнал при подключении и отключении

<details>
<summary>🔑 Решение</summary>

```rust
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("Echo server listening on :8080");

    loop {
        let (socket, addr) = listener.accept().await?;
        println!("[{addr}] Connected");

        tokio::spawn(async move {
            let (reader, mut writer) = socket.into_split();
            let mut reader = BufReader::new(reader);
            let mut line = String::new();

            loop {
                line.clear();
                match reader.read_line(&mut line).await {
                    Ok(0) => {
                        println!("[{addr}] Disconnected");
                        break;
                    }
                    Ok(_) => {
                        print!("[{addr}] Echo: {line}");
                        if writer.write_all(line.as_bytes()).await.is_err() {
                            println!("[{addr}] Write error, disconnecting");
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("[{addr}] Read error: {e}");
                        break;
                    }
                }
            }
        });
    }
}
```

</details>

---

### Упражнение 2: одновременная загрузка URL с ограничением частоты

Загрузите список URL одновременно, не более 5 запросов в каждый момент.

<details>
<summary>🔑 Решение</summary>

```rust
use futures::stream::{self, StreamExt};
use tokio::time::{sleep, Duration};

async fn fetch_urls(urls: Vec<String>) -> Vec<Result<String, String>> {
    // buffer_unordered(5) опрашивает не более 5 фьючеров одновременно.
    // Отдельный Semaphore не нужен.
    let results: Vec<_> = stream::iter(urls)
        .map(|url| {
            async move {
                println!("Fetching: {url}");

                match reqwest::get(&url).await {
                    Ok(resp) => match resp.text().await {
                        Ok(body) => Ok(body),
                        Err(e) => Err(format!("{url}: {e}")),
                    },
                    Err(e) => Err(format!("{url}: {e}")),
                }
            }
        })
        .buffer_unordered(5) // Один этот вызов ограничивает одновременность до 5
        .collect()
        .await;

    results
}

// Примечание: Semaphore нужен для ограничения одновременности независимо
// запущенных задач (tokio::spawn). buffer_unordered нужен при обработке
// потока. Не совмещайте оба для одного ограничения.
```

</details>

---

### Упражнение 3: корректное завершение с пулом работников

Постройте обработчик задач. Нужны три части.

- Очередь задач на канале
- N задач-работников читают очередь
- Корректное завершение по Ctrl+C: приём останавливается, текущая работа завершается

<details>
<summary>🔑 Решение</summary>

```rust
use tokio::sync::{mpsc, watch};
use tokio::time::{sleep, Duration};

struct WorkItem {
    id: u64,
    payload: String,
}

#[tokio::main]
async fn main() {
    let (work_tx, work_rx) = mpsc::channel::<WorkItem>(100);
    let (shutdown_tx, shutdown_rx) = watch::channel(false);

    // Запускаем 4 работника
    let mut worker_handles = Vec::new();
    let work_rx = std::sync::Arc::new(tokio::sync::Mutex::new(work_rx));

    for id in 0..4 {
        let rx = work_rx.clone();
        let mut shutdown = shutdown_rx.clone();
        let handle = tokio::spawn(async move {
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
                        println!("Worker {id}: processing item {}", work.id);
                        sleep(Duration::from_millis(200)).await; // Имитируем работу
                        println!("Worker {id}: done with item {}", work.id);
                    }
                    None => {
                        println!("Worker {id}: channel closed, exiting");
                        break;
                    }
                }
            }
        });
        worker_handles.push(handle);
    }

    // Отправитель: подаём работу
    let producer = tokio::spawn(async move {
        for i in 0..20 {
            let _ = work_tx.send(WorkItem {
                id: i,
                payload: format!("task-{i}"),
            }).await;
            sleep(Duration::from_millis(50)).await;
        }
    });

    // Ждём Ctrl+C
    tokio::signal::ctrl_c().await.unwrap();
    println!("\nShutdown signal received!");
    shutdown_tx.send(true).unwrap();
    producer.abort(); // Отменяем задачу отправителя

    // Ждём завершения работников
    for handle in worker_handles {
        let _ = handle.await;
    }
    println!("All workers shut down. Goodbye!");
}
```

</details>

---

### Упражнение 4: собственный асинхронный мьютекс

Реализуйте мьютекс для асинхронного кода через каналы, без `tokio::sync::Mutex`.

*Подсказка*: примените `tokio::sync::Semaphore` с одним разрешением: доступ станет последовательным.

<details>
<summary>🔑 Решение</summary>

```rust
use std::cell::UnsafeCell;
use std::sync::Arc;
use tokio::sync::{OwnedSemaphorePermit, Semaphore};

pub struct SimpleAsyncMutex<T> {
    data: Arc<UnsafeCell<T>>,
    semaphore: Arc<Semaphore>,
}

// БЕЗОПАСНОСТЬ: доступ к T последовательный: семафор выдаёт
// не более одного разрешения.
unsafe impl<T: Send> Send for SimpleAsyncMutex<T> {}
unsafe impl<T: Send> Sync for SimpleAsyncMutex<T> {}

pub struct SimpleGuard<T> {
    data: Arc<UnsafeCell<T>>,
    _permit: OwnedSemaphorePermit, // Уничтожается вместе с guard и снимает блокировку
}

impl<T> SimpleAsyncMutex<T> {
    pub fn new(value: T) -> Self {
        SimpleAsyncMutex {
            data: Arc::new(UnsafeCell::new(value)),
            semaphore: Arc::new(Semaphore::new(1)),
        }
    }

    pub async fn lock(&self) -> SimpleGuard<T> {
        let permit = self.semaphore.clone().acquire_owned().await.unwrap();
        SimpleGuard {
            data: self.data.clone(),
            _permit: permit,
        }
    }
}

impl<T> std::ops::Deref for SimpleGuard<T> {
    type Target = T;
    fn deref(&self) -> &T {
        // БЕЗОПАСНОСТЬ: у нас единственное разрешение семафора,
        // других SimpleGuard нет. Доступ исключительный.
        unsafe { &*self.data.get() }
    }
}

impl<T> std::ops::DerefMut for SimpleGuard<T> {
    fn deref_mut(&mut self) -> &mut T {
        // БЕЗОПАСНОСТЬ: то же рассуждение: одно разрешение
        // даёт исключительный доступ.
        unsafe { &mut *self.data.get() }
    }
}

// При уничтожении SimpleGuard уничтожается _permit
// и разрешение освобождается. Следующий lock() продолжает работу.

// Применение:
// let mutex = SimpleAsyncMutex::new(vec![1, 2, 3]);
// {
//     let mut guard = mutex.lock().await;
//     guard.push(4);
// } // здесь разрешение освобождается
```

**Главное**: асинхронные мьютексы обычно строят на семафорах. Семафор даёт асинхронное ожидание: при занятой блокировке `acquire()` приостанавливает задачу до освобождения разрешения. Именно так устроен `tokio::sync::Mutex`.

> **Почему `UnsafeCell`, а не `std::sync::Mutex`?** В прошлой версии упражнения
> применяли `Arc<Mutex<T>>`, а `Deref` и `DerefMut` вызывали `.lock().unwrap()`.
> Такой код не компилируется: возвращённая ссылка `&T` заимствует временный
> `MutexGuard`, который сразу уничтожают. `UnsafeCell` убирает промежуточный guard.
> Последовательный доступ через семафор делает `unsafe` корректным.

</details>

---

### Упражнение 5: конвейер на потоках

Постройте конвейер обработки данных на потоках.

1. Сгенерируйте числа от 1 до 100.
2. Отберите чётные.
3. Возведите каждое в квадрат.
4. Обрабатывайте по 10 одновременно; задержку имитируйте через `sleep`.
5. Соберите результаты.

<details>
<summary>🔑 Решение</summary>

```rust
use futures::stream::{self, StreamExt};
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let results: Vec<u64> = stream::iter(1u64..=100)
        // Шаг 2: отбираем чётные
        .filter(|x| futures::future::ready(x % 2 == 0))
        // Шаг 3: возводим в квадрат
        .map(|x| x * x)
        // Шаг 4: обрабатываем одновременно, имитируем асинхронную работу
        .map(|x| async move {
            sleep(Duration::from_millis(50)).await;
            println!("Processed: {x}");
            x
        })
        .buffer_unordered(10) // 10 одновременно
        // Шаг 5: собираем
        .collect()
        .await;

    println!("Got {} results", results.len());
    println!("Sum: {}", results.iter().sum::<u64>());
}
```

</details>

---

### Упражнение 6: select с таймаутом

Без `tokio::select!` и `tokio::time::timeout` реализуйте функцию, которая сравнивает фьючер с крайним сроком и возвращает `Either::Left(result)` или `Either::Right(())` при таймауте.

*Подсказка*: опирайтесь на комбинатор `Select` и `TimerFuture` из главы 6.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::Duration;

pub enum Either<A, B> {
    Left(A),
    Right(B),
}

pub struct Timeout<F> {
    future: F,
    timer: TimerFuture, // Из главы 6
}

impl<F: Future + Unpin> Timeout<F> {
    pub fn new(future: F, duration: Duration) -> Self {
        Timeout {
            future,
            timer: TimerFuture::new(duration),
        }
    }
}

impl<F: Future + Unpin> Future for Timeout<F> {
    type Output = Either<F::Output, ()>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Проверяем, не завершён ли основной фьючер
        if let Poll::Ready(val) = Pin::new(&mut self.future).poll(cx) {
            return Poll::Ready(Either::Left(val));
        }

        // Проверяем, не истёк ли таймер
        if let Poll::Ready(()) = Pin::new(&mut self.timer).poll(cx) {
            return Poll::Ready(Either::Right(()));
        }

        Poll::Pending
    }
}

// Применение:
// match Timeout::new(fetch_data(), Duration::from_secs(5)).await {
//     Either::Left(data) => println!("Got data: {data}"),
//     Either::Right(()) => println!("Timed out!"),
// }
```

**Главное**: `select` и `timeout` — это опрос двух фьючеров и проверка, какой завершился первым. Вся асинхронная экосистема построена на простом наборе: `poll`, `Pending`/`Ready`, `Waker`.

</details>

***
