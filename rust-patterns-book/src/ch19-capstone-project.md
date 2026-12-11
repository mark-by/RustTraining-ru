# Итоговый проект: типобезопасный планировщик задач

Проект объединяет приёмы всей книги в одну систему рабочего качества. Вы построите
**типобезопасный планировщик одновременных задач** на обобщениях, трейтах, типовом состоянии,
каналах, обработке ошибок и тестах.

**Расчётное время**: 4–6 часов | **Сложность**: ★★★

> **Что вы отработаете:**
> - Обобщения и границы трейтов (главы 1–2)
> - Приём типового состояния для жизненного цикла задачи (глава 3)
> - PhantomData для маркеров состояния без затрат (глава 4)
> - Каналы для связи с работниками (глава 5)
> - Одновременность через потоки с областью видимости (глава 6)
> - Обработку ошибок через `thiserror` (глава 9)
> - Тесты свойств (глава 13)
> - Проектирование API через `TryFrom` и проверенные типы (глава 14)

## Задача

Постройте планировщик задач со свойствами:

1. **Задачи** имеют типизированный жизненный цикл: `Pending → Running → Completed` или `Failed`
2. **Работники** берут задачи из канала, выполняют их и сообщают результат
3. **Планировщик** управляет приёмом задач, координацией работников и сбором результатов
4. Недопустимые переходы состояний дают **ошибку компиляции**

```mermaid
stateDiagram-v2
    [*] --> Pending: scheduler.submit(task)
    Pending --> Running: работник берёт задачу
    Running --> Completed: задача выполнена
    Running --> Failed: задача вернула Err
    Completed --> [*]: scheduler.results()
    Failed --> [*]: scheduler.results()

    Pending --> Pending: ❌ выполнить напрямую нельзя
    Completed --> Running: ❌ повторно запустить нельзя
```

## Шаг 1: типы задачи

Начните с маркеров типового состояния и обобщённой `Task`:

```rust
use std::marker::PhantomData;

// --- Маркеры состояний нулевого размера ---
struct Pending;
struct Running;
struct Completed;
struct Failed;

// --- Идентификатор задачи: newtype для типобезопасности ---
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct TaskId(u64);

// --- Структура Task, параметризованная состоянием жизненного цикла ---
struct Task<State, R> {
    id: TaskId,
    name: String,
    _state: PhantomData<State>,
    _result: PhantomData<R>,
}
```

**Ваша задача:** реализуйте переходы состояний так, чтобы:

- `Task<Pending, R>` переходила в `Task<Running, R>` через `start()`
- `Task<Running, R>` переходила в `Task<Completed, R>` или `Task<Failed, R>`
- Другие переходы не компилировались

<details>
<summary>💡 Подсказка</summary>

Метод перехода должен забирать `self` и возвращать новое состояние:

```rust
impl<R> Task<Pending, R> {
    fn start(self) -> Task<Running, R> {
        Task {
            id: self.id,
            name: self.name,
            _state: PhantomData,
            _result: PhantomData,
        }
    }
}
```

</details>

## Шаг 2: функция работы

Задаче нужна функция для выполнения. Примените упакованное замыкание:

```rust
struct WorkItem<R: Send + 'static> {
    id: TaskId,
    name: String,
    work: Box<dyn FnOnce() -> Result<R, String> + Send>,
}
```

**Ваша задача:** реализуйте `WorkItem::new()`, которая принимает имя задачи и замыкание.
Добавьте генератор `TaskId`: простой атомарный счётчик или счётчик под мьютексом.

## Шаг 3: обработка ошибок

Объявите типы ошибок планировщика через `thiserror`:

```rust,ignore
use thiserror::Error;

#[derive(Error, Debug)]
pub enum SchedulerError {
    #[error("scheduler is shut down")]
    ShutDown,

    #[error("task {0:?} failed: {1}")]
    TaskFailed(TaskId, String),

    #[error("channel send error")]
    ChannelError(#[from] std::sync::mpsc::SendError<()>),

    #[error("worker panicked")]
    WorkerPanic,
}
```

## Шаг 4: планировщик

Постройте планировщик на каналах (глава 5) и потоках с областью видимости (глава 6):

```rust
use std::sync::mpsc;

struct Scheduler<R: Send + 'static> {
    sender: Option<mpsc::Sender<WorkItem<R>>>,
    results: mpsc::Receiver<TaskResult<R>>,
    num_workers: usize,
}

struct TaskResult<R> {
    id: TaskId,
    name: String,
    outcome: Result<R, String>,
}
```

**Ваша задача:** реализуйте:

- `Scheduler::new(num_workers: usize) -> Self`: создаёт каналы и запускает работников
- `Scheduler::submit(&self, item: WorkItem<R>) -> Result<TaskId, SchedulerError>`
- `Scheduler::shutdown(self) -> Vec<TaskResult<R>>`: уничтожает отправителя, дожидается работников, собирает результаты

<details>
<summary>💡 Подсказка: цикл работника</summary>

```rust
fn worker_loop<R: Send + 'static>(
    rx: std::sync::Arc<std::sync::Mutex<mpsc::Receiver<WorkItem<R>>>>,
    result_tx: mpsc::Sender<TaskResult<R>>,
    worker_id: usize,
) {
    loop {
        let item = {
            let rx = rx.lock().unwrap();
            rx.recv()
        };
        match item {
            Ok(work_item) => {
                let outcome = (work_item.work)();
                let _ = result_tx.send(TaskResult {
                    id: work_item.id,
                    name: work_item.name,
                    outcome,
                });
            }
            Err(_) => break, // Канал закрыт
        }
    }
}
```

</details>

## Шаг 5: интеграционные тесты

Напишите тесты, которые проверяют:

1. **Удачный путь**: отправьте 10 задач, завершите работу, проверьте, что все 10 результатов `Ok`
2. **Обработка ошибок**: отправьте задачи с отказом, проверьте, что `TaskResult.outcome` равно `Err`
3. **Пустой планировщик**: создайте и сразу завершите: паник быть не должно
4. **Тест свойств** дополнительно: примените `proptest` и проверьте, что для любого N задач (1..100) планировщик всегда возвращает ровно N результатов

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn happy_path() {
        let scheduler = Scheduler::<String>::new(4);

        for i in 0..10 {
            let item = WorkItem::new(
                format!("task-{i}"),
                move || Ok(format!("result-{i}")),
            );
            scheduler.submit(item).unwrap();
        }

        let results = scheduler.shutdown();
        assert_eq!(results.len(), 10);
        for r in &results {
            assert!(r.outcome.is_ok());
        }
    }

    #[test]
    fn handles_failures() {
        let scheduler = Scheduler::<String>::new(2);

        scheduler.submit(WorkItem::new("good", || Ok("ok".into()))).unwrap();
        scheduler.submit(WorkItem::new("bad", || Err("boom".into()))).unwrap();

        let results = scheduler.shutdown();
        assert_eq!(results.len(), 2);

        let failures: Vec<_> = results.iter()
            .filter(|r| r.outcome.is_err())
            .collect();
        assert_eq!(failures.len(), 1);
    }
}
```

## Шаг 6: собираем вместе

Вот `main()`, который показывает систему целиком:

```rust,ignore
fn main() {
    let scheduler = Scheduler::<String>::new(4);

    // Отправляем задачи с разной нагрузкой
    for i in 0..20 {
        let item = WorkItem::new(
            format!("compute-{i}"),
            move || {
                // Имитируем работу
                std::thread::sleep(std::time::Duration::from_millis(10));
                if i % 7 == 0 {
                    Err(format!("task {i} hit a simulated error"))
                } else {
                    Ok(format!("task {i} completed with value {}", i * i))
                }
            },
        );
        // Примечание: .unwrap() применён для краткости.
        // В рабочем коде обрабатывайте SendError.
        scheduler.submit(item).unwrap();
    }

    println!("All tasks submitted. Shutting down...");
    let results = scheduler.shutdown();

    let (ok, err): (Vec<_>, Vec<_>) = results.iter()
        .partition(|r| r.outcome.is_ok());

    println!("\n✅ Succeeded: {}", ok.len());
    for r in &ok {
        println!("  {} → {}", r.name, r.outcome.as_ref().unwrap());
    }

    println!("\n❌ Failed: {}", err.len());
    for r in &err {
        println!("  {} → {}", r.name, r.outcome.as_ref().unwrap_err());
    }
}
```

## Критерии оценки

| Критерий | Цель |
|-----------|--------|
| Типобезопасность | Недопустимые переходы состояний не компилируются |
| Одновременность | Работники работают параллельно, гонок данных нет |
| Обработка ошибок | Все отказы попадают в `TaskResult`, паник нет |
| Тесты | Не менее 3 тестов; proptest дополнительно |
| Организация кода | Чистая структура модулей, открытый API на проверенных типах |
| Документация | У ключевых типов есть комментарии об инвариантах |

## Идеи развития

Когда базовый планировщик заработает, попробуйте улучшения.

1. **Очередь с приоритетом.** Добавьте newtype `Priority` (1–10) и обрабатывайте задачи с высоким приоритетом первыми.
2. **Политика повторов.** Задачи с отказом повторяются до N раз, затем помечаются окончательно отказавшими.
3. **Отмена.** Добавьте метод `cancel(TaskId)`, который убирает ожидающие задачи.
4. **Асинхронный вариант.** Перенесите на `tokio::spawn` с каналами `tokio::sync::mpsc` (глава 15).
5. **Метрики.** Считайте число задач на работника, среднее время выполнения и долю отказов.

***
