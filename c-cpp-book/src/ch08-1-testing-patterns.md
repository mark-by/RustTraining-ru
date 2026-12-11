## Приёмы тестирования для программистов на C++

> **Что вы изучите:** встроенную среду тестирования Rust: `#[test]`, `#[should_panic]`, тесты, возвращающие `Result`, сборщики тестовых данных, подмену через трейты, тестирование свойств через `proptest`, снимки через `insta` и организацию интеграционных тестов. Тестирование без настройки вместо Google Test и CMake.

Тестирование в C++ обычно опирается на внешние среды, такие как Google Test, Catch2 и Boost.Test,
со сложной интеграцией в сборку. Среда тестирования Rust **встроена в язык и набор
инструментов**: без зависимостей, без интеграции в CMake, без настройки средства запуска.

### Атрибуты тестов сверх `#[test]`

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn basic_pass() {
        assert_eq!(2 + 2, 4);
    }

    // Ожидаем панику: аналог EXPECT_DEATH в GTest
    #[test]
    #[should_panic]
    fn out_of_bounds_panics() {
        let v = vec![1, 2, 3];
        let _ = v[10]; // Паника, тест проходит
    }

    // Ожидаем панику с определённой частью текста
    #[test]
    #[should_panic(expected = "index out of bounds")]
    fn specific_panic_message() {
        let v = vec![1, 2, 3];
        let _ = v[10];
    }

    // Тест, возвращающий Result<(), E>: применяйте ?, а не unwrap()
    #[test]
    fn test_with_result() -> Result<(), String> {
        let value: u32 = "42".parse().map_err(|e| format!("{e}"))?;
        assert_eq!(value, 42);
        Ok(())
    }

    // Долгие тесты по умолчанию пропускаются;
    // запуск: cargo test -- --ignored
    #[test]
    #[ignore]
    fn slow_integration_test() {
        std::thread::sleep(std::time::Duration::from_secs(10));
    }
}
```

```bash
cargo test                          # Все тесты, кроме пропущенных
cargo test -- --ignored             # Только пропущенные тесты
cargo test -- --include-ignored     # ВСЕ тесты, включая пропущенные
cargo test test_name                # Тесты, чьё имя совпадает с образцом
cargo test -- --nocapture           # Показывать вывод println! во время тестов
cargo test -- --test-threads=1      # Тесты по очереди, для общего состояния
```

### Подготовка тестовых данных через сборщик

В C++ применяют приспособления Google Test, например `class MyTest : public ::testing::Test`.
В Rust применяют функции-сборщики или трейт `Default`:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Функция-сборщик: создаёт тестовые данные с разумными значениями по умолчанию
    fn make_gpu_event(severity: Severity, fault_code: u32) -> DiagEvent {
        DiagEvent {
            source: "accel_diag".to_string(),
            severity,
            message: format!("Test event FC:{fault_code}"),
            fault_code,
        }
    }

    // Многоразовый набор: заранее собранные события
    fn sample_events() -> Vec<DiagEvent> {
        vec![
            make_gpu_event(Severity::Critical, 67956),
            make_gpu_event(Severity::Warning, 32709),
            make_gpu_event(Severity::Info, 10001),
        ]
    }

    #[test]
    fn filter_critical_events() {
        let events = sample_events();
        let critical: Vec<_> = events.iter()
            .filter(|e| e.severity == Severity::Critical)
            .collect();
        assert_eq!(critical.len(), 1);
        assert_eq!(critical[0].fault_code, 67956);
    }
}
```

### Подмена зависимостей через трейты

В C++ для подмены нужны среды вроде Google Mock или ручные переопределения виртуальных
методов. В Rust объявите трейт зависимости и подмените реализацию в тестах:

```rust
// Рабочий трейт
trait SensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String>;
}

// Рабочая реализация
struct HwSensorReader;
impl SensorReader for HwSensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String> {
        // Настоящий вызов оборудования...
        Ok(72.5)
    }
}

// Подменная реализация для тестов: возвращает предсказуемые значения
#[cfg(test)]
struct MockSensorReader {
    temperatures: std::collections::HashMap<u32, f64>,
}

#[cfg(test)]
impl SensorReader for MockSensorReader {
    fn read_temperature(&self, sensor_id: u32) -> Result<f64, String> {
        self.temperatures.get(&sensor_id)
            .copied()
            .ok_or_else(|| format!("Unknown sensor {sensor_id}"))
    }
}

// Проверяемая функция обобщена по источнику данных
fn check_overtemp(reader: &impl SensorReader, ids: &[u32], threshold: f64) -> Vec<u32> {
    ids.iter()
        .filter(|&&id| reader.read_temperature(id).unwrap_or(0.0) > threshold)
        .copied()
        .collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn detect_overtemp_sensors() {
        let mut mock = MockSensorReader { temperatures: Default::default() };
        mock.temperatures.insert(0, 72.5);
        mock.temperatures.insert(1, 91.0);  // Выше порога
        mock.temperatures.insert(2, 65.0);

        let hot = check_overtemp(&mock, &[0, 1, 2], 80.0);
        assert_eq!(hot, vec![1]);
    }
}
```

### Временные файлы и каталоги в тестах

Тесты C++ часто применяют временные каталоги, зависящие от платформы. В Rust есть `tempfile`:

```rust
// Cargo.toml: [dev-dependencies]
// tempfile = "3"

#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::NamedTempFile;
    use std::io::Write;

    #[test]
    fn parse_config_from_file() -> Result<(), Box<dyn std::error::Error>> {
        // Временный файл удаляется сам при уничтожении
        let mut file = NamedTempFile::new()?;
        writeln!(file, r#"{{"sku": "ServerNode", "level": "Quick"}}"#)?;

        let config = load_config(file.path().to_str().unwrap())?;
        assert_eq!(config.sku, "ServerNode");
        Ok(())
        // здесь файл удаляется: код очистки не нужен
    }
}
```

### Тестирование свойств через `proptest`

Вместо отдельных тестовых случаев описывают **свойства**, которые должны выполняться для
всех входов. `proptest` создаёт случайные входы и находит минимальный падающий случай:

```rust
// Cargo.toml: [dev-dependencies]
// proptest = "1"

#[cfg(test)]
mod tests {
    use proptest::prelude::*;

    fn parse_and_format(n: u32) -> String {
        format!("{n}")
    }

    proptest! {
        #[test]
        fn roundtrip_u32(n: u32) {
            let formatted = parse_and_format(n);
            let parsed: u32 = formatted.parse().unwrap();
            prop_assert_eq!(n, parsed);
        }

        #[test]
        fn string_contains_no_null(s in "[a-zA-Z0-9 ]{0,100}") {
            prop_assert!(!s.contains('\0'));
        }
    }
}
```

### Снимки через `insta`

Для тестов со сложным выводом, например JSON или форматированными строками, `insta`
сама создаёт и хранит эталонные снимки:

```rust
// Cargo.toml: [dev-dependencies]
// insta = { version = "1", features = ["json"] }

#[cfg(test)]
mod tests {
    use insta::assert_json_snapshot;

    #[test]
    fn der_entry_format() {
        let entry = DerEntry {
            fault_code: 67956,
            component: "GPU".to_string(),
            message: "ECC error detected".to_string(),
        };
        // Первый запуск создаёт файл снимка в tests/snapshots/
        // Последующие запуски сравнивают с сохранённым снимком
        assert_json_snapshot!(entry);
    }
}
```

```bash
cargo insta test              # Прогон тестов и разбор новых и изменённых снимков
cargo insta review            # Интерактивный разбор изменений снимков
```

### Сравнение тестирования в C++ и Rust

| **C++, Google Test** | **Rust** | **Замечания** |
|----------------------|---------|----------|
| `TEST(Suite, Name) { }` | `#[test] fn name() { }` | Иерархия наборов и классов не нужна |
| `ASSERT_EQ(a, b)` | `assert_eq!(a, b)` | Встроенный макрос, среда не нужна |
| `ASSERT_NEAR(a, b, eps)` | `assert!((a - b).abs() < eps)` | Или крейт `approx` |
| `EXPECT_THROW(expr, type)` | `#[should_panic(expected = "...")]` | Или `catch_unwind` для тонкого контроля |
| `EXPECT_DEATH(expr, "msg")` | `#[should_panic(expected = "msg")]` | |
| `class Fixture : public ::testing::Test` | функции-сборщики и `Default` | Наследование не нужно |
| `MOCK_METHOD` из Google Mock | трейт и тестовая реализация | Явнее, без магии макросов |
| `INSTANTIATE_TEST_SUITE_P`, параметризованные тесты | `proptest!` или тесты, созданные макросом | |
| `SetUp()` и `TearDown()` | RAII через `Drop`: очистка автоматическая | Переменные уничтожаются в конце теста |
| Отдельный файл тестов и CMake | `cargo test` без настройки | |
| `ctest --output-on-failure` | `cargo test -- --nocapture` | |

----

### Интеграционные тесты: каталог `tests/`

Модульные тесты лежат в блоках `#[cfg(test)]` рядом с кодом. **Интеграционные тесты** лежат
в отдельном каталоге `tests/` в корне крейта и проверяют открытый API библиотеки так, как
это делал бы внешний потребитель:

```
my_crate/
├── src/
│   └── lib.rs          # Код библиотеки
├── tests/
│   ├── smoke.rs        # Каждый файл .rs это отдельный исполняемый файл тестов
│   ├── regression.rs
│   └── common/
│       └── mod.rs      # Общие вспомогательные функции, это не тест
└── Cargo.toml
```

```rust
// tests/smoke.rs: проверяет крейт так, как это делал бы внешний пользователь
use my_crate::DiagEngine;  // Доступен только открытый API

#[test]
fn engine_starts_successfully() {
    let engine = DiagEngine::new("test_config.json");
    assert!(engine.is_ok());
}

#[test]
fn engine_rejects_invalid_config() {
    let engine = DiagEngine::new("nonexistent.json");
    assert!(engine.is_err());
}
```

```rust
// tests/common/mod.rs: общие вспомогательные функции, это не отдельный файл тестов
pub fn setup_test_environment() -> tempfile::TempDir {
    let dir = tempfile::tempdir().unwrap();
    std::fs::write(dir.path().join("config.json"), r#"{"log_level": "debug"}"#).unwrap();
    dir
}
```

```rust
// tests/regression.rs: может применять общие вспомогательные функции
mod common;

#[test]
fn regression_issue_42() {
    let env = common::setup_test_environment();
    let engine = my_crate::DiagEngine::new(
        env.path().join("config.json").to_str().unwrap()
    );
    assert!(engine.is_ok());
}
```

**Запуск интеграционных тестов:**
```bash
cargo test                          # Идут и модульные, и интеграционные тесты
cargo test --test smoke             # Только tests/smoke.rs
cargo test --test regression        # Только tests/regression.rs
cargo test --lib                    # Только модульные тесты, без интеграционных
```

> **Главное отличие от модульных тестов**: интеграционным тестам недоступны закрытые функции
> и элементы `pub(crate)`. Это заставляет проверить, что открытого API достаточно, а это
> полезный сигнал для проектирования. В терминах C++ это проверка только через открытый
> заголовочный файл, без доступа через `friend`.

----
