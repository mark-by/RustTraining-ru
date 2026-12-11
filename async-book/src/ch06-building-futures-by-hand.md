# 6. Фьючеры вручную 🟡

> **Что вы изучите:**
> - Реализацию `TimerFuture` с пробуждением из потока
> - Комбинатор `Join`: два фьючера одновременно
> - Комбинатор `Select`: гонка двух фьючеров
> - Как комбинаторы складываются: фьючеры на всех уровнях

## Простой таймер

Теперь напишем настоящие полезные фьючеры с нуля. Это закрепит теорию из глав 2–5.

### TimerFuture: полный пример

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Waker};
use std::thread;
use std::time::{Duration, Instant};

pub struct TimerFuture {
    shared_state: Arc<Mutex<SharedState>>,
}

struct SharedState {
    completed: bool,
    waker: Option<Waker>,
}

impl TimerFuture {
    pub fn new(duration: Duration) -> Self {
        let shared_state = Arc::new(Mutex::new(SharedState {
            completed: false,
            waker: None,
        }));

        // Запускаем поток, который ставит completed = true через заданное время
        let thread_shared_state = Arc::clone(&shared_state);
        thread::spawn(move || {
            thread::sleep(duration);
            let mut state = thread_shared_state.lock().unwrap();
            state.completed = true;
            if let Some(waker) = state.waker.take() {
                waker.wake(); // Уведомляем исполнитель
            }
        });

        TimerFuture { shared_state }
    }
}

impl Future for TimerFuture {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut state = self.shared_state.lock().unwrap();
        if state.completed {
            Poll::Ready(())
        } else {
            // Сохраняем Waker: поток таймера через него разбудит фьючер.
            // ВАЖНО: всегда обновляйте Waker. Исполнитель мог заменить
            // его между опросами.
            state.waker = Some(cx.waker().clone());
            Poll::Pending
        }
    }
}

// Применение:
// async fn example() {
//     println!("Starting timer...");
//     TimerFuture::new(Duration::from_secs(2)).await;
//     println!("Timer done!");
// }
//
// ⚠️ Каждый таймер создаёт поток ОС. Для обучения это допустимо.
// В рабочем коде применяйте `tokio::time::sleep`: его обслуживает
// общее колесо таймеров, дополнительные потоки не нужны.
```

### Join: два фьючера одновременно

`Join` опрашивает два фьючера и завершается, когда завершились *оба*. Так устроен `tokio::join!`:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

/// Опрашивает два фьючера и возвращает оба результата кортежем
pub struct Join<A, B>
where
    A: Future,
    B: Future,
{
    a: MaybeDone<A>,
    b: MaybeDone<B>,
}

enum MaybeDone<F: Future> {
    Pending(F),
    Done(F::Output),
    Taken, // Результат уже забран
}

// MaybeDone<F> хранит F::Output. Компилятор не может доказать Unpin
// для F::Output, даже когда F: Unpin. Join применяют только с
// Unpin-фьючерами и не проецируют закрепление в поля. Поэтому ручная
// реализация Unpin безопасна и разрешает вызов self.get_mut() в poll().
impl<A: Future + Unpin, B: Future + Unpin> Unpin for Join<A, B> {}

impl<A, B> Join<A, B>
where
    A: Future,
    B: Future,
{
    pub fn new(a: A, b: B) -> Self {
        Join {
            a: MaybeDone::Pending(a),
            b: MaybeDone::Pending(b),
        }
    }
}

impl<A, B> Future for Join<A, B>
where
    A: Future + Unpin,
    B: Future + Unpin,
{
    type Output = (A::Output, B::Output);

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.get_mut();

        // Опрашиваем A, если он не завершён
        if let MaybeDone::Pending(ref mut fut) = this.a {
            if let Poll::Ready(val) = Pin::new(fut).poll(cx) {
                this.a = MaybeDone::Done(val);
            }
        }

        // Опрашиваем B, если он не завершён
        if let MaybeDone::Pending(ref mut fut) = this.b {
            if let Poll::Ready(val) = Pin::new(fut).poll(cx) {
                this.b = MaybeDone::Done(val);
            }
        }

        // Оба готовы?
        match (&this.a, &this.b) {
            (MaybeDone::Done(_), MaybeDone::Done(_)) => {
                // Забираем оба результата
                let a_val = match std::mem::replace(&mut this.a, MaybeDone::Taken) {
                    MaybeDone::Done(v) => v,
                    _ => unreachable!(),
                };
                let b_val = match std::mem::replace(&mut this.b, MaybeDone::Taken) {
                    MaybeDone::Done(v) => v,
                    _ => unreachable!(),
                };
                Poll::Ready((a_val, b_val))
            }
            _ => Poll::Pending, // Хотя бы один ещё не готов
        }
    }
}

// Применение: асинхронные блоки имеют !Unpin, поэтому их
// оборачивают в Box::pin.
// let (page1, page2) = Join::new(
//     Box::pin(http_get("https://example.com/a")),
//     Box::pin(http_get("https://example.com/b")),
// ).await;
// Оба запроса выполняются одновременно.
```

> **Главное:** «одновременно» здесь означает *поочерёдную работу в одном потоке*. `Join` не создаёт потоки. Он опрашивает оба фьючера в одном вызове `poll()`. Это кооперативная многозадачность, а не распараллеливание.

```mermaid
graph LR
    subgraph "Комбинаторы фьючеров"
        direction TB
        TIMER["TimerFuture<br/>Один фьючер, пробуждение по таймеру"]
        JOIN["Join&lt;A, B&gt;<br/>Ждёт ОБА"]
        SELECT["Select&lt;A, B&gt;<br/>Ждёт ПЕРВЫЙ"]
        RETRY["RetryFuture<br/>Повтор при ошибке"]
    end

    TIMER --> JOIN
    TIMER --> SELECT
    SELECT --> RETRY

    style TIMER fill:#d4efdf,stroke:#27ae60,color:#000
    style JOIN fill:#e8f4f8,stroke:#2980b9,color:#000
    style SELECT fill:#fef9e7,stroke:#f39c12,color:#000
    style RETRY fill:#fadbd8,stroke:#e74c3c,color:#000
```

### Select: гонка двух фьючеров

`Select` завершается, когда завершился *любой* из фьючеров. Второй уничтожают:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

pub enum Either<A, B> {
    Left(A),
    Right(B),
}

/// Возвращает первый завершившийся фьючер, второй уничтожает
pub struct Select<A, B> {
    a: A,
    b: B,
}

impl<A, B> Select<A, B> {
    pub fn new(a: A, b: B) -> Self {
        Select { a, b }
    }
}

impl<A, B> Future for Select<A, B>
where
    A: Future + Unpin,
    B: Future + Unpin,
{
    type Output = Either<A::Output, B::Output>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Сначала опрашиваем A
        if let Poll::Ready(val) = Pin::new(&mut self.a).poll(cx) {
            return Poll::Ready(Either::Left(val));
        }

        // Затем опрашиваем B
        if let Poll::Ready(val) = Pin::new(&mut self.b).poll(cx) {
            return Poll::Ready(Either::Right(val));
        }

        Poll::Pending
    }
}

// Применение с таймаутом:
// match Select::new(http_get(url), TimerFuture::new(timeout)).await {
//     Either::Left(response) => println!("Got response: {}", response),
//     Either::Right(()) => println!("Request timed out!"),
// }
```

> **О справедливости:** наш `Select` всегда опрашивает A первым. Если готовы оба фьючера, побеждает A. Макрос `select!` в tokio выбирает порядок опроса случайно, чтобы один фьючер не получал постоянное преимущество.

<details>
<summary><strong>🏋️ Упражнение: постройте RetryFuture</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** постройте `RetryFuture<F, Fut>`. Он принимает замыкание `F: Fn() -> Fut` и повторяет попытку до N раз, если внутренний фьючер вернул `Err`. Результат — первый `Ok` или последний `Err`.

*Подсказка:* понадобятся состояния «попытка выполняется» и «попытки исчерпаны».

<details>
<summary>🔑 Решение</summary>

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

pub struct RetryFuture<F, Fut, T, E>
where
    F: Fn() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    factory: F,
    current: Option<Pin<Box<Fut>>>,
    remaining: usize,
    last_error: Option<E>,
}

impl<F, Fut, T, E> RetryFuture<F, Fut, T, E>
where
    F: Fn() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    pub fn new(max_attempts: usize, factory: F) -> Self {
        let current = Some(Box::pin((factory)()));
        RetryFuture {
            factory,
            current,
            remaining: max_attempts.saturating_sub(1),
            last_error: None,
        }
    }
}

impl<F, Fut, T, E> Future for RetryFuture<F, Fut, T, E>
where
    F: Fn() -> Fut + Unpin,
    Fut: Future<Output = Result<T, E>>,
    E: Unpin,
{
    type Output = Result<T, E>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Pin<Box<Fut>> всегда Unpin. Поэтому структура Unpin, когда
        // Unpin реализуют F и E. Это позволяет безопасно вызывать
        // get_mut() без unsafe.
        loop {
            if let Some(ref mut fut) = self.current {
                match fut.as_mut().poll(cx) {
                    Poll::Ready(Ok(val)) => return Poll::Ready(Ok(val)),
                    Poll::Ready(Err(e)) => {
                        self.last_error = Some(e);
                        if self.remaining > 0 {
                            self.remaining -= 1;
                            self.current = Some(Box::pin((self.factory)()));
                            // Сразу опрашиваем новый фьючер в следующей итерации
                        } else {
                            return Poll::Ready(Err(self.last_error.take().unwrap()));
                        }
                    }
                    Poll::Pending => return Poll::Pending,
                }
            } else {
                return Poll::Ready(Err(self.last_error.take().unwrap()));
            }
        }
    }
}

// Применение:
// let result = RetryFuture::new(3, || async {
//     http_get("https://flaky-server.com/api").await
// }).await;
```

**Главное:** фьючер повтора сам является конечным автоматом. Он хранит текущую попытку и создаёт новые внутренние фьючеры при ошибке. Обёртка `Pin<Box<Fut>>` снимает требование `Fut: Unpin`. `Pin<Box<T>>` всегда реализует `Unpin`, поэтому с такой структурой удобно работать, а внутренний фьючер может быть любым. Так комбинаторы и складываются: фьючеры на всех уровнях.

</details>
</details>

> **Главное — фьючеры вручную**
> - Фьючеру нужны три вещи: состояние, реализация `poll()` и регистрация `Waker`
> - `Join` опрашивает оба вложенных фьючера. `Select` возвращает первый завершившийся
> - Комбинаторы сами являются фьючерами и оборачивают другие фьючеры. Цепочка уходит вниз без конца
> - Ручная реализация даёт глубокое понимание. В рабочем коде применяйте `tokio::join!` и `select!`

> **См. также:** [глава 2 — трейт Future](ch02-the-future-trait.md) даёт определение трейта. [Глава 8 — tokio подробно](ch08-tokio-deep-dive.md) показывает готовые промышленные аналоги.

***
