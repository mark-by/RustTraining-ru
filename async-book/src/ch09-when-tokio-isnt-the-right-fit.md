# 9. Когда tokio не подходит 🟡

> **Что вы изучите:**
> - Проблему `'static`: когда из-за `tokio::spawn` приходится всюду применять `Arc`
> - `LocalSet` для фьючеров `!Send`
> - `FuturesUnordered` для одновременности с заимствованием, без `spawn`
> - `JoinSet` для управляемых групп задач
> - Как писать библиотеки без привязки к среде исполнения

```mermaid
graph TD
    START["Нужны одновременные фьючеры?"] --> STATIC{"Фьючеры могут быть 'static?"}
    STATIC -->|Да| SEND{"Фьючеры реализуют Send?"}
    STATIC -->|Нет| FU["FuturesUnordered<br/>Работает в текущей задаче"]
    SEND -->|Да| SPAWN["tokio::spawn<br/>Многопоточный режим"]
    SEND -->|Нет| LOCAL["LocalSet<br/>Однопоточный режим"]
    SPAWN --> MANAGE{"Нужно отслеживать задачи<br/>или отменять их?"}
    MANAGE -->|Да| JOINSET["JoinSet / TaskTracker"]
    MANAGE -->|Нет| HANDLE["JoinHandle"]

    style START fill:#f5f5f5,stroke:#333,color:#000
    style FU fill:#d4efdf,stroke:#27ae60,color:#000
    style SPAWN fill:#e8f4f8,stroke:#2980b9,color:#000
    style LOCAL fill:#fef9e7,stroke:#f39c12,color:#000
    style JOINSET fill:#e8daef,stroke:#8e44ad,color:#000
    style HANDLE fill:#e8f4f8,stroke:#2980b9,color:#000
```

## Проблема фьючеров 'static

`spawn` в tokio требует фьючеры `'static`. Поэтому нельзя заимствовать локальные данные в запущенных задачах:

```rust
async fn process_items(items: &[String]) {
    // ❌ Так нельзя: items заимствована, а нужен 'static
    // for item in items {
    //     tokio::spawn(async {
    //         process(item).await;
    //     });
    // }

    // 😐 Обход 1: клонируем всё
    for item in items {
        let item = item.clone();
        tokio::spawn(async move {
            process(&item).await;
        });
    }

    // 😐 Обход 2: применяем Arc
    let items = Arc::new(items.to_vec());
    for i in 0..items.len() {
        let items = Arc::clone(&items);
        tokio::spawn(async move {
            process(&items[i]).await;
        });
    }
}
```

Это неудобно. В Go можно написать `go func() { use(item) }` с замыканием. В Rust система владения заставляет думать о том, кому принадлежат данные и как долго они живут.

### Замены `tokio::spawn`

Не каждая задача требует `spawn`. Три инструмента решают три *разные* проблемы:

```rust
// 1. FuturesUnordered: полностью обходится без 'static и без spawn
use futures::stream::{FuturesUnordered, StreamExt};

async fn process_items(items: &[String]) {
    let futures: FuturesUnordered<_> = items
        .iter()
        .map(|item| async move {
            // ✅ item заимствуется: spawn и 'static не нужны
            process(item).await
        })
        .collect();

    // Доводим все фьючеры до завершения
    futures.for_each(|result| async move {
        println!("Result: {result:?}");
    }).await;
}

// 2. tokio::task::LocalSet: выполняем фьючеры !Send в текущем потоке.
//    ⚠️ Требование 'static остаётся: решается Send, а не 'static.
use tokio::task::LocalSet;

let local_set = LocalSet::new();
local_set.run_until(async {
    tokio::task::spawn_local(async {
        // Здесь можно применять Rc, Cell и другие типы !Send
        let rc = std::rc::Rc::new(42);
        println!("{rc}");
    }).await.unwrap();
}).await;

// 3. JoinSet из tokio 1.21+: управляемый набор задач.
//    ⚠️ Требования 'static и Send остаются. Решается *управление*
//    задачами, а не проблема 'static. Инструмент полезен для
//    отслеживания, отмены и ожидания динамической группы задач.
use tokio::task::JoinSet;

async fn with_joinset() {
    let mut set = JoinSet::new();

    for i in 0..10 {
        // i реализует Copy и перемещается в замыкание, поэтому уже 'static.
        // Для заимствованных данных всё равно нужны Arc или клонирование.
        set.spawn(async move {
            tokio::time::sleep(Duration::from_millis(100)).await;
            i * 2
        });
    }

    while let Some(result) = set.join_next().await {
        println!("Task completed: {:?}", result.unwrap());
    }
}
```

> **Какой инструмент решает какую проблему?**
>
> | Ограничение | Инструмент | Обходится без `'static`? | Обходится без `Send`? |
> |---|---|---|---|
> | Фьючеры не могут быть `'static` | `FuturesUnordered` | ✅ Да | ✅ Да |
> | Фьючеры `'static`, но `!Send` | `LocalSet` | ❌ Нет | ✅ Да |
> | Нужно отслеживать задачи или отменять их | `JoinSet` | ❌ Нет | ❌ Нет |

### Лёгкие среды для библиотек

Если вы пишете библиотеку, не навязывайте пользователям tokio:

```rust
// ❌ ПЛОХО: библиотека навязывает tokio
pub async fn my_lib_function() {
    tokio::time::sleep(Duration::from_secs(1)).await;
    // Теперь пользователи обязаны применять tokio
}

// ✅ ХОРОШО: библиотека не зависит от среды
pub async fn my_lib_function() {
    // Применяем только типы из std::future и крейта futures
    do_computation().await;
}

// ✅ ХОРОШО: принимаем обобщённый фьючер для операций ввода-вывода
pub async fn fetch_with_retry<F, Fut, T, E>(
    operation: F,
    max_retries: usize,
) -> Result<T, E>
where
    F: Fn() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    for attempt in 0..max_retries {
        match operation().await {
            Ok(val) => return Ok(val),
            Err(e) if attempt == max_retries - 1 => return Err(e),
            Err(_) => continue,
        }
    }
    unreachable!()
}
```

> **Правило:** библиотеки должны зависеть от крейта `futures`, а не от `tokio`. Приложения зависят от `tokio` или другой выбранной среды. Так экосистема остаётся совместимой.

<details>
<summary><strong>🏋️ Упражнение: FuturesUnordered и spawn</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите одну функцию двумя способами. Первый способ применяет `tokio::spawn` с требованием `'static`. Второй применяет `FuturesUnordered` с заимствованием данных. Функция принимает `&[String]` и возвращает длину каждой строки после имитации асинхронного поиска.

Сравните: какому способу нужен `.clone()`? Какой может заимствовать исходный срез?

<details>
<summary>🔑 Решение</summary>

```rust
use futures::stream::{FuturesUnordered, StreamExt};
use tokio::time::{sleep, Duration};

// Версия 1: tokio::spawn требует 'static и клонирования
async fn lengths_with_spawn(items: &[String]) -> Vec<usize> {
    let mut handles = Vec::new();
    for item in items {
        let owned = item.clone(); // Клонирование обязательно: spawn требует 'static
        handles.push(tokio::spawn(async move {
            sleep(Duration::from_millis(10)).await;
            owned.len()
        }));
    }

    let mut results = Vec::new();
    for handle in handles {
        results.push(handle.await.unwrap());
    }
    results
}

// Версия 2: FuturesUnordered заимствует данные, клонирование не нужно
async fn lengths_without_spawn(items: &[String]) -> Vec<usize> {
    let futures: FuturesUnordered<_> = items
        .iter()
        .map(|item| async move {
            sleep(Duration::from_millis(10)).await;
            item.len() // ✅ Заимствует item: клонирование не нужно
        })
        .collect();

    futures.collect().await
}

#[tokio::test]
async fn test_both_versions() {
    let items = vec!["hello".into(), "world".into(), "rust".into()];

    let v1 = lengths_with_spawn(&items).await;
    // v1 сохраняет порядок вставки: ожидание идёт последовательно

    let mut v2 = lengths_without_spawn(&items).await;
    v2.sort(); // FuturesUnordered возвращает результаты в порядке завершения

    assert_eq!(v1, vec![5, 5, 4]);
    assert_eq!(v2, vec![4, 5, 5]);
}
```

**Главное:** `FuturesUnordered` обходится без `'static`, потому что все фьючеры работают в текущей задаче и не переходят между потоками. Цена решения: все фьючеры делят одну задачу. Если один заблокируется, остальные остановятся. Для вычислений, которые должны идти в отдельных потоках, применяйте `spawn`.

</details>
</details>

> **Главное — когда tokio не подходит**
> - `FuturesUnordered` выполняет фьючеры одновременно в текущей задаче без требования `'static`
> - `LocalSet` позволяет применять фьючеры `!Send` в однопоточном исполнителе
> - `JoinSet` из tokio 1.21+ даёт управляемые группы задач с автоматической очисткой
> - Библиотекам нужны только `std::future::Future` и крейт `futures`, без прямой зависимости от tokio

> **См. также:** [глава 8 — tokio подробно](ch08-tokio-deep-dive.md) объясняет, когда `spawn` подходит. [Глава 11 — потоки данных](ch11-streams-and-asynciterator.md) показывает `buffer_unordered()` как ещё один ограничитель одновременности.

***
