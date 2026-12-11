# Покрытие кода — что пропускают тесты 🟢

> **Что вы изучите:**
> - Покрытие по исходному коду через `cargo-llvm-cov`: самый точный инструмент для Rust
> - Быструю проверку через `cargo-tarpaulin` и `grcov` от Mozilla
> - Пороги покрытия в CI через Codecov и Coveralls
> - Стратегию тестирования по покрытию: сначала участки высокого риска
>
> **Связанные главы:** [Miri и санитайзеры](ch05-miri-valgrind-and-sanitizers-verifying-u.md) — покрытие находит непроверенный код, Miri находит неопределённое поведение в проверенном · [измерение быстродействия](ch03-benchmarking-measuring-what-matters.md) — покрытие показывает, *что проверено*, измерение — *что быстро* · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) — порог покрытия в конвейере

Покрытие кода показывает, какие строки, ветви и функции выполняют тесты. Оно не доказывает корректность: покрытая строка может содержать ошибку. Но покрытие надёжно показывает **слепые зоны** — пути кода, которые не проверяет ни один тест.

В проекте более 1000 тестов в разных крейтах. Инвестиции в тесты велики. Анализ покрытия отвечает на вопрос: доходит ли эта работа до кода, который важен?

### Покрытие по исходному коду через `llvm-cov`

Rust применяет LLVM, а LLVM даёт инструментирование покрытия по исходному коду: самый точный способ. Рекомендуемый инструмент — [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov):

```bash
# Установка
cargo install cargo-llvm-cov

# Или через компонент rustup: только низкоуровневые инструменты LLVM
rustup component add llvm-tools-preview
```

**Основное применение:**

```bash
# Запускаем тесты и печатаем покрытие по файлам
cargo llvm-cov

# Отчёт HTML: просмотр и подсветка по строкам
cargo llvm-cov --html
# Результат: target/llvm-cov/html/index.html

# Формат LCOV для интеграций CI
cargo llvm-cov --lcov --output-path lcov.info

# Покрытие всего рабочего пространства
cargo llvm-cov --workspace

# Только указанные пакеты
cargo llvm-cov --package accel_diag --package topology_lib

# Покрытие с тестами документации
cargo llvm-cov --doctests
```

**Как читать отчёт HTML:**

```text
target/llvm-cov/html/index.html
├── Файл                │ Функции │ Строки │ Ветви  │ Регионы
├─ accel_diag/src/lib.rs │  78.5% │ 82.3% │ 61.2% │  74.1%
├─ sel_mgr/src/parse.rs│  95.2%  │ 96.8% │ 88.0% │  93.5%
├─ topology_lib/src/.. │  91.0%  │ 93.4% │ 79.5% │  89.2%
└─ ...

Зелёный = покрыто   Красный = не покрыто   Жёлтый = покрыто частично (ветвь)
```

**Виды покрытия:**

| Вид | Что измеряет | Значение |
|------|------------------|-------------|
| **Покрытие строк** | Какие строки исходного кода выполнялись | Базовый ответ на вопрос «код выполнялся?» |
| **Покрытие ветвей** | Какие ветви `if` и `match` выбирались | Находит непроверенные условия |
| **Покрытие функций** | Какие функции вызывались | Находит мёртвый код |
| **Покрытие регионов** | Какие области кода, то есть подвыражения, выполнялись | Самый подробный уровень |

### `cargo-tarpaulin`: быстрый путь

[`cargo-tarpaulin`](https://github.com/xd009642/tarpaulin) — инструмент покрытия только для Linux. Его проще настроить: компоненты LLVM не нужны.

```bash
# Установка
cargo install cargo-tarpaulin

# Простой отчёт покрытия
cargo tarpaulin

# Вывод HTML
cargo tarpaulin --out Html

# С параметрами
cargo tarpaulin \
    --workspace \
    --timeout 120 \
    --out Xml Html \
    --output-dir coverage/ \
    --exclude-files "*/tests/*" "*/benches/*" \
    --ignore-panics

# Пропускаем отдельные крейты: исключаем крейт-двоичный файл
cargo tarpaulin --workspace --exclude diag_tool
```

**Сравнение tarpaulin и llvm-cov:**

| Свойство | cargo-llvm-cov | cargo-tarpaulin |
|---------|----------------|-----------------|
| Точность | По исходному коду, самая высокая | На основе ptrace, иногда считает лишнее |
| Платформа | Любая, на основе LLVM | Только Linux |
| Покрытие ветвей | Да | Ограниченно |
| Тесты документации | Да | Нет |
| Настройка | Нужен `llvm-tools-preview` | Самодостаточен |
| Скорость | Выше: инструментирование при компиляции | Ниже: накладные расходы ptrace |
| Стабильность | Очень высокая | Иногда ложные срабатывания |

**Рекомендация:** для точности применяйте `cargo-llvm-cov`. `cargo-tarpaulin` нужен для быстрой проверки, когда инструменты LLVM устанавливать не хочется.

### grcov: инструмент Mozilla

[`grcov`](https://github.com/mozilla/grcov) — сборщик покрытия от Mozilla. Он читает необработанные данные профилирования LLVM и строит отчёты в разных форматах:

```bash
# Установка
cargo install grcov

# Шаг 1. Сборка с инструментированием покрытия
export RUSTFLAGS="-Cinstrument-coverage"
export LLVM_PROFILE_FILE="target/coverage/%p-%m.profraw"
cargo build --tests

# Шаг 2. Тесты порождают файлы .profraw
cargo test

# Шаг 3. Собираем отчёт через grcov
grcov target/coverage/ \
    --binary-path target/debug/ \
    --source-dir . \
    --output-types html,lcov \
    --output-path target/coverage/report \
    --branch \
    --ignore-not-existing \
    --ignore "*/tests/*" \
    --ignore "*/.cargo/*"

# Шаг 4. Смотрим отчёт
open target/coverage/report/html/index.html
```

**Когда нужен grcov.** Он полезен, когда нужно **объединить покрытие нескольких запусков** (модульные тесты, интеграционные тесты, фаззинг) в один отчёт.

### Покрытие в CI: Codecov и Coveralls

Загружайте покрытие в сервис учёта: он хранит историю и показывает изменения в запросах на слияние:

```yaml
# .github/workflows/coverage.yml
name: Code Coverage

on: [push, pull_request]

jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: llvm-tools-preview

      - name: Установка cargo-llvm-cov
        uses: taiki-e/install-action@cargo-llvm-cov

      - name: Формирование покрытия
        run: cargo llvm-cov --workspace --lcov --output-path lcov.info

      - name: Загрузка в Codecov
        uses: codecov/codecov-action@v4
        with:
          files: lcov.info
          token: ${{ secrets.CODECOV_TOKEN }}
          fail_ci_if_error: true

      # Необязательно: минимальное покрытие
      - name: Проверка порога покрытия
        run: |
          cargo llvm-cov --workspace --fail-under-lines 80
          # Сборка завершается ошибкой, если покрытие строк ниже 80 %
```

**Пороги покрытия.** Задавайте минимум для каждого крейта, читая вывод JSON:

```bash
# Покрытие по крейтам в JSON
cargo llvm-cov --workspace --json | jq '.data[0].totals.lines.percent'

# Ошибка при значении ниже порога
cargo llvm-cov --workspace --fail-under-lines 80
cargo llvm-cov --workspace --fail-under-functions 70
cargo llvm-cov --workspace --fail-under-regions 60
```

### Стратегия тестирования по покрытию

Числа покрытия бессмысленны без стратегии. Вот как применять данные покрытия.

**Шаг 1. Оцените риск**

```text
Высокое покрытие, высокий риск  → ✅ Хорошо, поддерживайте
Высокое покрытие, низкий риск   → 🔄 Возможно, тестов слишком много: пропустите медленные
Низкое покрытие, высокий риск   → 🔴 Пишите тесты СЕЙЧАС: здесь живут ошибки
Низкое покрытие, низкий риск    → 🟡 Отслеживайте, но без паники
```

**Шаг 2. Смотрите на покрытие ветвей, а не только строк**

```rust
// 100 % строк, но 50 % ветвей: риск сохраняется
pub fn classify_temperature(temp_c: i32) -> ThermalState {
    if temp_c > 105 {       // проверено при temp=110: Critical
        ThermalState::Critical
    } else if temp_c > 85 { // проверено при temp=90: Warning
        ThermalState::Warning
    } else if temp_c < -10 { // НЕ ПРОВЕРЕНО: случай ошибки датчика пропущен
        ThermalState::SensorError
    } else {
        ThermalState::Normal  // проверено при temp=25: Normal
    }
}
```

**Шаг 3. Исключите шум**

```bash
# Исключаем код тестов: он всегда «покрыт»
cargo llvm-cov --workspace --ignore-filename-regex 'tests?\.rs$|benches/'

# Исключаем порождённый код
cargo llvm-cov --workspace --ignore-filename-regex 'target/'
```

В коде отмечайте участки, которые нельзя проверить:

```rust
// Инструменты покрытия понимают этот приём
#[cfg(not(tarpaulin_include))]  // tarpaulin
fn unreachable_hardware_path() {
    // Этот путь требует настоящей видеокарты
}

// Для llvm-cov применяйте другой подход: примите, что часть путей
// проверяют интеграционные тесты или тесты на оборудовании,
// а не модульные. Ведите список исключений покрытия.
```

### Дополнительные инструменты тестирования

**`proptest`: тестирование свойств** находит крайние случаи, которые пропускают ручные тесты:

```toml
[dev-dependencies]
proptest = "1"
```

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn parse_never_panics(input in "\\PC*") {
        // proptest порождает тысячи случайных строк. Если parse_gpu_csv
        // возбудит панику на любом входе, тест упадёт, а proptest
        // сократит отказывающий пример.
        let _ = parse_gpu_csv(&input);
    }

    #[test]
    fn temperature_roundtrip(raw in 0u16..4096) {
        let temp = Temperature::from_raw(raw);
        let md = temp.millidegrees_c();
        // Свойство: тысячные доли градуса всегда выводимы из сырого значения
        assert_eq!(md, (raw as i32) * 625 / 10);
    }
}
```

**`insta`: тестирование снимками** для больших структурированных выводов: JSON, текстовые отчёты:

```toml
[dev-dependencies]
insta = { version = "1", features = ["json"] }
```

```rust
#[test]
fn test_der_report_format() {
    let report = generate_der_report(&test_results);
    // Первый запуск создаёт файл снимка. Следующие запуски сравнивают
    // с ним. Команда cargo insta review принимает изменения
    // в интерактивном режиме.
    insta::assert_json_snapshot!(report);
}
```

> **Когда добавить proptest и insta.** Если модульные тесты проверяют только удачные примеры, proptest найдёт пропущенные крайние случаи. Если вы проверяете большие форматы вывода: отчёты JSON, записи DER, снимки insta писать и поддерживать быстрее, чем ручные утверждения.

### Применение: карта покрытия более 1000 тестов

В проекте более 1000 тестов, но покрытие не отслеживается. Отслеживание покажет распределение работы по тестам. Непокрытые пути — первые кандидаты на проверку через [Miri и санитайзеры](ch05-miri-valgrind-and-sanitizers-verifying-u.md):

**Рекомендуемая настройка покрытия:**

```bash
# Быстрое покрытие рабочего пространства: предлагаемая команда CI
cargo llvm-cov --workspace \
    --ignore-filename-regex 'tests?\.rs$' \
    --fail-under-lines 75 \
    --html

# Покрытие по крейтам для точечных улучшений
for crate in accel_diag event_log topology_lib network_diag compute_diag fan_diag; do
    echo "=== $crate ==="
    cargo llvm-cov --package "$crate" --json 2>/dev/null | \
        jq -r '.data[0].totals | "Lines: \(.lines.percent | round)%  Branches: \(.branches.percent | round)%"'
done
```

**Крейты с ожидаемо высоким покрытием** (по плотности тестов):

- `topology_lib` — набор тестов из 922 строк на эталонных файлах
- `event_log` — реестр с помощниками `create_test_record()`
- `cable_diag` — приёмы `make_test_event()` и `make_test_context()`

**Ожидаемые пробелы** (по осмотру кода):

- Ветви обработки ошибок в путях связи IPMI
- Ветви для конкретного оборудования видеокарт: нужна настоящая видеокарта
- Крайние случаи разбора `dmesg`: вывод зависит от платформы

> **Правило 80/20 в покрытии:** путь от 0 до 80 % покрытия прост. Путь от 80 до 95 % требует всё более искусственных сценариев. Путь от 95 до 100 % требует исключений `#[cfg(not(...))]` и редко оправдан. Практический минимум — **80 % покрытия строк и 70 % покрытия ветвей**.

### Решение проблем покрытия

| Симптом | Причина | Исправление |
|---------|-------|-----|
| `llvm-cov` показывает 0 % для всех файлов | Инструментирование не применено | Запускайте `cargo llvm-cov`, а не `cargo test`, затем `llvm-cov` отдельно |
| `unreachable!()` считается непокрытым | Эти ветви есть в скомпилированном коде | Примените `#[cfg(not(tarpaulin_include))]` или добавьте шаблон в исключения |
| Тестовый файл падает под покрытием | Конфликт инструментирования и санитайзера | Не совмещайте `cargo llvm-cov` с `-Zsanitizer=address`. Запускайте их отдельно |
| Покрытие в `llvm-cov` и `tarpaulin` различается | Разные способы инструментирования | Считайте `llvm-cov` источником истины: он использует средства компилятора. При больших расхождениях заведите задачу |
| `error: profraw file is malformed` | Тестовый файл упал во время работы | Сначала исправьте падение теста: при аварийном завершении файл profraw повреждён |
| Покрытие ветвей очень низкое | Оптимизатор создаёт ветви для `match`, `unwrap` и других мест | Для практических порогов ориентируйтесь на покрытие строк. Покрытие ветвей всегда ниже |

### Попробуйте сами

1. **Измерьте покрытие проекта.** Выполните `cargo llvm-cov --workspace --html` и откройте отчёт. Найдите три файла с самым низким покрытием. Они непроверены или их трудно проверять: код зависит от оборудования?

2. **Задайте порог покрытия.** Добавьте в CI команду `cargo llvm-cov --workspace --fail-under-lines 60`. Затем намеренно закомментируйте тест и проверьте, что CI завершится ошибкой. После этого поднимите порог до фактического покрытия минус 2 %.

3. **Ветви и строки.** Напишите функцию с `match` из трёх ветвей и проверьте тестами только две. Сравните покрытие строк (возможно, 66 %) и покрытие ветвей (возможно, 50 %). Какая метрика полезнее для вашего проекта?

### Выбор инструмента покрытия

```mermaid
flowchart TD
    START["Нужно покрытие кода?"] --> ACCURACY{"Что важнее?"}

    ACCURACY -->|"Максимальная точность"| LLVM["cargo-llvm-cov<br/>По исходному коду, средства компилятора"]
    ACCURACY -->|"Быстрая проверка"| TARP["cargo-tarpaulin<br/>Только Linux, быстро"]
    ACCURACY -->|"Сводка нескольких запусков"| GRCOV["grcov<br/>Mozilla, объединяет профили"]

    LLVM --> CI_GATE["Порог покрытия в CI<br/>--fail-under-lines 80"]
    TARP --> CI_GATE

    CI_GATE --> UPLOAD{"Куда загружать?"}
    UPLOAD -->|"Codecov"| CODECOV["codecov/codecov-action"]
    UPLOAD -->|"Coveralls"| COVERALLS["coverallsapp/github-action"]

    style LLVM fill:#91e5a3,color:#000
    style TARP fill:#e3f2fd,color:#000
    style GRCOV fill:#e3f2fd,color:#000
    style CI_GATE fill:#ffd43b,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: первый отчёт покрытия

Установите `cargo-llvm-cov`, запустите его на любом проекте Rust и откройте отчёт HTML. Найдите три файла с самым низким покрытием строк.

<details>
<summary>Решение</summary>

```bash
cargo install cargo-llvm-cov
cargo llvm-cov --workspace --html --open
# Отчёт сортирует файлы по покрытию: самые низкие внизу.
# Ищите файлы ниже 50 %: это слепые зоны.
```
</details>

#### 🟡 Упражнение 2: порог покрытия в CI

Добавьте в рабочий процесс GitHub Actions порог: сборка падает, если покрытие строк ниже 60 %. Проверьте работу, закомментировав тест.

<details>
<summary>Решение</summary>

```yaml
# .github/workflows/coverage.yml
name: Coverage
on: [push, pull_request]
jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: llvm-tools-preview
      - run: cargo install cargo-llvm-cov
      - run: cargo llvm-cov --workspace --fail-under-lines 60
```

Закомментируйте тест, отправьте изменения и посмотрите, как рабочий процесс завершится ошибкой.
</details>

### Главное

- `cargo-llvm-cov` — самый точный инструмент покрытия для Rust: он применяет средства компилятора
- Покрытие не доказывает корректность, но **нулевое покрытие доказывает отсутствие тестов**. Применяйте его для поиска слепых зон
- Задавайте порог покрытия в CI, например `--fail-under-lines 80`, чтобы не допускать регрессий
- Не гонитесь за 100 % покрытия. Сосредоточьтесь на путях высокого риска: обработка ошибок, `unsafe`, разбор
- Никогда не совмещайте инструментирование покрытия и санитайзеры в одном запуске

---
