# 5. Каналы и передача сообщений 🟢

> **Что вы изучите:**
> - Основы `std::sync::mpsc` и когда переходить на crossbeam-channel
> - Выбор канала через `select!` при работе с несколькими источниками
> - Ограниченные и неограниченные каналы, стратегии обратного давления
> - Приём акторов для инкапсуляции состояния с одновременным доступом

## std::sync::mpsc — стандартный канал

Стандартная библиотека Rust даёт канал «много отправителей, один получатель»:

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    // Создаём канал: tx (отправитель) и rx (получатель)
    let (tx, rx) = mpsc::channel();

    // Запускаем поток-отправитель
    let tx1 = tx.clone(); // Клон для нескольких отправителей
    thread::spawn(move || {
        for i in 0..5 {
            tx1.send(format!("producer-1: msg {i}")).unwrap();
            thread::sleep(Duration::from_millis(100));
        }
    });

    // Второй отправитель
    thread::spawn(move || {
        for i in 0..5 {
            tx.send(format!("producer-2: msg {i}")).unwrap();
            thread::sleep(Duration::from_millis(150));
        }
    });

    // Получатель: принимаем все сообщения
    for msg in rx {
        // Итератор rx заканчивается, когда уничтожены ВСЕ отправители
        println!("Received: {msg}");
    }
    println!("All producers done.");
}
```

> **Примечание:** `.unwrap()` у `.send()` применён для краткости. Он возбуждает панику, если получатель уничтожен. В рабочем коде обрабатывайте `SendError`.

**Главные свойства**:

- По умолчанию канал **неограниченный**: при медленном получателе память может закончиться
- `mpsc::sync_channel(N)` создаёт **ограниченный** канал с обратным давлением
- `rx.recv()` блокирует текущий поток до прихода сообщения
- `rx.try_recv()` возвращает результат сразу: `Err(TryRecvError::Empty)`, если сообщений нет
- Канал закрывается, когда уничтожены все `Sender`

```rust
// Ограниченный канал с обратным давлением:
let (tx, rx) = mpsc::sync_channel(10); // Буфер на 10 сообщений

thread::spawn(move || {
    for i in 0..1000 {
        tx.send(i).unwrap(); // БЛОКИРУЕТСЯ при полном буфере: естественное обратное давление
    }
});
```

> **Примечание:** `.unwrap()` применён для краткости. В рабочем коде обрабатывайте `SendError`, то есть уничтоженный получатель, и не допускайте паники.

### crossbeam-channel — рабочий инструмент

`crossbeam-channel` — фактический стандарт каналов в рабочем коде. Он быстрее `std::sync::mpsc` и поддерживает нескольких получателей (`mpmc`):

```rust,ignore
// Cargo.toml:
//   [dependencies]
//   crossbeam-channel = "0.5"
use crossbeam_channel::{bounded, unbounded, select, Sender, Receiver};
use std::thread;
use std::time::Duration;

fn main() {
    // Ограниченный канал MPMC
    let (tx, rx) = bounded::<String>(100);

    // Несколько отправителей
    for id in 0..4 {
        let tx = tx.clone();
        thread::spawn(move || {
            for i in 0..10 {
                tx.send(format!("worker-{id}: item-{i}")).unwrap();
            }
        });
    }
    drop(tx); // Уничтожаем исходный отправитель, чтобы канал мог закрыться

    // Несколько получателей: с std::sync::mpsc так нельзя
    let rx2 = rx.clone();
    let consumer1 = thread::spawn(move || {
        while let Ok(msg) = rx.recv() {
            println!("[consumer-1] {msg}");
        }
    });
    let consumer2 = thread::spawn(move || {
        while let Ok(msg) = rx2.recv() {
            println!("[consumer-2] {msg}");
        }
    });

    consumer1.join().unwrap();
    consumer2.join().unwrap();
}
```

### Выбор канала (select!)

Слушайте несколько каналов одновременно: как `select` в Go:

```rust,ignore
use crossbeam_channel::{bounded, tick, after, select};
use std::time::Duration;

fn main() {
    let (work_tx, work_rx) = bounded::<String>(10);
    let ticker = tick(Duration::from_secs(1));        // Периодический сигнал
    let deadline = after(Duration::from_secs(10));     // Однократный таймаут

    // Отправитель
    let tx = work_tx.clone();
    std::thread::spawn(move || {
        for i in 0..100 {
            tx.send(format!("job-{i}")).unwrap();
            std::thread::sleep(Duration::from_millis(500));
        }
    });
    drop(work_tx);

    loop {
        select! {
            recv(work_rx) -> msg => {
                match msg {
                    Ok(job) => println!("Processing: {job}"),
                    Err(_) => {
                        println!("Work channel closed");
                        break;
                    }
                }
            },
            recv(ticker) -> _ => {
                println!("Tick — heartbeat");
            },
            recv(deadline) -> _ => {
                println!("Deadline reached — shutting down");
                break;
            },
        }
    }
}
```

> **Сравнение с Go**: это ровно оператор `select` над каналами в Go.
> Макрос `select!` из crossbeam выбирает порядок случайно, чтобы не было голодания, как в Go.

### Ограниченные и неограниченные каналы, обратное давление

| Тип | Поведение при заполнении | Память | Случай применения |
|------|-------------------|--------|----------|
| **Неограниченный** | Не блокируется, растёт куча | Не ограничена ⚠️ | Редко: только если отправитель медленнее получателя |
| **Ограниченный** | `send()` ждёт места | Фиксирована | По умолчанию в рабочем коде: защита от исчерпания памяти |
| **Рандеву** (`bounded(0)`) | `send()` ждёт готовности получателя | Нет | Синхронизация и передача из рук в руки |

```rust
// Канал рандеву: нулевая ёмкость, прямая передача
let (tx, rx) = crossbeam_channel::bounded(0);
// tx.send(x) ждёт вызова rx.recv(), и наоборот.
// Так два потока точно синхронизируются.
```

**Правило**: в рабочем коде всегда применяйте ограниченные каналы, если не можете доказать,
что отправитель не обгонит получателя.

### Приём акторов на каналах

Приём акторов сериализует доступ к изменяемому состоянию через каналы: мьютексы не нужны:

```rust
use std::sync::mpsc;
use std::thread;

// Сообщения, которые принимает актор
enum CounterMsg {
    Increment,
    Decrement,
    Get(mpsc::Sender<i64>), // Канал ответа
}

struct CounterActor {
    count: i64,
    rx: mpsc::Receiver<CounterMsg>,
}

impl CounterActor {
    fn new(rx: mpsc::Receiver<CounterMsg>) -> Self {
        CounterActor { count: 0, rx }
    }

    fn run(mut self) {
        while let Ok(msg) = self.rx.recv() {
            match msg {
                CounterMsg::Increment => self.count += 1,
                CounterMsg::Decrement => self.count -= 1,
                CounterMsg::Get(reply) => {
                    let _ = reply.send(self.count);
                }
            }
        }
    }
}

// Дескриптор актора: дешёво клонируется, реализует Send и Sync
#[derive(Clone)]
struct Counter {
    tx: mpsc::Sender<CounterMsg>,
}

impl Counter {
    fn spawn() -> Self {
        let (tx, rx) = mpsc::channel();
        thread::spawn(move || CounterActor::new(rx).run());
        Counter { tx }
    }

    fn increment(&self) { let _ = self.tx.send(CounterMsg::Increment); }
    fn decrement(&self) { let _ = self.tx.send(CounterMsg::Decrement); }

    fn get(&self) -> i64 {
        let (reply_tx, reply_rx) = mpsc::channel();
        self.tx.send(CounterMsg::Get(reply_tx)).unwrap();
        reply_rx.recv().unwrap()
    }
}

fn main() {
    let counter = Counter::spawn();

    // Несколько потоков безопасно применяют счётчик: мьютекс не нужен
    let handles: Vec<_> = (0..10).map(|_| {
        let counter = counter.clone();
        thread::spawn(move || {
            for _ in 0..1000 {
                counter.increment();
            }
        })
    }).collect();

    for h in handles { h.join().unwrap(); }
    println!("Final count: {}", counter.get()); // 10000
}
```

> **Когда актор, а когда мьютекс**: акторы удобны, когда у состояния сложные инварианты,
> операции идут долго или нужно сериализовать доступ, не думая о порядке блокировок.
> Мьютексы проще для коротких критических секций.

> **Главное — каналы**
> - `crossbeam-channel` — основной инструмент в рабочем коде: быстрее и богаче `std::sync::mpsc`
> - `select!` заменяет сложный опрос нескольких источников декларативным выбором канала
> - Ограниченные каналы дают естественное обратное давление, неограниченные грозят исчерпанием памяти

> **См. также:** [глава 6 — одновременность](ch06-concurrency-vs-parallelism-vs-threads.md) разбирает потоки, Mutex и общее состояние. [Глава 16 — async](ch16-asyncawait-essentials.md) объясняет асинхронные каналы (`tokio::sync::mpsc`).

---

### Упражнение: пул работников на каналах ★★★ (около 45 минут)

Постройте пул работников на каналах. Условия:
- Диспетчер отправляет структуры `Job` через канал
- N работников берут задачи и отправляют результаты обратно
- Примените `std::sync::mpsc` с `Arc<Mutex<Receiver>>` для общей очереди работы

<details>
<summary>🔑 Решение</summary>

```rust
use std::sync::mpsc;
use std::thread;

struct Job {
    id: u64,
    data: String,
}

struct JobResult {
    job_id: u64,
    output: String,
    worker_id: usize,
}

fn worker_pool(jobs: Vec<Job>, num_workers: usize) -> Vec<JobResult> {
    let (job_tx, job_rx) = mpsc::channel::<Job>();
    let (result_tx, result_rx) = mpsc::channel::<JobResult>();

    let job_rx = std::sync::Arc::new(std::sync::Mutex::new(job_rx));

    let mut handles = Vec::new();
    for worker_id in 0..num_workers {
        let job_rx = job_rx.clone();
        let result_tx = result_tx.clone();
        handles.push(thread::spawn(move || {
            loop {
                let job = {
                    let rx = job_rx.lock().unwrap();
                    rx.recv()
                };
                match job {
                    Ok(job) => {
                        let output = format!("processed '{}' by worker {worker_id}", job.data);
                        result_tx.send(JobResult {
                            job_id: job.id, output, worker_id,
                        }).unwrap();
                    }
                    Err(_) => break,
                }
            }
        }));
    }
    drop(result_tx);

    let num_jobs = jobs.len();
    for job in jobs {
        job_tx.send(job).unwrap();
    }
    drop(job_tx);

    let results: Vec<_> = result_rx.into_iter().collect();
    assert_eq!(results.len(), num_jobs);

    for h in handles { h.join().unwrap(); }
    results
}

fn main() {
    let jobs: Vec<Job> = (0..20).map(|i| Job {
        id: i, data: format!("task-{i}"),
    }).collect();

    let results = worker_pool(jobs, 4);
    for r in &results {
        println!("[worker {}] job {}: {}", r.worker_id, r.job_id, r.output);
    }
}
```

</details>

***
