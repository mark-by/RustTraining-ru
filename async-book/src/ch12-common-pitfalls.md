# 12. Типичные ошибки 🔴

> **Что вы изучите:**
> - 9 частых ошибок в асинхронном Rust и способы их исправить
> - Почему блокировка исполнителя — ошибка номер один и как её снимает `spawn_blocking`
> - Риски отмены: что происходит, когда фьючер уничтожают посреди `await`
> - Отладку: `tokio-console`, `tracing`, `#[instrument]`
> - Тестирование: `#[tokio::test]`, `time::pause()`, подмену зависимостей через трейты

## Блокировка исполнителя

Главная ошибка в асинхронном Rust — выполнять блокирующий код в потоке асинхронного исполнителя. Другие задачи при этом голодают.

```rust
// ❌ НЕВЕРНО: блокирует весь поток исполнителя
async fn bad_handler() -> String {
    let data = std::fs::read_to_string("big_file.txt").unwrap(); // БЛОКИРУЕТ
    process(&data)
}

// ✅ ВЕРНО: блокирующую работу передаём отдельному пулу потоков
async fn good_handler() -> String {
    let data = tokio::task::spawn_blocking(|| {
        std::fs::read_to_string("big_file.txt").unwrap()
    }).await.unwrap();
    process(&data)
}

// ✅ ТОЖЕ ВЕРНО: асинхронная файловая система tokio
async fn also_good_handler() -> String {
    let data = tokio::fs::read_to_string("big_file.txt").await.unwrap();
    process(&data)
}
```

```mermaid
graph TB
    subgraph "❌ Блокирующий вызов в исполнителе"
        T1_BAD["Поток 1: std::fs::read()<br/>🔴 Заблокирован на 500 мс"]
        T2_BAD["Поток 2: обработка запросов<br/>🟢 Работает один"]
        TASKS_BAD["100 ожидающих задач<br/>⏳ Голодают"]
        T1_BAD -->|"не может опрашивать"| TASKS_BAD
    end

    subgraph "✅ spawn_blocking"
        T1_GOOD["Поток 1: опрос фьючеров<br/>🟢 Свободен"]
        T2_GOOD["Поток 2: опрос фьючеров<br/>🟢 Свободен"]
        BT["Поток блокирующего пула:<br/>std::fs::read()<br/>🔵 Отдельный пул"]
        TASKS_GOOD["100 задач<br/>✅ Все продвигаются"]
        T1_GOOD -->|"опрашивает"| TASKS_GOOD
        T2_GOOD -->|"опрашивает"| TASKS_GOOD
    end
```

### std::thread::sleep и tokio::time::sleep

```rust
// ❌ НЕВЕРНО: блокирует поток исполнителя на 5 секунд
async fn bad_delay() {
    std::thread::sleep(Duration::from_secs(5)); // Поток не может опрашивать другие задачи
}

// ✅ ВЕРНО: отдаёт управление исполнителю, другие задачи работают
async fn good_delay() {
    tokio::time::sleep(Duration::from_secs(5)).await; // Без блокировки
}
```

### MutexGuard через .await

```rust
use std::sync::Mutex; // Mutex из std не рассчитан на асинхронный код

// ⚠️ РИСК: MutexGuard удерживается через .await
async fn bad_mutex(data: &Mutex<Vec<String>>) {
    let mut guard = data.lock().unwrap();
    guard.push("item".into());
    some_io().await; // Здесь guard удерживается: другие потоки ждут блокировку
    guard.push("another".into());
}
// Примечание: этот код компилируется. std::sync::MutexGuard имеет !Send,
// но компилятор проверяет Send только при передаче фьючера туда, где это
// требуется, например в tokio::spawn. Прямой вызов bad_mutex(...).await
// компилируется. А tokio::spawn(bad_mutex(data)) завершится ошибкой
// ограничения Send.
```

**Почему это обычно проблема** — но не всегда:

Удержание `std::sync::Mutex` через `.await` блокирует **поток операционной системы** на всё время ввода-вывода. Исполнитель не может опрашивать другие задачи в этом потоке. Для коротких критических секций это лишние потери, для долгого ввода-вывода — заметное падение быстродействия.

**Но** иногда блокировку нужно удерживать через `.await`. Так транзакция базы данных держит блокировку между чтением и фиксацией. Если снять и повторно взять блокировку, появится **гонка TOCTOU**: проверка и использование идут в разное время. Другая задача может изменить данные между двумя критическими секциями. Правильное решение зависит от задачи:

```rust
// Вариант 1: ограничиваем область guard.
// Подходит, когда операции независимы.
async fn scoped_mutex(data: &Mutex<Vec<String>>) {
    {
        let mut guard = data.lock().unwrap();
        guard.push("item".into());
    } // Здесь guard уничтожают
    some_io().await; // Блокировка снята: другие задачи продолжают работу
    {
        let mut guard = data.lock().unwrap();
        guard.push("another".into());
    }
}
// ⚠️ Осторожно: между секциями другая задача может взять блокировку
//    и изменить Vec. Это допустимо, если два добавления независимы.
//    Но это ошибка, если "another" зависит от состояния, которое задал "item".

// Вариант 2: tokio::sync::Mutex. Удерживает блокировку через .await
// и не блокирует поток ОС. Лучший выбор для транзакционного чтения
// и записи через точку await.
use tokio::sync::Mutex as AsyncMutex;

async fn async_mutex(data: &AsyncMutex<Vec<String>>) {
    let mut guard = data.lock().await; // Асинхронная блокировка: поток не блокируется
    guard.push("item".into());
    some_io().await; // Допустимо: guard мьютекса tokio реализует Send
    guard.push("another".into());
    // Guard удерживается всё время: гонки TOCTOU нет, поток не заблокирован.
}
```

> **Какой мьютекс выбрать:**
> - `std::sync::Mutex` — короткие критические секции без `.await` внутри
> - `tokio::sync::Mutex` — блокировку нужно удерживать через точки `.await`: транзакционная семантика, защита от TOCTOU
> - `parking_lot::Mutex` — прямая замена `std`, быстрее и меньше, но `.await` внутри всё так же недопустим
>
> **Правило:** не делите критическую секцию вокруг `.await` бездумно. Проверьте, действительно ли две части независимы. Если вторая часть зависит от состояния первой, применяйте `tokio::sync::Mutex` или перестройте поток данных.

### Риски отмены

Уничтожение фьючера отменяет его. Но данные могут остаться в несогласованном состоянии:

```rust
// ❌ ОПАСНО: при отмене ресурс теряется
async fn transfer(from: &Account, to: &Account, amount: u64) {
    from.debit(amount).await;  // Если отмена здесь...
    to.credit(amount).await;   // ...деньги исчезают
}

// ✅ БЕЗОПАСНО: атомарная операция или компенсация
async fn safe_transfer(from: &Account, to: &Account, amount: u64) -> Result<(), Error> {
    // Транзакция базы данных: всё или ничего
    let tx = db.begin_transaction().await?;
    tx.debit(from, amount).await?;
    tx.credit(to, amount).await?;
    tx.commit().await?; // Фиксация только при успехе всех шагов
    Ok(())
}

// ✅ ТОЖЕ БЕЗОПАСНО: tokio::select! с учётом отмены
tokio::select! {
    result = transfer(from, to, amount) => {
        // Перевод завершён
    }
    _ = shutdown_signal() => {
        // Не отменяем перевод: даём ему завершиться.
        // Или откатываем явно.
    }
}
```

### Асинхронного Drop нет

Трейт `Drop` в Rust синхронный. Внутри `drop()` нельзя вызывать `.await`. Это часто вызывает путаницу:

```rust
struct DbConnection { /* ... */ }

impl Drop for DbConnection {
    fn drop(&mut self) {
        // ❌ Так нельзя: drop() синхронный
        // self.connection.shutdown().await;

        // ✅ Обход 1: запускаем задачу очистки без ожидания
        let conn = self.connection.take();
        tokio::spawn(async move {
            let _ = conn.shutdown().await;
        });

        // ✅ Обход 2: синхронное закрытие
        // self.connection.blocking_close();
    }
}
```

**Лучшая практика:** дайте явный метод `async fn close(self)` и опишите его в документации. `Drop` применяйте только как страховку, а не как основной путь очистки.

### Справедливость select! и голодание

```rust
use tokio::sync::mpsc;

// ❌ НЕСПРАВЕДЛИВО: fast побеждает всегда, slow голодает
async fn unfair(mut fast: mpsc::Receiver<i32>, mut slow: mpsc::Receiver<i32>) {
    loop {
        tokio::select! {
            Some(v) = fast.recv() => println!("fast: {v}"),
            Some(v) = slow.recv() => println!("slow: {v}"),
            // Если готовы оба, tokio выбирает случайно.
            // Но если fast готов ВСЕГДА, slow почти не опрашивают.
        }
    }
}

// ✅ СПРАВЕДЛИВО: применяем biased select или читаем пакетами
async fn fair(mut fast: mpsc::Receiver<i32>, mut slow: mpsc::Receiver<i32>) {
    loop {
        tokio::select! {
            biased; // Проверка строго по порядку: явный приоритет

            Some(v) = slow.recv() => println!("slow: {v}"),  // Приоритет
            Some(v) = fast.recv() => println!("fast: {v}"),
        }
    }
}
```

### Случайное последовательное выполнение

```rust
// ❌ ПОСЛЕДОВАТЕЛЬНО: всего 2 секунды
async fn slow() {
    let a = fetch("url_a").await; // 1 секунда
    let b = fetch("url_b").await; // 1 секунда: ждёт завершения a
}

// ✅ ОДНОВРЕМЕННО: всего 1 секунда
async fn fast() {
    let (a, b) = tokio::join!(
        fetch("url_a"), // Оба стартуют сразу
        fetch("url_b"),
    );
}

// ✅ ТОЖЕ ОДНОВРЕМЕННО: через let и join
async fn also_fast() {
    let fut_a = fetch("url_a"); // Создаём фьючер: он ленив и ещё не начат
    let fut_b = fetch("url_b"); // Создаём фьючер
    let (a, b) = tokio::join!(fut_a, fut_b); // Теперь оба работают одновременно
}
```

> **Ловушка:** `let a = fetch(url).await; let b = fetch(url).await;` выполняется последовательно. Второй `.await` не начинается до завершения первого. Для одновременной работы применяйте `join!` или `spawn`.

## Разбор: зависший рабочий сервис

Реальная ситуация: сервис 10 минут обрабатывает запросы, затем перестаёт отвечать. Ошибок в журнале нет. Загрузка процессора 0 %.

**Порядок диагностики:**

1. **Подключите `tokio-console`.** Он покажет более 200 задач в состоянии `Pending`
2. **Проверьте состояние задач.** Все ждут один и тот же `Mutex::lock().await`
3. **Найдите причину.** Одна задача удерживала `std::sync::MutexGuard` через `.await` и возбудила панику. Мьютекс стал отравленным. Остальные задачи получают ошибку на `lock().unwrap()`

**Исправление:**

| Было (ошибка) | Стало (исправлено) |
|-----------------|---------------|
| `std::sync::Mutex` | `tokio::sync::Mutex` |
| `.lock().unwrap()` через `.await` | Блокировку ограничивают до `.await` |
| Ожидание блокировки без таймаута | `tokio::time::timeout(dur, mutex.lock())` |
| Нет восстановления после отравления мьютекса | `tokio::sync::Mutex` не отравляется |

**Чек-лист профилактики:**
- [ ] Применяйте `tokio::sync::Mutex`, если guard пересекает `.await`
- [ ] Добавляйте `#[tracing::instrument]` к асинхронным функциям для трассировки интервалов
- [ ] Запускайте `tokio-console` в тестовой среде, чтобы рано находить зависшие задачи
- [ ] Добавьте проверки работоспособности, которые проверяют отклик задач

<details>
<summary><strong>🏋️ Упражнение: найдите ошибки</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** найдите все ошибки асинхронного кода в этом примере и исправьте их.

```rust
use std::sync::Mutex;

async fn process_requests(urls: Vec<String>) -> Vec<String> {
    let results = Mutex::new(Vec::new());
    
    for url in &urls {
        let response = reqwest::get(url).await.unwrap().text().await.unwrap();
        std::thread::sleep(std::time::Duration::from_millis(100)); // Rate limit
        let mut guard = results.lock().unwrap();
        guard.push(response);
        expensive_parse(&guard).await; // Parse all results so far
    }
    
    results.into_inner().unwrap()
}
```

<details>
<summary>🔑 Решение</summary>

**Найденные ошибки:**

1. **Последовательные запросы.** URL загружают по одному, а не одновременно
2. **`std::thread::sleep`.** Блокирует поток исполнителя
3. **MutexGuard через `.await`.** Guard жив, когда ожидают `expensive_parse`
4. **Нет одновременности.** Нужны `join!` или `FuturesUnordered`

```rust
use tokio::sync::Mutex;
use std::sync::Arc;
use futures::stream::{self, StreamExt};

async fn process_requests(urls: Vec<String>) -> Vec<String> {
    // Исправление 4: одновременная обработка через buffer_unordered
    let results: Vec<String> = stream::iter(urls)
        .map(|url| async move {
            let response = reqwest::get(&url).await.unwrap().text().await.unwrap();
            // Исправление 2: tokio::time::sleep вместо std::thread::sleep
            tokio::time::sleep(std::time::Duration::from_millis(100)).await;
            response
        })
        .buffer_unordered(10) // Не более 10 одновременных запросов
        .collect()
        .await;

    // Исправление 3: разбор после сбора данных. Мьютекс не нужен.
    for result in &results {
        expensive_parse(result).await;
    }

    results
}
```

**Главное:** часто асинхронный код можно перестроить и полностью убрать мьютексы. Соберите результаты через потоки или `join`, затем обработайте их. Проще, быстрее, без риска взаимной блокировки.

</details>
</details>

---

### Отладка асинхронного кода

Трассировки стека в асинхронном коде читать трудно. Они показывают цикл опроса исполнителя, а не вашу логическую цепочку вызовов. Вот основные инструменты.

#### tokio-console: просмотр задач в реальном времени

[tokio-console](https://github.com/tokio-rs/console) показывает все запущенные задачи, как `htop`. Видны состояние, длительность опроса, активность `Waker` и расход ресурсов.

```toml
# Cargo.toml
[dependencies]
console-subscriber = "0.4"
tokio = { version = "1", features = ["full", "tracing"] }
```

```rust
#[tokio::main]
async fn main() {
    console_subscriber::init(); // Заменяет подписчик tracing по умолчанию
    // ... остальной код приложения
}
```

Затем в другом терминале:

```bash
$ RUSTFLAGS="--cfg tokio_unstable" cargo run   # Обязательный флаг компиляции
$ tokio-console                                # Подключается к 127.0.0.1:6669
```

#### tracing и #[instrument]: структурированные журналы

Крейт [`tracing`](https://docs.rs/tracing) понимает времена жизни фьючеров. Интервалы остаются открытыми через точки `.await`. Поэтому вы видите логическую цепочку вызовов, даже когда поток ОС уже переключился на другое:

```rust
use tracing::{info, instrument};

#[instrument(skip(db_pool), fields(user_id = %user_id))]
async fn handle_request(user_id: u64, db_pool: &Pool) -> Result<Response> {
    info!("looking up user");
    let user = db_pool.get_user(user_id).await?;  // интервал остаётся открытым через .await
    info!(email = %user.email, "found user");
    let orders = fetch_orders(user_id).await?;     // тот же интервал
    Ok(build_response(user, orders))
}
```

Вывод с `tracing_subscriber::fmt::json()`:

```json
{"timestamp":"...","level":"INFO","span":{"name":"handle_request","user_id":"42"},"message":"looking up user"}
{"timestamp":"...","level":"INFO","span":{"name":"handle_request","user_id":"42"},"fields":{"email":"a@b.com"},"message":"found user"}
```

#### Чек-лист отладки

| Симптом | Вероятная причина | Инструмент |
|---------|-------------|------|
| Задача зависает навсегда | Нет `.await` или взаимная блокировка `Mutex` | Список задач в `tokio-console` |
| Низкая пропускная способность | Блокирующий вызов в асинхронном потоке | Гистограмма времени опроса в `tokio-console` |
| `Future is not Send` | Тип без `Send` удерживается через `.await` | Ошибка компилятора и `#[instrument]` для поиска места |
| Загадочная отмена | Родительский `select!` уничтожил ветвь | События жизненного цикла интервалов в `tracing` |

> **Совет:** включите `RUSTFLAGS="--cfg tokio_unstable"`, чтобы получить метрики задач в tokio-console. Это флаг компиляции, а не времени выполнения.

### Тестирование асинхронного кода

Асинхронный код создаёт особые сложности в тестах. Нужна среда исполнения, управление временем и способы проверки одновременной работы.

**Простые асинхронные тесты** через `#[tokio::test]`:

```rust
// Cargo.toml
// [dev-dependencies]
// tokio = { version = "1", features = ["full", "test-util"] }

#[tokio::test]
async fn test_basic_async() {
    let result = fetch_data().await;
    assert_eq!(result, "expected");
}

// Однопоточный тест: полезен для типов !Send
#[tokio::test(flavor = "current_thread")]
async fn test_single_threaded() {
    let rc = std::rc::Rc::new(42);
    let val = async { *rc }.await;
    assert_eq!(val, 42);
}

// Многопоточный тест с явным числом рабочих потоков
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn test_concurrent_behavior() {
    // Проверяет гонки при настоящей одновременности
    let counter = std::sync::Arc::new(std::sync::atomic::AtomicU32::new(0));
    let c1 = counter.clone();
    let c2 = counter.clone();
    let (a, b) = tokio::join!(
        tokio::spawn(async move { c1.fetch_add(1, std::sync::atomic::Ordering::SeqCst) }),
        tokio::spawn(async move { c2.fetch_add(1, std::sync::atomic::Ordering::SeqCst) }),
    );
    a.unwrap();
    b.unwrap();
    assert_eq!(counter.load(std::sync::atomic::Ordering::SeqCst), 2);
}
```

**Управление временем.** Проверяйте таймауты, не ожидая реально:

```rust
use tokio::time::{self, Duration, Instant};

#[tokio::test]
async fn test_timeout_behavior() {
    // Останавливаем время: sleep() продвигает его сразу, реальной задержки нет
    time::pause();

    let start = Instant::now();
    time::sleep(Duration::from_secs(3600)).await; // «Ждёт» час, а занимает 0 мс
    assert!(start.elapsed() >= Duration::from_secs(3600));
    // Тест занял миллисекунды, а не час
}

#[tokio::test]
async fn test_retry_timing() {
    time::pause();

    // Проверяем, что логика повтора выдерживает нужные интервалы
    let start = Instant::now();
    let result = retry_with_backoff(|| async {
        Err::<(), _>("simulated failure")
    }, 3, Duration::from_secs(1))
    .await;

    assert!(result.is_err());
    // 1 с + 2 с + 4 с = 7 с задержек, рост в два раза
    assert!(start.elapsed() >= Duration::from_secs(7));
}

#[tokio::test]
async fn test_deadline_exceeded() {
    time::pause();

    let result = tokio::time::timeout(
        Duration::from_secs(5),
        async {
            // Имитируем медленную операцию
            time::sleep(Duration::from_secs(10)).await;
            "done"
        }
    ).await;

    assert!(result.is_err()); // Таймаут
}
```

**Подмена асинхронных зависимостей.** Применяйте трейты или обобщения:

```rust
// Описываем трейт зависимости:
trait Storage {
    async fn get(&self, key: &str) -> Option<String>;
    async fn set(&self, key: &str, value: String);
}

// Рабочая реализация:
struct RedisStorage { /* ... */ }
impl Storage for RedisStorage {
    async fn get(&self, key: &str) -> Option<String> {
        // Настоящий вызов Redis
        todo!()
    }
    async fn set(&self, key: &str, value: String) {
        todo!()
    }
}

// Подмена в тесте:
struct MockStorage {
    data: std::sync::Mutex<std::collections::HashMap<String, String>>,
}

impl MockStorage {
    fn new() -> Self {
        MockStorage { data: std::sync::Mutex::new(std::collections::HashMap::new()) }
    }
}

impl Storage for MockStorage {
    async fn get(&self, key: &str) -> Option<String> {
        self.data.lock().unwrap().get(key).cloned()
    }
    async fn set(&self, key: &str, value: String) {
        self.data.lock().unwrap().insert(key.to_string(), value);
    }
}

// Проверяемая функция обобщена по Storage:
async fn cache_lookup<S: Storage>(store: &S, key: &str) -> String {
    match store.get(key).await {
        Some(val) => val,
        None => {
            let val = "computed".to_string();
            store.set(key, val.clone()).await;
            val
        }
    }
}

#[tokio::test]
async fn test_cache_miss_then_hit() {
    let mock = MockStorage::new();

    // Первый вызов: промах, значение вычисляют и сохраняют
    let val = cache_lookup(&mock, "key1").await;
    assert_eq!(val, "computed");

    // Второй вызов: попадание, значение берут из хранилища
    let val = cache_lookup(&mock, "key1").await;
    assert_eq!(val, "computed");
    assert!(mock.data.lock().unwrap().contains_key("key1"));
}
```

**Проверка каналов и обмена задачами:**

```rust
#[tokio::test]
async fn test_producer_consumer() {
    let (tx, mut rx) = tokio::sync::mpsc::channel(10);

    tokio::spawn(async move {
        for i in 0..5 {
            tx.send(i).await.unwrap();
        }
        // Здесь tx уничтожают: канал закрывается
    });

    let mut received = Vec::new();
    while let Some(val) = rx.recv().await {
        received.push(val);
    }

    assert_eq!(received, vec![0, 1, 2, 3, 4]);
}
```

| Приём | Когда применять | Инструмент |
|-------------|-------------|----------|
| `#[tokio::test]` | Все асинхронные тесты | `tokio = { features = ["macros", "rt"] }` |
| `time::pause()` | Проверка таймаутов, повторов, периодических задач | `tokio::time::pause()` |
| Подмена трейта | Проверка логики без ввода-вывода | Обобщение `<S: Storage>` |
| Режим `current_thread` | Типы `!Send`, детерминированное планирование | `#[tokio::test(flavor = "current_thread")]` |
| Режим `multi_thread` | Проверка гонок | `#[tokio::test(flavor = "multi_thread")]` |

> **Главное — типичные ошибки**
> - Не блокируйте исполнитель. Для вычислений и синхронной работы применяйте `spawn_blocking`
> - Не удерживайте `MutexGuard` через `.await`. Ограничивайте область блокировки или применяйте `tokio::sync::Mutex`
> - Отмена немедленно уничтожает фьючер. Для частичных операций применяйте приёмы, безопасные при отмене
> - Для отладки применяйте `tokio-console` и `#[tracing::instrument]`
> - Проверяйте асинхронный код через `#[tokio::test]` и `time::pause()` для детерминированного времени

> **См. также:** [глава 8 — tokio подробно](ch08-tokio-deep-dive.md) разбирает примитивы синхронизации. [Глава 13 — промышленные приёмы](ch13-production-patterns.md) объясняет корректное завершение и структурированную многозадачность.

***
