## Упражнения

### Упражнение 1: типобезопасный автомат состояний ★★ (около 30 минут)

Постройте автомат светофора на приёме типового состояния. Светофор должен переходить `Red → Green → Yellow → Red`, другие порядки невозможны.

<details>
<summary>🔑 Решение</summary>

```rust
use std::marker::PhantomData;

struct Red;
struct Green;
struct Yellow;

struct TrafficLight<State> {
    _state: PhantomData<State>,
}

impl TrafficLight<Red> {
    fn new() -> Self {
        println!("🔴 Red — STOP");
        TrafficLight { _state: PhantomData }
    }

    fn go(self) -> TrafficLight<Green> {
        println!("🟢 Green — GO");
        TrafficLight { _state: PhantomData }
    }
}

impl TrafficLight<Green> {
    fn caution(self) -> TrafficLight<Yellow> {
        println!("🟡 Yellow — CAUTION");
        TrafficLight { _state: PhantomData }
    }
}

impl TrafficLight<Yellow> {
    fn stop(self) -> TrafficLight<Red> {
        println!("🔴 Red — STOP");
        TrafficLight { _state: PhantomData }
    }
}

fn main() {
    let light = TrafficLight::new(); // Red
    let light = light.go();          // Green
    let light = light.caution();     // Yellow
    let light = light.stop();        // Red

    // light.caution(); // ❌ Ошибка компиляции: у Red нет метода caution
    // TrafficLight::new().stop(); // ❌ Ошибка компиляции: у Red нет метода stop
}
```

**Главное**: недопустимые переходы дают ошибку компиляции, а не панику при работе.

</details>

---

### Упражнение 2: единицы измерения через PhantomData ★★ (около 30 минут)

Расширьте приём единиц измерения из главы 4:
- `Meters`, `Seconds`, `Kilograms`
- Сложение одинаковых единиц
- Умножение: `Meters * Meters = SquareMeters`
- Деление: `Meters / Seconds = MetersPerSecond`

<details>
<summary>🔑 Решение</summary>

```rust
use std::marker::PhantomData;
use std::ops::{Add, Mul, Div};

#[derive(Clone, Copy)]
struct Meters;
#[derive(Clone, Copy)]
struct Seconds;
#[derive(Clone, Copy)]
struct Kilograms;
#[derive(Clone, Copy)]
struct SquareMeters;
#[derive(Clone, Copy)]
struct MetersPerSecond;

#[derive(Debug, Clone, Copy)]
struct Qty<U> {
    value: f64,
    _unit: PhantomData<U>,
}

impl<U> Qty<U> {
    fn new(v: f64) -> Self { Qty { value: v, _unit: PhantomData } }
}

impl<U> Add for Qty<U> {
    type Output = Qty<U>;
    fn add(self, rhs: Self) -> Self::Output { Qty::new(self.value + rhs.value) }
}

impl Mul<Qty<Meters>> for Qty<Meters> {
    type Output = Qty<SquareMeters>;
    fn mul(self, rhs: Qty<Meters>) -> Qty<SquareMeters> {
        Qty::new(self.value * rhs.value)
    }
}

impl Div<Qty<Seconds>> for Qty<Meters> {
    type Output = Qty<MetersPerSecond>;
    fn div(self, rhs: Qty<Seconds>) -> Qty<MetersPerSecond> {
        Qty::new(self.value / rhs.value)
    }
}

fn main() {
    let width = Qty::<Meters>::new(5.0);
    let height = Qty::<Meters>::new(3.0);
    let area = width * height; // Qty<SquareMeters>
    println!("Area: {:.1} m²", area.value);

    let dist = Qty::<Meters>::new(100.0);
    let time = Qty::<Seconds>::new(9.58);
    let speed = dist / time;
    println!("Speed: {:.2} m/s", speed.value);

    let sum = width + height; // Одинаковые единицы ✅
    println!("Sum: {:.1} m", sum.value);

    // let bad = width + time; // ❌ Ошибка компиляции: нельзя складывать метры и секунды
}
```

</details>

---

### Упражнение 3: пул работников на каналах ★★★ (около 45 минут)

Постройте пул работников на каналах. Условия:
- Диспетчер отправляет структуры `Job` через канал
- N работников берут задачи и отправляют результаты обратно
- Примените `crossbeam-channel` или `std::sync::mpsc`, если crossbeam недоступен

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

    // Оборачиваем получатель в Arc<Mutex> для совместного доступа работников
    let job_rx = std::sync::Arc::new(std::sync::Mutex::new(job_rx));

    // Запускаем работников
    let mut handles = Vec::new();
    for worker_id in 0..num_workers {
        let job_rx = job_rx.clone();
        let result_tx = result_tx.clone();
        handles.push(thread::spawn(move || {
            loop {
                // Блокировка, приём, снятие блокировки: короткая критическая секция
                let job = {
                    let rx = job_rx.lock().unwrap();
                    rx.recv() // Ждёт задачу или закрытие канала
                };
                match job {
                    Ok(job) => {
                        let output = format!("processed '{}' by worker {worker_id}", job.data);
                        result_tx.send(JobResult {
                            job_id: job.id,
                            output,
                            worker_id,
                        }).unwrap();
                    }
                    Err(_) => break, // Канал закрыт: выходим
                }
            }
        }));
    }
    drop(result_tx); // Уничтожаем свою копию: канал результатов закроется после работников

    // Отправляем задачи
    let num_jobs = jobs.len();
    for job in jobs {
        job_tx.send(job).unwrap();
    }
    drop(job_tx); // Закрываем канал задач: работники выйдут, дочитав очередь

    // Собираем результаты
    let mut results = Vec::new();
    for result in result_rx {
        results.push(result);
    }
    assert_eq!(results.len(), num_jobs);

    for h in handles { h.join().unwrap(); }
    results
}

fn main() {
    let jobs: Vec<Job> = (0..20).map(|i| Job {
        id: i,
        data: format!("task-{i}"),
    }).collect();

    let results = worker_pool(jobs, 4);
    for r in &results {
        println!("[worker {}] job {}: {}", r.worker_id, r.job_id, r.output);
    }
}
```

</details>

---

### Упражнение 4: конвейер комбинаторов высшего порядка ★★ (около 25 минут)

Создайте структуру `Pipeline` с цепочкой преобразований. Нужны метод `.pipe(f)` для добавления преобразования и `.execute(input)` для запуска всей цепочки.

<details>
<summary>🔑 Решение</summary>

```rust
struct Pipeline<T> {
    transforms: Vec<Box<dyn Fn(T) -> T>>,
}

impl<T: 'static> Pipeline<T> {
    fn new() -> Self {
        Pipeline { transforms: Vec::new() }
    }

    fn pipe(mut self, f: impl Fn(T) -> T + 'static) -> Self {
        self.transforms.push(Box::new(f));
        self
    }

    fn execute(self, input: T) -> T {
        self.transforms.into_iter().fold(input, |val, f| f(val))
    }
}

fn main() {
    let result = Pipeline::new()
        .pipe(|s: String| s.trim().to_string())
        .pipe(|s| s.to_uppercase())
        .pipe(|s| format!(">>> {s} <<<"))
        .execute("  hello world  ".to_string());

    println!("{result}"); // >>> HELLO WORLD <<<

    // Числовой конвейер:
    let result = Pipeline::new()
        .pipe(|x: i32| x * 2)
        .pipe(|x| x + 10)
        .pipe(|x| x * x)
        .execute(5);

    println!("{result}"); // (5*2 + 10)^2 = 400
}
```

**Дополнительно**: конвейер, меняющий тип между шагами, требует другой схемы: каждый `.pipe()` возвращает `Pipeline` с другим типом выхода. Это требует более сложной обобщённой обвязки.

</details>

---

### Упражнение 5: иерархия ошибок через thiserror ★★ (около 30 минут)

Спроектируйте иерархию типов ошибок для приложения обработки файлов. Отказы возможны при вводе-выводе, разборе (JSON и CSV) и проверке данных. Примените `thiserror` и покажите передачу через `?`.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("CSV error at line {line}: {message}")]
    Csv { line: usize, message: String },

    #[error("validation error: {field} — {reason}")]
    Validation { field: String, reason: String },
}

fn read_file(path: &str) -> Result<String, AppError> {
    Ok(std::fs::read_to_string(path)?) // io::Error → AppError::Io через #[from]
}

fn parse_json(content: &str) -> Result<serde_json::Value, AppError> {
    Ok(serde_json::from_str(content)?) // serde_json::Error → AppError::Json
}

fn validate_name(value: &serde_json::Value) -> Result<String, AppError> {
    let name = value.get("name")
        .and_then(|v| v.as_str())
        .ok_or_else(|| AppError::Validation {
            field: "name".into(),
            reason: "must be a non-null string".into(),
        })?;

    if name.is_empty() {
        return Err(AppError::Validation {
            field: "name".into(),
            reason: "must not be empty".into(),
        });
    }

    Ok(name.to_string())
}

fn process_file(path: &str) -> Result<String, AppError> {
    let content = read_file(path)?;
    let json = parse_json(&content)?;
    let name = validate_name(&json)?;
    Ok(name)
}

fn main() {
    match process_file("config.json") {
        Ok(name) => println!("Name: {name}"),
        Err(e) => eprintln!("Error: {e}"),
    }
}
```

</details>

---

### Упражнение 6: обобщённый трейт со связанными типами ★★★ (около 40 минут)

Спроектируйте трейт `Repository<T>` со связанными типами `Error` и `Id`. Реализуйте его для хранилища в памяти и покажите типобезопасность при компиляции.

<details>
<summary>🔑 Решение</summary>

```rust
use std::collections::HashMap;

trait Repository {
    type Item;
    type Id;
    type Error;

    fn get(&self, id: &Self::Id) -> Result<Option<&Self::Item>, Self::Error>;
    fn insert(&mut self, item: Self::Item) -> Result<Self::Id, Self::Error>;
    fn delete(&mut self, id: &Self::Id) -> Result<bool, Self::Error>;
}

#[derive(Debug, Clone)]
struct User {
    name: String,
    email: String,
}

struct InMemoryUserRepo {
    data: HashMap<u64, User>,
    next_id: u64,
}

impl InMemoryUserRepo {
    fn new() -> Self {
        InMemoryUserRepo { data: HashMap::new(), next_id: 1 }
    }
}

// Тип ошибки Infallible: операции в памяти не отказывают
impl Repository for InMemoryUserRepo {
    type Item = User;
    type Id = u64;
    type Error = std::convert::Infallible;

    fn get(&self, id: &u64) -> Result<Option<&User>, Self::Error> {
        Ok(self.data.get(id))
    }

    fn insert(&mut self, item: User) -> Result<u64, Self::Error> {
        let id = self.next_id;
        self.next_id += 1;
        self.data.insert(id, item);
        Ok(id)
    }

    fn delete(&mut self, id: &u64) -> Result<bool, Self::Error> {
        Ok(self.data.remove(id).is_some())
    }
}

// Обобщённая функция работает с ЛЮБЫМ хранилищем:
fn create_and_fetch<R: Repository>(repo: &mut R, item: R::Item) -> Result<(), R::Error>
where
    R::Item: std::fmt::Debug,
    R::Id: std::fmt::Debug,
{
    let id = repo.insert(item)?;
    println!("Inserted with id: {id:?}");
    let retrieved = repo.get(&id)?;
    println!("Retrieved: {retrieved:?}");
    Ok(())
}

fn main() {
    let mut repo = InMemoryUserRepo::new();
    create_and_fetch(&mut repo, User {
        name: "Alice".into(),
        email: "alice@example.com".into(),
    }).unwrap();
}
```

</details>

---

### Упражнение 7: безопасная обёртка над unsafe (глава 11) ★★★ (около 45 минут)

Напишите `FixedVec<T, const N: usize>`: вектор фиксированной ёмкости в стеке.
Требования:
- `push(&mut self, value: T) -> Result<(), T>` возвращает `Err(value)` при заполнении
- `pop(&mut self) -> Option<T>` возвращает и удаляет последний элемент
- `as_slice(&self) -> &[T]` одалживает инициализированные элементы
- Все открытые методы безопасны, весь `unsafe` инкапсулирован с комментариями `SAFETY:`
- `Drop` уничтожает инициализированные элементы

**Подсказка**: примените `MaybeUninit<T>` и `[const { MaybeUninit::uninit() }; N]`.

<details>
<summary>🔑 Решение</summary>

```rust
use std::mem::MaybeUninit;

pub struct FixedVec<T, const N: usize> {
    data: [MaybeUninit<T>; N],
    len: usize,
}

impl<T, const N: usize> FixedVec<T, N> {
    pub fn new() -> Self {
        FixedVec {
            data: [const { MaybeUninit::uninit() }; N],
            len: 0,
        }
    }

    pub fn push(&mut self, value: T) -> Result<(), T> {
        if self.len >= N { return Err(value); }
        // БЕЗОПАСНОСТЬ: len < N, поэтому data[len] в границах.
        self.data[self.len] = MaybeUninit::new(value);
        self.len += 1;
        Ok(())
    }

    pub fn pop(&mut self) -> Option<T> {
        if self.len == 0 { return None; }
        self.len -= 1;
        // БЕЗОПАСНОСТЬ: data[len] была инициализирована: до уменьшения len было больше 0.
        Some(unsafe { self.data[self.len].assume_init_read() })
    }

    pub fn as_slice(&self) -> &[T] {
        // БЕЗОПАСНОСТЬ: все data[0..len] инициализированы, а MaybeUninit<T>
        // имеет ту же раскладку, что T.
        unsafe { std::slice::from_raw_parts(self.data.as_ptr() as *const T, self.len) }
    }

    pub fn len(&self) -> usize { self.len }
    pub fn is_empty(&self) -> bool { self.len == 0 }
}

impl<T, const N: usize> Drop for FixedVec<T, N> {
    fn drop(&mut self) {
        // БЕЗОПАСНОСТЬ: data[0..len] инициализированы, уничтожаем каждый элемент.
        for i in 0..self.len {
            unsafe { self.data[i].assume_init_drop(); }
        }
    }
}

fn main() {
    let mut v = FixedVec::<String, 4>::new();
    v.push("hello".into()).unwrap();
    v.push("world".into()).unwrap();
    assert_eq!(v.as_slice(), &["hello", "world"]);
    assert_eq!(v.pop(), Some("world".into()));
    assert_eq!(v.len(), 1);
    // Drop уничтожит оставшееся "hello"
}
```

</details>

---

### Упражнение 8: декларативный макрос `map!` (глава 12) ★ (около 15 минут)

Напишите макрос `map!`, который создаёт `HashMap` из пар ключ-значение, как `vec![]`:

```rust
let m = map! {
    "host" => "localhost",
    "port" => "8080",
};
assert_eq!(m.get("host"), Some(&"localhost"));
assert_eq!(m.len(), 2);
```

Требования:
- Поддерживать запятую в конце
- Поддерживать пустой вызов `map!{}`
- Работать с любыми типами, реализующими `Into<K>` и `Into<V>`, для максимальной гибкости

<details>
<summary>🔑 Решение</summary>

```rust
macro_rules! map {
    // Пустой случай
    () => {
        std::collections::HashMap::new()
    };
    // Одна или несколько пар ключ => значение; запятая в конце необязательна
    ( $( $key:expr => $val:expr ),+ $(,)? ) => {{
        let mut m = std::collections::HashMap::new();
        $( m.insert($key, $val); )+
        m
    }};
}

fn main() {
    // Простое применение:
    let config = map! {
        "host" => "localhost",
        "port" => "8080",
        "timeout" => "30",
    };
    assert_eq!(config.len(), 3);
    assert_eq!(config["host"], "localhost");

    // Пустой словарь:
    let empty: std::collections::HashMap<String, String> = map!();
    assert!(empty.is_empty());

    // Другие типы:
    let scores = map! {
        1 => 100,
        2 => 200,
    };
    assert_eq!(scores[&1], 100);
}
```

</details>

---

### Упражнение 9: своя десериализация serde (глава 10) ★★★ (около 45 минут)

Спроектируйте обёртку `Duration`, которая разбирается из понятных человеку строк `"30s"`, `"5m"`, `"2h"` через свой десериализатор serde. Структура должна сериализоваться обратно в тот же формат.

<details>
<summary>🔑 Решение</summary>

```rust,ignore
use serde::{Deserialize, Deserializer, Serialize, Serializer};
use std::fmt;

#[derive(Debug, Clone, PartialEq)]
struct HumanDuration(std::time::Duration);

impl HumanDuration {
    fn from_str(s: &str) -> Result<Self, String> {
        let s = s.trim();
        if s.is_empty() { return Err("empty duration string".into()); }

        let (num_str, suffix) = s.split_at(
            s.find(|c: char| !c.is_ascii_digit()).unwrap_or(s.len())
        );
        let value: u64 = num_str.parse()
            .map_err(|_| format!("invalid number: {num_str}"))?;

        let duration = match suffix {
            "s" | "sec"  => std::time::Duration::from_secs(value),
            "m" | "min"  => std::time::Duration::from_secs(value * 60),
            "h" | "hr"   => std::time::Duration::from_secs(value * 3600),
            "ms"         => std::time::Duration::from_millis(value),
            other        => return Err(format!("unknown suffix: {other}")),
        };
        Ok(HumanDuration(duration))
    }
}

impl fmt::Display for HumanDuration {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let secs = self.0.as_secs();
        if secs == 0 {
            write!(f, "{}ms", self.0.as_millis())
        } else if secs % 3600 == 0 {
            write!(f, "{}h", secs / 3600)
        } else if secs % 60 == 0 {
            write!(f, "{}m", secs / 60)
        } else {
            write!(f, "{}s", secs)
        }
    }
}

impl Serialize for HumanDuration {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_str(&self.to_string())
    }
}

impl<'de> Deserialize<'de> for HumanDuration {
    fn deserialize<D: Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
        let s = String::deserialize(deserializer)?;
        HumanDuration::from_str(&s).map_err(serde::de::Error::custom)
    }
}

#[derive(Debug, Deserialize, Serialize)]
struct Config {
    timeout: HumanDuration,
    retry_interval: HumanDuration,
}

fn main() {
    let json = r#"{ "timeout": "30s", "retry_interval": "5m" }"#;
    let config: Config = serde_json::from_str(json).unwrap();

    assert_eq!(config.timeout.0, std::time::Duration::from_secs(30));
    assert_eq!(config.retry_interval.0, std::time::Duration::from_secs(300));

    // Обратная сериализация проходит корректно:
    let serialized = serde_json::to_string(&config).unwrap();
    assert!(serialized.contains("30s"));
    assert!(serialized.contains("5m"));
    println!("Config: {serialized}");
}
```

</details>

### Упражнение 10: одновременная загрузка с таймаутом ★★ (около 25 минут)

Напишите асинхронную функцию `fetch_all`, которая запускает три задачи через `tokio::spawn`.
Каждая имитирует сетевой вызов через `tokio::time::sleep`. Дождитесь всех трёх через
`tokio::try_join!`, обёрнутый в `tokio::time::timeout(Duration::from_secs(5), ...)`.
Верните `Result<Vec<String>, ...>` или ошибку, если задача отказала или истёк срок.

**Цели обучения**: `tokio::spawn`, `try_join!`, `timeout`, передача ошибок через границы задач.

<details>
<summary>Подсказка</summary>

Каждая запущенная задача возвращает `Result<String, _>`. `try_join!` снимает все три.
Оберните весь `try_join!` в `timeout()`: ошибка `Elapsed` означает истёкший срок.

</details>

<details>
<summary>Решение</summary>

```rust,ignore
use tokio::time::{sleep, timeout, Duration};

async fn fake_fetch(name: &'static str, delay_ms: u64) -> Result<String, String> {
    sleep(Duration::from_millis(delay_ms)).await;
    Ok(format!("{name}: OK"))
}

async fn fetch_all() -> Result<Vec<String>, Box<dyn std::error::Error>> {
    let deadline = Duration::from_secs(5);

    let (a, b, c) = timeout(deadline, async {
        let h1 = tokio::spawn(fake_fetch("svc-a", 100));
        let h2 = tokio::spawn(fake_fetch("svc-b", 200));
        let h3 = tokio::spawn(fake_fetch("svc-c", 150));
        tokio::try_join!(h1, h2, h3)
    })
    .await??; // первый ? снимает таймаут, второй ? снимает join

    Ok(vec![a?, b?, c?]) // снимаем внутренние Result
}

#[tokio::main]
async fn main() {
    let results = fetch_all().await.unwrap();
    for r in &results {
        println!("{r}");
    }
}
```

</details>

### Упражнение 11: конвейер на асинхронных каналах ★★★ (около 40 минут)

Постройте конвейер «отправитель → преобразователь → получатель» на `tokio::sync::mpsc`:

1. **Отправитель** посылает целые числа 1..=20 в канал A, ёмкость 4.
2. **Преобразователь** читает из канала A, возводит каждое значение в квадрат и посылает в канал B.
3. **Получатель** читает из канала B, собирает в `Vec<u64>` и возвращает его.

Все три этапа работают как одновременные задачи `tokio::spawn`. Примените ограниченные каналы,
чтобы показать обратное давление. Проверьте, что итоговый вектор равен `[1, 4, 9, ..., 400]`.

**Цели обучения**: `mpsc::channel`, обратное давление ограниченных каналов, `tokio::spawn`
с замыканиями `move`, корректное завершение через закрытие канала.

<details>
<summary>Решение</summary>

```rust,ignore
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx_a, mut rx_a) = mpsc::channel::<u64>(4); // ограниченный: обратное давление
    let (tx_b, mut rx_b) = mpsc::channel::<u64>(4);

    // Отправитель
    let producer = tokio::spawn(async move {
        for i in 1..=20u64 {
            tx_a.send(i).await.unwrap();
        }
        // Здесь tx_a уничтожается: канал A закрывается
    });

    // Преобразователь
    let transformer = tokio::spawn(async move {
        while let Some(val) = rx_a.recv().await {
            tx_b.send(val * val).await.unwrap();
        }
        // Здесь tx_b уничтожается: канал B закрывается
    });

    // Получатель
    let consumer = tokio::spawn(async move {
        let mut results = Vec::new();
        while let Some(val) = rx_b.recv().await {
            results.push(val);
        }
        results
    });

    producer.await.unwrap();
    transformer.await.unwrap();
    let results = consumer.await.unwrap();

    let expected: Vec<u64> = (1..=20).map(|x: u64| x * x).collect();
    assert_eq!(results, expected);
    println!("Pipeline complete: {results:?}");
}
```

</details>

***
