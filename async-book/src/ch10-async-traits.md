# 10. Асинхронные трейты 🟡

> **Что вы изучите:**
> - Почему асинхронные методы в трейтах стабилизировали только через несколько лет
> - RPITIT: асинхронные методы трейта в языке, Rust 1.75+
> - Сложность динамической диспетчеризации и ограничения `Send` через `trait_variant`
> - Асинхронные замыкания, Rust 1.85+: `async Fn()` и `async FnOnce()`

```mermaid
graph TD
    subgraph "Подходы к асинхронным трейтам"
        direction TB
        RPITIT["RPITIT (Rust 1.75+)<br/>async fn в трейте<br/>Только статическая диспетчеризация"]
        VARIANT["trait_variant<br/>Сам создаёт вариант с Send<br/>Только статическая диспетчеризация"]
        BOXED["Box&lt;dyn Future&gt;<br/>Ручная упаковка<br/>Работает везде"]
        CLOSURE["Асинхронные замыкания (1.85+)<br/>async Fn() / async FnOnce()<br/>Обратные вызовы и промежуточные слои"]
    end

    RPITIT -->|"Нужен Send?"| VARIANT
    RPITIT -->|"Нужна dyn?"| BOXED
    CLOSURE -->|"Заменяет"| BOXED

    style RPITIT fill:#d4efdf,stroke:#27ae60,color:#000
    style VARIANT fill:#e8f4f8,stroke:#2980b9,color:#000
    style BOXED fill:#fef9e7,stroke:#f39c12,color:#000
    style CLOSURE fill:#e8daef,stroke:#8e44ad,color:#000
```

## История: почему это заняло годы

Асинхронные методы в трейтах много лет были самой запрашиваемой возможностью Rust. Проблема:

```rust
// Код не компилировался до Rust 1.75 (декабрь 2023):
trait DataStore {
    async fn get(&self, key: &str) -> Option<String>;
}
// Причина: async fn возвращает impl Future<Output = T>,
// а impl Trait в позиции возврата трейта не поддерживался.
```

Основная сложность: когда метод трейта возвращает `impl Future`, каждая реализация возвращает *свой конкретный тип*. Компилятору нужен размер типа возврата, но методы трейта вызывают динамически.

### RPITIT: impl Trait в позиции возврата трейта

С Rust 1.75 это работает для статической диспетчеризации:

```rust
trait DataStore {
    async fn get(&self, key: &str) -> Option<String>;
    // Разворачивается в:
    // fn get(&self, key: &str) -> impl Future<Output = Option<String>>;
}

struct InMemoryStore {
    data: std::collections::HashMap<String, String>,
}

impl DataStore for InMemoryStore {
    async fn get(&self, key: &str) -> Option<String> {
        self.data.get(key).cloned()
    }
}

// ✅ Работает с обобщениями (статическая диспетчеризация):
async fn lookup<S: DataStore>(store: &S, key: &str) {
    if let Some(val) = store.get(key).await {
        println!("{key} = {val}");
    }
}
```

### Динамическая диспетчеризация и ограничения Send

Ограничение: `dyn DataStore` напрямую применить нельзя. Компилятор не знает размер возвращаемого фьючера.

```rust
// ❌ Не работает:
// async fn lookup_dyn(store: &dyn DataStore, key: &str) { ... }
// Ошибка: трейт `DataStore` несовместим с dyn: метод `get`
//        объявлен как `async`

// ✅ Обход: возвращаем упакованный фьючер
trait DynDataStore {
    fn get(&self, key: &str) -> Pin<Box<dyn Future<Output = Option<String>> + Send + '_>>;
}
```

**Проблема `Send`.** В многопоточных средах запущенные задачи должны реализовать `Send`. Асинхронные методы трейта не добавляют ограничение `Send` автоматически.

```rust
trait Worker {
    async fn run(self); // Фьючер может быть Send, а может и не быть
}

struct MyWorker;

impl Worker for MyWorker {
    async fn run(self) {
        // Если здесь применяются типы !Send, фьючер тоже !Send
        let rc = std::rc::Rc::new(42);
        some_work().await;
        println!("{rc}");
    }
}

// ❌ Ошибка: фьючер имеет !Send, потому что Rc имеет !Send.
// tokio::spawn(worker.run()); // Требуется Send + 'static
//
// Примечание: здесь применён self по значению. tokio::spawn требует
// 'static, а фьючер, который заимствует &self, не может быть 'static.
// Даже без Rc метод async fn run(&self) нельзя запустить через spawn.
```

### Крейт trait_variant

Крейт `trait_variant` из рабочей группы Rust по асинхронности сам создаёт вариант с `Send`:

```rust
// Cargo.toml: trait-variant = "0.1"

#[trait_variant::make(SendDataStore: Send)]
trait DataStore {
    async fn get(&self, key: &str) -> Option<String>;
    async fn set(&self, key: &str, value: String);
}

// Теперь есть два трейта:
// - DataStore: без ограничения Send у фьючеров
// - SendDataStore: все фьючеры реализуют Send
// Методы совпадают. Реализации пишут только DataStore и бесплатно
// получают SendDataStore, если их фьючеры реализуют Send.

// Применяйте SendDataStore, когда нужен spawn задач:
async fn spawn_lookup<S: SendDataStore + 'static>(store: Arc<S>) {
    tokio::spawn(async move {
        store.get("key").await;
    });
}

// ⚠️ Примечание: trait_variant НЕ включает динамическую диспетчеризацию.
// Порождаемый трейт по-прежнему возвращает impl Future, поэтому
// dyn SendDataStore несовместим с dyn. Для динамической диспетчеризации
// нужна ручная упаковка (Box::pin, см. выше) или крейт async-trait.
```

### Краткая справка: асинхронные трейты

| Подход | Статическая диспетчеризация | Динамическая диспетчеризация | Send | Накладные расходы на синтаксис |
|----------|:---:|:---:|:---:|---|
| `async fn` в трейте | ✅ | ❌ | Неявно | Нет |
| `trait_variant` | ✅ | ❌ | Явно | `#[trait_variant::make]` |
| Ручной `Box::pin` | ✅ | ✅ | Явно | Высокие |
| Крейт `async-trait` | ✅ | ✅ | `#[async_trait]` | Средние, процедурный макрос |

> **Рекомендация:** в новом коде (Rust 1.75+) применяйте асинхронные трейты языка. Добавляйте `trait_variant`, когда для `spawn` нужны ограничения `Send`. Для `dyn` применяйте ручной `Box::pin` или крейт `async-trait`. Встроенный подход не даёт накладных расходов при статической диспетчеризации.

### Асинхронные замыкания (Rust 1.85+)

С Rust 1.85 стабильны асинхронные замыкания. Такое замыкание захватывает окружение и возвращает фьючер:

```rust
// До 1.85: неудобный обход
let urls = vec!["https://a.com", "https://b.com"];
let fetchers: Vec<_> = urls.iter().map(|url| {
    let url = url.to_string();
    // Возвращает обычное замыкание, которое возвращает асинхронный блок
    move || async move { reqwest::get(&url).await }
}).collect();

// С 1.85 асинхронные замыкания работают напрямую
let fetchers: Vec<_> = urls.iter().map(|url| {
    async move || { reqwest::get(url).await }
    // ↑ Асинхронное замыкание: захватывает url и возвращает Future
}).collect();
```

Асинхронные замыкания реализуют новые трейты `AsyncFn`, `AsyncFnMut` и `AsyncFnOnce`. Они повторяют `Fn`, `FnMut` и `FnOnce`:

```rust
// Обобщённая функция, принимающая асинхронное замыкание
async fn retry<F>(max: usize, f: F) -> Result<String, Error>
where
    F: AsyncFn() -> Result<String, Error>,
{
    for _ in 0..max {
        if let Ok(val) = f().await {
            return Ok(val);
        }
    }
    f().await
}
```

> **При переходе:** если в коде есть `Fn() -> impl Future<Output = T>`, рассмотрите замену на `AsyncFn() -> T`. Подпись станет проще.

<details>
<summary><strong>🏋️ Упражнение: трейт асинхронного сервиса</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** спроектируйте трейт `Cache` с асинхронными методами `get` и `set`. Сделайте две реализации. Первая применяет `HashMap` в памяти. Вторая имитирует Redis и применяет `tokio::time::sleep` для задержки сети. Напишите обобщённую функцию, которая работает с обеими реализациями.

<details>
<summary>🔑 Решение</summary>

```rust
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;
use tokio::time::{sleep, Duration};

trait Cache {
    async fn get(&self, key: &str) -> Option<String>;
    async fn set(&self, key: &str, value: String);
}

// --- Реализация в памяти ---
struct MemoryCache {
    store: Mutex<HashMap<String, String>>,
}

impl MemoryCache {
    fn new() -> Self {
        MemoryCache {
            store: Mutex::new(HashMap::new()),
        }
    }
}

impl Cache for MemoryCache {
    async fn get(&self, key: &str) -> Option<String> {
        self.store.lock().await.get(key).cloned()
    }

    async fn set(&self, key: &str, value: String) {
        self.store.lock().await.insert(key.to_string(), value);
    }
}

// --- Имитация Redis ---
struct RedisCache {
    store: Mutex<HashMap<String, String>>,
    latency: Duration,
}

impl RedisCache {
    fn new(latency_ms: u64) -> Self {
        RedisCache {
            store: Mutex::new(HashMap::new()),
            latency: Duration::from_millis(latency_ms),
        }
    }
}

impl Cache for RedisCache {
    async fn get(&self, key: &str) -> Option<String> {
        sleep(self.latency).await; // Имитируем сетевой обмен
        self.store.lock().await.get(key).cloned()
    }

    async fn set(&self, key: &str, value: String) {
        sleep(self.latency).await;
        self.store.lock().await.insert(key.to_string(), value);
    }
}

// --- Обобщённая функция для любого Cache ---
async fn cache_demo<C: Cache>(cache: &C, label: &str) {
    cache.set("greeting", "Hello, async!".into()).await;
    let val = cache.get("greeting").await;
    println!("[{label}] greeting = {val:?}");
}

#[tokio::main]
async fn main() {
    let mem = MemoryCache::new();
    cache_demo(&mem, "memory").await;

    let redis = RedisCache::new(50);
    cache_demo(&redis, "redis").await;
}
```

**Главное:** одна обобщённая функция работает с обеими реализациями через статическую диспетчеризацию. Упаковки и лишних выделений памяти нет. Если такие фьючеры нужно запускать в многопоточной среде, добавьте `trait_variant::make(SendCache: Send)` и получите ограничения `Send`. Для динамической диспетчеризации применяйте ручной `Box::pin` или крейт `async-trait`.

</details>
</details>

> **Главное — асинхронные трейты**
> - С Rust 1.75 метод `async fn` можно писать прямо в трейте, без крейта `#[async_trait]`
> - `trait_variant::make` сам создаёт вариант с `Send` для запуска задач; только статическая диспетчеризация
> - Асинхронные замыкания `async Fn()` стабильны с 1.85. Применяйте их для обратных вызовов и промежуточных слоёв
> - В коде с жёсткими требованиями к быстродействию предпочитайте статическую диспетчеризацию `dyn`

> **См. также:** [глава 13 — промышленные приёмы](ch13-production-patterns.md) разбирает трейт `Service` из Tower. [Глава 6 — фьючеры вручную](ch06-building-futures-by-hand.md) показывает ручные реализации трейтов.

***
