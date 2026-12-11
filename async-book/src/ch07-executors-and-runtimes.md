# 7. Исполнители и среды исполнения 🟡

> **Что вы изучите:**
> - Задачи исполнителя: опрос и эффективное ожидание
> - Шесть основных библиотек и сред: mio, io_uring, tokio, async-std, smol, embassy
> - Схему выбора среды исполнения
> - Почему библиотеку делают независимой от среды исполнения

## Задачи исполнителя

У исполнителя две задачи.

1. **Опрашивать фьючеры**, когда они готовы продвигаться.
2. **Эффективно ждать**, когда готовых фьючеров нет. Для этого применяют API уведомлений ввода-вывода операционной системы.

```mermaid
graph TB
    subgraph Executor["Исполнитель (например, tokio)"]
        QUEUE["Очередь задач"]
        POLLER["Опросчик ввода-вывода<br/>(epoll/kqueue/io_uring)"]
        THREADS["Пул рабочих потоков"]
    end

    subgraph Tasks["Задачи"]
        T1["Задача 1<br/>(запрос HTTP)"]
        T2["Задача 2<br/>(запрос к БД)"]
        T3["Задача 3<br/>(чтение файла)"]
    end

    subgraph OS["Операционная система"]
        NET["Сетевой стек"]
        DISK["Дисковый ввод-вывод"]
    end

    T1 --> QUEUE
    T2 --> QUEUE
    T3 --> QUEUE
    QUEUE --> THREADS
    THREADS -->|"poll()"| T1
    THREADS -->|"poll()"| T2
    THREADS -->|"poll()"| T3
    POLLER <-->|"регистрация и уведомления"| NET
    POLLER <-->|"регистрация и уведомления"| DISK
    POLLER -->|"будит задачи"| QUEUE

    style Executor fill:#e3f2fd,color:#000
    style OS fill:#f3e5f5,color:#000
```

### mio: базовый уровень

[mio](https://github.com/tokio-rs/mio) (Metal I/O) не является исполнителем. Это библиотека уведомлений ввода-вывода самого низкого уровня с поддержкой разных платформ. Она оборачивает `epoll` (Linux), `kqueue` (macOS и BSD) и IOCP (Windows).

```rust
// Условное применение mio (упрощённо):
use mio::{Events, Interest, Poll, Token};
use mio::net::TcpListener;

let mut poll = Poll::new()?;
let mut events = Events::with_capacity(128);

let mut server = TcpListener::bind("0.0.0.0:8080")?;
poll.registry().register(&mut server, Token(0), Interest::READABLE)?;

// Цикл событий: блокируется до события
loop {
    poll.poll(&mut events, None)?; // Спит до события ввода-вывода
    for event in events.iter() {
        match event.token() {
            Token(0) => { /* у сервера новое соединение */ }
            _ => { /* готов другой ввод-вывод */ }
        }
    }
}
```

Большинство разработчиков не работают с mio напрямую. tokio и smol построены на нём.

### io_uring: модель завершения

`io_uring` в Linux (ядро 5.1 и новее) меняет модель ввода-вывода. mio и epoll работают по модели готовности. io_uring работает по модели завершения.

```text
Модель готовности (epoll / mio / tokio):
  1. Приложение: «этот сокет доступен для чтения?»      → epoll_wait()
  2. Ядро: «да, готов»                                  → событие EPOLLIN
  3. Приложение: read(fd, buf)                          → может кратко блокироваться

Модель завершения (io_uring):
  1. Приложение: «прочитай из этого сокета в этот буфер» → SQE
  2. Ядро выполняет чтение асинхронно
  3. Приложение получает готовый результат с данными     → CQE
```

```mermaid
graph LR
    subgraph "Модель готовности (epoll)"
        A1["Приложение: готово?"] --> K1["Ядро: да"]
        K1 --> A2["Приложение: read()"]
        A2 --> K2["Ядро: вот данные"]
    end

    subgraph "Модель завершения (io_uring)"
        B1["Приложение: прочитай это"] --> K3["Ядро: выполняется"]
        K3 --> B2["Приложение: результат и данные"]
    end

    style B1 fill:#c8e6c9,color:#000
    style B2 fill:#c8e6c9,color:#000
```

**Сложность с владением:** в io_uring буфер принадлежит ядру до завершения операции. Это противоречит стандартному трейту `AsyncRead`, который заимствует буфер. Поэтому у `tokio-uring` другие трейты ввода-вывода:

```rust
// Стандартный tokio (модель готовности): буфер заимствуется
let n = stream.read(&mut buf).await?;  // buf заимствован

// tokio-uring (модель завершения): буфер передают во владение
let (result, buf) = stream.read(buf).await;  // buf перемещают внутрь и возвращают
let n = result?;
```

```rust
// Cargo.toml: tokio-uring = "0.5"
// Только Linux, нужно ядро 5.1+

fn main() {
    tokio_uring::start(async {
        let file = tokio_uring::fs::File::open("data.bin").await.unwrap();
        let buf = vec![0u8; 4096];
        let (result, buf) = file.read_at(buf, 0).await;
        let bytes_read = result.unwrap();
        println!("Read {} bytes: {:?}", bytes_read, &buf[..bytes_read]);
    });
}
```

| Свойство | epoll (tokio) | io_uring (tokio-uring) |
|--------|--------------|----------------------|
| **Модель** | Уведомление о готовности | Уведомление о завершении |
| **Системные вызовы** | `epoll_wait` и `read`/`write` | Пакетное кольцо SQE и CQE |
| **Владение буфером** | У приложения (`&mut buf`) | Передача владения, перемещение `buf` |
| **Платформа** | Linux, macOS (kqueue), Windows (IOCP) | Только Linux 5.1+ |
| **Без копирования** | Нет, копия в пространстве пользователя | Да, зарегистрированные буферы |
| **Готовность** | Промышленная | Экспериментальная |

> **Когда нужен io_uring:** при интенсивном файловом вводе-выводе или сетевой работе, где ограничение — накладные расходы системных вызовов. Примеры: базы данных, системы хранения, прокси с более чем 100 000 соединений. Для большинства задач подходит стандартный tokio с epoll.

### tokio: среда с готовыми компонентами

Основная асинхронная среда в экосистеме Rust. Её применяют Axum, Hyper, Tonic и большинство рабочих серверов на Rust.

```rust
// Cargo.toml:
// [dependencies]
// tokio = { version = "1", features = ["full"] }

#[tokio::main]
async fn main() {
    // Запускает многопоточную среду с планировщиком,
    // который перехватывает работу у занятых потоков
    let handle = tokio::spawn(async {
        tokio::time::sleep(std::time::Duration::from_secs(1)).await;
        "done"
    });

    let result = handle.await.unwrap();
    println!("{result}");
}
```

**Возможности tokio:** таймеры, ввод-вывод, TCP и UDP, сокеты Unix, обработка сигналов, примитивы синхронизации (`Mutex`, `RwLock`, `Semaphore`, каналы), файловая система, процессы, интеграция с tracing.

### async-std: копия стандартной библиотеки

Повторяет API `std` в асинхронном виде. Менее популярна, чем tokio, но проще для начинающих.

```rust
// Cargo.toml:
// [dependencies]
// async-std = { version = "1", features = ["attributes"] }

#[async_std::main]
async fn main() {
    use async_std::fs;
    let content = fs::read_to_string("hello.txt").await.unwrap();
    println!("{content}");
}
```

### smol: минималистичная среда

Небольшая асинхронная среда без зависимостей. Подходит библиотекам, которым нужна асинхронность без tokio.

```rust
// Cargo.toml:
// [dependencies]
// smol = "2"

fn main() {
    smol::block_on(async {
        let result = smol::unblock(|| {
            // Блокирующий код выполняется в пуле потоков
            std::fs::read_to_string("hello.txt")
        }).await.unwrap();
        println!("{result}");
    });
}
```

### embassy: асинхронность для встраиваемых систем (no_std)

Асинхронная среда для встраиваемых систем. Не требует кучи и `std`.

```rust
// Работает на микроконтроллерах: STM32, nRF52, RP2040
#[embassy_executor::main]
async fn main(spawner: embassy_executor::Spawner) {
    // Мигаем светодиодом через async/await. RTOS не нужна.
    let mut led = Output::new(p.PA5, Level::Low, Speed::Low);
    loop {
        led.set_high();
        Timer::after(Duration::from_millis(500)).await;
        led.set_low();
        Timer::after(Duration::from_millis(500)).await;
    }
}
```

### Схема выбора среды исполнения

```mermaid
graph TD
    START["Выбор среды исполнения"]

    Q1{"Строите сетевой<br/>сервер?"}
    Q2{"Нужна экосистема tokio<br/>(Axum, Tonic, Hyper)?"}
    Q3{"Пишете библиотеку?"}
    Q4{"Встраиваемая система<br/>или no_std?"}
    Q5{"Нужно минимум<br/>зависимостей?"}

    TOKIO["🟢 tokio<br/>Лучшая экосистема, самая популярная"]
    SMOL["🔵 smol<br/>Минимум зависимостей, нет привязки к экосистеме"]
    EMBASSY["🟠 embassy<br/>Для встраиваемых систем, без выделения памяти"]
    ASYNC_STD["🟣 async-std<br/>API как в std, удобна для обучения"]
    AGNOSTIC["🔵 без привязки к среде<br/>только крейт futures"]

    START --> Q1
    Q1 -->|Да| Q2
    Q1 -->|Нет| Q3
    Q2 -->|Да| TOKIO
    Q2 -->|Нет| Q5
    Q3 -->|Да| AGNOSTIC
    Q3 -->|Нет| Q4
    Q4 -->|Да| EMBASSY
    Q4 -->|Нет| Q5
    Q5 -->|Да| SMOL
    Q5 -->|Нет| ASYNC_STD

    style TOKIO fill:#c8e6c9,color:#000
    style SMOL fill:#bbdefb,color:#000
    style EMBASSY fill:#ffe0b2,color:#000
    style ASYNC_STD fill:#e1bee7,color:#000
    style AGNOSTIC fill:#bbdefb,color:#000
```

### Сравнение сред исполнения

| Свойство | tokio | async-std | smol | embassy |
|---------|-------|-----------|------|---------|
| **Экосистема** | Основная | Небольшая | Минимальная | Встраиваемые системы |
| **Многопоточность** | ✅ С перехватом работы | ✅ | ✅ | ❌, одно ядро |
| **no_std** | ❌ | ❌ | ❌ | ✅ |
| **Таймер** | ✅ Встроенный | ✅ Встроенный | ✅ Через `async-io` | ✅ На основе HAL |
| **Ввод-вывод** | ✅ Свои абстракции | ✅ Копия `std` | ✅ Через `async-io` | ✅ Драйверы HAL |
| **Каналы** | ✅ Богатый набор | ✅ | ✅ Через `async-channel` | ✅ |
| **Сложность изучения** | Средняя | Низкая | Низкая | Высокая, нужно железо |
| **Размер двоичного файла** | Большой | Средний | Малый | Очень малый |

<details>
<summary><strong>🏋️ Упражнение: сравнение сред</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите одну программу на трёх средах: tokio, smol и async-std. Программа должна выполнить три шага.

1. Загрузить URL, заменив загрузку задержкой.
2. Прочитать файл, заменив чтение задержкой.
3. Напечатать оба результата.

Упражнение показывает: код `async/await` одинаков. Отличается только настройка среды.

<details>
<summary>🔑 Решение</summary>

```rust
// ----- версия tokio -----
// Cargo.toml: tokio = { version = "1", features = ["full"] }
#[tokio::main]
async fn main() {
    let (url_result, file_result) = tokio::join!(
        async {
            tokio::time::sleep(std::time::Duration::from_millis(100)).await;
            "Response from URL"
        },
        async {
            tokio::time::sleep(std::time::Duration::from_millis(50)).await;
            "Contents of file"
        },
    );
    println!("URL: {url_result}, File: {file_result}");
}

// ----- версия smol -----
// Cargo.toml: smol = "2", futures-lite = "2"
fn main() {
    smol::block_on(async {
        let (url_result, file_result) = futures_lite::future::zip(
            async {
                smol::Timer::after(std::time::Duration::from_millis(100)).await;
                "Response from URL"
            },
            async {
                smol::Timer::after(std::time::Duration::from_millis(50)).await;
                "Contents of file"
            },
        ).await;
        println!("URL: {url_result}, File: {file_result}");
    });
}

// ----- версия async-std -----
// Cargo.toml: async-std = { version = "1", features = ["attributes"] }
#[async_std::main]
async fn main() {
    let (url_result, file_result) = futures::future::join(
        async {
            async_std::task::sleep(std::time::Duration::from_millis(100)).await;
            "Response from URL"
        },
        async {
            async_std::task::sleep(std::time::Duration::from_millis(50)).await;
            "Contents of file"
        },
    ).await;
    println!("URL: {url_result}, File: {file_result}");
}
```

**Главное:** прикладная асинхронная логика одинакова во всех средах. Отличаются только точка входа и API таймеров и ввода-вывода. Поэтому библиотеки делают независимыми от среды: они применяют только `std::future::Future`.

</details>
</details>

> **Главное — исполнители и среды исполнения**
> - Задачи исполнителя: опрашивать разбуженные фьючеры и эффективно ждать через API ввода-вывода операционной системы
> - **tokio** — выбор по умолчанию для серверов. **smol** — минимальный размер. **embassy** — встраиваемые системы
> - Прикладная логика должна зависеть от `std::future::Future`, а не от конкретной среды
> - io_uring (Linux 5.1+) даёт высокое быстродействие ввода-вывода, но экосистема ещё развивается

> **См. также:** [глава 8 — tokio подробно](ch08-tokio-deep-dive.md) разбирает особенности tokio. [Глава 9 — когда tokio не подходит](ch09-when-tokio-isnt-the-right-fit.md) показывает альтернативы.

***
