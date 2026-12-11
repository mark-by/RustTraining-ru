# Собираем всё вместе — рабочий конвейер CI/CD 🟡

> **Что вы изучите:**
> - Устройство многоэтапного рабочего процесса GitHub Actions: проверка → тесты → покрытие → безопасность → кросс-сборка → выпуск
> - Стратегии кэширования через `rust-cache` и настройку `save-if`
> - Запуск Miri и санитайзеров по расписанию nightly
> - Автоматизацию задач через `Makefile.toml` и хуки перед фиксацией
> - Автоматический выпуск через `cargo-dist`
>
> **Связанные главы:** [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md) · [кросс-компиляция](ch02-cross-compilation-one-source-many-target.md) · [измерение быстродействия](ch03-benchmarking-measuring-what-matters.md) · [покрытие](ch04-code-coverage-seeing-what-tests-miss.md) · [Miri и санитайзеры](ch05-miri-valgrind-and-sanitizers-verifying-u.md) · [зависимости](ch06-dependency-management-and-supply-chain-s.md) · [профили выпуска](ch07-release-profiles-and-binary-size.md) · [инструменты времени компиляции](ch08-compile-time-and-developer-tools.md) · [`no_std`](ch09-no-std-and-feature-verification.md) · [Windows](ch10-windows-and-conditional-compilation.md)

Отдельные инструменты полезны. Конвейер, который запускает их автоматически при каждой отправке изменений, меняет работу команды. Глава собирает инструменты из глав 1–10 в единый конвейер CI/CD.

### Полный рабочий процесс GitHub Actions

Один файл рабочего процесса запускает все этапы проверки параллельно:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always
  CARGO_ENCODED_RUSTFLAGS: "-Dwarnings"  # Предупреждения считаются ошибками
  # Примечание: в отличие от RUSTFLAGS, CARGO_ENCODED_RUSTFLAGS
  # не влияет на сценарии сборки и процедурные макросы. Это убирает
  # ложные ошибки из-за предупреждений сторонних крейтов.
  # Если нужны строгие проверки и для сценариев сборки,
  # применяйте RUSTFLAGS="-Dwarnings".

jobs:
  # ─── Этап 1. Быстрая обратная связь, меньше 2 минут ───
  check:
    name: Check + Clippy + Format
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy, rustfmt

      - uses: Swatinem/rust-cache@v2  # Кэшируем зависимости

      - name: Check Cargo.lock
        run: cargo fetch --locked

      - name: Check doc
        run: RUSTDOCFLAGS='-Dwarnings' cargo doc --workspace --all-features --no-deps

      - name: Check compilation
        run: cargo check --workspace --all-targets --all-features

      - name: Clippy lints
        run: cargo clippy --workspace --all-targets --all-features -- -D warnings

      - name: Formatting
        run: cargo fmt --all -- --check

  # ─── Этап 2. Тесты, меньше 5 минут ───
  test:
    name: Test (${{ matrix.os }})
    needs: check
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2

      - name: Run tests
        run: cargo test --workspace

      - name: Run doc tests
        run: cargo test --workspace --doc

  # ─── Этап 3. Кросс-компиляция, меньше 10 минут ───
  cross:
    name: Cross (${{ matrix.target }})
    needs: check
    strategy:
      matrix:
        include:
          - target: x86_64-unknown-linux-musl
            os: ubuntu-latest
          - target: aarch64-unknown-linux-gnu
            os: ubuntu-latest
            use_cross: true
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}

      - name: Install musl-tools
        if: contains(matrix.target, 'musl')
        run: sudo apt-get install -y musl-tools

      - name: Install cross
        if: matrix.use_cross
        uses: taiki-e/install-action@cross

      - name: Build (native)
        if: "!matrix.use_cross"
        run: cargo build --release --target ${{ matrix.target }}

      - name: Build (cross)
        if: matrix.use_cross
        run: cross build --release --target ${{ matrix.target }}

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: binary-${{ matrix.target }}
          path: target/${{ matrix.target }}/release/diag_tool

  # ─── Этап 4. Покрытие, меньше 10 минут ───
  coverage:
    name: Code Coverage
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: llvm-tools-preview
      - uses: taiki-e/install-action@cargo-llvm-cov

      - name: Generate coverage
        run: cargo llvm-cov --workspace --lcov --output-path lcov.info

      - name: Enforce minimum coverage
        run: cargo llvm-cov --workspace --fail-under-lines 75

      - name: Upload to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: lcov.info
          token: ${{ secrets.CODECOV_TOKEN }}

  # ─── Этап 5. Проверка безопасности, меньше 15 минут ───
  miri:
    name: Miri
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@nightly
        with:
          components: miri

      - name: Run Miri
        run: cargo miri test --workspace
        env:
          MIRIFLAGS: "-Zmiri-backtrace=full"

  # ─── Этап 6. Измерения, только для запросов на слияние, меньше 10 минут ───
  bench:
    name: Benchmarks
    if: github.event_name == 'pull_request'
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable

      - name: Run benchmarks
        run: cargo bench -- --output-format bencher | tee bench.txt

      - name: Compare with baseline
        uses: benchmark-action/github-action-benchmark@v1
        with:
          tool: 'cargo'
          output-file-path: bench.txt
          github-token: ${{ secrets.GITHUB_TOKEN }}
          alert-threshold: '115%'
          comment-on-alert: true
```

**Порядок выполнения конвейера:**

```text
                    ┌─────────┐
                    │  check  │  ← clippy, fmt, cargo check (2 мин)
                    └────┬────┘
           ┌─────────┬──┴──┬──────────┬──────────┐
           ▼         ▼     ▼          ▼          ▼
       ┌──────┐  ┌──────┐ ┌────────┐ ┌──────┐ ┌──────┐
       │ test │  │cross │ │coverage│ │ miri │ │bench │
       │ (2×) │  │ (2×) │ │        │ │      │ │(PR)  │
       └──────┘  └──────┘ └────────┘ └──────┘ └──────┘
         3 мин    8 мин     8 мин     12 мин    5 мин

Общее время: около 14 минут, параллельно после этапа проверки
```

### Стратегии кэширования в CI

[`Swatinem/rust-cache@v2`](https://github.com/Swatinem/rust-cache) — стандартное действие кэширования для Rust. Оно кэширует `~/.cargo` и `target/` между запусками. Большим рабочим пространствам нужна настройка:

```yaml
# Простой вариант, как в примере выше
- uses: Swatinem/rust-cache@v2

# Настройка для большого рабочего пространства:
- uses: Swatinem/rust-cache@v2
  with:
    # Отдельные кэши для каждого задания:
    # тестовые артефакты не раздувают кэш сборки
    prefix-key: "v1-rust"
    key: ${{ matrix.os }}-${{ matrix.target || 'default' }}
    # Кэш сохраняется только в ветке main:
    # запросы на слияние читают кэш, но не пишут
    save-if: ${{ github.ref == 'refs/heads/main' }}
    # Кэшируем реестр Cargo, git-копии и каталог target
    cache-targets: true
    cache-all-crates: true
```

**Ловушки кэширования:**

| Проблема | Исправление |
|---------|-----|
| Кэш растёт без предела, больше 5 ГБ | Задайте `prefix-key: "v2-rust"`: кэш создастся заново |
| Разные возможности портят кэш | Применяйте `key: ${{ hashFiles('**/Cargo.lock') }}` |
| Кэш из запроса на слияние перезаписывает main | Задайте `save-if: ${{ github.ref == 'refs/heads/main' }}` |
| Кросс-цели раздувают кэш | Отдельный `key` на каждую тройку цели |

**Общий кэш между заданиями.**

Задание `check` сохраняет кэш. Следующие задания (`test`, `cross`, `coverage`) читают его. При `save-if` только для `main` запуски из запросов на слияние получают кэш зависимостей, но не пишут устаревшие данные.

> **Измеренный эффект в большом рабочем пространстве:** холодная сборка около 4 минут, сборка с кэшем около 45 секунд. Только действие кэширования экономит около 25 минут работы CI за запуск конвейера.

### Makefile.toml и cargo-make

[`cargo-make`](https://sagiegurari.github.io/cargo-make/) даёт переносимый запуск задач на разных платформах, в отличие от `make` и `Makefile`:

```bash
# Установка
cargo install cargo-make
```

```toml
# Makefile.toml в корне рабочего пространства

[config]
default_to_workspace = false

# ─── Задачи разработчика ───

[tasks.dev]
description = "Полная локальная проверка, как в CI"
dependencies = ["check", "test", "clippy", "fmt-check"]

[tasks.check]
command = "cargo"
args = ["check", "--workspace", "--all-targets"]

[tasks.test]
command = "cargo"
args = ["test", "--workspace"]

[tasks.clippy]
command = "cargo"
args = ["clippy", "--workspace", "--all-targets", "--", "-D", "warnings"]

[tasks.fmt]
command = "cargo"
args = ["fmt", "--all"]

[tasks.fmt-check]
command = "cargo"
args = ["fmt", "--all", "--", "--check"]

# ─── Покрытие ───

[tasks.coverage]
description = "Отчёт покрытия в HTML"
install_crate = "cargo-llvm-cov"
command = "cargo"
args = ["llvm-cov", "--workspace", "--html", "--open"]

[tasks.coverage-ci]
description = "Формат LCOV для загрузки из CI"
install_crate = "cargo-llvm-cov"
command = "cargo"
args = ["llvm-cov", "--workspace", "--lcov", "--output-path", "lcov.info"]

# ─── Измерения ───

[tasks.bench]
description = "Все измерения быстродействия"
command = "cargo"
args = ["bench"]

# ─── Кросс-компиляция ───

[tasks.build-musl]
description = "Статический двоичный файл musl"
command = "cargo"
args = ["build", "--release", "--target", "x86_64-unknown-linux-musl"]

[tasks.build-arm]
description = "Сборка для aarch64, нужен cross"
command = "cross"
args = ["build", "--release", "--target", "aarch64-unknown-linux-gnu"]

[tasks.build-all]
description = "Сборка для всех целей развёртывания"
dependencies = ["build-musl", "build-arm"]

# ─── Проверка безопасности ───

[tasks.miri]
description = "Miri на всех тестах"
toolchain = "nightly"
command = "cargo"
args = ["miri", "test", "--workspace"]

[tasks.audit]
description = "Поиск известных уязвимостей"
install_crate = "cargo-audit"
command = "cargo"
args = ["audit"]

# ─── Выпуск ───

[tasks.release-dry]
description = "Предпросмотр действий cargo-release"
install_crate = "cargo-release"
command = "cargo"
args = ["release", "--workspace", "--dry-run"]
```

**Применение:**

```bash
# Аналог конвейера CI на локальной машине
cargo make dev

# Покрытие: построить и открыть
cargo make coverage

# Сборка для всех целей
cargo make build-all

# Проверки безопасности
cargo make miri

# Поиск уязвимостей
cargo make audit
```

### Хуки перед фиксацией: свои сценарии и `cargo-husky`

Находите проблемы *до* CI. Рекомендуемый способ — свой хук git: он прост, прозрачен и не имеет внешних зависимостей:

```bash
#!/bin/sh
# .githooks/pre-commit

set -e

echo "=== Pre-commit checks ==="

# Сначала быстрые проверки
echo "→ cargo fmt --check"
cargo fmt --all -- --check

echo "→ cargo check"
cargo check --workspace --all-targets

echo "→ cargo clippy"
cargo clippy --workspace --all-targets -- -D warnings

echo "→ cargo test (lib only, fast)"
cargo test --workspace --lib

echo "=== All checks passed ==="
```

```bash
# Установка хука
git config core.hooksPath .githooks
chmod +x .githooks/pre-commit
```

**Альтернатива `cargo-husky`**: хук устанавливается через сценарий сборки.

> ⚠️ **Примечание:** `cargo-husky` не обновлялся с 2022 года. Он работает, но фактически без поддержки. Для новых проектов применяйте свой хук из примера выше.

```bash
cargo install cargo-husky
```

```toml
# Cargo.toml: добавить в dev-dependencies корневого крейта
[dev-dependencies]
cargo-husky = { version = "1", default-features = false, features = [
    "precommit-hook",
    "run-cargo-check",
    "run-cargo-clippy",
    "run-cargo-fmt",
    "run-cargo-test",
] }
```

### Рабочий процесс выпуска: `cargo-release` и `cargo-dist`

**`cargo-release`** автоматизирует повышение версии, установку тегов и публикацию:

```bash
# Установка
cargo install cargo-release
```

```toml
# release.toml в корне рабочего пространства
[workspace]
consolidate-commits = true
pre-release-commit-message = "chore: release {{version}}"
tag-message = "v{{version}}"
tag-name = "v{{version}}"

# Внутренние крейты не публикуем
[[package]]
name = "core_lib"
release = false

[[package]]
name = "diag_framework"
release = false

# Публикуем только основной двоичный файл
[[package]]
name = "diag_tool"
release = true
```

```bash
# Предпросмотр выпуска
cargo release patch --dry-run

# Выполнение выпуска: версия, фиксация, тег, при необходимости публикация
cargo release patch --execute
# 0.1.0 → 0.1.1

cargo release minor --execute
# 0.1.1 → 0.2.0
```

**`cargo-dist`** создаёт готовые файлы выпуска для GitHub Releases:

```bash
# Установка
cargo install cargo-dist

# Инициализация: создаёт рабочий процесс CI и метаданные
cargo dist init

# Предпросмотр того, что будет собрано
cargo dist plan

# Сборка выпуска: обычно выполняется в CI при отправке тега
cargo dist build
```

```toml
# Дополнения Cargo.toml после cargo dist init
[workspace.metadata.dist]
cargo-dist-version = "0.28.0"
ci = "github"
targets = [
    "x86_64-unknown-linux-gnu",
    "x86_64-unknown-linux-musl",
    "aarch64-unknown-linux-gnu",
    "x86_64-pc-windows-msvc",
]
install-path = "CARGO_HOME"
```

При отправке тега порождённый рабочий процесс GitHub Actions выполняет четыре шага.

1. Собирает двоичный файл для всех целевых платформ
2. Создаёт GitHub Release с архивами `.tar.gz` и `.zip`
3. Генерирует сценарии установки для shell и PowerShell
4. Публикует в crates.io, если настроено

### Попробуйте сами: итоговое упражнение

Упражнение связывает все главы. Постройте полный инженерный конвейер для нового рабочего пространства Rust.

1. **Создайте новое рабочее пространство** с двумя крейтами: библиотекой `core_lib` и двоичным файлом `cli`. Добавьте `build.rs`, который встраивает хеш git и метку времени сборки через `SOURCE_DATE_EPOCH` (глава 1).

2. **Настройте кросс-компиляцию** для `x86_64-unknown-linux-musl` и `aarch64-unknown-linux-gnu`. Проверьте сборку обеих целей через `cargo zigbuild` или `cross` (глава 2).

3. **Добавьте измерение** Criterion или Divan для функции из `core_lib`. Запустите локально и запишите исходные значения (глава 3).

4. **Измерьте покрытие** через `cargo llvm-cov`. Задайте минимум 80 % и проверьте, что порог проходит (глава 4).

5. **Запустите `cargo +nightly careful test`** и `cargo miri test`. Добавьте тест для кода `unsafe`, если он есть (глава 5).

6. **Настройте `cargo-deny`**: файл `deny.toml` запрещает `openssl` и требует лицензии MIT или Apache-2.0 (глава 6).

7. **Оптимизируйте профиль выпуска**: `lto = "thin"`, `strip = true`, `codegen-units = 1`. Измерьте размер файла до и после через `cargo bloat` (глава 7).

8. **Добавьте проверку `cargo hack --each-feature`**. Создайте возможность для необязательной зависимости и проверьте, что она компилируется отдельно (глава 9).

9. **Напишите рабочий процесс GitHub Actions** из этой главы со всеми шестью этапами. Добавьте `Swatinem/rust-cache@v2` с настройкой `save-if`.

**Критерии успеха:** отправка в GitHub проходит все этапы CI, а `cargo dist plan` показывает целевые платформы выпуска. У вас есть конвейер Rust промышленного уровня.

### Устройство конвейера CI

```mermaid
flowchart LR
    subgraph "Этап 1. Быстрая проверка, меньше 2 минут"
        CHECK["cargo check<br/>cargo clippy<br/>cargo fmt"]
    end

    subgraph "Этап 2. Тесты, меньше 5 минут"
        TEST["cargo nextest<br/>cargo test --doc"]
    end

    subgraph "Этап 3. Покрытие"
        COV["cargo llvm-cov<br/>порог 80 %"]
    end

    subgraph "Этап 4. Безопасность"
        SEC["cargo audit<br/>cargo deny check"]
    end

    subgraph "Этап 5. Кросс-сборка"
        CROSS["статический musl<br/>aarch64 и x86_64"]
    end

    subgraph "Этап 6. Выпуск, только по тегу"
        REL["cargo dist<br/>GitHub Release"]
    end

    CHECK --> TEST --> COV --> SEC --> CROSS --> REL

    style CHECK fill:#91e5a3,color:#000
    style TEST fill:#91e5a3,color:#000
    style COV fill:#e3f2fd,color:#000
    style SEC fill:#ffd43b,color:#000
    style CROSS fill:#e3f2fd,color:#000
    style REL fill:#b39ddb,color:#000
```

### Главное

- Стройте CI из параллельных этапов: быстрые проверки первыми, тяжёлые задания после них
- `Swatinem/rust-cache@v2` с `save-if: ${{ github.ref == 'refs/heads/main' }}` не даёт кэшу запросов на слияние вытеснять основной
- Запускайте Miri и тяжёлые санитайзеры по расписанию `schedule:`, а не при каждой отправке
- `Makefile.toml` и `cargo make` сводят работу многих инструментов к одной команде для разработчика
- `cargo-dist` автоматизирует сборку выпусков для разных платформ. Матрицы YAML для платформ писать вручную не нужно

---
