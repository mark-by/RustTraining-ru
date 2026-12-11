## Журналирование и трассировка: syslog и printf превращаются в `log` и `tracing`

> **Что вы изучите:** двухуровневую архитектуру журналирования Rust, то есть фасад и серверную часть, крейты `log` и `tracing`, структурированное журналирование с интервалами, а также замену отладки через `printf` и `syslog`.

Диагностический код на C++ обычно применяет `printf`, `syslog` или свои средства
журналирования. В Rust есть стандартная двухуровневая архитектура: **фасадный** крейт,
то есть `log` или `tracing`, и **серверная часть**, то есть сама реализация журнала.

### Фасад `log`: универсальный API журналирования Rust

Крейт `log` даёт макросы, повторяющие уровни важности syslog. Библиотеки применяют макросы
`log`, а исполняемые файлы выбирают серверную часть:

```rust
// Cargo.toml
// [dependencies]
// log = "0.4"
// env_logger = "0.11"    # Одна из многих серверных частей

use log::{info, warn, error, debug, trace};

fn check_sensor(id: u32, temp: f64) {
    trace!("Reading sensor {id}");           // Самый подробный уровень
    debug!("Sensor {id} raw value: {temp}"); // Подробности для разработки

    if temp > 85.0 {
        warn!("Sensor {id} high temperature: {temp}°C");
    }
    if temp > 95.0 {
        error!("Sensor {id} CRITICAL: {temp}°C — initiating shutdown");
    }
    info!("Sensor {id} check complete");     // Обычная работа
}

fn main() {
    // Инициализация серверной части: обычно один раз в main()
    env_logger::init();  // Управляется переменной среды RUST_LOG

    check_sensor(0, 72.5);
    check_sensor(1, 91.0);
}
```

```bash
# Уровень журнала задаётся переменной среды
RUST_LOG=debug cargo run          # Показать debug и выше
RUST_LOG=warn cargo run           # Только warn и error
RUST_LOG=my_crate=trace cargo run # Фильтр по модулю
RUST_LOG=my_crate::gpu=debug,warn cargo run  # Смешанные уровни
```

### Сравнение с C++

| C++ | Rust, `log` | Замечания |
|-----|-------------|-------|
| `printf("DEBUG: %s\n", msg)` | `debug!("{msg}")` | Формат проверяется при компиляции |
| `syslog(LOG_ERR, "...")` | `error!("...")` | Куда писать, решает серверная часть |
| `#ifdef DEBUG` вокруг вызовов | `trace!` и `debug!` убираются при `max_level` | Нет затрат, когда выключено |
| Свой `Logger::log(level, msg)` | `log::info!("...")`: все крейты применяют один API | Универсальный фасад, сменная серверная часть |
| Подробность журнала по файлам | `RUST_LOG=crate::module=level` | Через среду, без пересборки |

### Крейт `tracing`: структурированное журналирование с интервалами

`tracing` расширяет `log` **структурированными полями** и **интервалами**, то есть
областями со временем. Это особенно полезно в диагностическом коде, где нужен контекст:

```rust
// Cargo.toml
// [dependencies]
// tracing = "0.1"
// tracing-subscriber = { version = "0.3", features = ["env-filter"] }

use tracing::{info, warn, error, instrument, info_span};

#[instrument(skip(data), fields(gpu_id = gpu_id, data_len = data.len()))]
fn run_gpu_test(gpu_id: u32, data: &[u8]) -> Result<(), String> {
    info!("Starting GPU test");

    let span = info_span!("ecc_check", gpu_id);
    let _guard = span.enter();  // Все журналы внутри области несут gpu_id

    if data.is_empty() {
        error!(gpu_id, "No test data provided");
        return Err("empty data".to_string());
    }

    // Структурированные поля: разбираются машиной, а не только подстановка в строку
    info!(
        gpu_id,
        temp_celsius = 72.5,
        ecc_errors = 0,
        "ECC check passed"
    );

    Ok(())
}

fn main() {
    // Инициализация приёмника tracing
    tracing_subscriber::fmt()
        .with_env_filter("debug")  // Или переменная среды RUST_LOG
        .with_target(true)          // Показывать путь модуля
        .with_thread_ids(true)      // Показывать идентификаторы потоков
        .init();

    let _ = run_gpu_test(0, &[1, 2, 3]);
}
```

Вывод через `tracing-subscriber`:
```rust
2026-02-15T10:30:00.123Z DEBUG ThreadId(01) run_gpu_test{gpu_id=0 data_len=3}: my_crate: Starting GPU test
2026-02-15T10:30:00.124Z  INFO ThreadId(01) run_gpu_test{gpu_id=0 data_len=3}:ecc_check{gpu_id=0}: my_crate: ECC check passed gpu_id=0 temp_celsius=72.5 ecc_errors=0
```

### `#[instrument]`: автоматическое создание интервала

Атрибут `#[instrument]` сам создаёт интервал с именем функции и её аргументами:

```rust
use tracing::instrument;

#[instrument]
fn parse_sel_record(record_id: u16, sensor_type: u8, data: &[u8]) -> Result<(), String> {
    // Каждый журнал внутри функции автоматически несёт:
    // record_id, sensor_type и data, если для неё есть Debug
    tracing::debug!("Parsing SEL record");
    Ok(())
}

// skip: исключить крупные или чувствительные аргументы из интервала
// fields: добавить вычисленные поля
#[instrument(skip(raw_buffer), fields(buf_len = raw_buffer.len()))]
fn decode_ipmi_response(raw_buffer: &[u8]) -> Result<Vec<u8>, String> {
    tracing::trace!("Decoding {} bytes", raw_buffer.len());
    Ok(raw_buffer.to_vec())
}
```

### `log` и `tracing`: что выбирать

| Свойство | `log` | `tracing` |
|--------|-------|-----------|
| **Сложность** | Просто: пять макросов | Богаче: интервалы, поля, `instrument` |
| **Структурированные данные** | Только подстановка в строку | Поля ключ-значение: `info!(gpu_id = 0, "msg")` |
| **Время и интервалы** | Нет | Да: `#[instrument]`, `span.enter()` |
| **Асинхронность** | Базовая | Полноценная: интервалы проходят через `.await` |
| **Совместимость** | Универсальный фасад | Совместим с `log` через переходный слой |
| **Когда брать** | Простые приложения и библиотеки | Диагностические средства, асинхронный код, наблюдение |

> **Рекомендация**: берите `tracing` для рабочих диагностических проектов со
> структурированным выводом. Берите `log` для простых библиотек, где важны минимальные
> зависимости. `tracing` содержит слой совместимости, поэтому библиотеки с макросами `log`
> работают и с приёмником `tracing`.

### Варианты серверной части

| Крейт серверной части | Куда пишет | Когда применять |
|--------------|--------|----------|
| `env_logger` | stderr, с цветом | Разработка, простые утилиты командной строки |
| `tracing-subscriber` | stderr, с форматированием | Рабочая среда с `tracing` |
| `syslog` | Системный syslog | Системные службы Linux |
| `tracing-journald` | Журнал systemd | Службы под управлением systemd |
| `tracing-appender` | Файлы с ротацией | Долго работающие службы |
| `tracing-opentelemetry` | Сборщик OpenTelemetry | Распределённая трассировка |

----
