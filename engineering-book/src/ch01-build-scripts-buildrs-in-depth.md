# Сценарии сборки — `build.rs` подробно 🟢

> **Что вы изучите:**
> - Как `build.rs` встраивается в конвейер сборки Cargo и когда он работает
> - Пять рабочих приёмов: константы времени компиляции, сборка C и C++, генерация кода protobuf, линковка через `pkg-config`, обнаружение возможностей
> - Антипаттерны, которые замедляют сборку или ломают кросс-компиляцию
> - Как совместить прослеживаемость и воспроизводимость сборки
>
> **Связанные главы:** [кросс-компиляция](ch02-cross-compilation-one-source-many-target.md) применяет сценарии сборки для целевых платформ · [`no_std` и возможности](ch09-no-std-and-feature-verification.md) расширяет флаги `cfg`, заданные здесь · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) управляет сценариями сборки в автоматизации

Любой пакет Cargo может содержать файл `build.rs` в корне крейта. Cargo компилирует и запускает этот файл *до* компиляции крейта. Сценарий сборки передаёт данные обратно в Cargo через инструкции `println!` в стандартный вывод.

### Что такое build.rs и когда он работает

```text
┌─────────────────────────────────────────────────────────┐
│                  Конвейер сборки Cargo                   │
│                                                         │
│  1. Разрешение зависимостей                             │
│  2. Загрузка крейтов                                    │
│  3. Компиляция build.rs  ← обычный Rust, идёт на HOST   │
│  4. Запуск build.rs      ← stdout → инструкции Cargo    │
│  5. Компиляция крейта (с инструкциями из шага 4)        │
│  6. Линковка                                            │
└─────────────────────────────────────────────────────────┘
```

Основные факты:

- `build.rs` работает на **хост-машине**, а не на целевой. При кросс-компиляции сценарий сборки работает на машине разработчика, даже если итоговый двоичный файл предназначен другой архитектуре.
- Область действия сценария ограничена его пакетом. Он не влияет на сборку других крейтов. Исключение: пакет объявляет ключ `links` в `Cargo.toml`. Тогда он передаёт метаданные зависимым крейтам через `cargo::metadata=KEY=VALUE`.
- Сценарий работает **при каждом** обнаружении изменения. Инструкции `cargo::rerun-if-changed` ограничивают повторные запуски.

> **Примечание (Rust 1.71+).** Cargo запоминает отпечаток скомпилированного `build.rs`. Если двоичный файл не изменился, сценарий не запускают заново, даже когда метки времени исходников изменились. При этом `cargo::rerun-if-changed=build.rs` по-прежнему полезен. Без *любой* инструкции `rerun-if-changed` Cargo запускает `build.rs` при изменении **любого файла пакета**, а не только `build.rs`. Инструкция `cargo::rerun-if-changed=build.rs` ограничивает запуск изменением самого `build.rs`. В больших крейтах это заметно экономит время компиляции.
- Сценарий может передавать *флаги cfg*, *переменные окружения*, *аргументы линковщика* и *пути к файлам*, которые использует основной крейт.

Минимальная запись в `Cargo.toml`:

```toml
[package]
name = "my-crate"
version = "0.1.0"
edition = "2021"
build = "build.rs"       # По умолчанию: Cargo ищет build.rs сам
# build = "src/build.rs" # или разместите файл в другом месте
```

### Протокол инструкций Cargo

Сценарий сборки общается с Cargo через инструкции в стандартном выводе. С Rust 1.77 предпочтителен префикс `cargo::` вместо старого `cargo:`.

| Инструкция | Назначение |
|-------------|---------|
| `cargo::rerun-if-changed=PATH` | Запускать `build.rs` заново только при изменении PATH |
| `cargo::rerun-if-env-changed=VAR` | Запускать заново только при изменении переменной окружения VAR |
| `cargo::rustc-link-lib=NAME` | Линковать с системной библиотекой NAME |
| `cargo::rustc-link-search=PATH` | Добавить PATH в путь поиска библиотек |
| `cargo::rustc-cfg=KEY` | Задать флаг `#[cfg(KEY)]` для условной компиляции |
| `cargo::rustc-cfg=KEY="VALUE"` | Задать флаг `#[cfg(KEY = "VALUE")]` |
| `cargo::rustc-env=KEY=VALUE` | Задать переменную окружения, доступную через `env!()` |
| `cargo::rustc-cdylib-link-arg=FLAG` | Передать FLAG линковщику для целей cdylib |
| `cargo::warning=MESSAGE` | Показать предупреждение при компиляции |
| `cargo::metadata=KEY=VALUE` | Сохранить метаданные, доступные зависимым крейтам |

```rust
// build.rs: минимальный пример
fn main() {
    // Повторный запуск только при изменении самого build.rs
    println!("cargo::rerun-if-changed=build.rs");

    // Задаём переменную окружения времени компиляции
    let timestamp = std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .map(|d| d.as_secs().to_string())
        .unwrap_or_else(|_| "0".into());
    println!("cargo::rustc-env=BUILD_TIMESTAMP={timestamp}");
}
```

### Приём 1: константы времени компиляции

Самый частый случай: записать метаданные сборки в двоичный файл, чтобы выводить их во время работы: хеш git, дату сборки, идентификатор задания CI.

```rust
// build.rs
use std::process::Command;

fn main() {
    println!("cargo::rerun-if-changed=.git/HEAD");
    println!("cargo::rerun-if-changed=.git/refs");

    // Хеш фиксации git
    let output = Command::new("git")
        .args(["rev-parse", "--short", "HEAD"])
        .output()
        .expect("git not found");
    let git_hash = String::from_utf8_lossy(&output.stdout).trim().to_string();
    println!("cargo::rustc-env=GIT_HASH={git_hash}");

    // Профиль сборки: debug или release
    let profile = std::env::var("PROFILE").unwrap_or_else(|_| "unknown".into());
    println!("cargo::rustc-env=BUILD_PROFILE={profile}");

    // Тройка цели
    let target = std::env::var("TARGET").unwrap_or_else(|_| "unknown".into());
    println!("cargo::rustc-env=BUILD_TARGET={target}");
}
```

```rust
// src/main.rs: читаем значения времени сборки
fn print_version() {
    println!(
        "{} {} (git:{} target:{} profile:{})",
        env!("CARGO_PKG_NAME"),
        env!("CARGO_PKG_VERSION"),
        env!("GIT_HASH"),
        env!("BUILD_TARGET"),
        env!("BUILD_PROFILE"),
    );
}
```

> **Встроенные переменные окружения Cargo** доступны без `build.rs`: `CARGO_PKG_NAME`, `CARGO_PKG_VERSION`, `CARGO_PKG_AUTHORS`, `CARGO_PKG_DESCRIPTION`, `CARGO_MANIFEST_DIR`. См. [полный список](https://doc.rust-lang.org/cargo/reference/environment-variables.html#environment-variables-cargo-sets-for-crates).

### Приём 2: сборка кода C и C++ через крейт `cc`

Когда крейт Rust оборачивает библиотеку C или требует небольшой помощник на C (частый случай в работе с оборудованием), крейт [`cc`](https://docs.rs/cc) упрощает сборку внутри `build.rs`.

```toml
# Cargo.toml
[build-dependencies]
cc = "1.0"
```

```rust
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=csrc/");

    cc::Build::new()
        .file("csrc/ipmi_raw.c")
        .file("csrc/smbios_parser.c")
        .include("csrc/include")
        .flag("-Wall")
        .flag("-Wextra")
        .opt_level(2)
        .compile("diag_helpers");
    // Команда создаёт libdiag_helpers.a и сама выдаёт нужные
    // инструкции cargo::rustc-link-lib и cargo::rustc-link-search.
}
```

```rust
// src/lib.rs: привязки FFI к собранному коду C
extern "C" {
    fn ipmi_raw_command(
        netfn: u8,
        cmd: u8,
        data: *const u8,
        data_len: usize,
        response: *mut u8,
        response_len: *mut usize,
    ) -> i32;
}

/// Безопасная обёртка над низкоуровневым интерфейсом команд IPMI.
/// Предполагается перечисление IpmiError { CommandFailed(i32), ... }
pub fn send_ipmi_command(netfn: u8, cmd: u8, data: &[u8]) -> Result<Vec<u8>, IpmiError> {
    let mut response = vec![0u8; 256];
    let mut response_len: usize = response.len();

    // БЕЗОПАСНОСТЬ: буфер response достаточно велик,
    // response_len инициализирован верно.
    let rc = unsafe {
        ipmi_raw_command(
            netfn,
            cmd,
            data.as_ptr(),
            data.len(),
            response.as_mut_ptr(),
            &mut response_len,
        )
    };

    if rc != 0 {
        return Err(IpmiError::CommandFailed(rc));
    }
    response.truncate(response_len);
    Ok(response)
}
```

Для кода C++ примените `.cpp(true)` и `.flag("-std=c++17")`:

```rust
// build.rs: вариант для C++
fn main() {
    println!("cargo::rerun-if-changed=cppsrc/");

    cc::Build::new()
        .cpp(true)
        .file("cppsrc/vendor_parser.cpp")
        .flag("-std=c++17")
        .flag("-fno-exceptions")    // как в модели Rust без исключений
        .compile("vendor_helpers");
}
```

### Приём 3: Protocol Buffers и генерация кода

Сценарии сборки хорошо подходят для генерации кода: файлы схем `.proto`, `.fbs` или `.json` превращаются в исходный код Rust при компиляции. Вот приём для protobuf через [`prost-build`](https://docs.rs/prost-build):

```toml
# Cargo.toml
[build-dependencies]
prost-build = "0.13"
```

```rust
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=proto/");

    prost_build::compile_protos(
        &["proto/diagnostics.proto", "proto/telemetry.proto"],
        &["proto/"],
    )
    .expect("Failed to compile protobuf definitions");
}
```

```rust
// src/lib.rs: подключаем порождённый код
pub mod diagnostics {
    include!(concat!(env!("OUT_DIR"), "/diagnostics.rs"));
}

pub mod telemetry {
    include!(concat!(env!("OUT_DIR"), "/telemetry.rs"));
}
```

> **`OUT_DIR`** — каталог, который Cargo передаёт сценарию сборки для порождённых файлов. У каждого крейта свой `OUT_DIR` внутри `target/`.

### Приём 4: линковка системных библиотек через `pkg-config`

Для системных библиотек с файлами `.pc` (systemd, OpenSSL, libpci) крейт [`pkg-config`](https://docs.rs/pkg-config) опрашивает систему и выдаёт нужные инструкции линковки:

```toml
# Cargo.toml
[build-dependencies]
pkg-config = "0.3"
```

```rust
// build.rs
fn main() {
    // Ищем libpci: применяется для перечисления устройств PCIe
    pkg_config::Config::new()
        .atleast_version("3.6.0")
        .probe("libpci")
        .expect("libpci >= 3.6.0 not found — install pciutils-dev");

    // Ищем libsystemd: необязательно, для интеграции с sd_notify
    if pkg_config::probe_library("libsystemd").is_ok() {
        println!("cargo::rustc-cfg=has_systemd");
    }
}
```

```rust
// src/lib.rs: условная компиляция по результату pkg-config
#[cfg(has_systemd)]
mod systemd_notify {
    extern "C" {
        fn sd_notify(unset_environment: i32, state: *const std::ffi::c_char) -> i32;
    }

    pub fn notify_ready() {
        let state = std::ffi::CString::new("READY=1").unwrap();
        // БЕЗОПАСНОСТЬ: state — корректная C-строка с нулём в конце.
        unsafe { sd_notify(0, state.as_ptr()) };
    }
}

#[cfg(not(has_systemd))]
mod systemd_notify {
    pub fn notify_ready() {
        // ничего не делает в системах без systemd
    }
}
```

### Приём 5: обнаружение возможностей и условная компиляция

Сценарий сборки может проверить окружение компиляции и задать флаги cfg для условных ветвей основного крейта.

**Определение архитектуры процессора и ОС** (безопасно: это константы времени компиляции):

```rust
// build.rs: определяем возможности процессора и ОС
fn main() {
    println!("cargo::rerun-if-changed=build.rs");

    let target = std::env::var("TARGET").unwrap();
    let target_os = std::env::var("CARGO_CFG_TARGET_OS").unwrap();

    // Включаем оптимизированные пути AVX2 на x86_64
    if target.starts_with("x86_64") {
        println!("cargo::rustc-cfg=has_x86_64");
    }

    // Включаем пути NEON на aarch64
    if target.starts_with("aarch64") {
        println!("cargo::rustc-cfg=has_aarch64");
    }

    // Проверяем наличие /dev/ipmi0 на этапе сборки
    if target_os == "linux" && std::path::Path::new("/dev/ipmi0").exists() {
        println!("cargo::rustc-cfg=has_ipmi_device");
    }
}
```

> ⚠️ **Пример антипаттерна.** Код ниже выглядит заманчиво, но создаёт проблемы. **Не применяйте его в рабочей системе.**

```rust
// build.rs: ПЛОХО, определяем оборудование во время сборки
fn main() {
    // АНТИПАТТЕРН: двоичный файл привязан к оборудованию сборочной
    // машины. Если собрать на машине с видеокартой и развернуть
    // на машине без неё, файл молча предполагает наличие видеокарты.
    if std::process::Command::new("accel-query")
        .arg("--query-gpu=name")
        .arg("--format=csv,noheader")
        .output()
        .is_ok()
    {
        println!("cargo::rustc-cfg=has_accel_device");
    }
}
```

```rust
// src/gpu.rs: код, который зависит от результата сборки
pub fn query_gpu_info() -> GpuResult {
    #[cfg(has_accel_device)]
    {
        run_accel_query()
    }

    #[cfg(not(has_accel_device))]
    {
        GpuResult::NotAvailable("accel-query not found at build time".into())
    }
}
```

> ⚠️ **Почему это неверно.** Для необязательного оборудования определять устройство во время работы почти всегда лучше, чем во время сборки. Собранный файл *привязан к конфигурации сборочной машины* и поведёт себя иначе на целевой. Определяйте во время сборки только возможности, которые действительно фиксированы при компиляции: архитектуру, ОС, наличие библиотек. Оборудование вроде видеокарт определяйте во время работы через `which accel-query` или проверку `accel-mgmt`.

### Антипаттерны и ловушки

| Антипаттерн | Чем плох | Исправление |
|-------------|-------------|-----|
| Нет `rerun-if-changed` | `build.rs` работает при *каждой* сборке и замедляет итерации | Всегда выдавайте хотя бы `cargo::rerun-if-changed=build.rs` |
| Сетевые вызовы в `build.rs` | Сборка не работает без сети и невоспроизводима | Скачайте файлы заранее или вынесите загрузку в отдельный шаг |
| Запись в `src/` | Cargo не ожидает изменения исходников во время сборки | Пишите в `OUT_DIR` и подключайте через `include!()` |
| Тяжёлые вычисления | Замедляют каждую команду `cargo build` | Кэшируйте результат в `OUT_DIR` и ограничьте запуск через `rerun-if-changed` |
| Игнорирование кросс-компиляции | `Command::new("gcc")` без учёта `$CC` | Применяйте крейт `cc`: он сам настраивает набор инструментов для целевой платформы |
| Паника без контекста | `unwrap()` даёт невнятную ошибку «build script failed» | Применяйте `.expect("понятное сообщение")` или `cargo::warning=` |

### Применение: встраивание метаданных сборки

Сейчас проект применяет `env!("CARGO_PKG_VERSION")` для вывода версии. Сценарий сборки добавит более подробные метаданные:

```rust
// build.rs: предлагаемое дополнение
fn main() {
    println!("cargo::rerun-if-changed=.git/HEAD");
    println!("cargo::rerun-if-changed=.git/refs");
    println!("cargo::rerun-if-changed=build.rs");

    // Встраиваем хеш git для прослеживаемости в отчётах диагностики
    if let Ok(output) = std::process::Command::new("git")
        .args(["rev-parse", "--short=10", "HEAD"])
        .output()
    {
        let hash = String::from_utf8_lossy(&output.stdout).trim().to_string();
        println!("cargo::rustc-env=APP_GIT_HASH={hash}");
    } else {
        println!("cargo::rustc-env=APP_GIT_HASH=unknown");
    }

    // Встраиваем метку времени сборки для сопоставления отчётов
    let timestamp = std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .map(|d| d.as_secs().to_string())
        .unwrap_or_else(|_| "0".into());
    println!("cargo::rustc-env=APP_BUILD_EPOCH={timestamp}");

    // Передаём тройку цели: полезна при развёртывании
    // на разных архитектурах
    let target = std::env::var("TARGET").unwrap_or_else(|_| "unknown".into());
    println!("cargo::rustc-env=APP_TARGET={target}");
}
```

```rust
// src/version.rs: читаем метаданные
pub struct BuildInfo {
    pub version: &'static str,
    pub git_hash: &'static str,
    pub build_epoch: &'static str,
    pub target: &'static str,
}

pub const BUILD_INFO: BuildInfo = BuildInfo {
    version: env!("CARGO_PKG_VERSION"),
    git_hash: env!("APP_GIT_HASH"),
    build_epoch: env!("APP_BUILD_EPOCH"),
    target: env!("APP_TARGET"),
};

impl BuildInfo {
    /// Разбирает метку времени при необходимости. Преобразование
    /// `const &str` в `u64` невозможно в стабильном Rust:
    /// функции `const` для разбора строки нет.
    pub fn build_epoch_secs(&self) -> u64 {
        self.build_epoch.parse().unwrap_or(0)
    }
}

impl std::fmt::Display for BuildInfo {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "DiagTool v{} (git:{} target:{})",
            self.version, self.git_hash, self.target
        )
    }
}
```

> **Вывод по проекту:** в коде нет ни одного `build.rs`, хотя крейтов много. Причина: код написан на чистом Rust без зависимостей от C, без генерации и без линковки системных библиотек. Когда такие задачи появляются, `build.rs` — нужный инструмент. Но не добавляйте его «просто так». Отсутствие сценариев сборки в большом коде — признак чистой архитектуры, а не пробел. О том, как проект управляет цепочкой поставок без своей логики сборки, см. [управление зависимостями](ch06-dependency-management-and-supply-chain-s.md).

### Попробуйте сами

1. **Встройте метаданные git.** Создайте `build.rs`, который передаёт `APP_GIT_HASH` и `APP_BUILD_EPOCH` как переменные окружения. Прочитайте их через `env!()` в `main.rs` и напечатайте сведения о сборке. Проверьте, что хеш меняется после фиксации.

2. **Проверьте системную библиотеку.** Напишите `build.rs`, который через `pkg-config` ищет `libz` (zlib) и передаёт `cargo::rustc-cfg=has_zlib` при успехе. В `main.rs` выводите «zlib available» или «zlib not found» по флагу cfg.

3. **Вызовите ошибку сборки намеренно.** Удалите строку `rerun-if-changed` из `build.rs` и посмотрите, сколько раз сценарий запускается при `cargo build` и `cargo test`. Затем верните строку и сравните.

### Воспроизводимые сборки

Глава 1 учит встраивать метки времени и хеши git в двоичные файлы. Это полезно для прослеживаемости, но **противоречит воспроизводимости сборки**: свойству, при котором одна и та же сборка всегда даёт один и тот же двоичный файл.

**Противоречие:**

| Цель | Как достигается | Цена |
|------|-------------|-----|
| Прослеживаемость | `APP_BUILD_EPOCH` в двоичном файле | Каждая сборка уникальна, целостность не проверить |
| Воспроизводимость | `cargo build --locked` всегда даёт одинаковый результат | Метаданных времени сборки нет |

**Практическое решение:**

```bash
# 1. Всегда применяйте --locked в CI: так Cargo.lock учитывается
cargo build --release --locked
# Ошибка, если Cargo.lock отсутствует или устарел.
# Так ловится проблема «у меня работает».

# 2. Для критичных к воспроизводимости сборок задайте SOURCE_DATE_EPOCH
SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) cargo build --release --locked
# Берётся время последней фиксации, а не текущее:
# одна фиксация даёт один двоичный файл.
```

```rust
// В build.rs: учитываем SOURCE_DATE_EPOCH для воспроизводимости
let timestamp = std::env::var("SOURCE_DATE_EPOCH")
    .unwrap_or_else(|_| {
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .map(|d| d.as_secs().to_string())
            .unwrap_or_else(|_| "0".into())
    });
println!("cargo::rustc-env=APP_BUILD_EPOCH={timestamp}");
```

> **Лучшая практика:** учитывайте `SOURCE_DATE_EPOCH` в сценарии сборки. Тогда сборки выпуска воспроизводимы: хеш git, зафиксированные зависимости и постоянная метка времени дают один и тот же двоичный файл. Сборки разработки при этом получают текущее время.

### Схема выбора для сценария сборки

```mermaid
flowchart TD
    START["Нужна работа во время сборки?"] -->|Нет| SKIP["build.rs не нужен"]
    START -->|Да| WHAT{"Какая работа?"}

    WHAT -->|"Метаданные"| P1["Приём 1<br/>Константы времени компиляции"]
    WHAT -->|"Сборка C и C++"| P2["Приём 2<br/>Крейт cc"]
    WHAT -->|"Генерация кода"| P3["Приём 3<br/>prost-build / tonic-build"]
    WHAT -->|"Системная библиотека"| P4["Приём 4<br/>pkg-config"]
    WHAT -->|"Обнаружение возможностей"| P5["Приём 5<br/>Флаги cfg"]

    P1 --> RERUN["Всегда выдавайте<br/>cargo::rerun-if-changed"]
    P2 --> RERUN
    P3 --> RERUN
    P4 --> RERUN
    P5 --> RERUN

    style SKIP fill:#91e5a3,color:#000
    style RERUN fill:#ffd43b,color:#000
    style P1 fill:#e3f2fd,color:#000
    style P2 fill:#e3f2fd,color:#000
    style P3 fill:#e3f2fd,color:#000
    style P4 fill:#e3f2fd,color:#000
    style P5 fill:#e3f2fd,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: отметка версии

Создайте минимальный крейт с `build.rs`. Сценарий встраивает текущий хеш git и профиль сборки в переменные окружения. Напечатайте их из `main()`. Проверьте, что вывод различается в сборке debug и release.

<details>
<summary>Решение</summary>

```rust
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=.git/HEAD");
    println!("cargo::rerun-if-changed=build.rs");

    let hash = std::process::Command::new("git")
        .args(["rev-parse", "--short", "HEAD"])
        .output()
        .map(|o| String::from_utf8_lossy(&o.stdout).trim().to_string())
        .unwrap_or_else(|_| "unknown".into());
    println!("cargo::rustc-env=GIT_HASH={hash}");
    println!("cargo::rustc-env=BUILD_PROFILE={}", std::env::var("PROFILE").unwrap_or_default());
}
```

```rust,ignore
// src/main.rs
fn main() {
    println!("{} v{} (git:{} profile:{})",
        env!("CARGO_PKG_NAME"),
        env!("CARGO_PKG_VERSION"),
        env!("GIT_HASH"),
        env!("BUILD_PROFILE"),
    );
}
```

```bash
cargo run           # покажет profile:debug
cargo run --release # покажет profile:release
```
</details>

#### 🟡 Упражнение 2: условная системная библиотека

Напишите `build.rs`, который проверяет наличие `libz` и `libpci` через `pkg-config` и задаёт флаг cfg для каждой найденной. В `main.rs` напечатайте, какие библиотеки найдены при сборке.

<details>
<summary>Решение</summary>

```toml
# Cargo.toml
[build-dependencies]
pkg-config = "0.3"
```

```rust,ignore
// build.rs
fn main() {
    println!("cargo::rerun-if-changed=build.rs");
    if pkg_config::probe_library("zlib").is_ok() {
        println!("cargo::rustc-cfg=has_zlib");
    }
    if pkg_config::probe_library("libpci").is_ok() {
        println!("cargo::rustc-cfg=has_libpci");
    }
}
```

```rust
// src/main.rs
fn main() {
    #[cfg(has_zlib)]
    println!("✅ zlib detected");
    #[cfg(not(has_zlib))]
    println!("❌ zlib not found");

    #[cfg(has_libpci)]
    println!("✅ libpci detected");
    #[cfg(not(has_libpci))]
    println!("❌ libpci not found");
}
```
</details>

### Главное

- `build.rs` работает на **хост-машине** во время компиляции. Всегда выдавайте `cargo::rerun-if-changed`, чтобы избежать лишних пересборок
- Для сборки C и C++ применяйте крейт `cc`, а не прямые команды `gcc`: он правильно настраивает набор инструментов кросс-компиляции
- Порождаемые файлы пишите в `OUT_DIR`, а не в `src/`: Cargo не ожидает изменения исходников во время сборки
- Для необязательного оборудования определяйте устройство во время работы, а не во время сборки
- Чтобы сборки с метками времени были воспроизводимы, учитывайте `SOURCE_DATE_EPOCH`

---
