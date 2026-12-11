## Основные инструменты Rust для разработчика на C#

> **Что вы изучите:** инструменты разработки Rust и их аналоги в C#: Clippy вместо анализаторов Roslyn,
> rustfmt вместо dotnet format, cargo doc вместо XML-документации, cargo watch вместо dotnet watch и расширения VS Code.
>
> **Сложность:** 🟢 Начальный уровень

### Сравнение инструментов

| Инструмент C# | Аналог в Rust | Установка | Назначение |
|---------|----------------|---------|---------|
| Анализаторы Roslyn | **Clippy** | `rustup component add clippy` | Статический анализ и советы по стилю |
| `dotnet format` | **rustfmt** | `rustup component add rustfmt` | Автоматическое форматирование |
| Комментарии документации XML | **`cargo doc`** | Есть изначально | Создание документации HTML |
| OmniSharp и Roslyn | **rust-analyzer** | Расширение VS Code | Поддержка в среде разработки |
| `dotnet watch` | **cargo-watch** | `cargo install cargo-watch` | Пересборка при сохранении |
| Нет аналога | **cargo-expand** | `cargo install cargo-expand` | Просмотр развёртывания макросов |
| `dotnet audit` | **cargo-audit** | `cargo install cargo-audit` | Поиск уязвимостей |

### Clippy: автоматический рецензент кода
```bash
# Запуск Clippy по проекту
cargo clippy

# Предупреждения как ошибки для непрерывной интеграции
cargo clippy -- -D warnings

# Автоматическое исправление замечаний
cargo clippy --fix
```

```rust
// Clippy ловит сотни антиприёмов:

// До Clippy:
if x == true { }           // предупреждение: сравнение с bool
let _ = vec.len() == 0;    // предупреждение: лучше .is_empty()
for i in 0..vec.len() { }  // предупреждение: лучше .iter().enumerate()

// После советов Clippy:
if x { }
let _ = vec.is_empty();
for (i, item) in vec.iter().enumerate() { }
```

### rustfmt: единое форматирование
```bash
# Форматирование всех файлов
cargo fmt

# Проверка форматирования без изменений, для непрерывной интеграции
cargo fmt -- --check
```

```toml
# rustfmt.toml: настройка форматирования, как .editorconfig
max_width = 100
tab_spaces = 4
use_field_init_shorthand = true
```

### cargo doc: создание документации
```bash
# Собрать и открыть документацию, включая зависимости
cargo doc --open

# Запустить тесты из документации
cargo test --doc
```

```rust
/// Вычисляет площадь круга.
///
/// # Аргументы
/// * `radius` — радиус круга, должен быть неотрицательным
///
/// # Примеры
/// ```
/// let area = my_crate::circle_area(5.0);
/// assert!((area - 78.54).abs() < 0.01);
/// ```
///
/// # Паники
/// Паникует, если `radius` отрицателен.
pub fn circle_area(radius: f64) -> f64 {
    assert!(radius >= 0.0, "radius must be non-negative");
    std::f64::consts::PI * radius * radius
}
// Код в блоках /// ``` компилируется и выполняется при `cargo test`!
```

### cargo watch: автоматическая пересборка
```bash
# Пересборка при изменении файлов, как dotnet watch
cargo watch -x check          # Только проверка типов, самый быстрый вариант
cargo watch -x test           # Запускать тесты при сохранении
cargo watch -x 'run -- args'  # Запускать программу при сохранении
cargo watch -x clippy         # Статический анализ при сохранении
```

### cargo expand: что порождают макросы
```bash
# Просмотр развёрнутого вывода выводимых макросов
cargo expand --lib            # Развернуть lib.rs
cargo expand module_name      # Развернуть конкретный модуль
```

### Рекомендуемые расширения VS Code

| Расширение | Назначение |
|-----------|---------|
| **rust-analyzer** | Дополнение кода, ошибки в строке, перестройка |
| **CodeLLDB** | Отладчик, как отладчик Visual Studio |
| **Even Better TOML** | Подсветка синтаксиса Cargo.toml |
| **crates** | Показ последних версий крейтов в Cargo.toml |
| **Error Lens** | Показ ошибок и предупреждений в строке |

***

Для более глубокого изучения продвинутых тем, упомянутых в руководстве, смотрите парные
учебные материалы:

- **[Rust Patterns](../../rust-patterns-book/src/SUMMARY.md)**: проекции `Pin`, свои аллокаторы, арена-приёмы, структуры данных без блокировок и продвинутые приёмы небезопасного кода
- **[Async Rust Training](../../async-book/src/SUMMARY.md)**: подробный разбор tokio, безопасности отмены асинхронных операций, потоковой обработки и рабочих асинхронных архитектур
- **[Rust Training for C++ Developers](../../c-cpp-book/src/SUMMARY.md)**: полезно, если в команде есть опыт на C++; охватывает соответствие семантики перемещения, отличия RAII и шаблоны в сравнении с обобщёнными типами
- **[Rust Training for C Developers](../../c-cpp-book/src/SUMMARY.md)**: важно для задач взаимодействия; охватывает приёмы FFI, отладку встроенного Rust и программирование с `no_std`
