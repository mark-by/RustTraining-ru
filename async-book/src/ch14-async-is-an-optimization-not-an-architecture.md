# 14. Асинхронность — оптимизация, а не архитектура 🔴

> **Что вы изучите:**
> - Почему асинхронность заражает весь код и почему это ошибка дизайна, а не достоинство
> - Приём «синхронное ядро, асинхронная оболочка»: большая часть кода остаётся проверяемой и отлаживаемой
> - Что делать в сложном случае: логика тоже требует ввода-вывода
> - Когда `spawn_blocking` — исправление, а когда симптом
> - Когда асинхронность действительно нужна в ядре логики
> - Почему синхронные библиотеки удобнее для композиции, чем асинхронные

Вы прочитали 13 глав об асинхронном Rust. Вот главное, чего книга ещё не сказала: **большая часть вашего кода не должна быть асинхронной.**

## Проблема раскраски функций

Боб Нистром в статье ["What Color is Your Function?"](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/) называет основную причину. Асинхронная функция может вызывать синхронную. Синхронная не может вызывать асинхронную. Если одна функция стала асинхронной, вся цепочка вызовов выше тоже обязана стать асинхронной.

В Rust это **хуже**, чем в C# или JavaScript. Асинхронность заражает не только подписи функций, но и типы:

| Синхронный код | Асинхронный аналог | Чем отличается |
|---|---|---|
| `fn process(&self)` | `async fn process(&self)` | Вызывающий код тоже должен быть асинхронным |
| `&mut T` | `Arc<Mutex<T>>` | Запущенным задачам нужны `'static + Send` |
| `std::sync::Mutex` | `tokio::sync::Mutex` | Другой тип, если блокировка удерживается через `.await` |
| Возврат `impl Trait` | `impl Future<Output = T> + Send` | Проще с RPITIT (Rust 1.75, глава 10), но раскраска остаётся |
| `#[test]` | `#[tokio::test]` | Тестам нужна среда исполнения |
| Трассировка стека: 5 кадров | Трассировка стека: 25 кадров | Половина кадров — внутренние кадры среды |

Каждая строка — решение, которое нужно принять, реализовать верно и поддерживать. И ни одно из них не относится к прикладной логике. Отрасль движется в обратную сторону. Виртуальные потоки Project Loom в Java и горутины Go позволяют писать синхронный на вид код, который среда исполнения дёшево распределяет. Rust выбрал явную асинхронность ради управления без накладных расходов. Но это управление стоит сложности, и платить за него нужно осознанно, а не по умолчанию.

## «Но потоки дороги»

Обычное возражение: «нам нужна асинхронность, потому что потоки дороги». В большинстве случаев команды ошибаются в оценке масштаба.

- **Память стека.** Каждый поток ОС резервирует 8 МБ виртуального адресного пространства (значение по умолчанию в Linux). Но ОС выделяет физические страницы только при обращении. Почти простаивающий поток занимает 20–80 КБ физической памяти.
- **Переключение контекста.** 1–5 мкс на современном оборудовании. При 50 одновременных запросах это незаметно. При 100 000 переключений в секунду это уже измеримо.
- **Создание потока.** 10–30 мкс в Linux. Пул потоков (rayon, `std::thread::scope`) сводит эту цену к нулю.

Честный порог, где асинхронность оправдывает сложность, — примерно **1–10 тысяч одновременных соединений, которые почти всё время ждут**. Здесь раскрываются epoll и io_uring: стек на каждое соединение становится заметной ценой. Ниже порога пул потоков проще, быстрее в отладке и достаточно быстр. Выше порога выигрывает асинхронность. Большинство сервисов остаются ниже порога.

## Сложный пример: логика тоже требует ввода-вывода

Простая чистая функция `fn add(a: i32, b: i32) -> i32` явно не требует асинхронности. Это неинтересный урок. Интересен случай, когда прикладной логике ввод-вывод *кажется* нужным: проверка остатков на складе, расчёт цены с запросом курса, конвейер заказа с поиском клиента.

Рассмотрим сервис обработки заказов. Вариант «всё асинхронно» выглядит естественно.

### Вариант A: асинхронность во всём ядре

```rust
// orders.rs: асинхронность на всех уровнях

pub async fn process_order(order: Order) -> Result<Receipt, OrderError> {
    // Шаг 1. Проверка: чистые бизнес-правила без ввода-вывода
    validate_items(&order)?;
    validate_quantities(&order)?;

    // Шаг 2. Проверка остатков: нужен запрос к базе данных
    let stock = inventory_client.check(&order.items).await?;
    if !stock.all_available() {
        return Err(OrderError::OutOfStock(stock.missing()));
    }

    // Шаг 3. Расчёт цены: чистая математика, но функция асинхронная,
    // потому что мы уже в асинхронном контексте
    let pricing = calculate_pricing(&order, &stock);

    // Шаг 4. Скидка: нужен вызов внешнего сервиса
    let discount = discount_service.lookup(order.customer_id).await?;
    let final_price = pricing.apply_discount(discount);

    // Шаг 5. Формирование чека: чистая функция
    Ok(Receipt::new(order, final_price))
}
```

Это *разумный* асинхронный код. Злоупотребления `Arc<Mutex>` нет, есть только последовательные `await`. Большинство разработчиков напишут так и пойдут дальше.

Но посмотрите, что получилось. `validate_items`, `validate_quantities`, `calculate_pricing` и `Receipt::new` — чистые функции. Они попали в асинхронный контекст только потому, что шаги 2 и 4 требуют ввода-вывода. Вся функция обязана быть асинхронной. Её тесты требуют среды исполнения. Каждый вызывающий наверх по цепочке тоже получил раскраску.

### Вариант B: синхронное ядро, асинхронная оболочка

Альтернатива: отделить *что решить* от *как получить данные*.

```rust
// core.rs: чистая бизнес-логика, без асинхронности и без зависимости от tokio

pub fn validate_order(order: &Order) -> Result<ValidatedOrder, OrderError> {
    validate_items(order)?;
    validate_quantities(order)?;
    Ok(ValidatedOrder::from(order))
}

pub fn check_stock(
    order: &ValidatedOrder,
    stock: &StockResult,
) -> Result<StockedOrder, OrderError> {
    if !stock.all_available() {
        return Err(OrderError::OutOfStock(stock.missing()));
    }
    Ok(StockedOrder::from(order, stock))
}

pub fn finalize(
    order: &StockedOrder,
    discount: Discount,
) -> Receipt {
    let pricing = calculate_pricing(order);
    let final_price = pricing.apply_discount(discount);
    Receipt::new(order, final_price)
}
```

```rust
// shell.rs: тонкая асинхронная оболочка.
//
// Примечание: оператор ? на сетевых вызовах требует
// impl From<reqwest::Error> for OrderError или единого перечисления
// ошибок. См. главу 12.

use crate::core;

pub async fn process_order(order: Order) -> Result<Receipt, OrderError> {
    // Синхронно: проверка
    let validated = core::validate_order(&order)?;

    // Асинхронно: получаем остатки. Это задача оболочки
    let stock = inventory_client.check(&validated.items).await?;

    // Синхронно: применяем бизнес-правило к полученным данным
    let stocked = core::check_stock(&validated, &stock)?;

    // Асинхронно: получаем скидку
    let discount = discount_service.lookup(order.customer_id).await?;

    // Синхронно: завершаем
    Ok(core::finalize(&stocked, discount))
}
```

Асинхронная оболочка — это **конвейер «получить → решить → получить → решить»**. Каждый шаг «решить» — синхронная функция. Она принимает результат ввода-вывода как аргумент, а не запрашивает его сама.

### Сравнение тестов

Синхронное ядро проверяет каждое бизнес-правило без среды исполнения и подмен:

```rust
#[test]
fn out_of_stock_rejects_order() {
    let order = validated_order(vec![item("widget", 10)]);
    let stock = stock_result(vec![("widget", 3)]); // доступно только 3

    let result = core::check_stock(&order, &stock);
    assert_eq!(result.unwrap_err(), OrderError::OutOfStock(vec!["widget"]));
}

#[test]
fn discount_applied_correctly() {
    let order = stocked_order(100_00); // цена в копейках
    let receipt = core::finalize(&order, Discount::Percent(15));
    assert_eq!(receipt.final_price, 85_00);
}
```

Асинхронная оболочка получает тонкий *интеграционный* тест. Он проверяет связи, а не логику:

```rust
#[tokio::test]
async fn process_order_integration() {
    let mock_inventory = mock_service(/* возвращает остатки */);
    let mock_discounts = mock_service(/* возвращает 10 % */);
    let receipt = process_order(sample_order()).await.unwrap();
    assert!(receipt.final_price > 0);
    // Корректность логики уже доказана тестами ядра выше
}
```

### Почему это важно

| Свойство | Асинхронность во всём ядре | Синхронное ядро и асинхронная оболочка |
|---|---|---|
| Бизнес-правила проверяют без среды исполнения | Нет | **Да** |
| Число модульных тестов с `#[tokio::test]` | Все | **Только интеграционные** |
| Ошибки ввода-вывода смешаны с ошибками логики | Да, один тип `Result` для обоих | **Нет**: ядро возвращает ошибки логики, оболочка обрабатывает ошибки ввода-вывода |
| `validate_order` применяют в утилите, WASM и пакетной обработке | Нет: tokio попадает транзитивно | **Да**: чистая `fn` |
| Трассировки стека через бизнес-логику | Перемешаны с кадрами среды | **Чистые** |
| Замена HTTP-клиента на gRPC | Требует правки функций ядра | **Правка только в оболочке** |

Главная мысль: **вызовы ввода-вывода на шагах 2 и 4 не обязаны быть внутри бизнес-логики. Это её входные данные.** Синхронное ядро принимает `StockResult` и `Discount` как аргументы. Откуда они пришли — HTTP, gRPC, тестовая заготовка или кэш — забота оболочки.

## Запах `spawn_blocking`

В главе 12 `spawn_blocking` показан как исправление случайной блокировки исполнителя. Это верное исправление для разового блокирующего вызова: `std::fs::read`, библиотека сжатия, старая функция FFI.

Но если вы оборачиваете в `spawn_blocking` большие участки кода:

```rust
async fn handler(req: Request) -> Response {
    // Если так выглядит ваш код, граница проведена неверно
    tokio::task::spawn_blocking(move || {
        let validated = validate(&req);       // синхронно
        let enriched = enrich(validated);      // синхронно
        let result = process(enriched);        // синхронно
        let output = format_response(result);  // синхронно
        output
    }).await.unwrap()
}
```

...этот код говорит вам: **логика никогда не была асинхронной.** Вам не нужен `spawn_blocking`. Вам нужен синхронный модуль, который асинхронный обработчик вызывает напрямую:

```rust
async fn handler(req: Request) -> Response {
    // validate, enrich, process и format синхронны.
    // spawn_blocking не нужен: они быстры и почти не нагружают процессор.
    let response = my_core::handle(req);
    response
}
```

Оставляйте `spawn_blocking` для действительно тяжёлых вычислений: разбор больших сообщений, обработка изображений, сжатие. Там время работы действительно заморит исполнитель. Для обычной бизнес-логики, которая выполняется за микросекунды, прямой синхронный вызов проще и правильнее.

## Библиотеки: сначала синхронный API

Для авторов библиотек вопрос границы ещё важнее. Синхронную библиотеку применяют и синхронный, и асинхронный код:

```rust
// Синхронная библиотека: применима везде
let report = my_lib::analyze(&data);

// Вызывающий A: синхронная утилита
fn main() {
    let report = my_lib::analyze(&data);
    println!("{report}");
}

// Вызывающий B: асинхронный обработчик, всё работает
async fn handler() -> Json<Report> {
    let report = my_lib::analyze(&data); // синхронный вызов в асинхронном контексте допустим
    Json(report)
}

// Вызывающий C: тяжёлый анализ. Он сам решает вынести работу в отдельный поток
async fn handler_heavy() -> Json<Report> {
    let data = data.clone();
    let report = tokio::task::spawn_blocking(move || {
        my_lib::analyze(&data) // границу асинхронности задаёт вызывающий
    }).await.unwrap();
    Json(report)
}
```

Асинхронная библиотека загоняет *всех* вызывающих в среду исполнения:

```rust
// Асинхронная библиотека: применима только в асинхронном контексте
let report = my_lib::analyze(&data).await; // вызывающий обязан быть асинхронным

// Синхронный вызывающий? Нужен block_on, и надежда, что вложенной среды нет.
let report = tokio::runtime::Runtime::new().unwrap().block_on(
    my_lib::analyze(&data)
); // хрупко: паника, если среда уже запущена
```

**По умолчанию делайте синхронный API.** Если библиотека только вычисляет, преобразует данные или разбирает текст, асинхронность ей не нужна. Если библиотека работает с вводом-выводом, дайте синхронное ядро и необязательный асинхронный слой за флагом сборки. Пусть границу выбирает вызывающий.

## Когда асинхронность нужна в ядре

Не всё можно разделить чисто. Асинхронность нужна в ядре логики в трёх случаях.

- **Разветвление и сбор — это и есть логика.** Если правило звучит «опроси 5 сервисов цен одновременно и верни минимальную», одновременность *является* логикой, а не технической обвязкой. Если вынести её в синхронный код с потоками, получится худшая копия асинхронности.
- **Потоковая обработка — это логика.** Обработка непрерывного потока событий с обратным давлением — нетривиальная прикладная логика, а не просто обёртка над вводом-выводом.
- **Долгоживущие соединения с состоянием.** Обработчики WebSocket, двунаправленные потоки gRPC и автоматы протоколов имеют переходы состояний, связанные с событиями ввода-вывода. Итоговый проект в [главе 17](ch17-capstone-project.md), асинхронный чат-сервер, — ровно этот случай: одновременные соединения, рассылка по комнатам и корректное завершение по своей природе асинхронны.

**Проверка:** если без `async` функцию пришлось бы заменять потоками, каналами или ручным опросом, асинхронность оправдана. Если без `async` достаточно удалить ключевое слово и ничего не менять, асинхронность была не нужна.

## Правило выбора

```mermaid
graph TD
    START["Нужна ли этой функции асинхронность?"] --> IO{"Работает с вводом-выводом?"}
    IO -->|Нет| SYNC["синхронная fn: всегда"]
    IO -->|Да| BOUNDARY{"Находится на границе?<br/>обработчик, главный цикл, accept()"}
    BOUNDARY -->|Да| ASYNC_SHELL["async fn: это оболочка"]
    BOUNDARY -->|Нет| CORE_IO{"Ввод-вывод — суть логики?<br/>разветвление, поток,<br/>соединение с состоянием"}
    CORE_IO -->|Да| ASYNC_CORE["async fn: оправдана"]
    CORE_IO -->|Нет| EXTRACT["Вынесите логику в синхронную fn.<br/>Передайте результаты ввода-вывода<br/>аргументами."]

    style SYNC fill:#d4efdf,stroke:#27ae60,color:#000
    style ASYNC_SHELL fill:#e8f4f8,stroke:#2980b9,color:#000
    style ASYNC_CORE fill:#e8f4f8,stroke:#2980b9,color:#000
    style EXTRACT fill:#d4efdf,stroke:#27ae60,color:#000
```

> **Правило:** начинайте с синхронного кода. Добавляйте асинхронность только на внешней границе ввода-вывода. Переносите её внутрь, только если можете назвать *конкретные одновременные операции ввода-вывода*, которые оправдывают сложность.

---

<details>
<summary><strong>🏋️ Упражнение: вынесите синхронное ядро</strong> (нажмите, чтобы раскрыть)</summary>

Этот обработчик axum смешивает логику и ввод-вывод. Перестройте его в синхронный модуль ядра и тонкую асинхронную оболочку.

```rust
use axum::{Json, extract::Path};

async fn get_device_report(Path(device_id): Path<String>) -> Result<Json<Report>, AppError> {
    // Получаем исходные данные телеметрии устройства по HTTP
    let raw = reqwest::get(format!("http://bmc-{device_id}/telemetry"))
        .await?
        .json::<RawTelemetry>()
        .await?;

    // Бизнес-логика: преобразуем исходные показания датчиков
    // в откалиброванные значения
    let mut readings = Vec::new();
    for sensor in &raw.sensors {
        let calibrated = (sensor.raw_value as f64) * sensor.scale + sensor.offset;
        if calibrated < sensor.min_valid || calibrated > sensor.max_valid {
            return Err(AppError::SensorOutOfRange {
                name: sensor.name.clone(),
                value: calibrated,
            });
        }
        readings.push(CalibratedReading {
            name: sensor.name.clone(),
            value: calibrated,
            unit: sensor.unit.clone(),
        });
    }

    // Бизнес-логика: определяем состояние устройства
    let critical_count = readings.iter()
        .filter(|r| r.value > 90.0)
        .count();
    let health = if critical_count > 2 { Health::Critical }
                 else if critical_count > 0 { Health::Warning }
                 else { Health::Ok };

    // Получаем метаданные устройства из сервиса инвентаризации
    let meta = reqwest::get(format!("http://inventory/devices/{device_id}"))
        .await?
        .json::<DeviceMetadata>()
        .await?;

    Ok(Json(Report {
        device_id,
        device_name: meta.name,
        health,
        readings,
        timestamp: chrono::Utc::now(),
    }))
}
```

**Цели:**

1. Создайте `core.rs` с синхронными функциями `calibrate_sensors`, `classify_health` и `build_report`
2. Создайте `shell.rs` с тонким асинхронным обработчиком: получает данные, затем вызывает синхронное ядро
3. Напишите тесты `#[test]`, а не `#[tokio::test]`, для трёх случаев: показание вне диапазона, пороги классификации, обычный отчёт

**Подсказки:**
- Синхронное ядро принимает `RawTelemetry` и `DeviceMetadata` как входные данные. Оно не должно знать, что они пришли по HTTP.
- Понадобятся небольшие вспомогательные функции для тестовых данных: `raw_telemetry()`, `sensor()`, `reading()`, `device_meta()`. Их подписи понятны из примеров применения.

<details>
<summary>🔑 Решение</summary>

```rust
// core.rs: без асинхронных зависимостей

pub fn calibrate_sensors(raw: &RawTelemetry) -> Result<Vec<CalibratedReading>, AppError> {
    raw.sensors.iter().map(|sensor| {
        let calibrated = (sensor.raw_value as f64) * sensor.scale + sensor.offset;
        if calibrated < sensor.min_valid || calibrated > sensor.max_valid {
            return Err(AppError::SensorOutOfRange {
                name: sensor.name.clone(),
                value: calibrated,
            });
        }
        Ok(CalibratedReading {
            name: sensor.name.clone(),
            value: calibrated,
            unit: sensor.unit.clone(),
        })
    }).collect()
}

pub fn classify_health(readings: &[CalibratedReading]) -> Health {
    let critical_count = readings.iter()
        .filter(|r| r.value > 90.0)
        .count();
    if critical_count > 2 { Health::Critical }
    else if critical_count > 0 { Health::Warning }
    else { Health::Ok }
}

pub fn build_report(
    device_id: String,
    readings: Vec<CalibratedReading>,
    meta: &DeviceMetadata,
) -> Report {
    Report {
        device_id,
        device_name: meta.name.clone(),
        health: classify_health(&readings),
        readings,
        timestamp: chrono::Utc::now(),
    }
}
```

```rust
// shell.rs: только граница асинхронности

pub async fn get_device_report(
    Path(device_id): Path<String>,
) -> Result<Json<Report>, AppError> {
    let raw = reqwest::get(format!("http://bmc-{device_id}/telemetry"))
        .await?
        .json::<RawTelemetry>()
        .await?;

    let readings = core::calibrate_sensors(&raw)?;

    let meta = reqwest::get(format!("http://inventory/devices/{device_id}"))
        .await?
        .json::<DeviceMetadata>()
        .await?;

    Ok(Json(core::build_report(device_id, readings, &meta)))
}
```

```rust
// core_tests.rs: среда исполнения не нужна

// Вспомогательные функции для тестовых данных: без ввода-вывода
fn sensor(name: &str, raw_value: f64, valid_range: std::ops::Range<f64>) -> RawSensor {
    RawSensor {
        name: name.into(),
        raw_value,
        scale: 1.0,
        offset: 0.0,
        min_valid: valid_range.start,
        max_valid: valid_range.end,
        unit: "unit".into(),
    }
}

fn raw_telemetry(sensors: Vec<RawSensor>) -> RawTelemetry {
    RawTelemetry { sensors }
}

fn reading(name: &str, value: f64) -> CalibratedReading {
    CalibratedReading { name: name.into(), value, unit: "unit".into() }
}

fn device_meta(name: &str) -> DeviceMetadata {
    DeviceMetadata { name: name.into() }
}

#[test]
fn sensor_out_of_range_rejected() {
    let raw = raw_telemetry(vec![sensor("gpu_temp", 105.0, 0.0..100.0)]);
    let result = core::calibrate_sensors(&raw);
    assert!(matches!(result, Err(AppError::SensorOutOfRange { .. })));
}

#[test]
fn health_classification() {
    let readings = vec![
        reading("a", 50.0),  // норма
        reading("b", 95.0),  // критично
        reading("c", 91.0),  // критично
        reading("d", 92.0),  // критично
    ];
    assert_eq!(core::classify_health(&readings), Health::Critical);
}

#[test]
fn normal_report() {
    let raw = raw_telemetry(vec![sensor("fan_rpm", 3000.0, 0.0..10000.0)]);
    let readings = core::calibrate_sensors(&raw).unwrap();
    let meta = device_meta("gpu-node-42");
    let report = core::build_report("dev-1".into(), readings, &meta);
    assert_eq!(report.health, Health::Ok);
    assert_eq!(report.readings.len(), 1);
}
```

**Что изменилось:** асинхронный обработчик уменьшился с 30 строк смешанной логики и ввода-вывода до 8 строк чистой оркестрации. Бизнес-правила (калибровка, проверка диапазона, пороги состояния) проверяют через `#[test]`. Тест идёт миллисекунды и не зависит от tokio, reqwest и поддельного HTTP-сервера.

</details>
</details>

---

> **Главное:**
>
> 1. Асинхронность — **оптимизация мультиплексирования ввода-вывода**, а не архитектура приложения. Большая часть бизнес-логики синхронна.
> 2. **Синхронное ядро, асинхронная оболочка.** Бизнес-правила живут в чистых синхронных функциях и получают результаты ввода-вывода аргументами. Асинхронная оболочка строит последовательность запросов и вызывает ядро.
> 3. Если вы оборачиваете большие блоки в `spawn_blocking`, **граница проведена неверно**. Перенесите логику в синхронный модуль.
> 4. **Библиотекам нужен синхронный API по умолчанию.** Асинхронная библиотека загоняет всех вызывающих в среду исполнения. Синхронная позволяет вызывающему самому задать границу.
> 5. Асинхронность оправдана при **разветвлении и сборе, потоковой обработке и соединениях с состоянием**. Там одновременность *является* бизнес-логикой.
>
> **См. также:** [глава 12 — типичные ошибки](ch12-common-pitfalls.md) о `spawn_blocking` как тактическом исправлении · [глава 13 — промышленные приёмы](ch13-production-patterns.md) об обратном давлении и структурированной многозадачности · [глава 17 — итоговый проект: асинхронный чат-сервер](ch17-capstone-project.md), где асинхронность — верная архитектура
