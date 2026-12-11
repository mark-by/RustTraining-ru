# 5. Что скрывает конечный автомат 🟢

> **Что вы изучите:**
> - Как компилятор превращает `async fn` в конечный автомат на основе перечисления
> - Сравнение исходного кода и порождённых состояний
> - Почему большие массивы в стеке внутри `async fn` увеличивают размер фьючера
> - Оптимизацию уничтожения: значение уничтожают сразу, когда оно больше не нужно

## Что порождает компилятор

Компилятор превращает последовательный на вид код `async fn` в конечный автомат на основе перечисления. Понимание этого превращения объясняет быстродействие асинхронного Rust и многие его особенности.

### Сравнение: async fn и конечный автомат

```rust
// Что вы пишете:
async fn fetch_two_pages() -> String {
    let page1 = http_get("https://example.com/a").await;
    let page2 = http_get("https://example.com/b").await;
    format!("{page1}\n{page2}")
}
```

Компилятор порождает примерно такое:

```rust
enum FetchTwoPagesStateMachine {
    // Состояние 0: готовимся вызвать http_get для page1
    Start,

    // Состояние 1: ждём page1 и храним фьючер
    WaitingPage1 {
        fut1: HttpGetFuture,
    },

    // Состояние 2: page1 получена, ждём page2
    WaitingPage2 {
        page1: String,
        fut2: HttpGetFuture,
    },

    // Конечное состояние
    Complete,
}

impl Future for FetchTwoPagesStateMachine {
    type Output = String;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<String> {
        loop {
            match self.as_mut().get_mut() {
                Self::Start => {
                    let fut1 = http_get("https://example.com/a");
                    *self.as_mut().get_mut() = Self::WaitingPage1 { fut1 };
                }
                Self::WaitingPage1 { fut1 } => {
                    let page1 = match Pin::new(fut1).poll(cx) {
                        Poll::Ready(v) => v,
                        Poll::Pending => return Poll::Pending,
                    };
                    let fut2 = http_get("https://example.com/b");
                    *self.as_mut().get_mut() = Self::WaitingPage2 { page1, fut2 };
                }
                Self::WaitingPage2 { page1, fut2 } => {
                    let page2 = match Pin::new(fut2).poll(cx) {
                        Poll::Ready(v) => v,
                        Poll::Pending => return Poll::Pending,
                    };
                    let result = format!("{page1}\n{page2}");
                    *self.as_mut().get_mut() = Self::Complete;
                    return Poll::Ready(result);
                }
                Self::Complete => panic!("polled after completion"),
            }
        }
    }
}
```

> **Примечание:** это *условная* схема. Настоящий компилятор применяет `unsafe`-проекции закрепления. Вызовы `get_mut()` здесь требуют `Unpin`, а асинхронные автоматы имеют `!Unpin`. Цель примера — показать переходы состояний, а не дать компилируемый код.

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> WaitingPage1: создаём фьючер http_get №1
    WaitingPage1 --> WaitingPage1: poll() → Pending
    WaitingPage1 --> WaitingPage2: poll() → Ready(page1)
    WaitingPage2 --> WaitingPage2: poll() → Pending
    WaitingPage2 --> Complete: poll() → Ready(page2)
    Complete --> [*]: возврат format!("{page1}\\n{page2}")
```

> **Содержимое состояний:**
> - **WaitingPage1** — хранит `fut1: HttpGetFuture`; память под `page2` ещё не выделена
> - **WaitingPage2** — хранит `page1: String` и `fut2: HttpGetFuture`; `fut1` уже уничтожен

### Почему это важно для быстродействия

**Нет накладных расходов.** Автомат — перечисление в стеке. Отдельного выделения памяти в куче, сборщика мусора и упаковки нет. Исключение — явный вызов `Box::pin()`.

**Размер.** Размер перечисления равен размеру самого большого варианта. Каждая точка `.await` создаёт новый вариант. Отсюда следствие:

```rust
async fn small() {
    let a: u8 = 0;
    yield_now().await;
    let b: u8 = 0;
    yield_now().await;
}
// Размер ≈ max(size_of(u8), size_of(u8)) + дискриминант + размеры фьючеров
//      ≈ мало

async fn big() {
    let buf: [u8; 1_000_000] = [0; 1_000_000]; // 1 МБ в стеке
    some_io().await;
    process(&buf);
}
// Размер ≈ 1 МБ + размеры вложенных фьючеров
// ⚠️ Не размещайте большие буферы в стеке асинхронной функции.
// Применяйте Vec<u8> или Box<[u8]>.
```

**Оптимизация уничтожения.** При переходе автомат уничтожает значения, которые больше не нужны. В примере выше `fut1` уничтожают при переходе из `WaitingPage1` в `WaitingPage2`. Компилятор вставляет уничтожение сам.

> **Практическое правило:** большие массивы в стеке внутри `async fn` увеличивают размер фьючера. При переполнении стека в асинхронном коде ищите большие массивы и глубоко вложенные фьючеры. При необходимости размещайте вложенные фьючеры в куче через `Box::pin()`.

### Упражнение: предскажите конечный автомат

<details>
<summary>🏋️ Упражнение (нажмите, чтобы раскрыть)</summary>

**Задача:** по этой асинхронной функции нарисуйте автомат, который породит компилятор. Сколько в нём состояний (вариантов перечисления)? Какие значения хранит каждое состояние?

```rust
async fn pipeline(url: &str) -> Result<usize, Error> {
    let response = fetch(url).await?;
    let body = response.text().await?;
    let parsed = parse(body).await?;
    Ok(parsed.len())
}
```

<details>
<summary>🔑 Решение</summary>

Пять состояний.

1. **Start** — хранит `url`
2. **WaitingFetch** — хранит `url` и фьючер `fetch`
3. **WaitingText** — хранит `response` и фьючер `text()`
4. **WaitingParse** — хранит `body` и фьючер `parse`
5. **Done** — вернул `Ok(parsed.len())`

Каждая точка `.await` создаёт точку приостановки, то есть новый вариант перечисления. Оператор `?` добавляет ранний выход, но не добавляет состояний. Он лишь проверяет значение `Poll::Ready` через `match`.

</details>
</details>

> **Главное — что скрывает конечный автомат**
> - `async fn` компилируется в перечисление с одним вариантом на каждую точку `.await`
> - **Размер** фьючера равен размеру самого большого варианта. Большие значения в стеке его увеличивают
> - Компилятор сам вставляет **уничтожение** значений при переходах состояний
> - Когда размер фьючера становится проблемой, применяйте `Box::pin()` или размещение в куче

> **См. также:** [глава 4 — Pin и Unpin](ch04-pin-and-unpin.md) объясняет, почему порождённое перечисление требует закрепления. [Глава 6 — фьючеры вручную](ch06-building-futures-by-hand.md) показывает, как строить такие автоматы самому.

***
