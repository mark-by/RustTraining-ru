# 3. Как работает опрос 🟡

> **Что вы изучите:**
> - Цикл опроса в исполнителе: опрос → ожидание → пробуждение → новый опрос
> - Как написать простейший исполнитель с нуля
> - Правила ложных пробуждений и их значение
> - Вспомогательные функции: `poll_fn()` и `yield_now()`

## Конечный автомат опроса

Исполнитель работает в цикле. Он опрашивает фьючер. Если фьючер вернул `Pending`, исполнитель откладывает его до срабатывания `Waker`. Затем опрашивает снова. Это иная схема, чем потоки операционной системы, где планированием управляет ядро.

```mermaid
stateDiagram-v2
    [*] --> Idle : Фьючер создан
    Idle --> Polling : исполнитель вызывает poll()
    Polling --> Complete : Ready(value)
    Polling --> Waiting : Pending
    Waiting --> Polling : вызван waker.wake()
    Complete --> [*] : значение возвращено
```

> **Важно:** в состоянии *Waiting* фьючер **обязан** зарегистрировать `Waker` в источнике ввода-вывода. Без регистрации программа зависнет навсегда.

### Простейший исполнитель

Чтобы понять устройство исполнителей, напишем самый простой.

```rust
use std::future::Future;
use std::task::{Context, Poll, RawWaker, RawWakerVTable, Waker};
use std::pin::Pin;

/// Простейший исполнитель: опрашивает в цикле до Ready
fn block_on<F: Future>(mut future: F) -> F::Output {
    // Закрепляем фьючер в стеке
    // БЕЗОПАСНОСТЬ: после этой точки future не перемещается. Мы обращаемся
    // к нему только через закреплённую ссылку до завершения.
    let mut future = unsafe { Pin::new_unchecked(&mut future) };

    // Создаём пустой Waker: он только разрешает повторный опрос.
    // Нерационально, но просто.
    fn noop_raw_waker() -> RawWaker {
        fn no_op(_: *const ()) {}
        fn clone(_: *const ()) -> RawWaker { noop_raw_waker() }
        let vtable = &RawWakerVTable::new(clone, no_op, no_op, no_op);
        RawWaker::new(std::ptr::null(), vtable)
    }

    // БЕЗОПАСНОСТЬ: noop_raw_waker() возвращает корректный RawWaker
    // с правильной таблицей методов.
    let waker = unsafe { Waker::from_raw(noop_raw_waker()) };
    let mut cx = Context::from_waker(&waker);

    // Активно опрашиваем до завершения
    loop {
        match future.as_mut().poll(&mut cx) {
            Poll::Ready(value) => return value,
            Poll::Pending => {
                // Настоящий исполнитель усыпил бы поток и ждал waker.wake().
                // Здесь простое вращение.
                std::thread::yield_now();
            }
        }
    }
}

// Применение:
fn main() {
    let result = block_on(async {
        println!("Hello from our mini executor!");
        42
    });
    println!("Got: {result}");
}
```

> **Не применяйте этот код в рабочей системе.** Он непрерывно опрашивает и тратит процессор. Настоящие исполнители (tokio, smol) применяют `epoll`, `kqueue` или `io_uring` и спят до готовности ввода-вывода. Но пример показывает главную идею: исполнитель — это цикл с вызовом `poll()`.

### Уведомления о пробуждении

Настоящий исполнитель работает по событиям. Когда все фьючеры вернули `Pending`, исполнитель спит. `Waker` — механизм прерывания.

```rust
// Условная модель главного цикла настоящего исполнителя:
fn executor_loop(tasks: &mut TaskQueue) {
    loop {
        // 1. Опрашиваем все разбуженные задачи
        while let Some(task) = tasks.get_woken_task() {
            match task.poll() {
                Poll::Ready(result) => task.complete(result),
                Poll::Pending => { /* задача остаётся в очереди и ждёт пробуждения */ }
            }
        }

        // 2. Спим до события (epoll_wait, kevent и другие).
        //    Основную работу выполняет mio или polling.
        tasks.wait_for_events(); // блокируется до события ввода-вывода или Waker
    }
}
```

### Ложные пробуждения

Фьючер могут опросить, когда ввод-вывод ещё не готов. Это *ложное пробуждение*. Фьючер обязан обработать его корректно.

```rust
impl Future for MyFuture {
    type Output = Data;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Data> {
        // ✅ ВЕРНО: всегда проверяйте фактическое условие
        if let Some(data) = self.try_read_data() {
            Poll::Ready(data)
        } else {
            // Заново регистрируем Waker: он мог измениться
            self.register_waker(cx.waker());
            Poll::Pending
        }

        // ❌ НЕВЕРНО: считать, что опрос означает готовность данных
        // let data = self.read_data(); // может заблокироваться или возбудить панику
        // Poll::Ready(data)
    }
}
```

**Правила реализации `poll()`**:
1. **Не блокируйтесь.** Если данных нет, сразу возвращайте `Pending`
2. **Всегда регистрируйте `Waker` заново.** Между опросами он мог измениться
3. **Обрабатывайте ложные пробуждения.** Проверяйте фактическое условие, не полагайтесь на пробуждение
4. **Не опрашивайте фьючер после `Ready`.** Поведение **не определено**: возможна паника, `Pending` или повтор `Ready`. Безопасный опрос после завершения гарантирует только `FusedFuture`

<details>
<summary><strong>🏋️ Упражнение: фьючер с флагом и защитой от ложных пробуждений</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** реализуйте `FlagFuture`. Он хранит общий флаг `Arc<AtomicBool>`. При опросе фьючер проверяет, что флаг равен `true`. Если да, фьючер завершается со значением `Ready(())`. Если нет, фьючер сохраняет `Waker` и возвращает `Pending`. Условие: фьючер обязан корректно обрабатывать **ложные пробуждения**. Он проверяет флаг при каждом опросе и не считает флаг установленным только по факту пробуждения.

*Подсказка:* понадобится `Arc<Mutex<Option<Waker>>>` или похожая конструкция. Через неё внешний поток устанавливает флаг и будит фьючер. Краткое альтернативное решение даёт `poll_fn`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::sync::atomic::{AtomicBool, Ordering};
use std::task::{Context, Poll, Waker};

struct FlagFuture {
    flag: Arc<AtomicBool>,
    waker_slot: Arc<Mutex<Option<Waker>>>,
}

impl FlagFuture {
    fn new(flag: Arc<AtomicBool>, waker_slot: Arc<Mutex<Option<Waker>>>) -> Self {
        FlagFuture { flag, waker_slot }
    }
}

impl Future for FlagFuture {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Всегда проверяем фактическое условие: пробуждение само по себе ничего не значит
        if self.flag.load(Ordering::Acquire) {
            return Poll::Ready(());
        }

        // Сохраняем Waker, чтобы получить уведомление
        let mut slot = self.waker_slot.lock().unwrap();
        *slot = Some(cx.waker().clone());

        // Повторная проверка после сохранения Waker закрывает гонку:
        // флаг могли установить между первой проверкой и сохранением
        if self.flag.load(Ordering::Acquire) {
            Poll::Ready(())
        } else {
            Poll::Pending
        }
    }
}

// Сторона установки флага, например другой поток или задача:
fn set_flag(flag: &AtomicBool, waker_slot: &Mutex<Option<Waker>>) {
    flag.store(true, Ordering::Release);
    if let Some(waker) = waker_slot.lock().unwrap().take() {
        waker.wake();
    }
}

// Тот же код через poll_fn:
// async fn wait_for_flag(flag: Arc<AtomicBool>, waker_slot: Arc<Mutex<Option<Waker>>>) {
//     std::future::poll_fn(|cx| {
//         if flag.load(Ordering::Acquire) {
//             return Poll::Ready(());
//         }
//         *waker_slot.lock().unwrap() = Some(cx.waker().clone());
//         if flag.load(Ordering::Acquire) { Poll::Ready(()) } else { Poll::Pending }
//     }).await
// }
```

**Главное:** двойная проверка (проверка → сохранение `Waker` → повторная проверка) закрывает гонку между изменением условия и регистрацией `Waker`. Этот приём применяют все фьючеры ввода-вывода. Он же показывает, зачем нужна обработка ложных пробуждений.

</details>
</details>

### Вспомогательные функции: `poll_fn` и `yield_now`

Две функции из стандартной библиотеки и tokio позволяют не писать полную реализацию `Future`.

```rust
use std::future::poll_fn;
use std::task::Poll;

// poll_fn создаёт одноразовый фьючер из замыкания
let value = poll_fn(|cx| {
    // Работа с cx.waker(), возврат Ready или Pending
    Poll::Ready(42)
}).await;

// Применение на практике: API на обратных вызовах превращаем в асинхронный вызов
async fn read_when_ready(source: &MySource) -> Data {
    poll_fn(|cx| source.poll_read(cx)).await
}
```

```rust
// yield_now: добровольно отдаём управление исполнителю
// Полезно в асинхронных циклах с вычислениями, чтобы другие задачи не голодали
async fn cpu_heavy_work(items: &[Item]) {
    for (i, item) in items.iter().enumerate() {
        process(item); // Вычисления

        // Каждые 100 элементов отдаём управление другим задачам
        if i % 100 == 0 {
            tokio::task::yield_now().await;
        }
    }
}
```

> **Когда нужен `yield_now()`:** если асинхронная функция считает в цикле без точек `.await`, она монополизирует поток исполнителя. Вставляйте `yield_now().await` через равные интервалы, чтобы включить кооперативное планирование.

> **Главное — как работает опрос**
> - Исполнитель повторно вызывает `poll()` для разбуженных фьючеров
> - Фьючеры обрабатывают **ложные пробуждения** и всегда проверяют фактическое условие
> - `poll_fn()` создаёт фьючер из замыкания на один вызов
> - `yield_now()` отдаёт управление исполнителю в асинхронном коде с вычислениями

> **См. также:** [глава 2 — трейт Future](ch02-the-future-trait.md) даёт определение трейта. [Глава 5 — конечный автомат](ch05-the-state-machine-reveal.md) показывает, что порождает компилятор.

***
