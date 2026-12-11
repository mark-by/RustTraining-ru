# 16. Основы async/await 🔴

> **Что вы изучите:**
> - Чем трейт `Future` в Rust отличается от горутин Go и asyncio в Python
> - Быстрый старт с Tokio: запуск задач, `join!`, настройка среды
> - Частые ошибки асинхронного кода и способы их исправить
> - Когда выносить блокирующую работу через `spawn_blocking`

## Фьючеры, среды исполнения и `async fn`

Асинхронная модель Rust *принципиально отличается* от горутин Go и `asyncio` в Python. Для начала достаточно понять три понятия.

1. **`Future` — ленивый конечный автомат.** Вызов `async fn` ничего не выполняет: он возвращает `Future`, который нужно опросить.
2. **Нужна среда исполнения** для опроса фьючеров: `tokio`, `async-std` или `smol`. Стандартная библиотека объявляет `Future`, но среды не даёт.
3. **`async fn` — синтаксический сахар.** Компилятор превращает функцию в конечный автомат, реализующий `Future`.

```rust
// Future — это просто трейт:
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

// async fn разворачивается в:
// fn fetch_data(url: &str) -> impl Future<Output = Result<Vec<u8>, Error>>
async fn fetch_data(url: &str) -> Result<Vec<u8>, reqwest::Error> {
    let response = reqwest::get(url).await?;  // .await ждёт готовности
    let bytes = response.bytes().await?;
    Ok(bytes.to_vec())
}
```

### Быстрый старт с Tokio

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

```rust,ignore
use tokio::time::{sleep, Duration};
use tokio::task;

#[tokio::main]
async fn main() {
    // Запускаем одновременные задачи, как лёгкие потоки:
    let handle_a = task::spawn(async {
        sleep(Duration::from_millis(100)).await;
        "task A done"
    });

    let handle_b = task::spawn(async {
        sleep(Duration::from_millis(50)).await;
        "task B done"
    });

    // .await для обоих: они работают одновременно, а не последовательно
    let (a, b) = tokio::join!(handle_a, handle_b);
    println!("{}, {}", a.unwrap(), b.unwrap());
}
```

### Частые ошибки асинхронного кода

| Ошибка | Причина | Исправление |
|---------|---------------|-----|
| Блокировка в асинхронном коде | `std::thread::sleep` или вычисления блокируют исполнитель | Применяйте `tokio::task::spawn_blocking` или `rayon` |
| Ошибки границы `Send` | Фьючер, живущий через `.await`, содержит тип `!Send`: например, `Rc` или `MutexGuard` | Перестройте код: уничтожьте значение вне `Send` до `.await` |
| Фьючер не опрашивают | Вызов `async fn` без `.await` и без запуска ничего не делает | Всегда вызывайте `.await` или `tokio::spawn` |
| `MutexGuard` через `.await` | `std::sync::MutexGuard` имеет `!Send`, а задача может продолжиться в другом потоке | Применяйте `tokio::sync::Mutex` или уничтожайте guard до `.await` |
| Случайное последовательное выполнение | `let a = foo().await; let b = bar().await;` идёт последовательно | Для одновременности применяйте `tokio::join!` или `tokio::spawn` |

```rust
// ❌ Блокируем асинхронный исполнитель:
async fn bad() {
    std::thread::sleep(std::time::Duration::from_secs(5)); // Блокирует весь поток
}

// ✅ Выносим блокирующую работу:
async fn good() {
    tokio::task::spawn_blocking(|| {
        std::thread::sleep(std::time::Duration::from_secs(5)); // Работа в блокирующем пуле
    }).await.unwrap();
}
```

> **Подробный разбор асинхронности.** О `Stream`, `select!`, безопасности отмены,
> структурированной многозадачности и промежуточных слоях `tower` см. отдельную книгу
> **«Асинхронный Rust»**. Здесь описано ровно столько, сколько нужно для чтения
> и написания простого асинхронного кода.

### Запуск задач и структурированная многозадачность

`spawn` в Tokio создаёт новую асинхронную задачу: похоже на `thread::spawn`, но намного легче:

```rust,ignore
use tokio::task;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    // Запускаем три одновременные задачи
    let h1 = task::spawn(async {
        sleep(Duration::from_millis(200)).await;
        "fetched user profile"
    });

    let h2 = task::spawn(async {
        sleep(Duration::from_millis(100)).await;
        "fetched order history"
    });

    let h3 = task::spawn(async {
        sleep(Duration::from_millis(150)).await;
        "fetched recommendations"
    });

    // Ждём все три одновременно, а не последовательно
    let (r1, r2, r3) = tokio::join!(h1, h2, h3);
    println!("{}", r1.unwrap());
    println!("{}", r2.unwrap());
    println!("{}", r3.unwrap());
}
```

**`join!`, `try_join!` и `select!`**:

| Макрос | Поведение | Когда применять |
|-------|----------|----------|
| `join!` | Ждёт ВСЕ фьючеры | Все задачи должны завершиться |
| `try_join!` | Ждёт все, но выходит на первой ошибке `Err` | Задачи возвращают `Result` |
| `select!` | Возвращает результат ПЕРВОГО завершившегося | Таймауты, отмена |

```rust,ignore
use tokio::time::{timeout, Duration};

async fn fetch_with_timeout() -> Result<String, Box<dyn std::error::Error>> {
    let result = timeout(Duration::from_secs(5), async {
        // Имитируем медленный сетевой вызов
        tokio::time::sleep(Duration::from_millis(100)).await;
        Ok::<_, Box<dyn std::error::Error>>("data".to_string())
    }).await??; // Первый ? снимает Elapsed, второй — внутренний Result

    Ok(result)
}
```

### Границы Send и почему фьючеры должны их соблюдать

Когда вы передаёте фьючер в `tokio::spawn`, он может продолжиться в другом потоке ОС.
Значит, фьючер должен реализовать `Send`. Частые ошибки:

```rust,ignore
use std::rc::Rc;

async fn not_send() {
    let rc = Rc::new(42); // Rc имеет !Send
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    println!("{}", rc); // rc жив через .await, поэтому фьючер !Send
}

// Исправление 1: уничтожить значение до .await
async fn fixed_drop() {
    let data = {
        let rc = Rc::new(42);
        *rc // Копируем значение наружу
    }; // Здесь rc уничтожается
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    println!("{}", data); // Просто i32, а он реализует Send
}

// Исправление 2: применить Arc вместо Rc
async fn fixed_arc() {
    let arc = std::sync::Arc::new(42); // Arc реализует Send
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    println!("{}", arc); // ✅ Фьючер реализует Send
}
```

> **Подробный разбор асинхронности.** О `Stream`, `select!`, безопасности отмены,
> структурированной многозадачности и промежуточных слоях `tower` см. отдельную книгу
> **«Асинхронный Rust»**. Здесь описано ровно столько, сколько нужно для чтения
> и написания простого асинхронного кода.

> **См. также:** [глава 5 — каналы](ch05-channels-and-message-passing.md) разбирает синхронные каналы. [Глава 6 — одновременность](ch06-concurrency-vs-parallelism-vs-threads.md) сравнивает потоки ОС и асинхронные задачи.

> **Главное — асинхронность**
> - `async fn` возвращает ленивый `Future`: ничего не выполняется до `.await` или запуска
> - Для вычислений и блокирующей работы внутри асинхронного кода применяйте `tokio::task::spawn_blocking`
> - Не удерживайте `std::sync::MutexGuard` через `.await`: применяйте `tokio::sync::Mutex`
> - При запуске фьючер должен реализовать `Send`: уничтожайте типы `!Send` до точек `.await`

---

### Упражнение: одновременная загрузка с таймаутом ★★ (около 25 минут)

Напишите асинхронную функцию `fetch_all`, которая запускает три задачи через `tokio::spawn`.
Каждая имитирует сетевой вызов через `tokio::time::sleep`. Дождитесь всех трёх через
`tokio::try_join!`, обёрнутый в `tokio::time::timeout(Duration::from_secs(5), ...)`.
Верните `Result<Vec<String>, ...>` или ошибку, если задача отказала или истёк срок.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use tokio::time::{sleep, timeout, Duration};

async fn fake_fetch(name: &'static str, delay_ms: u64) -> Result<String, String> {
    sleep(Duration::from_millis(delay_ms)).await;
    Ok(format!("{name}: OK"))
}

async fn fetch_all() -> Result<Vec<String>, Box<dyn std::error::Error>> {
    let deadline = Duration::from_secs(5);

    let (a, b, c) = timeout(deadline, async {
        let h1 = tokio::spawn(fake_fetch("svc-a", 100));
        let h2 = tokio::spawn(fake_fetch("svc-b", 200));
        let h3 = tokio::spawn(fake_fetch("svc-c", 150));
        tokio::try_join!(h1, h2, h3)
    })
    .await??;

    Ok(vec![a?, b?, c?])
}

#[tokio::main]
async fn main() {
    let results = fetch_all().await.unwrap();
    for r in &results {
        println!("{r}");
    }
}
```

</details>

***
