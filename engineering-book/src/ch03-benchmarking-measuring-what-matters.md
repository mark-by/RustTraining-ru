# Измерение быстродействия — измеряем то, что важно 🟡

> **Что вы изучите:**
> - Почему простое измерение через `Instant::now()` даёт ненадёжные результаты
> - Статистическое измерение через Criterion.rs и более лёгкий вариант Divan
> - Поиск горячих участков через `perf`, пламенные графы и PGO
> - Настройку непрерывного измерения в CI: регрессии находятся автоматически
>
> **Связанные главы:** [профили выпуска](ch07-release-profiles-and-binary-size.md) — найдя горячий участок, оптимизируйте файл · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) — задание измерения в конвейере · [покрытие кода](ch04-code-coverage-seeing-what-tests-miss.md) — покрытие говорит, что проверено, а измерение — что быстро

«В 97 % случаев о мелких оптимизациях стоит забыть: преждевременная оптимизация — корень всех зол. Но оставшиеся 3 % упускать нельзя». — Дональд Кнут

Сложность не в том, чтобы *написать* измерение. Сложность в том, чтобы получить **значимые, воспроизводимые и применимые** числа. Глава показывает инструменты, которые переводят вас от «кажется, быстро» к «есть статистическое доказательство, что запрос на слияние № 347 замедлил разбор на 4,2 %».

### Почему не `std::time::Instant`?

Соблазн:

```rust
// ❌ Наивное измерение: результаты ненадёжны
use std::time::Instant;

fn main() {
    let start = Instant::now();
    let result = parse_device_query_output(&sample_data);
    let elapsed = start.elapsed();
    println!("Parsing took {:?}", elapsed);
    // Проблема 1: компилятор может удалить result как неиспользуемый код
    // Проблема 2: одно измерение, статистической значимости нет
    // Проблема 3: изменение частоты процессора, троттлинг, другие процессы
    // Проблема 4: холодный и горячий кэш не разделены
}
```

Проблемы ручного измерения:

1. **Удаление неиспользуемого кода.** Если результат не применяется, компилятор может пропустить вычисление.
2. **Нет прогрева.** Первый запуск включает промахи кэша, эффекты JIT (в Rust их нет, но остаются страничные отказы ОС) и ленивую инициализацию.
3. **Нет статистики.** Одно измерение ничего не говорит о разбросе, выбросах и доверительных интервалах.
4. **Нет поиска регрессий.** Сравнить с предыдущими запусками нельзя.

### Criterion.rs: статистическое измерение

[Criterion.rs](https://bheisler.github.io/criterion.rs/book/) — фактический стандарт микровычислений в Rust. Он применяет статистические методы и сам находит регрессии.

**Настройка:**

```toml
# Cargo.toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports", "cargo_bench_support"] }

[[bench]]
name = "parsing_bench"
harness = false  # Применяем средство запуска Criterion, а не встроенное в тесты
```

**Полное измерение:**

```rust
// benches/parsing_bench.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};

/// Разобранная информация о видеокарте
#[derive(Debug, Clone)]
struct GpuInfo {
    index: u32,
    name: String,
    temp_c: u32,
    power_w: f64,
}

/// Проверяемая функция: имитируем разбор вывода CSV о устройствах
fn parse_gpu_csv(input: &str) -> Vec<GpuInfo> {
    input
        .lines()
        .filter(|line| !line.starts_with('#'))
        .filter_map(|line| {
            let fields: Vec<&str> = line.split(", ").collect();
            if fields.len() >= 4 {
                Some(GpuInfo {
                    index: fields[0].parse().ok()?,
                    name: fields[1].to_string(),
                    temp_c: fields[2].parse().ok()?,
                    power_w: fields[3].parse().ok()?,
                })
            } else {
                None
            }
        })
        .collect()
}

fn bench_parse_gpu_csv(c: &mut Criterion) {
    // Показательные тестовые данные
    let small_input = "0, Acme Accel-V1-80GB, 32, 65.5\n\
                       1, Acme Accel-V1-80GB, 34, 67.2\n";

    let large_input = (0..64)
        .map(|i| format!("{i}, Acme Accel-X1-80GB, {}, {:.1}\n", 30 + i % 20, 60.0 + i as f64))
        .collect::<String>();

    c.bench_function("parse_2_gpus", |b| {
        b.iter(|| parse_gpu_csv(black_box(small_input)))
    });

    c.bench_function("parse_64_gpus", |b| {
        b.iter(|| parse_gpu_csv(black_box(&large_input)))
    });
}

criterion_group!(benches, bench_parse_gpu_csv);
criterion_main!(benches);
```

**Запуск и чтение результатов:**

```bash
# Запускаем все измерения
cargo bench

# Запускаем одно измерение по имени
cargo bench -- parse_64

# Вывод:
# parse_2_gpus        time:   [1.2345 µs  1.2456 µs  1.2578 µs]
#                      ▲            ▲           ▲
#                      │       доверительный интервал
#                   lower 95%    median    upper 95%
#
# parse_64_gpus       time:   [38.123 µs  38.456 µs  38.812 µs]
#                     change: [-1.2345% -0.5678% +0.1234%] (p = 0.12 > 0.05)
#                     No change in performance detected.
```

**Что делает `black_box()`.** Это подсказка компилятору: она запрещает удаление кода и слишком агрессивное свёртывание констант. Через `black_box` компилятор не видит, поэтому обязан вычислить результат.

### Параметризованные измерения и группы

Сравнивайте несколько реализаций или размеров входа:

```rust
// benches/comparison_bench.rs
use criterion::{criterion_group, criterion_main, Criterion, BenchmarkId, Throughput};

fn bench_parsing_strategies(c: &mut Criterion) {
    let mut group = c.benchmark_group("csv_parsing");

    // Проверяем разные размеры входа
    for num_gpus in [1, 8, 32, 64, 128] {
        let input = generate_gpu_csv(num_gpus);

        // Задаём пропускную способность для отчёта в байтах в секунду
        group.throughput(Throughput::Bytes(input.len() as u64));

        group.bench_with_input(
            BenchmarkId::new("split_based", num_gpus),
            &input,
            |b, input| b.iter(|| parse_split(input)),
        );

        group.bench_with_input(
            BenchmarkId::new("regex_based", num_gpus),
            &input,
            |b, input| b.iter(|| parse_regex(input)),
        );

        group.bench_with_input(
            BenchmarkId::new("nom_based", num_gpus),
            &input,
            |b, input| b.iter(|| parse_nom(input)),
        );
    }
    group.finish();
}

criterion_group!(benches, bench_parsing_strategies);
criterion_main!(benches);
```

**Вывод.** Criterion строит отчёт HTML в `target/criterion/report/index.html`. В нём есть диаграммы распределения, сравнения и анализ регрессий. Откройте файл в браузере.

### Divan: более лёгкий вариант

[Divan](https://github.com/nvzqz/divan) — более новый каркас измерений. Он применяет атрибуты вместо макросов Criterion:

```toml
# Cargo.toml
[dev-dependencies]
divan = "0.1"

[[bench]]
name = "parsing_bench"
harness = false
```

```rust
// benches/parsing_bench.rs
use divan::black_box;

const SMALL_INPUT: &str = "0, Acme Accel-V1-80GB, 32, 65.5\n\
                          1, Acme Accel-V1-80GB, 34, 67.2\n";

fn generate_gpu_csv(n: usize) -> String {
    (0..n)
        .map(|i| format!("{i}, Acme Accel-X1-80GB, {}, {:.1}\n", 30 + i % 20, 60.0 + i as f64))
        .collect()
}

fn main() {
    divan::main();
}

#[divan::bench]
fn parse_2_gpus() -> Vec<GpuInfo> {
    parse_gpu_csv(black_box(SMALL_INPUT))
}

#[divan::bench(args = [1, 8, 32, 64, 128])]
fn parse_n_gpus(n: usize) -> Vec<GpuInfo> {
    let input = generate_gpu_csv(n);
    parse_gpu_csv(black_box(&input))
}

// Divan печатает аккуратную таблицу:
// ╰─ parse_2_gpus   fastest  │ slowest  │ median   │ mean     │ samples │ iters
//                   1.234 µs │ 1.567 µs │ 1.345 µs │ 1.350 µs │ 100     │ 1600
```

**Когда выбрать Divan:**
- Проще API: атрибуты, меньше шаблонного кода
- Быстрее компиляция: меньше зависимостей
- Удобно для быстрой проверки во время разработки

**Когда выбрать Criterion:**
- Статистический поиск регрессий между запусками
- Отчёты HTML с диаграммами
- Зрелая экосистема и больше интеграций с CI

### Профилирование через `perf` и пламенные графы

Измерения говорят, *как быстро*. Профилирование говорит, *куда уходит время*.

```bash
# Шаг 1. Сборка с отладочной информацией:
# скорость выпуска, отладочные символы
cargo build --release
# Проверьте наличие отладочной информации:
# [profile.release]
# debug = true          # Добавьте временно для профилирования

# Шаг 2. Запись через perf
perf record --call-graph=dwarf ./target/release/diag_tool --run-diagnostics

# Шаг 3. Строим пламенный граф
# Установка: cargo install flamegraph
# Необязательно: cargo install addr2line --features=bin
cargo flamegraph --root -- --run-diagnostics
# Открывает интерактивный граф SVG

# Другой вариант: perf и inferno
perf script | inferno-collapse-perf | inferno-flamegraph > flamegraph.svg
```

**Как читать пламенный граф:**

- **Ширина** — время в функции; шире значит медленнее
- **Высота** — глубина стека вызовов; выше не значит медленнее, только глубже
- **Низ** — точка входа, **верх** — листовые функции, которые выполняют работу
- Ищите широкие плато сверху: это горячие участки

### Оптимизация по профилю (PGO)

Оптимизация по профилю (PGO) — приём оптимизации компилятора для ускорения программ с интенсивными вычислениями. Смысл: собрать данные о типичном выполнении программы (например, какие ветви она выбирает) и применить их для встраивания, раскладки машинного кода, распределения регистров и других оптимизаций.

Данные о выполнении собирают разными способами. Можно запустить программу в профилировщике (например, `perf`). Другой способ — построить инструментированный двоичный файл, то есть файл со встроенным сбором данных, и запустить его. Второй способ обычно даёт более точные данные, и именно его поддерживает rustc.

Пример PGO на основе инструментирования:

```bash
# Шаг 1. Сборка с инструментированием
RUSTFLAGS="-Cprofile-generate=/tmp/pgo-data" cargo build --release

# Шаг 2. Запускаем типичную нагрузку
./target/release/diag_tool --run-full   # порождает данные профиля

# Шаг 3. Объединяем данные профиля
# Применяйте llvm-profdata той версии LLVM, что у rustc:
# $(rustc --print sysroot)/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-profdata
# Или установите компонент llvm-tools: rustup component add llvm-tools
llvm-profdata merge -o /tmp/pgo-data/merged.profdata /tmp/pgo-data/

# Шаг 4. Пересборка с учётом профиля
RUSTFLAGS="-Cprofile-use=/tmp/pgo-data/merged.profdata" cargo build --release
# Типичный выигрыш: 5–20 % для кода, ограниченного процессором:
# разбор, криптография, генерация кода. Для кода, ограниченного
# вводом-выводом или системными вызовами, выигрыш заметно меньше:
# процессор в основном ждёт, а не выполняет горячие циклы.
```

Вместо прямого применения компилятора можно взять [cargo-pgo](https://github.com/kobzol/cargo-pgo). У него понятный интерфейс командной строки, и он снимает ручную работу.

С `cargo-pgo` тот же порядок выглядит так:

```bash
# Шаг 1. Сборка с инструментированием
cargo pgo build

# Шаг 2. Запускаем типичную нагрузку
cargo pgo run -- --run-full

# Шаг 3. Пересборка с учётом профиля
cargo pgo optimize
```

Выборочный PGO (SPGO) — более сложный способ. Он снижает накладные расходы времени выполнения по сравнению с инструментированием. Лучшее описание сейчас — [руководство Clang по PGO](https://clang.llvm.org/docs/UsersManual.html#using-sampling-profilers).

> **Совет:** прежде чем тратить время на PGO, проверьте, что в [профиле выпуска](ch07-release-profiles-and-binary-size.md) включён LTO. Обычно он даёт больший выигрыш при меньших усилиях.

Что читать дальше:

* Официальное [руководство rustc](https://doc.rust-lang.org/rustc/profile-guided-optimization.html) по PGO.
* [Awesome PGO](https://github.com/zamazan4ik/awesome-pgo) — набор измерений PGO для реальных приложений и руководства для разных компиляторов, включая выборочный PGO.
* [LLVM BOLT](https://github.com/llvm/llvm-project/blob/main/bolt/README.md) — технология оптимизации после линковки (PLO). PLO применяют для дополнительных оптимизаций после PGO. `cargo-pgo` поддерживает `llvm-bolt`.

### `hyperfine`: быстрое измерение всей программы

[`hyperfine`](https://github.com/sharkdp/hyperfine) измеряет целые команды, а не отдельные функции. Он подходит для общей оценки двоичного файла:

```bash
# Установка
cargo install hyperfine
# Или через apt в Ubuntu 23.04 и новее

# Простое измерение
hyperfine './target/release/diag_tool --run-diagnostics'

# Сравниваем две реализации
hyperfine './target/release/diag_tool_v1 --run-diagnostics' \
          './target/release/diag_tool_v2 --run-diagnostics'

# Прогрев и минимальное число повторов
hyperfine --warmup 3 --min-runs 10 './target/release/diag_tool --run-all'

# Выгружаем результаты в JSON для сравнения в CI
hyperfine --export-json bench.json './target/release/diag_tool --run-all'
```

**Когда `hyperfine`, а когда Criterion:**

- `hyperfine` — время всей программы, сравнение до и после перестройки, нагрузка с вводом-выводом
- Criterion — микровычисления отдельных функций, статистический поиск регрессий

### Непрерывное измерение в CI

Находите регрессии до выпуска:

```yaml
# .github/workflows/bench.yml
name: Benchmarks

on:
  pull_request:
    paths: ['**/*.rs', 'Cargo.toml', 'Cargo.lock']

jobs:
  benchmark:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: dtolnay/rust-toolchain@stable

      - name: Run benchmarks
        # Нужна возможность cargo_bench_support в criterion для --output-format
        run: cargo bench -- --output-format bencher | tee bench_output.txt

      - name: Store benchmark result
        uses: benchmark-action/github-action-benchmark@v1
        with:
          tool: 'cargo'
          output-file-path: bench_output.txt
          github-token: ${{ secrets.GITHUB_TOKEN }}
          auto-push: true
          alert-threshold: '120%'    # Предупреждение при замедлении на 20 %
          comment-on-alert: true
          fail-on-alert: true        # Блокировать запрос на слияние при регрессии
```

**Что важно в CI:**

- Применяйте **отдельные машины** для измерений, а не общие: результаты стабильнее
- Фиксируйте тип машины, если CI облачный
- Храните историю: так находятся постепенные регрессии
- Задавайте порог по допустимому отклонению: 5 % для горячих путей, 20 % для редких

### Применение: быстродействие разбора

В проекте есть несколько участков разбора, чувствительных к быстродействию. Измерения будут полезны:

| Участок разбора | Крейт | Почему важно |
|------------------|-------|----------------|
| Вывод CSV и XML запроса ускорителей | `device_diag` | Вызывается на каждую видеокарту, до 8 раз за запуск |
| Разбор событий датчиков | `event_log` | Тысячи записей на загруженных серверах |
| JSON топологии PCIe | `topology_lib` | Сложные вложенные структуры, проверяются эталонными файлами |
| Сериализация итогового JSON | `diag_framework` | Итоговый отчёт, важен размер |
| Загрузка JSON конфигурации | `config_loader` | Задержка запуска |

**Первое рекомендуемое измерение** — разбор топологии: для него уже есть эталонные файлы:

```rust
// topology_lib/benches/parse_bench.rs: предлагаемый файл
use criterion::{criterion_group, criterion_main, Criterion, Throughput};
use std::fs;

fn bench_topology_parse(c: &mut Criterion) {
    let mut group = c.benchmark_group("topology_parse");

    for golden_file in ["S2001", "S1015", "S1035", "S1080"] {
        let path = format!("tests/test_data/{golden_file}.json");
        let data = fs::read_to_string(&path).expect("golden file not found");
        group.throughput(Throughput::Bytes(data.len() as u64));

        group.bench_function(golden_file, |b| {
            b.iter(|| {
                topology_lib::TopologyProfile::from_json_str(
                    criterion::black_box(&data)
                )
            });
        });
    }
    group.finish();
}

criterion_group!(benches, bench_topology_parse);
criterion_main!(benches);
```

### Попробуйте сами

1. **Напишите измерение Criterion.** Возьмите любую функцию разбора. Создайте каталог `benches/`, настройте измерение пропускной способности в байтах в секунду. Запустите `cargo bench` и изучите отчёт HTML.

2. **Постройте пламенный граф.** Соберите проект с `debug = true` в `[profile.release]`, затем выполните `cargo flamegraph -- <аргументы>`. Найдите три самых широких стека сверху: это горячие участки.

3. **Сравните через `hyperfine`.** Установите `hyperfine` и измерьте общее время работы файла с разными флагами. Сравните с временами отдельных функций из Criterion. Куда уходит время, которое Criterion не видит? Ответ: ввод-вывод, системные вызовы, запуск процесса.

### Выбор инструмента измерения

```mermaid
flowchart TD
    START["Нужно измерить быстродействие?"] --> WHAT{"Что измеряем?"}

    WHAT -->|"Одна функция"| CRITERION["Criterion.rs<br/>Статистика, поиск регрессий"]
    WHAT -->|"Быстрая проверка функции"| DIVAN["Divan<br/>Легче, атрибуты"]
    WHAT -->|"Вся программа"| HYPERFINE["hyperfine<br/>Общее время работы"]
    WHAT -->|"Найти горячие участки"| PERF["perf и flamegraph<br/>Профилировщик по выборке"]

    CRITERION --> CI_BENCH["Непрерывное измерение<br/>в GitHub Actions"]
    PERF --> OPTIMIZE["Оптимизация по профилю<br/>(PGO)"]

    style CRITERION fill:#91e5a3,color:#000
    style DIVAN fill:#91e5a3,color:#000
    style HYPERFINE fill:#e3f2fd,color:#000
    style PERF fill:#ffd43b,color:#000
    style CI_BENCH fill:#e3f2fd,color:#000
    style OPTIMIZE fill:#ffd43b,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: первое измерение в Criterion

Создайте крейт с функцией сортировки `Vec<u64>` из 10 000 случайных элементов. Напишите измерение Criterion, затем замените сортировку на `.sort_unstable()` и оцените разницу в отчёте HTML.

<details>
<summary>Решение</summary>

```toml
# Cargo.toml
[[bench]]
name = "sort_bench"
harness = false

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
rand = "0.8"
```

```rust
// benches/sort_bench.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};
use rand::Rng;

fn generate_data(n: usize) -> Vec<u64> {
    let mut rng = rand::thread_rng();
    (0..n).map(|_| rng.gen()).collect()
}

fn bench_sort(c: &mut Criterion) {
    let mut group = c.benchmark_group("sort-10k");

    group.bench_function("stable", |b| {
        b.iter_batched(
            || generate_data(10_000),
            |mut data| { data.sort(); black_box(&data); },
            criterion::BatchSize::SmallInput,
        )
    });

    group.bench_function("unstable", |b| {
        b.iter_batched(
            || generate_data(10_000),
            |mut data| { data.sort_unstable(); black_box(&data); },
            criterion::BatchSize::SmallInput,
        )
    });

    group.finish();
}

criterion_group!(benches, bench_sort);
criterion_main!(benches);
```

```bash
cargo bench
open target/criterion/sort-10k/report/index.html
```
</details>

#### 🟡 Упражнение 2: горячий участок на пламенном графе

Соберите проект с `debug = true` в `[profile.release]`, постройте пламенный граф и найдите три самых широких стека.

<details>
<summary>Решение</summary>

```toml
# Cargo.toml
[profile.release]
debug = true  # Сохраняем символы для пламенного графа
```

```bash
cargo install flamegraph
cargo flamegraph --release -- <ваши аргументы>
# Открывает flamegraph.svg в браузере.
# Самые широкие стеки сверху — горячие участки.
```
</details>

### Главное

- Не измеряйте через `Instant::now()`. Применяйте Criterion.rs: он даёт статистику и находит регрессии
- `black_box()` не даёт компилятору удалить измеряемый код
- `hyperfine` измеряет время всей программы, Criterion — отдельные функции. Применяйте оба
- Пламенные графы показывают, *куда* уходит время. Измерения показывают, *сколько* времени уходит
- Непрерывное измерение в CI находит регрессии до выпуска

---
