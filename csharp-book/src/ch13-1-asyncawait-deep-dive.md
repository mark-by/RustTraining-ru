## Асинхронное программирование: Task в C# и Future в Rust

> **Что вы изучите:** ленивый `Future` в Rust и нетерпеливый `Task` в C#, модель исполнителя (tokio),
> отмену через `Drop` и `select!` вместо `CancellationToken`, а также рабочие приёмы для параллельных запросов.
>
> **Сложность:** 🔴 Продвинутый уровень

Разработчик на C# хорошо знает `async` и `await`. Rust использует те же ключевые слова, но
с совсем другой моделью выполнения.

### Модель исполнителя

```csharp
// C#: среда выполнения сама даёт пул потоков и планировщик задач
// async/await работает сразу, без дополнительной настройки
public async Task<string> FetchDataAsync(string url)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url);  // Планируется пулом потоков .NET
}
// .NET управляет пулом потоков, планированием задач и контекстом синхронизации
```

```rust
// Rust: встроенной асинхронной среды выполнения нет. Исполнителя выбираете вы.
// Самый популярный это tokio.
async fn fetch_data(url: &str) -> Result<String, reqwest::Error> {
    let body = reqwest::get(url).await?.text().await?;
    Ok(body)
}

// Для выполнения асинхронного кода НУЖНА среда выполнения:
#[tokio::main]  // Этот макрос настраивает среду tokio
async fn main() {
    let data = fetch_data("https://example.com").await.unwrap();
    println!("{}", &data[..100]);
}
```

### Future и Task

| | `Task<T>` в C# | `Future<Output = T>` в Rust |
|---|---|---|
| **Выполнение** | Начинается сразу при создании | **Ленивый**: ничего не делает до `.await` |
| **Среда выполнения** | Встроенная, пул потоков CLR | Внешняя: tokio, async-std и прочие |
| **Отмена** | `CancellationToken` | Уничтожение `Future` или `tokio::select!` |
| **Конечный автомат** | Создаёт компилятор | Создаёт компилятор |
| **Размер** | В куче | На стеке, пока не упакован |

```rust
// ВАЖНО: фьючеры в Rust ленивы!
async fn compute() -> i32 { println!("Computing!"); 42 }

let future = compute();  // Ничего не напечатано! Фьючер ещё не опрашивался.
let result = future.await; // Теперь "Computing!" напечатано
```

```csharp
// Задачи в C# начинаются сразу!
var task = ComputeAsync();  // "Computing!" напечатано сразу
var result = await task;    // Здесь только ожидание завершения
```

### Отмена: CancellationToken и Drop с select!

```csharp
// C#: кооперативная отмена через CancellationToken
public async Task ProcessAsync(CancellationToken ct)
{
    while (!ct.IsCancellationRequested)
    {
        await Task.Delay(1000, ct);  // Даёт исключение при отмене
        DoWork();
    }
}

var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
await ProcessAsync(cts.Token);
```

```rust
// Rust: отмена через уничтожение фьючера или через tokio::select!
use tokio::time::{sleep, Duration};

async fn process() {
    loop {
        sleep(Duration::from_secs(1)).await;
        do_work();
    }
}

// Приём тайм-аута через select!
async fn run_with_timeout() {
    tokio::select! {
        _ = process() => { println!("Completed"); }
        _ = sleep(Duration::from_secs(5)) => { println!("Timed out!"); }
    }
    // Когда select! выбирает ветвь тайм-аута, фьючер process() УНИЧТОЖАЕТСЯ,
    // очистка происходит сама, CancellationToken не нужен
}
```

### Рабочий приём: параллельные запросы с тайм-аутом

```csharp
// C#: параллельные HTTP-запросы с тайм-аутом
public async Task<string[]> FetchAllAsync(string[] urls, CancellationToken ct)
{
    var tasks = urls.Select(url => httpClient.GetStringAsync(url, ct));
    return await Task.WhenAll(tasks);
}
```

```rust
// Rust: параллельные запросы через tokio::join! или futures::join_all
use futures::future::join_all;

async fn fetch_all(urls: &[&str]) -> Vec<Result<String, reqwest::Error>> {
    let futures = urls.iter().map(|url| reqwest::get(*url));
    let responses = join_all(futures).await;

    let mut results = Vec::new();
    for resp in responses {
        results.push(resp?.text().await);
    }
    results
}

// С тайм-аутом:
async fn fetch_all_with_timeout(urls: &[&str]) -> Result<Vec<String>, &'static str> {
    tokio::time::timeout(
        Duration::from_secs(10),
        async {
            let futures: Vec<_> = urls.iter()
                .map(|url| async { reqwest::get(*url).await?.text().await })
                .collect();
            let results = join_all(futures).await;
            results.into_iter().collect::<Result<Vec<_>, _>>()
        }
    )
    .await
    .map_err(|_| "Request timed out")?
    .map_err(|_| "Request failed")
}
```

<details>
<summary><strong>🏋️ Упражнение: асинхронный приём тайм-аута</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: напишите асинхронную функцию, которая запрашивает два адреса параллельно, возвращает
ответ того, кто ответил первым, и отменяет второй. В C# это `Task.WhenAny`.

<details>
<summary>🔑 Решение</summary>

```rust
use tokio::time::{sleep, Duration};

// Имитация асинхронного запроса
async fn fetch(url: &str, delay_ms: u64) -> String {
    sleep(Duration::from_millis(delay_ms)).await;
    format!("Response from {url}")
}

async fn fetch_first(url1: &str, url2: &str) -> String {
    tokio::select! {
        result = fetch(url1, 200) => {
            println!("URL 1 won");
            result
        }
        result = fetch(url2, 500) => {
            println!("URL 2 won");
            result
        }
    }
    // Фьючер проигравшей ветви уничтожается автоматически, то есть отменяется
}

#[tokio::main]
async fn main() {
    let result = fetch_first("https://fast.api", "https://slow.api").await;
    println!("{result}");
}
```

**Главное**: `tokio::select!` это аналог `Task.WhenAny`: он запускает несколько фьючеров
наперегонки, завершается по первому и уничтожает, то есть отменяет, остальные.

</details>
</details>

### Запуск независимых задач через `tokio::spawn`

В C# `Task.Run` запускает работу независимо от вызывающего. Аналог в Rust это `tokio::spawn`:

```rust
use tokio::task;

async fn background_work() {
    // Работает независимо, даже если фьючер вызывающего уничтожат
    let handle = task::spawn(async {
        tokio::time::sleep(Duration::from_secs(2)).await;
        42
    });

    // Делаем другую работу, пока запущенная задача выполняется...
    println!("Doing other work");

    // Ждём результат, когда он нужен
    let result = handle.await.unwrap(); // 42
}
```

```csharp
// Аналог в C#
var task = Task.Run(async () => {
    await Task.Delay(2000);
    return 42;
});
// Делаем другую работу...
var result = await task;
```

**Главное отличие**: обычный блок `async {}` ленивый, он ничего не делает до `await`.
`tokio::spawn` сразу запускает его в среде выполнения, как `Task.Run` в C#.

### Pin: зачем в асинхронном Rust есть понятие, которого нет в C#

Разработчик на C# с `Pin` не встречается: сборщик мусора в CLR свободно перемещает объекты
и сам обновляет все ссылки. В Rust сборщика мусора нет. Когда компилятор превращает `async fn`
в конечный автомат, эта структура может содержать внутренние указатели на свои же поля.
Перемещение структуры сделало бы такие указатели негодными.

`Pin<T>` это обёртка со смыслом: **«это значение не будет перемещено в памяти»**.

```rust
// Pin встречается в таких местах:
trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
    //           ^^^^^^^^^^^^^^ закреплено: внутренние ссылки остаются годными
}

// Возврат упакованного фьючера из трейта:
fn make_future() -> Pin<Box<dyn Future<Output = i32> + Send>> {
    Box::pin(async { 42 })
}
```

**На практике `Pin` вы почти никогда не пишете сами.** Синтаксис `async fn` и `.await`
делает это за вас. Встретить `Pin` можно только в трёх местах:
- в сообщениях компилятора, следуйте предложению
- в `tokio::select!`, применяйте макрос `pin!()`
- в методах трейтов, возвращающих `dyn Future`, применяйте `Box::pin(async { ... })`

> **Нужен подробный разбор?** Парный курс [Async Rust Training](../../async-book/src/ch04-pin-and-unpin.md)
> полностью описывает `Pin`, `Unpin`, структуры со ссылками на себя и структурное закрепление.

***
