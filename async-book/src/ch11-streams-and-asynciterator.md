# 11. Потоки данных и AsyncIterator 🟡

> **Что вы изучите:**
> - Трейт `Stream`: асинхронная итерация по нескольким значениям
> - Создание потоков: `stream::iter`, `async_stream`, `unfold`
> - Комбинаторы потоков: `map`, `filter`, `buffer_unordered`, `fold`
> - Трейты асинхронного ввода-вывода: `AsyncRead`, `AsyncWrite`, `AsyncBufRead`

## Обзор трейта Stream

`Stream` относится к `Iterator` так же, как `Future` к одному значению. Поток выдаёт несколько значений асинхронно:

```rust
// std::iter::Iterator: синхронно, много значений
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

// futures::Stream: асинхронно, много значений
trait Stream {
    type Item;
    fn poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>>;
}
```

```mermaid
graph LR
    subgraph "Синхронно"
        VAL["Значение<br/>(T)"]
        ITER["Итератор<br/>(много T)"]
    end

    subgraph "Асинхронно"
        FUT["Фьючер<br/>(асинхронный T)"]
        STREAM["Поток<br/>(много T асинхронно)"]
    end

    VAL -->|"сделать асинхронным"| FUT
    ITER -->|"сделать асинхронным"| STREAM
    VAL -->|"сделать множественным"| ITER
    FUT -->|"сделать множественным"| STREAM

    style VAL fill:#e3f2fd,color:#000
    style ITER fill:#e3f2fd,color:#000
    style FUT fill:#c8e6c9,color:#000
    style STREAM fill:#c8e6c9,color:#000
```

### Создание потоков

```rust
use futures::stream::{self, StreamExt};
use tokio::time::{interval, Duration};
use tokio_stream::wrappers::IntervalStream;

// 1. Из итератора
let s = stream::iter(vec![1, 2, 3]);

// 2. Из асинхронного генератора, крейт async_stream.
// Cargo.toml: async-stream = "0.3"
use async_stream::stream;

fn countdown(from: u32) -> impl futures::Stream<Item = u32> {
    stream! {
        for i in (0..=from).rev() {
            tokio::time::sleep(Duration::from_millis(500)).await;
            yield i;
        }
    }
}

// 3. Из интервала tokio
let tick_stream = IntervalStream::new(interval(Duration::from_secs(1)));

// 4. Из получателя канала, tokio_stream::wrappers
let (tx, rx) = tokio::sync::mpsc::channel::<String>(100);
let rx_stream = tokio_stream::wrappers::ReceiverStream::new(rx);

// 5. Через unfold: генерация из асинхронного состояния
let s = stream::unfold(0u32, |state| async move {
    if state >= 5 {
        None // Поток завершился
    } else {
        let next = state + 1;
        Some((state, next)) // Выдаём state, новое состояние — next
    }
});
```

### Чтение потоков

```rust
use futures::stream::{self, StreamExt};

async fn stream_examples() {
    let s = stream::iter(vec![1, 2, 3, 4, 5]);

    // for_each: обрабатываем каждый элемент
    s.for_each(|x| async move {
        println!("{x}");
    }).await;

    // map и collect
    let doubled: Vec<i32> = stream::iter(vec![1, 2, 3])
        .map(|x| x * 2)
        .collect()
        .await;

    // filter
    let evens: Vec<i32> = stream::iter(1..=10)
        .filter(|x| futures::future::ready(x % 2 == 0))
        .collect()
        .await;

    // buffer_unordered: обрабатываем N элементов одновременно
    let results: Vec<_> = stream::iter(vec!["url1", "url2", "url3"])
        .map(|url| async move {
            // Имитируем запрос HTTP
            tokio::time::sleep(Duration::from_millis(100)).await;
            format!("response from {url}")
        })
        .buffer_unordered(10) // Не более 10 одновременных запросов
        .collect()
        .await;

    // take, skip, zip, chain: как у Iterator
    let first_three: Vec<i32> = stream::iter(1..=100)
        .take(3)
        .collect()
        .await;
}
```

### Сравнение с IAsyncEnumerable из C#

| Свойство | `Stream` в Rust | `IAsyncEnumerable<T>` в C# |
|---------|--------------|--------------------------|
| **Синтаксис** | `stream! { yield x; }` | `await foreach` / `yield return` |
| **Отмена** | Уничтожение потока | `CancellationToken` |
| **Обратное давление** | Потребитель управляет частотой опроса | Потребитель управляет `MoveNextAsync` |
| **Наличие в языке** | Нет, нужен крейт `futures` | Да, с C# 8.0 |
| **Комбинаторы** | `.map()`, `.filter()`, `.buffer_unordered()` | LINQ и `System.Linq.Async` |
| **Обработка ошибок** | `Stream<Item = Result<T, E>>` | Исключение в асинхронном итераторе |

```rust
// Rust: поток строк базы данных.
// Примечание: при операторе ? внутри тела нужен try_stream!, а не stream!.
// stream! не передаёт ошибки. try_stream! выдаёт Err(e) и завершает поток.
fn get_users(db: &Database) -> impl Stream<Item = Result<User, DbError>> + '_ {
    try_stream! {
        let mut cursor = db.query("SELECT * FROM users").await?;
        while let Some(row) = cursor.next().await {
            yield User::from_row(row?);
        }
    }
}

// Чтение:
let mut users = pin!(get_users(&db));
while let Some(result) = users.next().await {
    match result {
        Ok(user) => println!("{}", user.name),
        Err(e) => eprintln!("Error: {e}"),
    }
}
```

```csharp
// Аналог на C#:
async IAsyncEnumerable<User> GetUsers() {
    await using var reader = await db.QueryAsync("SELECT * FROM users");
    while (await reader.ReadAsync()) {
        yield return User.FromRow(reader);
    }
}

// Чтение:
await foreach (var user in GetUsers()) {
    Console.WriteLine(user.Name);
}
```

<details>
<summary><strong>🏋️ Упражнение: асинхронный сбор статистики</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** дан поток показаний датчика `Stream<Item = f64>`. Напишите асинхронную функцию, которая читает поток и возвращает `(count, min, max, average)`. Применяйте комбинаторы `StreamExt`, не собирайте данные в `Vec`.

*Подсказка:* для накопления состояния применяйте `.fold()`.

<details>
<summary>🔑 Решение</summary>

```rust
use futures::stream::{self, StreamExt};

#[derive(Debug)]
struct Stats {
    count: usize,
    min: f64,
    max: f64,
    sum: f64,
}

impl Stats {
    fn average(&self) -> f64 {
        if self.count == 0 { 0.0 } else { self.sum / self.count as f64 }
    }
}

async fn compute_stats<S: futures::Stream<Item = f64>>(stream: S) -> Stats {
    stream
        .fold(
            Stats { count: 0, min: f64::INFINITY, max: f64::NEG_INFINITY, sum: 0.0 },
            |mut acc, value| async move {
                acc.count += 1;
                acc.min = acc.min.min(value);
                acc.max = acc.max.max(value);
                acc.sum += value;
                acc
            },
        )
        .await
}

#[tokio::test]
async fn test_stats() {
    let readings = stream::iter(vec![23.5, 24.1, 22.8, 25.0, 23.9]);
    let stats = compute_stats(readings).await;

    assert_eq!(stats.count, 5);
    assert!((stats.min - 22.8).abs() < f64::EPSILON);
    assert!((stats.max - 25.0).abs() < f64::EPSILON);
    assert!((stats.average() - 23.86).abs() < 0.01);
}
```

**Главное:** комбинаторы потоков, например `.fold()`, обрабатывают элементы по одному и не собирают данные в память. Это важно для больших и бесконечных потоков.

</details>
</details>

### Трейты асинхронного ввода-вывода: AsyncRead, AsyncWrite, AsyncBufRead

Трейты `std::io::Read` и `Write` — основа синхронного ввода-вывода. Их асинхронные аналоги — основа асинхронного. Эти трейты дают `tokio::io` или `futures::io` для кода без привязки к среде:

```rust
// tokio::io: асинхронные версии трейтов std::io

/// Читает байты из источника асинхронно
pub trait AsyncRead {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,  // Безопасная обёртка tokio над неинициализированной памятью
    ) -> Poll<io::Result<()>>;
}

/// Записывает байты в приёмник асинхронно
pub trait AsyncWrite {
    fn poll_write(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<io::Result<usize>>;

    fn poll_flush(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>>;
    fn poll_shutdown(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<()>>;
}

/// Буферизованное чтение с поддержкой строк
pub trait AsyncBufRead: AsyncRead {
    fn poll_fill_buf(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<io::Result<&[u8]>>;
    fn consume(self: Pin<&mut Self>, amt: usize);
}
```

**На практике** эти методы `poll_*` вызывают редко. Обычно применяют расширяющие трейты `AsyncReadExt` и `AsyncWriteExt`. Они дают удобные методы с `.await`:

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt, AsyncBufReadExt};
use tokio::net::TcpStream;
use tokio::io::BufReader;

async fn io_examples() -> tokio::io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:8080").await?;

    // AsyncWriteExt: write_all, write_u32, write_buf и другие
    stream.write_all(b"GET / HTTP/1.0\r\n\r\n").await?;

    // AsyncReadExt: read, read_exact, read_to_end, read_to_string
    let mut response = Vec::new();
    stream.read_to_end(&mut response).await?;

    // AsyncBufReadExt: read_line, lines(), split()
    let file = tokio::fs::File::open("config.txt").await?;
    let reader = BufReader::new(file);
    let mut lines = reader.lines();
    while let Some(line) = lines.next_line().await? {
        println!("{line}");
    }

    Ok(())
}
```

**Свой асинхронный ввод-вывод** строят поверх обычного TCP:

```rust
use tokio::io::{AsyncRead, AsyncWrite, ReadBuf};
use std::pin::Pin;
use std::task::{Context, Poll};

/// Протокол с префиксом длины: [длина u32][данные]
struct FramedStream<T> {
    inner: T,
}

impl<T: AsyncRead + AsyncReadExt + Unpin> FramedStream<T> {
    /// Читает один полный кадр
    async fn read_frame(&mut self) -> tokio::io::Result<Vec<u8>>
    {
        // Читаем префикс длины: 4 байта
        let len = self.inner.read_u32().await? as usize;

        // Читаем ровно столько байт
        let mut payload = vec![0u8; len];
        self.inner.read_exact(&mut payload).await?;
        Ok(payload)
    }
}

impl<T: AsyncWrite + AsyncWriteExt + Unpin> FramedStream<T> {
    /// Записывает один полный кадр
    async fn write_frame(&mut self, data: &[u8]) -> tokio::io::Result<()>
    {
        self.inner.write_u32(data.len() as u32).await?;
        self.inner.write_all(data).await?;
        self.inner.flush().await?;
        Ok(())
    }
}
```

| Синхронный трейт | Асинхронный трейт (tokio) | Асинхронный трейт (futures) | Расширяющий трейт |
|-----------|--------------------|-----------------------|----------------|
| `std::io::Read` | `tokio::io::AsyncRead` | `futures::io::AsyncRead` | `AsyncReadExt` |
| `std::io::Write` | `tokio::io::AsyncWrite` | `futures::io::AsyncWrite` | `AsyncWriteExt` |
| `std::io::BufRead` | `tokio::io::AsyncBufRead` | `futures::io::AsyncBufRead` | `AsyncBufReadExt` |
| `std::io::Seek` | `tokio::io::AsyncSeek` | `futures::io::AsyncSeek` | `AsyncSeekExt` |

> **Трейты tokio и futures.** Они похожи, но не совпадают. `AsyncRead` в tokio применяет `ReadBuf` и безопасно работает с неинициализированной памятью. `futures::AsyncRead` применяет `&mut [u8]`. Для перехода между ними применяйте `tokio_util::compat`.

> **Копирование:** `tokio::io::copy(&mut reader, &mut writer)` — асинхронный аналог `std::io::copy`. Он полезен прокси-серверам и при передаче файлов. `tokio::io::copy_bidirectional` копирует данные в обе стороны одновременно.

<details>
<summary><strong>🏋️ Упражнение: асинхронный счётчик строк</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите асинхронную функцию, которая принимает любой источник `AsyncBufRead` и возвращает число непустых строк. Функция должна работать с файлами, потоками TCP и любым буферизованным читателем.

*Подсказка:* примените `AsyncBufReadExt::lines()` и считайте строки, где `!line.is_empty()`.

<details>
<summary>🔑 Решение</summary>

```rust
use tokio::io::AsyncBufReadExt;

async fn count_non_empty_lines<R: tokio::io::AsyncBufRead + Unpin>(
    reader: R,
) -> tokio::io::Result<usize> {
    let mut lines = reader.lines();
    let mut count = 0;
    while let Some(line) = lines.next_line().await? {
        if !line.is_empty() {
            count += 1;
        }
    }
    Ok(count)
}

// Работает с любым AsyncBufRead:
// let file = tokio::io::BufReader::new(tokio::fs::File::open("data.txt").await?);
// let count = count_non_empty_lines(file).await?;
//
// let tcp = tokio::io::BufReader::new(TcpStream::connect("...").await?);
// let count = count_non_empty_lines(tcp).await?;
```

**Главное:** если код написан против `AsyncBufRead`, а не против конкретного типа, он работает с файлами, сокетами, каналами и буферами в памяти: `tokio::io::BufReader::new(std::io::Cursor::new(data))`.

</details>
</details>

> **Главное — потоки данных и AsyncIterator**
> - `Stream` — асинхронный аналог `Iterator`. Он выдаёт `Poll::Ready(Some(item))` или `Poll::Ready(None)`
> - `.buffer_unordered(N)` обрабатывает N элементов одновременно. Это основной инструмент одновременной работы с потоками
> - `async_stream::stream!` — простой способ создать свой поток; внутри применяют `yield`
> - `AsyncRead` и `AsyncBufRead` дают обобщённый код ввода-вывода для файлов, сокетов и каналов

> **См. также:** [глава 9 — когда tokio не подходит](ch09-when-tokio-isnt-the-right-fit.md) разбирает `FuturesUnordered`. [Глава 13 — промышленные приёмы](ch13-production-patterns.md) объясняет обратное давление с ограниченными каналами.

***
