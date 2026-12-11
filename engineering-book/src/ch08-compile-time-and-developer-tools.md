# Время компиляции и инструменты разработчика 🟡

> **Что вы изучите:**
> - Кэширование компиляции через `sccache` на локальной машине и в CI
> - Ускорение линковки через `mold`: в 3–10 раз быстрее стандартного линковщика
> - `cargo-nextest`: более быстрый и информативный запуск тестов
> - Инструменты обзора кода: `cargo-expand`, `cargo-geiger`, `cargo-watch`
> - Проверки рабочего пространства, политику MSRV и документацию как проверку CI
>
> **Связанные главы:** [профили выпуска](ch07-release-profiles-and-binary-size.md) — LTO и оптимизация размера файла · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) — эти инструменты встраиваются в конвейер · [зависимости](ch06-dependency-management-and-supply-chain-s.md) — меньше зависимостей, быстрее сборка

### Ускорение компиляции: sccache, mold, cargo-nextest

Долгая компиляция — главная проблема разработчиков в Rust. Вместе эти инструменты сокращают цикл правки на 50–80 %.

**`sccache`: общий кэш компиляции:**

```bash
# Установка
cargo install sccache

# Настраиваем как обёртку rustc
export RUSTC_WRAPPER=sccache

# Или постоянно в .cargo/config.toml:
# [build]
# rustc-wrapper = "sccache"

# Первая сборка: обычная скорость, кэш заполняется
cargo build --release  # 3 минуты

# Очистка и повторная сборка: попадания в кэш для неизменённых крейтов
cargo clean && cargo build --release  # 45 секунд

# Статистика кэша
sccache --show-stats
# Compile requests        1,234
# Cache hits               987 (80%)
# Cache misses             247
```

`sccache` поддерживает общие кэши (S3, GCS, Azure Blob) для команды и CI.

**`mold`: более быстрый линковщик:**

Линковка часто самая долгая фаза. `mold` в 3–5 раз быстрее `lld` и в 10–20 раз быстрее стандартного GNU `ld`:

```bash
# Установка
sudo apt install mold  # Ubuntu 22.04 и новее
# Примечание: mold предназначен для целей ELF (Linux).
# macOS применяет Mach-O, а не ELF. Линковщик macOS (ld64) уже быстрый.
# Если нужен более быстрый вариант: brew install sold.
# sold — версия mold для Mach-O, экспериментальная и менее зрелая.
# На практике линковка в macOS редко становится ограничением.
```

```toml
# Применяем mold для линковки
# .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "link-arg=-fuse-ld=mold"]
```

```bash
# См. https://github.com/rui314/mold/blob/main/docs/mold.md#environment-variables
export MOLD_JOBS=1

# Проверяем, что применяется mold
cargo build -v 2>&1 | grep mold
```

**`cargo-nextest`: более быстрый запуск тестов:**

```bash
# Установка
cargo install cargo-nextest

# Запуск тестов: параллельно по умолчанию, таймаут на тест, повторы
cargo nextest run

# Главные преимущества перед cargo test:
# - каждый тест идёт в своём процессе, изоляция лучше
# - параллельный запуск с разумным планированием
# - таймауты на отдельный тест: CI больше не зависает
# - вывод JUnit XML для CI
# - повторы упавших тестов

# Настройка
cargo nextest run --retries 2 --fail-fast

# Архив тестовых файлов: собрать один раз, запускать на нескольких машинах
cargo nextest archive --archive-file tests.tar.zst
cargo nextest run --archive-file tests.tar.zst
```

```toml
# .config/nextest.toml
[profile.default]
retries = 0
slow-timeout = { period = "60s", terminate-after = 3 }
fail-fast = true

[profile.ci]
retries = 2
fail-fast = false
junit = { path = "test-results.xml" }
```

**Общая настройка для разработки:**

```toml
# .cargo/config.toml: ускоряем цикл разработки
[build]
rustc-wrapper = "sccache"       # Кэшируем артефакты компиляции

[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "link-arg=-fuse-ld=mold"]  # Линковка быстрее

# Профиль разработки: оптимизируем зависимости, но не ваш код
# (в Cargo.toml)
# [profile.dev.package."*"]
# opt-level = 2
```

### cargo-expand и cargo-geiger: обзор кода

**`cargo-expand`** показывает, что порождают макросы:

```bash
cargo install cargo-expand

# Раскрываем все макросы в модуле
cargo expand --lib accel_diag::vendor

# Раскрываем конкретный derive.
# Дан код: #[derive(Debug, Serialize, Deserialize)].
# cargo expand показывает порождённые блоки impl.
cargo expand --lib --tests
```

Инструмент незаменим при отладке вывода `#[derive]`, раскрытия `macro_rules!` и понимания того, что `serde` порождает для ваших типов.

Кроме `cargo-expand`, макросы раскрывает rust-analyzer:

1. Поставьте курсор на макрос.
2. Откройте палитру команд, например `F1` в VSCode.
3. Найдите команду `rust-analyzer: Expand macro recursively at caret`.

**`cargo-geiger`** считает `unsafe` во всём дереве зависимостей:

```bash
cargo install cargo-geiger

cargo geiger
# Вывод:
# Metric output format: x/y
#   x = unsafe code used by the build
#   y = total unsafe code found in the crate
#
# Functions  Expressions  Impls  Traits  Methods
# 0/0        0/0          0/0    0/0     0/0      ✅ my_crate
# 0/5        0/23         0/2    0/0     0/3      ✅ serde
# 3/3        14/14        0/0    0/0     2/2      ❗ libc
# 15/15      142/142      4/4    0/0     12/12    ☢️ ring

# Обозначения:
# ✅ = unsafe не применяется
# ❗ = unsafe применяется частично
# ☢️ = много unsafe
```

Для политики проекта «ноль `unsafe`» команда `cargo geiger` проверяет, что ни одна зависимость не добавляет `unsafe` в граф вызовов, который реально выполняет ваш код.

### Проверки рабочего пространства: `[workspace.lints]`

С Rust 1.74 проверки Clippy и компилятора настраивают централизованно в `Cargo.toml`. Атрибуты `#![deny(...)]` в каждом крейте больше не нужны:

```toml
# Корневой Cargo.toml: настройки проверок для всех крейтов
[workspace.lints.clippy]
unwrap_used = "warn"         # Предпочитайте ? или expect("причина")
dbg_macro = "deny"           # В зафиксированном коде нет dbg!()
todo = "warn"                # Отслеживаем незаконченные реализации
large_enum_variant = "warn"  # Ловим случайный рост размера

[workspace.lints.rust]
unsafe_code = "deny"         # Политика «ноль unsafe»
missing_docs = "warn"        # Поощряем документацию
```

```toml
# Cargo.toml каждого крейта: подключаем проверки рабочего пространства
[lints]
workspace = true
```

Это заменяет разбросанные атрибуты `#![deny(clippy::unwrap_used)]` и даёт единую политику во всём рабочем пространстве.

**Автоматическое исправление предупреждений Clippy:**

```bash
# Clippy сам применяет применимые машинно исправления
cargo clippy --fix --workspace --all-targets --allow-dirty

# То же с предложениями, которые могут изменить поведение.
# Проверяйте результат внимательно.
cargo clippy --fix --workspace --all-targets --allow-dirty -- -W clippy::pedantic
```

> **Совет:** запускайте `cargo clippy --fix` перед фиксацией изменений. Он исправляет мелочи: неиспользуемые импорты, лишние клонирования, упрощения типов. Вручную это утомительно.

### Политика MSRV и rust-version

Минимальная поддерживаемая версия Rust (MSRV) гарантирует сборку крейта на старых наборах инструментов. Это важно при развёртывании на системах с зафиксированной версией Rust.

```toml
# Cargo.toml
[package]
name = "diag_tool"
version = "0.1.0"
rust-version = "1.75"    # Минимальная требуемая версия Rust
```

```bash
# Проверяем соответствие MSRV
cargo +1.75.0 check --workspace

# Автоматический поиск MSRV
cargo install cargo-msrv
cargo msrv find
# Вывод: Minimum Supported Rust Version is 1.75.0

# Проверка в CI
cargo msrv verify
```

**MSRV в CI:**

```yaml
jobs:
  msrv:
    name: Check MSRV
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@master
        with:
          toolchain: "1.75.0"    # Совпадает с rust-version в Cargo.toml
      - run: cargo check --workspace
```

**Стратегия MSRV:**

- **Двоичные приложения**: применяйте последнюю стабильную версию. MSRV не нужен.
- **Крейты-библиотеки** для crates.io: задайте MSRV как самую старую версию Rust, которая поддерживает все применяемые возможности. Обычно это `N-2`, то есть две версии назад от текущей.
- **Корпоративные системы**: задайте MSRV по самой старой версии Rust, установленной на парке машин.

### Применение: профиль рабочего файла

В проекте уже хороший [профиль выпуска](ch07-release-profiles-and-binary-size.md):

```toml
# Текущий Cargo.toml рабочего пространства
[profile.release]
lto = true           # ✅ Полная оптимизация между крейтами
codegen-units = 1    # ✅ Максимум оптимизации
panic = "abort"      # ✅ Без разматывания стека
strip = true         # ✅ Символы удалены для развёртывания

[profile.dev]
opt-level = 0        # ✅ Быстрая компиляция
debug = true         # ✅ Полная отладочная информация
```

**Рекомендуемые дополнения:**

```toml
# Оптимизируем зависимости в режиме разработки: тесты идут быстрее
[profile.dev.package."*"]
opt-level = 2

# Профиль тестов: небольшая оптимизация, чтобы медленные тесты
# не выходили по таймауту
[profile.test]
opt-level = 1

# Проверки переполнения остаются в выпуске: безопасность
[profile.release]
lto = true
codegen-units = 1
panic = "abort"
strip = true
overflow-checks = true    # ← добавьте: ловим переполнение целых чисел
debug = "line-tables-only" # ← добавьте: трассировки без полного DWARF
```

**Рекомендуемые инструменты разработчика:**

```toml
# .cargo/config.toml (предлагаемый файл)
[build]
rustc-wrapper = "sccache"  # После первой сборки попаданий в кэш более 80 %

[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "link-arg=-fuse-ld=mold"]  # Линковка быстрее в 3–5 раз
```

**Ожидаемое влияние на проект:**

| Метрика | Сейчас | С дополнениями |
|--------|---------|----------------|
| Файл выпуска | Около 10 МБ: strip и LTO | Тот же |
| Сборка разработки | Около 45 с | Около 25 с: sccache и mold |
| Пересборка при изменении одного файла | Около 15 с | Около 5 с: sccache и mold |
| Запуск тестов | `cargo test` | `cargo nextest`, в 2 раза быстрее |
| Поиск уязвимостей зависимостей | Нет | `cargo audit` в CI |
| Проверка лицензий | Вручную | `cargo deny` автоматически |
| Поиск неиспользуемых зависимостей | Вручную | `cargo udeps` в CI |

### `cargo-watch`: пересборка при изменении файлов

[`cargo-watch`](https://github.com/watchexec/cargo-watch) повторяет команду при каждом изменении исходного файла. Это нужно для быстрой обратной связи:

```bash
# Установка
cargo install cargo-watch

# Проверка при каждом сохранении: мгновенная обратная связь
cargo watch -x check

# Clippy и тесты при изменении
cargo watch -x 'clippy --workspace --all-targets' -x 'test --workspace --lib'

# Наблюдение только за отдельными крейтами: быстрее в больших пространствах
cargo watch -w accel_diag/src -x 'test -p accel_diag'

# Очистка экрана между запусками
cargo watch -c -x check
```

> **Совет:** вместе с `mold` и `sccache` из раздела выше повторная проверка при небольших изменениях занимает меньше секунды.

### `cargo doc` и документация рабочего пространства

В большом рабочем пространстве документация нужна, чтобы находить нужные элементы. `cargo doc` применяет rustdoc и строит HTML из комментариев документации и сигнатур типов:

```bash
# Документация всех крейтов: открывается в браузере
cargo doc --workspace --no-deps --open

# С закрытыми элементами: полезно во время разработки
cargo doc --workspace --no-deps --document-private-items

# Проверка ссылок без сборки HTML: быстрая проверка CI
cargo doc --workspace --no-deps 2>&1 | grep -E 'warning|error'
```

**Ссылки внутри документации** соединяют типы между крейтами без URL:

```rust
/// Запускает диагностику видеокарты с настройками [`GpuConfig`].
///
/// Реализацию см. в [`crate::accel_diag::run_diagnostics`].
/// Возвращает [`DiagResult`], который можно сериализовать
/// в формат [`DerReport`](crate::core_lib::DerReport).
pub fn run_accel_diag(config: &GpuConfig) -> DiagResult {
    // ...
}
```

**Показ API для отдельных платформ в документации:**

```rust
// Cargo.toml: [package.metadata.docs.rs]
// all-features = true
// rustdoc-args = ["--cfg", "docsrs"]

/// Только Windows: читает состояние батареи через API Win32.
///
/// Доступно только в сборках `cfg(windows)`.
#[cfg(windows)]
#[doc(cfg(windows))]  // Показывает в документации пометку «Available on Windows only»
pub fn get_battery_status() -> Option<u8> {
    // ...
}
```

**Проверка документации в CI:**

```yaml
# Добавить в рабочий процесс CI
- name: Check documentation
  run: RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
  # Сломанные ссылки в документации считаются ошибками
```

> **Для проекта:** при большом числе крейтов `cargo doc --workspace` помогает новым участникам найти API. Добавьте `RUSTDOCFLAGS="-D warnings"` в CI: сломанные ссылки найдутся до слияния.

### Схема выбора при медленной сборке

```mermaid
flowchart TD
    START["Сборка слишком долгая?"] --> WHERE{"Где время?"}

    WHERE -->|"Перекомпиляция<br/>неизменённых крейтов"| SCCACHE["sccache<br/>Общий кэш компиляции"]
    WHERE -->|"Фаза линковки"| MOLD["Линковщик mold<br/>в 3–10 раз быстрее"]
    WHERE -->|"Запуск тестов"| NEXTEST["cargo-nextest<br/>Параллельный запуск"]
    WHERE -->|"Всё вместе"| COMBO["Всё перечисленное и<br/>cargo-udeps для зависимостей"]

    SCCACHE --> CI_CACHE{"CI или локально?"}
    CI_CACHE -->|"CI"| S3["Общий кэш S3 или GCS"]
    CI_CACHE -->|"Локально"| LOCAL["Локальный дисковый кэш<br/>настраивается сам"]

    style SCCACHE fill:#91e5a3,color:#000
    style MOLD fill:#e3f2fd,color:#000
    style NEXTEST fill:#ffd43b,color:#000
    style COMBO fill:#b39ddb,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: настройте sccache и mold

Установите `sccache` и `mold`, настройте их в `.cargo/config.toml`, затем измерьте улучшение времени чистой пересборки.

<details>
<summary>Решение</summary>

```bash
# Установка
cargo install sccache
sudo apt install mold  # Ubuntu 22.04 и новее

# Настройка .cargo/config.toml:
cat > .cargo/config.toml << 'EOF'
[build]
rustc-wrapper = "sccache"

[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]
EOF

# Первая сборка: заполняет кэш
time cargo build --release  # например, 180 с

# Очистка и повторная сборка: попадания в кэш
cargo clean
time cargo build --release  # например, 45 с

sccache --show-stats
# Попаданий в кэш должно быть 60–80 % и больше
```
</details>

#### 🟡 Упражнение 2: перейдите на cargo-nextest

Установите `cargo-nextest` и запустите набор тестов. Сравните общее время с `cargo test`. Насколько быстрее?

<details>
<summary>Решение</summary>

```bash
cargo install cargo-nextest

# Стандартный запуск тестов
time cargo test --workspace 2>&1 | tail -5

# nextest: параллельный запуск по тестовым файлам
time cargo nextest run --workspace 2>&1 | tail -5

# Обычное ускорение: в 2–5 раз для больших пространств.
# nextest также даёт:
# - время каждого теста
# - повторы нестабильных тестов
# - вывод JUnit XML для CI
cargo nextest run --workspace --retries 2
```
</details>

### Главное

- `sccache` с хранилищем S3 или GCS делит кэш компиляции между командой и CI
- `mold` — самый быстрый линковщик для ELF: время линковки падает с секунд до миллисекунд
- `cargo-nextest` запускает тесты параллельно по файлам и даёт понятный вывод и повторы
- `cargo-geiger` считает `unsafe`. Запускайте его до приёма новых зависимостей
- `[workspace.lints]` централизует настройки Clippy и rustc для всех крейтов

---
