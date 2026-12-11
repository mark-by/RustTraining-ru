# 2. Трейт Future 🟡

> **Что вы изучите:**
> - Трейт `Future`: `Output`, `poll()`, `Context`, `Waker`
> - Как `Waker` сообщает исполнителю, что нужен новый опрос
> - Контракт: без вызова `wake()` программа зависнет молча
> - Как написать настоящий фьючер вручную (`Delay`)

## Устройство фьючера

В асинхронном Rust всё в итоге реализует этот трейт:

```rust
pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),   // Фьючер завершился со значением T
    Pending,    // Фьючер не готов. Опросите позже
}
```

Это всё. Фьючер — любой объект, который можно *опросить* вопросом «ты готов?». Ответ — «да, вот результат» или «ещё нет, я разбужу тебя, когда буду готов».

### Output, poll(), Context, Waker

```mermaid
sequenceDiagram
    participant E as Исполнитель
    participant F as Фьючер (задача)
    participant OS as Операционная система<br/>(например, epoll/kqueue)
    participant R as Реактор (среда исполнения)

    E->>F: Вызывает poll(cx)
    Note right of F: Фьючер пробует выполнить операцию
    F->>OS: Системный вызов (например, чтение сокета TCP)
    OS-->>F: Возвращает ошибку: не готово

    F->>R: Регистрирует Waker
    F-->>E: Возвращает Poll::Pending
    Note left of E: Задача уходит<br/>из очереди выполнения

    E->>E: (Исполнитель берёт другие задачи или ждёт)
    R->>OS: epoll_wait(): реактор ждёт событий ОС

    Note right of OS: (Позже) Приходят новые данные
    OS-->>R: Будит реактор: данные готовы

    R->>R: Реактор находит Waker
    R->>E: Вызывает Waker::wake()
    Note right of E: Задача возвращается<br/>в очередь исполнителя

    E->>F: Снова вызывает poll(cx)
    Note right of F: Фьючер повторяет операцию
    F->>OS: Системный вызов (например, чтение сокета TCP)
    OS-->>F: Успех: возвращает буфер данных
    F-->>E: Возвращает Poll::Ready(Data)
```

Разберём каждый элемент:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// Фьючер, который сразу возвращает 42
struct Ready42;

impl Future for Ready42 {
    type Output = i32; // Что фьючер в итоге вернёт

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<i32> {
        Poll::Ready(42) // Всегда готов: ожидания нет
    }
}
```

**Составные части**:
- **`Output`** — тип значения, которое фьючер вернёт при завершении
- **`poll()`** — исполнитель вызывает метод, чтобы проверить продвижение. Метод возвращает `Ready(value)` или `Pending`
- **`Pin<&mut Self>`** — гарантирует, что фьючер не переместится в памяти. Причину разберём в главе 4
- **`Context`** — хранит `Waker`. Через него фьючер сообщает исполнителю, что готов продвигаться

### Контракт Waker

`Waker` — механизм обратного вызова. Когда фьючер возвращает `Pending`, он *обязан* обеспечить вызов `waker.wake()` позже. Иначе исполнитель больше не опросит фьючер, и программа зависнет.

```rust
use std::task::{Context, Poll, Waker};
use std::pin::Pin;
use std::future::Future;
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::Duration;

/// Фьючер, который завершается через задержку. Учебная реализация.
struct Delay {
    completed: Arc<Mutex<bool>>,
    waker_stored: Arc<Mutex<Option<Waker>>>,
    duration: Duration,
    started: bool,
}

impl Delay {
    fn new(duration: Duration) -> Self {
        Delay {
            completed: Arc::new(Mutex::new(false)),
            waker_stored: Arc::new(Mutex::new(None)),
            duration,
            started: false,
        }
    }
}

impl Future for Delay {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // Проверяем завершение до сохранения Waker
        if *self.completed.lock().unwrap() {
            return Poll::Ready(());
        }

        // Сохраняем Waker: при каждом опросе исполнитель может передать новый
        *self.waker_stored.lock().unwrap() = Some(cx.waker().clone());

        // Запускаем таймер в фоне при первом опросе
        if !self.started {
            self.started = true;
            let completed = Arc::clone(&self.completed);
            let waker = Arc::clone(&self.waker_stored);
            let duration = self.duration;

            thread::spawn(move || {
                thread::sleep(duration);
                *completed.lock().unwrap() = true;

                // ВАЖНО: будим исполнитель, чтобы он опросил фьючер снова
                if let Some(w) = waker.lock().unwrap().take() {
                    w.wake(); // Сообщаем исполнителю о готовности
                }
            });
        }

        // Повторно проверяем завершение после сохранения Waker: закрываем гонку
        if *self.completed.lock().unwrap() {
            return Poll::Ready(());
        }

        Poll::Pending // Ещё не готово
    }
}
```

> **Главное:** в C# планировщик задач будит исполнитель сам. В Rust за вызов `waker.wake()` отвечаете вы или библиотека ввода-вывода. Без вызова программа зависнет молча.

### Упражнение: реализуйте CountdownFuture

<details>
<summary>🏋️ Упражнение (нажмите, чтобы раскрыть)</summary>

**Задача:** реализуйте `CountdownFuture`. Он считает от N до 0 и печатает текущее значение при каждом опросе. На нуле он завершается со значением `Ready("Liftoff!")`.

*Подсказка:* фьючер хранит текущий счётчик и уменьшает его при каждом опросе. Не забывайте заново регистрировать `Waker`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct CountdownFuture {
    count: u32,
}

impl CountdownFuture {
    fn new(start: u32) -> Self {
        CountdownFuture { count: start }
    }
}

impl Future for CountdownFuture {
    type Output = &'static str;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.count == 0 {
            println!("Liftoff!");
            Poll::Ready("Liftoff!")
        } else {
            println!("{}...", self.count);
            self.count -= 1;
            cx.waker().wake_by_ref(); // Сразу планируем новый опрос
            Poll::Pending
        }
    }
}
```

**Главное:** этот фьючер опрашивают по одному разу на каждый шаг счёта. Каждый раз он возвращает `Pending` и сразу будит себя для нового опроса. В рабочем коде вместо активного опроса применяйте таймер.

</details>
</details>

> **Главное — трейт Future**
> - `Future::poll()` возвращает `Poll::Ready(value)` или `Poll::Pending`
> - До возврата `Pending` фьючер обязан зарегистрировать `Waker`. Через него исполнитель узнаёт, когда опросить фьючер снова
> - `Pin<&mut Self>` гарантирует, что фьючер не переместится в памяти. Это нужно для самоссылающихся автоматов, см. главу 4
> - Весь асинхронный Rust — `async fn`, `.await`, комбинаторы — построен на этом трейте

> **См. также:** [глава 3 — как работает опрос](ch03-how-poll-works.md) объясняет цикл исполнителя. [Глава 6 — фьючеры вручную](ch06-building-futures-by-hand.md) даёт более сложные реализации.

***
