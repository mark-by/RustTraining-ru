# Кросс-компиляция — один исходник, много целей 🟡

> **Что вы изучите:**
> - Как устроены тройки целей Rust и как добавить их через `rustup`
> - Сборку статических двоичных файлов musl для контейнеров и облака
> - Кросс-компиляцию для ARM (aarch64) своими наборами инструментов, через `cross` и `cargo-zigbuild`
> - Настройку матричных сборок GitHub Actions для нескольких архитектур
>
> **Связанные главы:** [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md) — `build.rs` работает на HOST при кросс-компиляции · [профили выпуска](ch07-release-profiles-and-binary-size.md) — настройки LTO и strip для кросс-скомпилированных файлов · [Windows](ch10-windows-and-conditional-compilation.md) — кросс-компиляция для Windows и цели `no_std`

Кросс-компиляция — сборка исполняемого файла на одной машине (**хост**) для работы на другой машине (**цель**). Хост может быть вашим ноутбуком x86_64. Цель — сервер ARM, контейнер на musl или машина Windows. В Rust это вполне выполнимо: `rustc` уже кросс-компилятор. Ему нужны только библиотеки целевой платформы и совместимый линковщик.

### Устройство тройки цели

Каждую цель компиляции Rust обозначает **тройка цели**. Часто в ней четыре части, хотя название говорит о трёх:

```text
<arch>-<vendor>-<os>-<env>

Примеры:
  x86_64  - unknown - linux  - gnu      ← обычный Linux (glibc)
  x86_64  - unknown - linux  - musl     ← статический Linux (musl libc)
  aarch64 - unknown - linux  - gnu      ← 64-битный Linux на ARM
  x86_64  - pc      - windows- msvc     ← Windows с MSVC
  aarch64 - apple   - darwin            ← macOS на Apple Silicon
  x86_64  - unknown - none              ← без ОС (bare metal)
```

Список доступных целей:

```bash
# Все цели, в которые умеет компилировать rustc (около 250)
rustc --print target-list | wc -l

# Установленные цели в системе
rustup target list --installed

# Текущая цель по умолчанию
rustc -vV | grep host
```

### Установка целей через rustup

```bash
# Добавляем библиотеки цели: std, core и alloc для неё
rustup target add x86_64-unknown-linux-musl
rustup target add aarch64-unknown-linux-gnu

# Теперь можно собирать:
cargo build --target x86_64-unknown-linux-musl
cargo build --target aarch64-unknown-linux-gnu  # нужен линковщик, см. ниже
```

**Что даёт `rustup target add`.** Готовые библиотеки `std`, `core` и `alloc` для цели. Линковщик C и библиотеку C команда *не* добавляет. Для целей, которым нужен набор инструментов C (большинство целей `gnu`), установите его отдельно.

```bash
# Ubuntu и Debian: кросс-линковщик для aarch64
sudo apt install gcc-aarch64-linux-gnu

# Ubuntu и Debian: набор инструментов musl для статических сборок
sudo apt install musl-tools

# Fedora
sudo dnf install gcc-aarch64-linux-gnu
```

### `.cargo/config.toml` — настройки для каждой цели

Вместо `--target` в каждой команде задайте значения по умолчанию в `.cargo/config.toml` в корне проекта или в домашнем каталоге:

```toml
# .cargo/config.toml

# Цель по умолчанию для проекта. Необязательно:
# без неё остаётся родная цель.
# [build]
# target = "x86_64-unknown-linux-musl"

# Линковщик для кросс-компиляции aarch64
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
rustflags = ["-C", "target-feature=+crc"]

# Линковщик для статических сборок musl: обычно подходит системный gcc
[target.x86_64-unknown-linux-musl]
linker = "musl-gcc"
rustflags = ["-C", "target-feature=+crc,+aes"]

# ARM 32 бита: Raspberry Pi и встраиваемые системы
[target.armv7-unknown-linux-gnueabihf]
linker = "arm-linux-gnueabihf-gcc"

# Переменные окружения для всех целей
[env]
# Пример: свой sysroot
# SYSROOT = "/opt/cross/sysroot"
```

**Порядок поиска файлов конфигурации** (побеждает первый найденный):

1. `<project>/.cargo/config.toml`
2. `<project>/../.cargo/config.toml` — родительские каталоги, вверх по дереву
3. `$CARGO_HOME/config.toml`, обычно `~/.cargo/config.toml`

### Статические файлы с musl

Для минимальных контейнеров (Alpine, образы scratch) или систем, где версия glibc не под вашим контролем, собирайте с musl:

```bash
# Устанавливаем цель musl
rustup target add x86_64-unknown-linux-musl
sudo apt install musl-tools  # даёт musl-gcc

# Собираем полностью статический файл
cargo build --release --target x86_64-unknown-linux-musl

# Проверяем статическую линковку
file target/x86_64-unknown-linux-musl/release/diag_tool
# → ELF 64-bit LSB executable, x86-64, statically linked

ldd target/x86_64-unknown-linux-musl/release/diag_tool
# → not a dynamic executable
```

**Сравнение статической и динамической сборки:**

| Свойство | glibc, динамическая | musl, статическая |
|--------|-----------------|---------------|
| Размер файла | Меньше: общие библиотеки | Больше: прирост около 5–15 МБ |
| Переносимость | Нужна совпадающая версия glibc | Работает в любом Linux |
| Разрешение имён DNS | Полная поддержка `nsswitch` | Базовый резолвер, без mDNS |
| Развёртывание | Нужен sysroot или контейнер | Один файл, зависимостей нет |
| Быстродействие | Выделение памяти чуть быстрее | Выделение памяти чуть медленнее |
| Поддержка `dlopen()` | Да | Нет |

> **Для проекта:** статическая сборка musl подходит для развёртывания на разнородном оборудовании, где версию ОС не гарантировать. Модель «один файл» убирает проблему «у меня работает».

### Кросс-компиляция для ARM (aarch64)

Серверы ARM (AWS Graviton, Ampere Altra, Grace) встречаются в центрах обработки данных всё чаще. Кросс-компиляция для aarch64 с хоста x86_64:

```bash
# Шаг 1. Устанавливаем цель и кросс-линковщик
rustup target add aarch64-unknown-linux-gnu
sudo apt install gcc-aarch64-linux-gnu

# Шаг 2. Настраиваем линковщик в .cargo/config.toml, см. выше

# Шаг 3. Сборка
cargo build --release --target aarch64-unknown-linux-gnu

# Шаг 4. Проверка файла
file target/aarch64-unknown-linux-gnu/release/diag_tool
# → ELF 64-bit LSB executable, ARM aarch64
```

**Запуск тестов для целевой архитектуры** требует одного из двух:

- Настоящей машины ARM
- Эмуляции QEMU в режиме пользователя

```bash
# QEMU в режиме пользователя: запускает файлы ARM на x86_64
sudo apt install qemu-user qemu-user-static binfmt-support

# Теперь cargo test запускает кросс-скомпилированные тесты через QEMU
cargo test --target aarch64-unknown-linux-gnu
# Медленно: каждый тест эмулируется. Для проверки в CI, не для ежедневной работы.
```

Настройте QEMU как средство запуска тестов в `.cargo/config.toml`:

```toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
runner = "qemu-aarch64-static -L /usr/aarch64-linux-gnu"
```

### Инструмент `cross`: кросс-компиляция в Docker

Инструмент [`cross`](https://github.com/cross-rs/cross) даёт кросс-компиляцию без настройки: он применяет готовые образы Docker.

```bash
# Устанавливаем cross из crates.io: стабильные выпуски
cargo install cross
# Или из git для новых возможностей, менее стабильно:
# cargo install cross --git https://github.com/cross-rs/cross

# Кросс-компиляция без настройки набора инструментов
cross build --release --target aarch64-unknown-linux-gnu
cross build --release --target x86_64-unknown-linux-musl
cross build --release --target armv7-unknown-linux-gnueabihf

# Кросс-тесты: QEMU есть в образе Docker
cross test --target aarch64-unknown-linux-gnu
```

**Как это работает.** `cross` заменяет `cargo` и выполняет сборку в контейнере Docker с готовым набором инструментов кросс-компиляции. Исходный код монтируется в контейнер, результат попадает в обычный каталог `target/`.

**Свой образ Docker** задают в `Cross.toml`:

```toml
# Cross.toml
[target.aarch64-unknown-linux-gnu]
# Свой образ Docker с дополнительными системными библиотеками
image = "my-registry/cross-aarch64:latest"

# Заранее устанавливаем системные пакеты
pre-build = [
    "dpkg --add-architecture arm64",
    "apt-get update && apt-get install -y libpci-dev:arm64"
]

[target.aarch64-unknown-linux-gnu.env]
# Передаём переменные окружения в контейнер
passthrough = ["CI", "GITHUB_TOKEN"]
```

`cross` требует Docker или Podman, но снимает необходимость вручную ставить кросс-компиляторы, sysroot и QEMU. Для CI это рекомендуемый подход.

### Zig как кросс-линковщик

[Zig](https://ziglang.org/) содержит компилятор C и sysroot для примерно 40 целей в одном архиве около 40 МБ. Поэтому он удобен как кросс-линковщик для Rust:

```bash
# Устанавливаем Zig: один файл, менеджер пакетов не нужен
# Скачайте с https://ziglang.org/download/
# Или через менеджер пакетов:
sudo snap install zig --classic --beta  # Ubuntu
brew install zig                          # macOS

# Устанавливаем cargo-zigbuild
cargo install cargo-zigbuild
```

**Зачем Zig?** Главное преимущество — выбор версии glibc при линковке. Zig позволяет указать точную версию glibc, поэтому файл работает в старых дистрибутивах Linux:

```bash
# Сборка для glibc 2.17: совместимость с CentOS 7 и RHEL 7
cargo zigbuild --release --target x86_64-unknown-linux-gnu.2.17

# Сборка для aarch64 с glibc 2.28: Ubuntu 18.04 и новее
cargo zigbuild --release --target aarch64-unknown-linux-gnu.2.28

# Сборка для musl: полностью статическая
cargo zigbuild --release --target x86_64-unknown-linux-musl
```

Суффикс `.2.17` — расширение Zig. Он задаёт линковщику использовать версии символов glibc 2.17, поэтому файл работает в CentOS 7 и новее. Docker, sysroot и установка кросс-компилятора не нужны.

**Сравнение: cross, cargo-zigbuild и ручная сборка:**

| Свойство | Вручную | cross | cargo-zigbuild |
|---------|--------|-------|----------------|
| Трудозатраты настройки | Высокие: набор инструментов для каждой цели | Низкие: нужен Docker | Низкие: один файл |
| Нужен Docker | Нет | Да | Нет |
| Выбор версии glibc | Нет: берётся glibc хоста | Нет: берётся glibc контейнера | Да: точная версия |
| Запуск тестов | Нужен QEMU | Включён | Нужен QEMU |
| macOS → Linux | Сложно | Просто | Просто |
| Linux → macOS | Очень сложно | Не поддерживается | Ограниченно |
| Прирост размера файла | Нет | Нет | Нет |

### Конвейер CI: матрица GitHub Actions

Рабочий процесс CI, который собирает несколько целей:

```yaml
# .github/workflows/cross-build.yml
name: Cross-Platform Build

on: [push, pull_request]

env:
  CARGO_TERM_COLOR: always

jobs:
  build:
    strategy:
      matrix:
        include:
          - target: x86_64-unknown-linux-gnu
            os: ubuntu-latest
            name: linux-x86_64
          - target: x86_64-unknown-linux-musl
            os: ubuntu-latest
            name: linux-x86_64-static
          - target: aarch64-unknown-linux-gnu
            os: ubuntu-latest
            name: linux-aarch64
            use_cross: true
          - target: x86_64-pc-windows-msvc
            os: windows-latest
            name: windows-x86_64

    runs-on: ${{ matrix.os }}
    name: Build (${{ matrix.name }})

    steps:
      - uses: actions/checkout@v4

      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}

      - name: Установка инструментов musl
        if: matrix.target == 'x86_64-unknown-linux-musl'
        run: sudo apt-get install -y musl-tools

      - name: Установка cross
        if: matrix.use_cross
        run: cargo install cross

      - name: Сборка (родная)
        if: "!matrix.use_cross"
        run: cargo build --release --target ${{ matrix.target }}

      - name: Сборка (кросс)
        if: matrix.use_cross
        run: cross build --release --target ${{ matrix.target }}

      - name: Запуск тестов
        if: "!matrix.use_cross"
        run: cargo test --target ${{ matrix.target }}

      - name: Загрузка артефакта
        uses: actions/upload-artifact@v4
        with:
          name: diag_tool-${{ matrix.name }}
          path: target/${{ matrix.target }}/release/diag_tool*
```

### Применение: сборки для серверов разных архитектур

Сейчас у двоичного файла нет настроек кросс-компиляции. Для инструмента диагностики оборудования, который развёртывают на разных серверах, рекомендуем такое дополнение:

```text
my_workspace/
├── .cargo/
│   └── config.toml          ← настройки линковщиков по целям
├── Cross.toml                ← настройки инструмента cross
└── .github/workflows/
    └── cross-build.yml       ← матрица CI для 3 целей
```

**Рекомендуемый `.cargo/config.toml`:**

```toml
# .cargo/config.toml проекта

# Оптимизации профиля выпуска. Они уже в Cargo.toml, показаны для справки.
# [profile.release]
# lto = true
# codegen-units = 1
# panic = "abort"
# strip = true

# aarch64 для серверов ARM: Graviton, Ampere, Grace
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"

# musl для переносимых статических файлов
[target.x86_64-unknown-linux-musl]
linker = "musl-gcc"
```

**Рекомендуемые цели сборки:**

| Цель | Случай применения | Куда развёртывать |
|--------|----------|-----------|
| `x86_64-unknown-linux-gnu` | Родная сборка по умолчанию | Обычные серверы x86 |
| `x86_64-unknown-linux-musl` | Статический файл для любого дистрибутива | Контейнеры, минимальные системы |
| `aarch64-unknown-linux-gnu` | Серверы ARM | Graviton, Ampere, Grace |

> **Главное:** в корневом `Cargo.toml` рабочего пространства уже заданы `lto = true`, `codegen-units = 1`, `panic = "abort"` и `strip = true`. Это подходящий профиль выпуска для кросс-скомпилированных файлов; полную таблицу влияния см. в [профилях выпуска](ch07-release-profiles-and-binary-size.md). Вместе с musl получается один статический файл около 10 МБ без зависимостей времени выполнения.

### Решение проблем кросс-компиляции

| Симптом | Причина | Исправление |
|---------|-------|-----|
| `linker 'aarch64-linux-gnu-gcc' not found` | Нет набора инструментов кросс-линковщика | `sudo apt install gcc-aarch64-linux-gnu` |
| `cannot find -lssl` для цели musl | Системный OpenSSL собран с glibc | Включите возможность `vendored`: `openssl = { version = "0.10", features = ["vendored"] }` |
| `build.rs` запускает не ту программу | `build.rs` работает на HOST, а не на цели | В `build.rs` проверяйте `CARGO_CFG_TARGET_OS`, а не `cfg!(target_os)` |
| Тесты проходят локально, но падают в `cross` | В образе Docker нет тестовых данных | Смонтируйте данные через `Cross.toml`: `[build.env] volumes = ["./TestArea:/TestArea"]` |
| `undefined reference to __cxa_thread_atexit_impl` | На цели старая glibc | Примените `cargo-zigbuild` с явной версией glibc: `--target x86_64-unknown-linux-gnu.2.17` |
| Файл падает с ошибкой сегментации на ARM | Собрано для другого варианта ARM | Проверьте тройку цели: для 64-битного ARM нужна `aarch64-unknown-linux-gnu` |
| `GLIBC_2.XX not found` при запуске | На машине сборки новее glibc | Примените musl для статической сборки или `cargo-zigbuild` с фиксацией версии glibc |

### Схема выбора при кросс-компиляции

```mermaid
flowchart TD
    START["Нужна кросс-компиляция?"] --> STATIC{"Нужен статический файл?"}

    STATIC -->|Да| MUSL["Цель musl<br/>--target x86_64-unknown-linux-musl"]
    STATIC -->|Нет| GLIBC{"Нужна старая glibc?"}

    GLIBC -->|Да| ZIG["cargo-zigbuild<br/>--target x86_64-unknown-linux-gnu.2.17"]
    GLIBC -->|Нет| ARCH{"Какая архитектура?"}

    ARCH -->|"Та же"| NATIVE["Свой набор инструментов<br/>rustup target add и линковщик"]
    ARCH -->|"ARM или другая"| DOCKER{"Есть Docker?"}

    DOCKER -->|Да| CROSS["cross build<br/>через Docker, без настройки"]
    DOCKER -->|Нет| MANUAL["Ручной sysroot<br/>apt install gcc-aarch64-linux-gnu"]

    style MUSL fill:#91e5a3,color:#000
    style ZIG fill:#91e5a3,color:#000
    style CROSS fill:#91e5a3,color:#000
    style NATIVE fill:#e3f2fd,color:#000
    style MANUAL fill:#ffd43b,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: статический файл musl

Соберите любой двоичный файл Rust для `x86_64-unknown-linux-musl`. Проверьте статическую линковку командами `file` и `ldd`.

<details>
<summary>Решение</summary>

```bash
rustup target add x86_64-unknown-linux-musl
cargo new hello-static && cd hello-static
cargo build --release --target x86_64-unknown-linux-musl

# Проверка
file target/x86_64-unknown-linux-musl/release/hello-static
# Вывод: ... statically linked ...

ldd target/x86_64-unknown-linux-musl/release/hello-static
# Вывод: not a dynamic executable
```
</details>

#### 🟡 Упражнение 2: матрица кросс-сборки в GitHub Actions

Напишите рабочий процесс GitHub Actions, который собирает проект для трёх целей: `x86_64-unknown-linux-gnu`, `x86_64-unknown-linux-musl` и `aarch64-unknown-linux-gnu`. Примените матричную стратегию.

<details>
<summary>Решение</summary>

```yaml
name: Cross-build
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        target:
          - x86_64-unknown-linux-gnu
          - x86_64-unknown-linux-musl
          - aarch64-unknown-linux-gnu
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}
      - name: Установка cross
        run: cargo install cross --locked
      - name: Сборка
        run: cross build --release --target ${{ matrix.target }}
      - uses: actions/upload-artifact@v4
        with:
          name: binary-${{ matrix.target }}
          path: target/${{ matrix.target }}/release/my-binary
```
</details>

### Главное

- `rustc` уже кросс-компилятор. Нужны только нужная цель и линковщик
- **musl** даёт полностью статические файлы без зависимостей времени выполнения. Это удобно для контейнеров
- **`cargo-zigbuild`** решает вопрос версии glibc для корпоративных дистрибутивов Linux
- **`cross`** — простой путь для ARM и редких целей: sysroot готовит Docker
- Всегда проверяйте файл командами `file` и `ldd`: он должен соответствовать целевой платформе

---
