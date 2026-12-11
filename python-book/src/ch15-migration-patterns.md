## Частые приёмы Python в Rust

> **Что вы изучите:** как переводить dict в структуру, класс в структуру с impl, генератор списка в цепочку итераторов,
> декоратор в трейт, менеджер контекста в Drop и RAII. А также основные крейты и порядок постепенного перехода.
>
> **Сложность:** 🟡 средний уровень

### Словарь и структура
```python
# Python: словарь как контейнер данных, очень часто
user = {
    "name": "Alice",
    "age": 30,
    "email": "alice@example.com",
    "active": True,
}
print(user["name"])
```

```rust
// Rust: структура с именованными полями
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
struct User {
    name: String,
    age: i32,
    email: String,
    active: bool,
}

let user = User {
    name: "Alice".into(),
    age: 30,
    email: "alice@example.com".into(),
    active: true,
};
println!("{}", user.name);
```

### Менеджер контекста и RAII (Drop)
```python
# Python: менеджер контекста для очистки ресурса
class FileManager:
    def __init__(self, path):
        self.file = open(path, 'w')

    def __enter__(self):
        return self.file

    def __exit__(self, *args):
        self.file.close()

with FileManager("output.txt") as f:
    f.write("hello")
# Файл закрывается автоматически при выходе из with
```

```rust
// Rust: RAII. Трейт Drop срабатывает при выходе значения из области видимости
use std::fs::File;
use std::io::Write;

fn write_file() -> std::io::Result<()> {
    let mut file = File::create("output.txt")?;
    file.write_all(b"hello")?;
    Ok(())
    // Файл закрывается автоматически при выходе file из области видимости.
    // with не нужен: очистку делает RAII.
}
```

### Декоратор и функция высшего порядка либо макрос
```python
# Python: декоратор для измерения времени
import functools, time

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timed
def slow_function():
    time.sleep(1)
```

```rust
// Rust: декораторов нет. Применяйте функции-обёртки или макросы
use std::time::Instant;

fn timed<F, R>(name: &str, f: F) -> R
where
    F: FnOnce() -> R,
{
    let start = Instant::now();
    let result = f();
    println!("{} took {:.4?}", name, start.elapsed());
    result
}

// Применение:
let result = timed("slow_function", || {
    std::thread::sleep(std::time::Duration::from_secs(1));
    42
});
```

### Конвейер итераторов для обработки данных
```python
# Python: цепочка преобразований
import csv
from collections import Counter

def analyze_sales(filename):
    with open(filename) as f:
        reader = csv.DictReader(f)
        sales = [
            row for row in reader
            if float(row["amount"]) > 100
        ]
    by_region = Counter(sale["region"] for sale in sales)
    top_regions = by_region.most_common(5)
    return top_regions
```

```rust
// Rust: цепочки итераторов со строгими типами
use std::collections::HashMap;

#[derive(Debug, serde::Deserialize)]
struct Sale {
    region: String,
    amount: f64,
}

fn analyze_sales(filename: &str) -> Vec<(String, usize)> {
    let data = std::fs::read_to_string(filename).unwrap();
    let mut reader = csv::Reader::from_reader(data.as_bytes());

    let mut by_region: HashMap<String, usize> = HashMap::new();
    for sale in reader.deserialize::<Sale>().flatten() {
        if sale.amount > 100.0 {
            *by_region.entry(sale.region).or_insert(0) += 1;
        }
    }

    let mut top: Vec<_> = by_region.into_iter().collect();
    top.sort_by(|a, b| b.1.cmp(&a.1));
    top.truncate(5);
    top
}
```

### Глобальная конфигурация и единственный экземпляр
```python
# Python: единственный экземпляр уровня модуля, частый приём
# config.py
import json

class Config:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            with open("config.json") as f:
                cls._instance.data = json.load(f)
        return cls._instance

config = Config()  # Единственный экземпляр уровня модуля
```

```rust
// Rust: OnceLock для ленивой статической инициализации, Rust 1.70+
use std::sync::OnceLock;
use serde_json::Value;

static CONFIG: OnceLock<Value> = OnceLock::new();

fn get_config() -> &'static Value {
    CONFIG.get_or_init(|| {
        let data = std::fs::read_to_string("config.json")
            .expect("Failed to read config");
        serde_json::from_str(&data)
            .expect("Failed to parse config")
    })
}

// Применение где угодно:
let db_host = get_config()["database"]["host"].as_str().unwrap();
```

***

## Основные крейты для разработчиков на Python

### Обработка данных и сериализация

| Задача | Python | Крейт Rust | Примечание |
|------|--------|-----------|-------|
| JSON | `json` | `serde_json` | Безопасная по типам сериализация |
| CSV | `csv`, `pandas` | `csv` | Потоковая обработка, мало памяти |
| YAML | `pyyaml` | `serde_yaml` | Файлы конфигурации |
| TOML | `tomllib` | `toml` | Файлы конфигурации |
| Проверка данных | `pydantic` | `serde` и своя логика | Проверка при компиляции |
| Дата и время | `datetime` | `chrono` | Полная поддержка часовых поясов |
| Регулярные выражения | `re` | `regex` | Очень быстро |
| UUID | `uuid` | `uuid` | То же понятие |

### Веб и сеть

| Задача | Python | Крейт Rust | Примечание |
|------|--------|-----------|-------|
| Клиент HTTP | `requests` | `reqwest` | Асинхронный по умолчанию |
| Веб-каркас | `FastAPI`, `Flask` | `axum`, `actix-web` | Очень быстро |
| WebSocket | `websockets` | `tokio-tungstenite` | Асинхронно |
| gRPC | `grpcio` | `tonic` | Полная поддержка |
| База данных SQL | `sqlalchemy` | `sqlx`, `diesel` | SQL проверяется при компиляции |
| Redis | `redis-py` | `redis` | Асинхронная поддержка |

### Командная строка и система

| Задача | Python | Крейт Rust | Примечание |
|------|--------|-----------|-------|
| Аргументы | `argparse`, `click` | `clap` | Макросы derive |
| Цветной вывод | `colorama` | `colored` | Цвета терминала |
| Индикатор хода | `tqdm` | `indicatif` | Тот же вид |
| Наблюдение за файлами | `watchdog` | `notify` | Все платформы |
| Журналирование | `logging` | `tracing` | Структурировано, готово к асинхронности |
| Переменные окружения | `os.environ` | `std::env` и `dotenvy` | Поддержка .env |
| Подпроцессы | `subprocess` | `std::process::Command` | Встроено |
| Временные файлы | `tempfile` | `tempfile` | То же имя |

### Тестирование

| Задача | Python | Крейт Rust | Примечание |
|------|--------|-----------|-------|
| Каркас тестов | `pytest` | Встроенный и `rstest` | `cargo test` |
| Подмена | `unittest.mock` | `mockall` | Через трейты |
| Тестирование свойств | `hypothesis` | `proptest` | Похожий API |
| Тестирование снимками | `syrupy` | `insta` | Утверждение снимков |
| Измерение быстродействия | `pytest-benchmark` | `criterion` | Статистика |
| Покрытие кода | `coverage.py` | `cargo-tarpaulin` | На основе LLVM |

***

## Порядок постепенного перехода

```mermaid
flowchart TB
    A["1️⃣ Профилируйте Python:<br/>найдите горячие участки"] --> B["2️⃣ Напишите расширение Rust<br/>PyO3 и maturin"]
    B --> C["3️⃣ Замените вызов Python<br/>тот же API"]
    C --> D["4️⃣ Расширяйте постепенно<br/>новые функции"]
    D --> E{"Полная перепись<br/>оправдана?"}
    E -->|Да| F["Только Rust 🦀"]
    E -->|Нет| G["Гибрид 🐍 и 🦀"]
    style A fill:#ffeeba
    style B fill:#fff3cd
    style C fill:#d4edda
    style D fill:#d4edda
    style F fill:#c3e6cb
    style G fill:#c3e6cb
```

> 📌 **См. также**: [глава 14 — небезопасный Rust и FFI](ch14-unsafe-rust-and-ffi.md) разбирает низкоуровневые детали FFI, нужные для привязок PyO3.

### Шаг 1. Найдите горячие участки

```python
# Сначала профилируйте код Python
import cProfile
cProfile.run('main()')  # Найдите функции, нагружающие процессор

# Или применяйте выборочный профилировщик py-spy:
# py-spy top --pid <python-pid>
# py-spy record -o profile.svg -- python main.py
```

### Шаг 2. Напишите расширение Rust для горячего участка

```bash
# Создайте расширение Rust через maturin
cd my_python_project
maturin init --bindings pyo3

# Напишите горячую функцию на Rust, см. раздел о PyO3
# Сборка и установка:
maturin develop --release
```

### Шаг 3. Замените вызов Python на вызов Rust

```python
# Было:
result = python_hot_function(data)  # Медленно

# Стало:
import my_rust_extension
result = my_rust_extension.hot_function(data)  # Быстро

# Тот же API, те же тесты, в 10–100 раз быстрее
```

### Шаг 4. Расширяйте постепенно

```text
Недели 1–2: одну функцию на процессоре замените на Rust
Недели 3–4: замените слой разбора и проверки данных
Месяц 2:   замените основной конвейер данных
Месяц 3+:  рассмотрите полную перепись на Rust, если выигрыш оправдан

Главный принцип: Python для оркестрации, Rust для вычислений.
```

---

## 💼 Разбор: ускорение конвейера данных через PyO3

У финтех-стартапа конвейер Python обрабатывает 2 ГБ файлов транзакций в день.
Узкое место — проверка и преобразование данных:

```python
# Python: медленная часть, около 12 минут на 2 ГБ
import csv
from decimal import Decimal
from datetime import datetime

def validate_and_transform(filepath: str) -> list[dict]:
    results = []
    with open(filepath) as f:
        reader = csv.DictReader(f)
        for row in reader:
            # Разбор и проверка каждого поля
            amount = Decimal(row["amount"])
            if amount < 0:
                raise ValueError(f"Negative amount: {amount}")
            date = datetime.strptime(row["date"], "%Y-%m-%d")
            category = categorize(row["merchant"])  # Сопоставление строк, около 50 правил

            results.append({
                "amount_cents": int(amount * 100),
                "date": date.isoformat(),
                "category": category,
                "merchant": row["merchant"].strip().lower(),
            })
    return results
# Около 12 минут на 15 миллионов строк. Пробовали pandas:
# около 8 минут, но 6 ГБ памяти.
```

**Шаг 1**: профилирование показало узкое место: разбор CSV, преобразование Decimal
и сопоставление строк дают 95 % времени.

**Шаг 2**: расширение на Rust:

```rust
// src/lib.rs: расширение PyO3
use pyo3::prelude::*;
use pyo3::types::PyList;
use std::fs::File;
use std::io::BufReader;

#[derive(Debug)]
struct Transaction {
    amount_cents: i64,
    date: String,
    category: String,
    merchant: String,
}

fn categorize(merchant: &str) -> &'static str {
    // Aho-Corasick или простые правила: компилируются один раз, работают быстро
    if merchant.contains("amazon") { "shopping" }
    else if merchant.contains("uber") || merchant.contains("lyft") { "transport" }
    else if merchant.contains("starbucks") { "food" }
    else { "other" }
}

#[pyfunction]
fn process_transactions(path: &str) -> PyResult<Vec<(i64, String, String, String)>> {
    let file = File::open(path).map_err(|e| pyo3::exceptions::PyIOError::new_err(e.to_string()))?;
    let mut reader = csv::Reader::from_reader(BufReader::new(file));

    let mut results = Vec::with_capacity(15_000_000); // Заранее выделяем память

    for record in reader.records() {
        let record = record.map_err(|e| pyo3::exceptions::PyValueError::new_err(e.to_string()))?;
        let amount_str = &record[0];
        let amount_cents = parse_amount_cents(amount_str)?;  // Свой разбор без Decimal
        let date = &record[1];  // Уже в формате ISO, нужна только проверка
        let merchant = record[2].trim().to_lowercase();
        let category = categorize(&merchant).to_string();

        results.push((amount_cents, date.to_string(), category, merchant));
    }
    Ok(results)
}

#[pymodule]
fn fast_pipeline(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(process_transactions, m)?)?;
    Ok(())
}
```

**Шаг 3**: в Python заменена одна строка:

```python
# Было:
results = validate_and_transform("transactions.csv")  # 12 минут

# Стало:
import fast_pipeline
results = fast_pipeline.process_transactions("transactions.csv")  # 45 секунд

# Та же оркестрация Python, те же тесты, то же развёртывание.
# Заменена одна функция.
```

**Результаты**:
| Метрика | Python: csv и Decimal | Rust: PyO3 и крейт csv |
|--------|----------------------|------------------------|
| Время на 2 ГБ и 15 миллионов строк | 12 минут | 45 секунд |
| Пиковая память | 6 ГБ на pandas, 2 ГБ на csv | 200 МБ |
| Изменено строк Python | — | 1: импорт и вызов |
| Написано кода Rust | — | Около 60 строк |
| Тесты | 47 из 47 | 47 из 47, без изменений |

> **Главный вывод**: переписывать всё приложение не нужно. Найдите 5 % кода, которые
> занимают 95 % времени, перепишите их на Rust через PyO3, остальное оставьте на Python.
> Команда перешла от «нужно больше серверов» к «хватает одного сервера».

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: матрица решений о переходе</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** у вас веб-приложение на Python со следующими компонентами. Для каждого решите: **оставить на Python**, **переписать на Rust** или **мост PyO3**. Обоснуйте выбор.

1. Обработчики маршрутов Flask: разбор запросов, ответы JSON
2. Создание миниатюр изображений: работа на процессоре, 10 тысяч изображений в день
3. Запросы ORM к базе данных, SQLAlchemy
4. Разбор CSV-файлов на 2 ГБ с финансовыми данными, запуск раз в ночь
5. Панель администратора на шаблонах Jinja2

<details>
<summary>🔑 Решение</summary>

| Компонент | Решение | Обоснование |
|---|---|---|
| Обработчики Flask | 🐍 Оставить Python | Работа с вводом-выводом, много кода каркаса, выигрыш от Rust мал |
| Миниатюры изображений | 🦀 Мост PyO3 | Горячий путь на процессоре. API Python сохраняется, внутри Rust |
| Запросы ORM | 🐍 Оставить Python | SQLAlchemy зрелая, запросы ограничены вводом-выводом |
| Разбор CSV на 2 ГБ | 🦀 Мост PyO3 или полностью Rust | Ограничение и процессором, и памятью. Разбор без копирования в Rust даёт большой выигрыш |
| Панель администратора | 🐍 Оставить Python | Код интерфейса и шаблонов, быстродействие не критично |

**Главное**: удачный кандидат на переход — код на процессоре, важный для быстродействия, с чистой границей. Связующий код и обработчики с вводом-выводом переписывать не нужно: выигрыш не оправдает затрат.

</details>
</details>

***
