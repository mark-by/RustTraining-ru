# Крейты и модули в Rust

> **Что вы изучите:** как Rust организует код в модули и крейты: закрытость по умолчанию, модификаторы `pub`, рабочие пространства и экосистему `crates.io`. Заменяет заголовочные файлы C и C++, `#include` и управление зависимостями через CMake.

- Модули это основная единица организации кода внутри крейтов
    - Каждый исходный файл (.rs) это отдельный модуль, и он может создавать вложенные модули ключевым словом ```mod```.
    - Все типы в модуле и подмодуле **закрыты** по умолчанию и не видны снаружи того же крейта, если явно не помечены ```pub```, то есть открытыми. Область действия ```pub``` можно сузить до ```pub(crate)``` и подобных
    - Даже открытый тип не появляется в области другого модуля сам: его нужно импортировать ключевым словом ```use```. Дочерние подмодули могут обращаться к типам родителя через ```use super::```
    - Исходные файлы (.rs) **не** попадают в крейт автоматически, если не перечислены явно в ```main.rs``` для исполняемого файла или в ```lib.rs```

# Упражнение: модули и функции
- Изменим наш [hello world](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=522d86dbb8c4af71ff2ec081fb76aee7), чтобы он вызывал другую функцию
    - Как уже говорилось, функции объявляют ключевым словом ```fn```. Ключевое слово ```->``` объявляет, что функция возвращает значение, по умолчанию ничего, типа ```u32```, то есть беззнаковое 32-битное целое
    - Функции имеют область видимости модуля, то есть две функции с одинаковым именем в двух модулях не конфликтуют
        - Область видимости модуля распространяется на все типы: например, ```struct foo``` в ```mod a { struct foo; }``` это отдельный тип ```a::foo```, не совпадающий с ```b::foo``` из ```mod b { struct foo; }```

**Начальный код**: допишите функции:
```rust
mod math {
    // TODO: реализуйте pub fn add(a: u32, b: u32) -> u32
}

fn greet(name: &str) -> String {
    // TODO: верните "Hello, <name>! The secret number is <math::add(21,21)>"
    todo!()
}

fn main() {
    println!("{}", greet("Rustacean"));
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
mod math {
    pub fn add(a: u32, b: u32) -> u32 {
        a + b
    }
}

fn greet(name: &str) -> String {
    format!("Hello, {}! The secret number is {}", name, math::add(21, 21))
}

fn main() {
    println!("{}", greet("Rustacean"));
}
// Вывод: Hello, Rustacean! The secret number is 42
```

</details>


## Рабочие пространства и крейты, то есть пакеты

- Любой значимый проект на Rust стоит организовывать через рабочее пространство
    - Рабочее пространство это просто набор локальных крейтов, из которых собираются целевые файлы. В `Cargo.toml` в корне рабочего пространства должны быть перечислены составляющие пакеты, то есть крейты

```toml
[workspace]
resolver = "2"
members = ["package1", "package2"]
```

```text
workspace_root/
|-- Cargo.toml      # настройка рабочего пространства
|-- package1/
|   |-- Cargo.toml  # настройка пакета 1
|   `-- src/
|       `-- lib.rs  # исходный код пакета 1
|-- package2/
|   |-- Cargo.toml  # настройка пакета 2
|   `-- src/
|       `-- main.rs # исходный код пакета 2
```

---
## Упражнение: рабочее пространство и зависимости пакетов
- Создадим простой пакет и применим его из нашей программы ```hello world```
- Создайте каталог рабочего пространства
```bash
mkdir workspace
cd workspace
```
- Создайте файл Cargo.toml с таким содержимым. Так создаётся пустое рабочее пространство
```toml
[workspace]
resolver = "2"
members = []
```
- Добавьте пакеты: ключ ```cargo new --lib``` создаёт библиотеку, а не исполняемый файл
```bash
cargo new hello
cargo new --lib hellolib
```

## Упражнение: рабочее пространство и зависимости пакетов
- Посмотрите на созданные файлы Cargo.toml в ```hello``` и ```hellolib```. Оба пакета добавлены в верхний ```Cargo.toml```
- Наличие ```lib.rs``` в ```hellolib``` означает библиотечный пакет, варианты настройки смотрите на https://doc.rust-lang.org/cargo/reference/cargo-targets.html
- Добавьте зависимость от ```hellolib``` в ```Cargo.toml``` пакета ```hello```
```toml
[dependencies]
hellolib = {path = "../hellolib"}
```
- Примените ```add()``` из ```hellolib```
```rust
fn main() {
    println!("Hello, world! {}", hellolib::add(21, 21));
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

Полная настройка рабочего пространства:

```bash
# Команды терминала
mkdir workspace && cd workspace

# Создаём Cargo.toml рабочего пространства
cat > Cargo.toml << 'EOF'
[workspace]
resolver = "2"
members = ["hello", "hellolib"]
EOF

cargo new hello
cargo new --lib hellolib
```

```toml
# hello/Cargo.toml: добавляем зависимость
[dependencies]
hellolib = {path = "../hellolib"}
```

```rust
// hellolib/src/lib.rs: add() уже создана командой cargo new --lib
pub fn add(left: u64, right: u64) -> u64 {
    left + right
}
```

```rust,ignore
// hello/src/main.rs
fn main() {
    println!("Hello, world! {}", hellolib::add(21, 21));
}
// Вывод: Hello, world! 42
```

</details>

# Крейты сообщества с crates.io
- У Rust богатая экосистема крейтов сообщества, см. https://crates.io/
    - Философия Rust в том, чтобы держать стандартную библиотеку компактной и отдавать функциональность крейтам сообщества
    - Жёстких правил применения крейтов сообщества нет, но практическое правило: крейт должен быть достаточно зрелым, на что указывает номер версии, и активно поддерживаться. При сомнениях обращайтесь к внутренним источникам
- У каждого крейта на ```crates.io``` есть основная и дополнительная версии
    - Крейты должны соблюдать правила ```SemVer```, описанные здесь: https://doc.rust-lang.org/cargo/reference/semver.html
    - Кратко: в пределах одной дополнительной версии ломающих изменений быть не должно. Например, v0.11 должен быть совместим с v0.15, но в v0.20 ломающие изменения возможны

# Зависимости крейтов и SemVer
- Крейт может требовать конкретную версию, конкретную дополнительную или основную версию либо ничего не требовать. Примеры записей ```Cargo.toml``` для зависимости от крейта ```rand```
- Не ниже ```0.10.0```, но подходит любая ```< 0.11.0```
```toml
[dependencies]
rand = { version = "0.10.0"}
```
- Только ```0.10.0```, ничего другого
```toml
[dependencies]
rand = { version = "=0.10.0"}
```
- Не важно, ```cargo``` выберет последнюю версию
```toml
[dependencies]
rand = { version = "*"}
```
- Справка: https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html
----
# Упражнение: крейт rand
- Измените пример ```helloworld```, чтобы он печатал случайное число
- Добавьте зависимость командой ```cargo add rand```
- Справку по API смотрите на ```https://docs.rs/rand/latest/rand/```

**Начальный код**: добавьте это в `main.rs` после `cargo add rand`:
```rust,ignore
use rand::RngExt;

fn main() {
    let mut rng = rand::rng();
    // TODO: создайте и напечатайте случайное u32 в диапазоне 1..=100
    // TODO: создайте и напечатайте случайное bool
    // TODO: создайте и напечатайте случайное f64
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use rand::RngExt;

fn main() {
    let mut rng = rand::rng();
    let n: u32 = rng.random_range(1..=100);
    println!("Random number (1-100): {n}");

    // Случайное логическое значение
    let b: bool = rng.random();
    println!("Random bool: {b}");

    // Случайное дробное от 0.0 до 1.0
    let f: f64 = rng.random();
    println!("Random float: {f:.4}");
}
```

</details>

# Cargo.toml и Cargo.lock
- Как уже говорилось, Cargo.lock создаётся из Cargo.toml автоматически
    - Смысл Cargo.lock в воспроизводимости сборок. Например, если в ```Cargo.toml``` указана версия ```0.10.0```, cargo вправе выбрать любую версию ```< 0.11.0```
    - В Cargo.lock записана *конкретная* версия крейта rand, применённая при сборке
    - Рекомендация: включайте ```Cargo.lock``` в репозиторий git, чтобы сборки были воспроизводимы

## Возможность cargo test
- Модульные тесты Rust по соглашению лежат в том же исходном файле и обычно собраны в отдельный модуль
    - Код тестов никогда не попадает в готовый файл. Это возможно благодаря средству ```cfg```, то есть настройке. Настройки полезны, например, для кода под конкретную платформу, ```Linux``` или ```Windows```
    - Тесты запускают командой ```cargo test```. Справка: https://doc.rust-lang.org/reference/conditional-compilation.html

```rust
pub fn add(left: u64, right: u64) -> u64 {
    left + right
}
// Попадёт в сборку только при тестировании
#[cfg(test)]
mod tests {
    use super::*; // Делает видимыми все типы родительской области
    #[test]
    fn it_works() {
        let result = add(2, 2); // Или super::add(2, 2);
        assert_eq!(result, 4);
    }
}
```

# Другие возможности cargo
- У ```cargo``` есть и другие полезные возможности
    - ```cargo clippy``` отлично проверяет код статически. Как правило, предупреждения стоит исправлять, и лишь изредка подавлять, если это действительно оправдано
    - ```cargo format``` запускает средство ```rustfmt``` и форматирует исходный код. Применение средства даёт единое форматирование кода в репозитории и прекращает споры о стиле
    - ```cargo doc``` создаёт документацию из комментариев вида ```///```. Документация всех крейтов на ```crates.io``` создана этим способом

### Профили сборки: управление оптимизацией

В C вы передаёте `-O0`, `-O2`, `-Os`, `-flto` компилятору `gcc` или `clang`. В Rust профили
сборки задают в `Cargo.toml`:

```toml
# Cargo.toml: настройка профилей сборки

[profile.dev]
opt-level = 0          # Без оптимизации: быстрая сборка, как -O0
debug = true           # Полные отладочные символы, как -g

[profile.release]
opt-level = 3          # Максимальная оптимизация, как -O3
lto = "fat"            # Оптимизация при компоновке, как -flto
strip = true           # Удаление символов, как команда strip
codegen-units = 1      # Одна единица генерации кода: сборка медленнее, оптимизация лучше
panic = "abort"        # Без таблиц развёртывания стека, файл меньше
```

| Флаг C и GCC | Ключ Cargo.toml | Значения |
|------------|---------------|--------|
| `-O0`, `-O2`, `-O3` | `opt-level` | `0`, `1`, `2`, `3`, `"s"`, `"z"` |
| `-flto` | `lto` | `false`, `"thin"`, `"fat"` |
| `-g` или без `-g` | `debug` | `true`, `false`, `"line-tables-only"` |
| команда `strip` | `strip` | `"none"`, `"debuginfo"`, `"symbols"`, `true` или `false` |
| нет аналога | `codegen-units` | `1` даёт лучшую оптимизацию и самую медленную сборку |

```bash
cargo build              # Использует [profile.dev]
cargo build --release    # Использует [profile.release]
```

### Скрипты сборки (`build.rs`): компоновка с библиотеками C

В C для компоновки библиотек и генерации кода применяют Makefile или CMake. В Rust для
этого служит файл `build.rs` в корне крейта:

```rust
// build.rs: выполняется до компиляции крейта

fn main() {
    // Компонуем системную библиотеку C, как -lbmc_ipmi в gcc
    println!("cargo::rustc-link-lib=bmc_ipmi");

    // Где искать библиотеку, как -L/usr/lib/bmc
    println!("cargo::rustc-link-search=/usr/lib/bmc");

    // Повторный запуск, если изменился заголовок C
    println!("cargo::rerun-if-changed=wrapper.h");
}
```

Можно даже компилировать исходники C прямо из крейта Rust:

```toml
# Cargo.toml
[build-dependencies]
cc = "1"  # Интеграция с компилятором C
```

```rust
// build.rs
fn main() {
    cc::Build::new()
        .file("src/c_helpers/ipmi_raw.c")
        .include("/usr/include/bmc")
        .compile("ipmi_raw");   // Создаёт libipmi_raw.a и компонует её сам
    println!("cargo::rerun-if-changed=src/c_helpers/ipmi_raw.c");
}
```

| C, Make и CMake | `build.rs` в Rust |
|-----------------|-----------------|
| `-lfoo` | `println!("cargo::rustc-link-lib=foo")` |
| `-L/path` | `println!("cargo::rustc-link-search=/path")` |
| Компиляция исходника C | `cc::Build::new().file("foo.c").compile("foo")` |
| Генерация кода | Запись файлов в `$OUT_DIR`, затем `include!()` |

### Кросс-компиляция

В C кросс-компиляция требует отдельного набора инструментов, например `arm-linux-gnueabihf-gcc`,
и настройки Make или CMake. В Rust:

```bash
# Установка цели кросс-компиляции
rustup target add aarch64-unknown-linux-gnu

# Кросс-компиляция
cargo build --target aarch64-unknown-linux-gnu --release
```

Компоновщик задают в `.cargo/config.toml`:

```toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
```

| Кросс-компиляция в C | Аналог в Rust |
|-----------------|-----------------|
| `apt install gcc-aarch64-linux-gnu` | `rustup target add aarch64-unknown-linux-gnu` и установка компоновщика |
| `CC=aarch64-linux-gnu-gcc make` | `.cargo/config.toml`, раздел `[target.X] linker = "..."` |
| `#ifdef __aarch64__` | `#[cfg(target_arch = "aarch64")]` |
| Отдельные цели Makefile | `cargo build --target ...` |

### Флаги возможностей: условная компиляция

В C для условной компиляции применяют `#ifdef` и `-DFOO`. В Rust применяют флаги
возможностей, объявленные в `Cargo.toml`:

```toml
# Cargo.toml
[features]
default = ["json"]         # Включено по умолчанию
json = ["dep:serde_json"]  # Необязательная зависимость
verbose = []               # Флаг без зависимости
gpu = ["dep:cuda-sys"]     # Необязательная поддержка GPU
```

```rust
// Код под условием возможности:
#[cfg(feature = "json")]
pub fn parse_config(data: &str) -> Result<Config, Error> {
    serde_json::from_str(data).map_err(Error::from)
}

#[cfg(feature = "verbose")]
macro_rules! verbose {
    ($($arg:tt)*) => { eprintln!("[VERBOSE] {}", format!($($arg)*)); }
}
#[cfg(not(feature = "verbose"))]
macro_rules! verbose {
    ($($arg:tt)*) => {}; // Не создаёт кода
}
```

| Препроцессор C | Флаги возможностей Rust |
|---------------|-------------------|
| `gcc -DDEBUG` | `cargo build --features verbose` |
| `#ifdef DEBUG` | `#[cfg(feature = "verbose")]` |
| `#define MAX 100` | `const MAX: u32 = 100;` |
| `#ifdef __linux__` | `#[cfg(target_os = "linux")]` |

### Интеграционные тесты и модульные тесты

Модульные тесты лежат рядом с кодом в блоке `#[cfg(test)]`. **Интеграционные тесты** лежат
в каталоге `tests/` и проверяют только **открытый API** крейта:

```rust
// tests/smoke_test.rs: #[cfg(test)] не нужен
use my_crate::parse_config;

#[test]
fn parse_valid_config() {
    let config = parse_config("test_data/valid.json").unwrap();
    assert_eq!(config.max_retries, 5);
}
```

| Свойство | Модульные тесты, `#[cfg(test)]` | Интеграционные тесты, `tests/` |
|--------|----------------------------|------------------------------|
| Где лежат | В том же файле, что и код | В отдельном каталоге `tests/` |
| Что видят | Закрытые и открытые элементы | Только **открытый API** |
| Команда запуска | `cargo test` | `cargo test --test smoke_test` |


### Приёмы и стратегии тестирования

Команды, работающие с прошивками на C, обычно пишут тесты в CUnit, CMocka или своих средах
с большой обвязкой. Встроенная среда тестирования Rust заметно богаче. В этом разделе
приёмы, нужные в рабочем коде.

#### `#[should_panic]`: проверка ожидаемых паник

```rust
// Проверяем, что определённые условия дают панику, как провал assert в C
#[test]
#[should_panic(expected = "index out of bounds")]
fn test_bounds_check() {
    let v = vec![1, 2, 3];
    let _ = v[10];  // Должна быть паника
}

#[test]
#[should_panic(expected = "temperature exceeds safe limit")]
fn test_thermal_shutdown() {
    fn check_temperature(celsius: f64) {
        if celsius > 105.0 {
            panic!("temperature exceeds safe limit: {celsius}°C");
        }
    }
    check_temperature(110.0);
}
```

#### `#[ignore]`: долгие тесты и тесты с оборудованием

```rust
// Помечаем тесты, которым нужны особые условия, как #ifdef HARDWARE_TEST в C
#[test]
#[ignore = "requires GPU hardware"]
fn test_gpu_ecc_scrub() {
    // Этот тест идёт только на машинах с GPU
    // Запуск: cargo test -- --ignored
    // Запуск: cargo test -- --include-ignored, тогда пойдут ВСЕ тесты
}
```

#### Тесты, возвращающие Result, вместо цепочек unwrap

```rust
// Вместо множества unwrap(), скрывающих настоящую причину отказа:
#[test]
fn test_config_parsing() -> Result<(), Box<dyn std::error::Error>> {
    let json = r#"{"hostname": "node-01", "port": 8080}"#;
    let config: ServerConfig = serde_json::from_str(json)?;  // ? вместо unwrap()
    assert_eq!(config.hostname, "node-01");
    assert_eq!(config.port, 8080);
    Ok(())  // Тест проходит, если дошли сюда без ошибки
}
```

#### Подготовка данных через функции-сборщики

В C применяют `setUp()` и `tearDown()`. В Rust применяют вспомогательные функции и `Drop`:

```rust
struct TestFixture {
    temp_dir: std::path::PathBuf,
    config: Config,
}

impl TestFixture {
    fn new() -> Self {
        let temp_dir = std::env::temp_dir().join(format!("test_{}", std::process::id()));
        std::fs::create_dir_all(&temp_dir).unwrap();
        let config = Config {
            log_dir: temp_dir.clone(),
            max_retries: 3,
            ..Default::default()
        };
        Self { temp_dir, config }
    }
}

impl Drop for TestFixture {
    fn drop(&mut self) {
        // Автоматическая очистка: как tearDown() в C, но забыть её нельзя
        let _ = std::fs::remove_dir_all(&self.temp_dir);
    }
}

#[test]
fn test_with_fixture() {
    let fixture = TestFixture::new();
    // Применяем fixture.config, fixture.temp_dir...
    assert!(fixture.temp_dir.exists());
    // здесь fixture уничтожается автоматически, очистка выполняется
}
```

#### Подмена трейтов для интерфейсов оборудования

В C для подмены работы с оборудованием нужны трюки препроцессора или замена указателей на
функции. В Rust это естественно делают трейты:

```rust
// Рабочий трейт для связи по IPMI
trait IpmiTransport {
    fn send_command(&self, cmd: u8, data: &[u8]) -> Result<Vec<u8>, String>;
}

// Настоящая реализация, применяется в работе
struct RealIpmi { /* сведения о соединении с BMC */ }
impl IpmiTransport for RealIpmi {
    fn send_command(&self, cmd: u8, data: &[u8]) -> Result<Vec<u8>, String> {
        // Реально обращается к оборудованию BMC
        todo!("Real IPMI call")
    }
}

// Подменная реализация, применяется в тестах
struct MockIpmi {
    responses: std::collections::HashMap<u8, Vec<u8>>,
}
impl IpmiTransport for MockIpmi {
    fn send_command(&self, cmd: u8, _data: &[u8]) -> Result<Vec<u8>, String> {
        self.responses.get(&cmd)
            .cloned()
            .ok_or_else(|| format!("No mock response for cmd 0x{cmd:02x}"))
    }
}

// Обобщённая функция работает и с настоящей, и с подменной реализацией
fn read_sensor_temperature(transport: &dyn IpmiTransport) -> Result<f64, String> {
    let response = transport.send_command(0x2D, &[])?;
    if response.len() < 2 {
        return Err("Response too short".into());
    }
    Ok(response[0] as f64 + (response[1] as f64 / 256.0))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_temperature_reading() {
        let mut mock = MockIpmi { responses: std::collections::HashMap::new() };
        mock.responses.insert(0x2D, vec![72, 128]); // 72.5 градуса

        let temp = read_sensor_temperature(&mock).unwrap();
        assert!((temp - 72.5).abs() < 0.01);
    }

    #[test]
    fn test_short_response() {
        let mock = MockIpmi { responses: std::collections::HashMap::new() };
        // Ответ не настроен, значит будет ошибка
        assert!(read_sensor_temperature(&mock).is_err());
    }
}
```

#### Тестирование свойств через `proptest`

Вместо проверки конкретных значений проверяют **свойства**, которые должны выполняться всегда:

```rust
// Cargo.toml: [dev-dependencies] proptest = "1"
use proptest::prelude::*;

fn parse_sensor_id(s: &str) -> Option<u32> {
    s.strip_prefix("sensor_")?.parse().ok()
}

fn format_sensor_id(id: u32) -> String {
    format!("sensor_{id}")
}

proptest! {
    #[test]
    fn roundtrip_sensor_id(id in 0u32..10000) {
        // Свойство: после вывода и разбора получаем исходное значение
        let formatted = format_sensor_id(id);
        let parsed = parse_sensor_id(&formatted);
        prop_assert_eq!(parsed, Some(id));
    }

    #[test]
    fn parse_rejects_garbage(s in "[^s].*") {
        // Свойство: строки, не начинающиеся с 's', не должны разбираться
        let result = parse_sensor_id(&s);
        prop_assert!(result.is_none());
    }
}
```

#### Сравнение тестирования в C и Rust

| Тестирование в C | Аналог в Rust |
|-----------|----------------|
| `CUnit`, `CMocka`, своя среда | встроенный `#[test]` и `cargo test` |
| `setUp()` и `tearDown()` | функция-сборщик и трейт `Drop` |
| подменные функции под `#ifdef TEST` | внедрение зависимости через трейт |
| `assert(x == y)` | `assert_eq!(x, y)` с автоматическим выводом различий |
| отдельный исполняемый файл тестов | тот же файл, условная компиляция через `#[cfg(test)]` |
| `valgrind --leak-check=full ./test` | `cargo test` с безопасностью памяти по умолчанию и `cargo miri test` |
| покрытие: `gcov` и `lcov` | `cargo tarpaulin` или `cargo llvm-cov` |
| обнаружение тестов: регистрация вручную | автоматически: любая функция с `#[test]` находится сама |
