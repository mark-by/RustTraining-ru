## Путь обучения и следующие шаги

> **Что вы изучите:** структурированный план обучения (недели 1–2, месяцы 1–3 и далее), рекомендуемые книги и материалы,
> частые ошибки разработчиков на C# (путаница во владении, борьба с проверкой заимствований),
> а также структурированное наблюдение через `tracing` в сравнении с `ILogger`.
>
> **Сложность:** 🟢 Начальный уровень

### Ближайшие шаги, недели 1–2
1. **Настройте окружение**
   - Установите Rust через [rustup.rs](https://rustup.rs/)
   - Настройте VS Code с расширением rust-analyzer
   - Создайте первый проект командой `cargo new hello_world`

2. **Освойте основы**
   - Отработайте владение на простых упражнениях
   - Пишите функции с разными видами параметров: `&str`, `String`, `&mut`
   - Реализуйте простые структуры и методы

3. **Практика обработки ошибок**
   - Переведите код C# с `try` и `catch` на приёмы с `Result`
   - Отработайте оператор `?` и оператор `match`
   - Реализуйте свои типы ошибок

### Средние цели, месяцы 1–2
1. **Коллекции и итераторы**
   - Освойте `Vec<T>`, `HashMap<K,V>` и `HashSet<T>`
   - Изучите методы итераторов: `map`, `filter`, `collect`, `fold`
   - Сравните циклы `for` и цепочки итераторов

2. **Трейты и обобщённые типы**
   - Реализуйте частые трейты: `Debug`, `Clone`, `PartialEq`
   - Пишите обобщённые функции и структуры
   - Разберитесь в границах трейтов и предложении `where`

3. **Структура проекта**
   - Разложите код по модулям
   - Разберитесь в видимости `pub`
   - Работайте с внешними крейтами с crates.io

### Продвинутые темы, месяц 3 и далее
1. **Параллелизм**
   - Изучите трейты `Send` и `Sync`
   - Применяйте `std::thread` для базового параллелизма
   - Освойте `tokio` для асинхронного программирования

2. **Управление памятью**
   - Разберитесь в `Rc<T>` и `Arc<T>` для общего владения
   - Поймите, когда нужен `Box<T>` для выделения в куче
   - Освойте времена жизни для сложных задач

3. **Настоящие проекты**
   - Соберите утилиту командной строки с `clap`
   - Создайте веб-API на `axum` или `warp`
   - Напишите библиотеку и опубликуйте её на crates.io

### Рекомендуемые материалы

#### Книги
- **"The Rust Programming Language"** (бесплатно онлайн): официальная книга
- **"Rust by Example"** (бесплатно онлайн): примеры с практикой
- **"Programming Rust"** автора Jim Blandy: глубокий технический разбор

#### Онлайн-материалы
- [Rust Playground](https://play.rust-lang.org/): запуск кода в браузере
- [Rustlings](https://github.com/rust-lang/rustlings): интерактивные упражнения
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/): практические примеры

#### Проекты для практики
1. **Калькулятор командной строки**: тренирует перечисления и сопоставление с образцом
2. **Организатор файлов**: работа с файловой системой и обработкой ошибок
3. **Обработчик JSON**: изучение serde и преобразования данных
4. **HTTP-сервер**: понимание асинхронности и сетевого взаимодействия
5. **Библиотека для работы с базой данных**: освоение трейтов, обобщённых типов и обработки ошибок

### Частые ошибки разработчиков на C#

#### Путаница во владении
```rust
// ТАК НЕ НАДО: попытка применить перемещённое значение
fn wrong_way() {
    let s = String::from("hello");
    takes_ownership(s);
    // println!("{}", s); // ОШИБКА: s перемещён
}

// ТАК НАДО: применяйте ссылки или клонирование, когда нужно
fn right_way() {
    let s = String::from("hello");
    borrows_string(&s);
    println!("{}", s); // Можно: s всё ещё здесь владелец
}

fn takes_ownership(s: String) { /* s перемещён сюда */ }
fn borrows_string(s: &str) { /* s заимствован здесь */ }
```

#### Борьба с проверкой заимствований
```rust
// ТАК НЕ НАДО: несколько изменяемых ссылок
fn wrong_borrowing() {
    let mut v = vec![1, 2, 3];
    let r1 = &mut v;
    // let r2 = &mut v; // ОШИБКА: изменяемо заимствовать можно только один раз
}

// ТАК НАДО: ограничьте область изменяемых заимствований
fn right_borrowing() {
    let mut v = vec![1, 2, 3];
    {
        let r1 = &mut v;
        r1.push(4);
    } // здесь r1 выходит из области видимости
    
    let r2 = &mut v; // Можно: других изменяемых заимствований нет
    r2.push(5);
}
```

#### Ожидание значения null
```rust
// ТАК НЕ НАДО: ожидать поведения как с null
fn no_null_in_rust() {
    // let s: String = null; // В Rust null НЕТ!
}

// ТАК НАДО: применяйте Option<T> явно
fn use_option_instead() {
    let maybe_string: Option<String> = None;
    
    match maybe_string {
        Some(s) => println!("Got string: {}", s),
        None => println!("No string available"),
    }
}
```

### Последние советы

1. **Доверяйте компилятору**: ошибки Rust помогают, а не мешают
2. **Начинайте с малого**: сначала простые программы, затем постепенно усложняйте
3. **Читайте чужой код**: изучайте популярные крейты на GitHub
4. **Просите помощи**: сообщество Rust приветливое и отзывчивое
5. **Занимайтесь регулярно**: понятия Rust становятся естественными с практикой

Помните: у Rust есть кривая обучения, но она окупается безопасностью памяти,
производительностью и параллелизмом без страха. Система владения, которая сначала кажется
ограничением, становится сильным средством для написания корректных и эффективных программ.

---

**Поздравляем!** Теперь у вас есть прочная основа для перехода с C# на Rust. Начинайте
с простых проектов, будьте терпеливы в обучении и постепенно переходите к более сложным
приложениям. Выгоды Rust в безопасности и производительности оправдывают начальные вложения
в обучение.


<!-- ch16.2a: структурированное наблюдение через tracing -->
## Структурированное наблюдение: `tracing` в сравнении с ILogger и Serilog

Разработчик на C# привык к **структурированному журналированию** через `ILogger`, **Serilog**
или **NLog**, где сообщения несут типизированные свойства ключ-значение. Крейт `log` в Rust
даёт базовое журналирование по уровням, а **`tracing`** стал рабочим стандартом
структурированного наблюдения: он поддерживает интервалы, асинхронность и распределённую
трассировку.

### Почему `tracing`, а не `log`

| Свойство | Крейт `log` | Крейт `tracing` | Аналог в C# |
|---------|------------|-----------------|----------------|
| Сообщения по уровням | ✅ `info!()`, `error!()` | ✅ `info!()`, `error!()` | `ILogger.LogInformation()` |
| Структурированные поля | ❌ только подстановка в строку | ✅ типизированные поля ключ-значение | Serilog `Log.Information("{User}", user)` |
| Интервалы, то есть контекст области | ❌ | ✅ `#[instrument]`, `span!()` | `ILogger.BeginScope()` |
| Учёт асинхронности | ❌ контекст теряется на `.await` | ✅ интервалы проходят через `.await` | `Activity` и `DiagnosticSource` |
| Распределённая трассировка | ❌ | ✅ интеграция с OpenTelemetry | `System.Diagnostics.Activity` |
| Форматы вывода | базовые | JSON, читаемый, компактный, OTLP | приёмники Serilog |

### Начало работы
```toml
# Cargo.toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

### Базовое применение: структурированное журналирование
```csharp
// Serilog в C#
Log.Information("Processing order {OrderId} for {Customer}, total {Total:C}",
    orderId, customer.Name, order.Total);
// Вывод: Processing order 12345 for Alice, total $99.95
// JSON:  {"OrderId": 12345, "Customer": "Alice", "Total": 99.95, ...}
```

```rust
use tracing::{info, warn, error, debug, instrument};

// Структурированные поля: типизированные, без подстановки в строку
info!(order_id = 12345, customer = "Alice", total = 99.95,
      "Processing order");
// Вывод: INFO Processing order order_id=12345 customer="Alice" total=99.95
// JSON:  {"order_id": 12345, "customer": "Alice", "total": 99.95, ...}

// Значения из переменных
let order_id = 12345;
info!(order_id, "Order received");  // имя поля берётся из имени переменной

// Поля по условию
if let Some(promo) = promo_code {
    info!(order_id, promo_code = %promo, "Promo applied");
    //                        ^ знак % означает форматирование через Display
    //                        знак ? означал бы форматирование через Debug
}
```

### Интервалы: главная особенность для асинхронного кода

Интервалы задают контекст области, который несёт поля через вызовы функций и точки `.await`.
Это как `ILogger.BeginScope()`, но безопасно для асинхронного кода.

```csharp
// C#: Activity и BeginScope
using var activity = new Activity("ProcessOrder").Start();
activity.SetTag("order_id", orderId);

using (_logger.BeginScope(new Dictionary<string, object> { ["OrderId"] = orderId }))
{
    _logger.LogInformation("Starting processing");
    await ProcessPaymentAsync();
    _logger.LogInformation("Payment complete");  // OrderId всё ещё в области
}
```

```rust
use tracing::{info, instrument, Instrument};

// #[instrument] сам создаёт интервал с аргументами функции как полями
#[instrument(skip(db), fields(customer_name))]
async fn process_order(order_id: u64, db: &Database) -> Result<(), AppError> {
    let order = db.get_order(order_id).await?;
    
    // Добавляем поле в текущий интервал при работе
    tracing::Span::current().record("customer_name", &order.customer_name.as_str());
    
    info!("Starting processing");
    process_payment(&order).await?;        // контекст интервала сохраняется через .await!
    info!(items = order.items.len(), "Payment complete");
    Ok(())
}
// Каждое сообщение внутри функции автоматически несёт:
//   order_id=12345 customer_name="Alice"
// Даже во вложенных асинхронных вызовах!

// Ручное создание интервала, как BeginScope
async fn batch_process(orders: Vec<u64>, db: &Database) {
    for order_id in orders {
        let span = tracing::info_span!("process_order", order_id);
        
        // .instrument(span) привязывает интервал к фьючеру
        process_order(order_id, db)
            .instrument(span)
            .await
            .unwrap_or_else(|e| error!("Failed: {e}"));
    }
}
```

### Настройка приёмника, как приёмники Serilog

```rust
use tracing_subscriber::{fmt, EnvFilter, layer::SubscriberExt, util::SubscriberInitExt};

fn init_tracing() {
    // Разработка: читаемый вывод с цветом
    tracing_subscriber::registry()
        .with(EnvFilter::try_from_default_env()
            .unwrap_or_else(|_| "my_app=debug,tower_http=info".into()))
        .with(fmt::layer().pretty())  // Цветной вывод с отступами интервалов
        .init();
}

fn init_tracing_production() {
    // Рабочая среда: вывод JSON для сбора журналов, как приёмник JSON в Serilog
    tracing_subscriber::registry()
        .with(EnvFilter::new("my_app=info"))
        .with(fmt::layer().json())  // Структурированный JSON
        .init();
    // Вывод: {"timestamp":"...","level":"INFO","fields":{"order_id":123},...}
}
```

```bash
# Управление уровнями через переменную среды, как MinimumLevel в Serilog
RUST_LOG=my_app=debug,hyper=warn cargo run
RUST_LOG=trace cargo run  # всё подряд
```

### Шпаргалка перехода с Serilog на tracing

| Serilog и ILogger | tracing | Замечания |
|-------------------|---------|-------|
| `Log.Information("{Key}", val)` | `info!(key = val, "message")` | Поля типизированы, без подстановки в строку |
| `Log.ForContext("Key", val)` | `span.record("key", val)` | Добавляет поля в текущий интервал |
| `using BeginScope(...)` | `#[instrument]` или `info_span!()` | Автоматически при `#[instrument]` |
| `.WriteTo.Console()` | `fmt::layer()` | Читаемый вывод |
| `.WriteTo.Seq()` и `.File()` | `fmt::layer().json()` с записью в файл | Или крейт `tracing-appender` |
| `.Enrich.WithProperty()` | `span!(Level::INFO, "name", key = val)` | Поля интервала |
| `LogEventLevel.Debug` | `tracing::Level::DEBUG` | Понятие то же |
| Деструктуризация `{@Object}` | `field = ?value` для Debug или `%value` для Display | `?` это Debug, `%` это Display |

### Интеграция с OpenTelemetry
```toml
# Для распределённой трассировки, как System.Diagnostics с экспортёром OTLP
[dependencies]
tracing-opentelemetry = "0.22"
opentelemetry = "0.21"
opentelemetry-otlp = "0.14"
```

```rust
// Добавляем слой OpenTelemetry рядом с выводом в консоль
use tracing_opentelemetry::OpenTelemetryLayer;

fn init_otel() {
    let tracer = opentelemetry_otlp::new_pipeline()
        .tracing()
        .with_exporter(opentelemetry_otlp::new_exporter().tonic())
        .install_batch(opentelemetry_sdk::runtime::Tokio)
        .expect("Failed to create OTLP tracer");

    tracing_subscriber::registry()
        .with(OpenTelemetryLayer::new(tracer))  // Отправляет интервалы в Jaeger или Tempo
        .with(fmt::layer())                      // И печатает в консоль
        .init();
}
// Теперь интервалы #[instrument] автоматически становятся распределёнными трассами!
```

***
