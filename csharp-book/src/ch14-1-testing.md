## Тестирование в Rust и C#

> **Что вы изучите:** встроенный `#[test]` и xUnit, параметризованные тесты через `rstest`, как `[Theory]`,
> тестирование свойств через `proptest`, подмену зависимостей через `mockall` и приёмы асинхронных тестов.
>
> **Сложность:** 🟡 Средний уровень

### Модульные тесты
```csharp
// C#: xUnit
using Xunit;

public class CalculatorTests
{
    [Fact]
    public void Add_ReturnsSum()
    {
        var calc = new Calculator();
        Assert.Equal(5, calc.Add(2, 3));
    }

    [Theory]
    [InlineData(1, 2, 3)]
    [InlineData(0, 0, 0)]
    [InlineData(-1, 1, 0)]
    public void Add_Theory(int a, int b, int expected)
    {
        Assert.Equal(expected, new Calculator().Add(a, b));
    }
}
```

```rust
// Rust: встроенное тестирование, внешняя среда не нужна
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]  // Компилируется только при `cargo test`
mod tests {
    use super::*;  // Импорт из родительского модуля

    #[test]
    fn add_returns_sum() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    fn add_negative_numbers() {
        assert_eq!(add(-1, 1), 0);
    }

    #[test]
    #[should_panic(expected = "overflow")]
    fn add_overflow_panics() {
        let _ = add(i32::MAX, 1); // в отладочной сборке паника
    }
}
```

### Параметризованные тесты, как `[Theory]`
```rust
// Для параметризованных тестов берите крейт rstest
use rstest::rstest;

#[rstest]
#[case(1, 2, 3)]
#[case(0, 0, 0)]
#[case(-1, 1, 0)]
fn test_add(#[case] a: i32, #[case] b: i32, #[case] expected: i32) {
    assert_eq!(add(a, b), expected);
}

// Подготовка данных, как методы настройки теста
#[rstest]
fn test_with_fixture(#[values(1, 2, 3)] x: i32) {
    assert!(x > 0);
}
```

### Сравнение утверждений

| C#, xUnit | Rust | Замечания |
|-------------|------|-------|
| `Assert.Equal(expected, actual)` | `assert_eq!(expected, actual)` | При отказе печатает различия |
| `Assert.NotEqual(a, b)` | `assert_ne!(a, b)` | |
| `Assert.True(condition)` | `assert!(condition)` | |
| `Assert.Contains("sub", str)` | `assert!(str.contains("sub"))` | |
| `Assert.Throws<T>(() => ...)` | `#[should_panic]` | Или `std::panic::catch_unwind` |
| `Assert.Null(obj)` | `assert!(option.is_none())` | null нет, есть `Option` |

### Организация тестов

```text
my_crate/
├── src/
│   ├── lib.rs          # Модульные тесты в #[cfg(test)] mod tests { }
│   └── parser.rs       # У каждого модуля может быть свой модуль тестов
├── tests/              # Интеграционные тесты, каждый файл это отдельный крейт
│   ├── parser_test.rs  # Проверяет открытый API как внешний потребитель
│   └── api_test.rs
└── benches/            # Замеры производительности через крейт criterion
    └── my_benchmark.rs
```

```rust
// tests/parser_test.rs: интеграционный тест
// Доступен только ОТКРЫТЫЙ API, как при тестировании извне сборки
use my_crate::parser;

#[test]
fn test_parse_valid_input() {
    let result = parser::parse("valid input");
    assert!(result.is_ok());
}
```

### Асинхронные тесты
```csharp
// C#: асинхронный тест в xUnit
[Fact]
public async Task GetUser_ReturnsUser()
{
    var service = new UserService();
    var user = await service.GetUserAsync(1);
    Assert.Equal("Alice", user.Name);
}
```

```rust
// Rust: асинхронный тест через tokio
#[tokio::test]
async fn get_user_returns_user() {
    let service = UserService::new();
    let user = service.get_user(1).await.unwrap();
    assert_eq!(user.name, "Alice");
}
```

### Подмена зависимостей через mockall
```rust
use mockall::automock;

#[automock]                         // Создаёт структуру MockUserRepo
trait UserRepo {
    fn find_by_id(&self, id: u32) -> Option<User>;
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn service_returns_user_from_repo() {
        let mut mock = MockUserRepo::new();
        mock.expect_find_by_id()
            .with(mockall::predicate::eq(1))
            .returning(|_| Some(User { name: "Alice".into() }));

        let service = UserService::new(mock);
        let user = service.get_user(1).unwrap();
        assert_eq!(user.name, "Alice");
    }
}
```

```csharp
// C#: аналог на Moq
var mock = new Mock<IUserRepo>();
mock.Setup(r => r.FindById(1)).Returns(new User { Name = "Alice" });
var service = new UserService(mock.Object);
Assert.Equal("Alice", service.GetUser(1).Name);
```

<details>
<summary><strong>🏋️ Упражнение: напишите полный набор тестов</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: для этой функции напишите тесты, покрывающие обычный случай, пустой ввод,
числовые строки и символы Unicode.

```rust
pub fn title_case(input: &str) -> String {
    input.split_whitespace()
        .map(|word| {
            let mut chars = word.chars();
            match chars.next() {
                Some(c) => format!("{}{}", c.to_uppercase(), chars.as_str().to_lowercase()),
                None => String::new(),
            }
        })
        .collect::<Vec<_>>()
        .join(" ")
}
```

<details>
<summary>🔑 Решение</summary>

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn happy_path() {
        assert_eq!(title_case("hello world"), "Hello World");
    }

    #[test]
    fn empty_input() {
        assert_eq!(title_case(""), "");
    }

    #[test]
    fn single_word() {
        assert_eq!(title_case("rust"), "Rust");
    }

    #[test]
    fn already_title_case() {
        assert_eq!(title_case("Hello World"), "Hello World");
    }

    #[test]
    fn all_caps() {
        assert_eq!(title_case("HELLO WORLD"), "Hello World");
    }

    #[test]
    fn extra_whitespace() {
        // split_whitespace обрабатывает несколько пробелов
        assert_eq!(title_case("  hello   world  "), "Hello World");
    }

    #[test]
    fn unicode() {
        assert_eq!(title_case("café résumé"), "Café Résumé");
    }

    #[test]
    fn numeric_words() {
        assert_eq!(title_case("hello 42 world"), "Hello 42 World");
    }
}
```

**Главное**: встроенная среда тестирования Rust покрывает почти все задачи модульных тестов.
Для параметризованных тестов берите `rstest`, для подмены зависимостей `mockall`. Большая
среда вроде xUnit не нужна.

</details>
</details>


<!-- ch14a.1: тестирование свойств через proptest -->
## Тестирование свойств: доказательство корректности на масштабе

Разработчик на C#, знакомый с **FsCheck**, узнает тестирование свойств: вместо отдельных
тестовых случаев вы описываете *свойства*, которые обязаны выполняться для **всех возможных
входов**, а среда создаёт тысячи случайных входов, чтобы их нарушить.

### Зачем нужно тестирование свойств
```csharp
// C#: тесты пишут вручную и проверяют отдельные случаи
[Fact]
public void Reverse_Twice_Returns_Original()
{
    var list = new List<int> { 1, 2, 3 };
    list.Reverse();
    list.Reverse();
    Assert.Equal(new[] { 1, 2, 3 }, list);
}
// А пустые списки? Один элемент? 10 000 элементов? Отрицательные числа?
// Понадобятся десятки случаев, написанных вручную.
```

```rust
// Rust: proptest создаёт тысячи входов автоматически
use proptest::prelude::*;

fn reverse<T: Clone>(v: &[T]) -> Vec<T> {
    v.iter().rev().cloned().collect()
}

proptest! {
    #[test]
    fn reverse_twice_is_identity(ref v in prop::collection::vec(any::<i32>(), 0..1000)) {
        let reversed_twice = reverse(&reverse(v));
        prop_assert_eq!(v, &reversed_twice);
    }
    // proptest прогоняет это на сотнях случайных Vec<i32>:
    // [], [0], [i32::MIN, i32::MAX], [42; 999], случайные последовательности...
    // При отказе он СЖИМАЕТ вход до наименьшего падающего случая!
}
```

### Начало работы с proptest
```toml
# Cargo.toml
[dev-dependencies]
proptest = "1.4"
```

### Частые приёмы для разработчика на C#

```rust
use proptest::prelude::*;

// 1. Свойство кругового обхода: сериализация и разбор дают исходное значение
// Как проверка JsonSerializer.Serialize и Deserialize
proptest! {
    #[test]
    fn json_roundtrip(name in "[a-zA-Z]{1,50}", age in 0u32..150) {
        let user = User { name: name.clone(), age };
        let json = serde_json::to_string(&user).unwrap();
        let parsed: User = serde_json::from_str(&json).unwrap();
        prop_assert_eq!(user, parsed);
    }
}

// 2. Свойство инварианта: результат всегда удовлетворяет условию
proptest! {
    #[test]
    fn sort_output_is_sorted(ref v in prop::collection::vec(any::<i32>(), 0..500)) {
        let mut sorted = v.clone();
        sorted.sort();
        // Каждая соседняя пара должна идти по порядку
        for window in sorted.windows(2) {
            prop_assert!(window[0] <= window[1]);
        }
    }
}

// 3. Свойство эталона: сравниваем две реализации
proptest! {
    #[test]
    fn fast_path_matches_slow_path(input in "[0-9a-f]{1,100}") {
        let result_fast = parse_hex_fast(&input);
        let result_slow = parse_hex_slow(&input);
        prop_assert_eq!(result_fast, result_slow);
    }
}

// 4. Свои стратегии: создаём данные, осмысленные для предметной области
fn valid_email() -> impl Strategy<Value = String> {
    ("[a-z]{1,20}", "[a-z]{1,10}", prop::sample::select(vec!["com", "org", "io"]))
        .prop_map(|(user, domain, tld)| format!("{}@{}.{}", user, domain, tld))
}

proptest! {
    #[test]
    fn email_parsing_accepts_valid_emails(email in valid_email()) {
        let result = Email::new(&email);
        prop_assert!(result.is_ok(), "Failed to parse: {}", email);
    }
}
```

### Сравнение proptest и FsCheck

| Свойство | FsCheck в C# | proptest в Rust |
|---------|-----------|---------------|
| Создание случайных входов | `Arb.Generate<T>()` | `any::<T>()` |
| Свои генераторы | `Arb.Register<T>()` | `impl Strategy<Value = T>` |
| Сжатие при отказе | Автоматически | Автоматически |
| Образцы строк | Вручную | Стратегия `"[regex]"` |
| Создание коллекций | `Gen.ListOf` | `prop::collection::vec(strategy, range)` |
| Соединение генераторов | `Gen.Select` | `.prop_map()`, `.prop_flat_map()` |
| Число прогонов | `Config.MaxTest` | `#![proptest_config(ProptestConfig::with_cases(10000))]` внутри блока `proptest!` |

### Когда тестирование свойств, а когда модульные тесты

| **Модульные тесты**, когда | **proptest**, когда |
|------------------------|----------------------|
| Проверяются конкретные крайние случаи | Проверяются инварианты на всех входах |
| Проверяются тексты и коды ошибок | Проверяются свойства кругового обхода: разбор и вывод |
| Нужны интеграционные тесты и подмена зависимостей | Сравниваются две реализации |
| Поведение зависит от конкретных значений | Нужно утверждение «для всех X выполняется P» |

---

## Интеграционные тесты: каталог `tests/`

Модульные тесты лежат внутри `src/` в блоке `#[cfg(test)]`. Интеграционные тесты лежат
в отдельном каталоге `tests/` и проверяют **открытый API** крейта, примерно как интеграционные
тесты C# ссылаются на проект как на внешнюю сборку.

```
my_crate/
├── src/
│   ├── lib.rs          // открытый API
│   └── internal.rs     // закрытая реализация
├── tests/
│   ├── smoke.rs        // каждый файл это отдельный тестовый исполняемый файл
│   ├── api_tests.rs
│   └── common/
│       └── mod.rs      // общие вспомогательные функции для тестов
└── Cargo.toml
```

### Написание интеграционных тестов

Каждый файл в `tests/` компилируется как отдельный крейт, зависящий от вашей библиотеки:

```rust
// tests/smoke.rs: доступны только pub-элементы из my_crate
use my_crate::{process_order, Order, OrderResult};

#[test]
fn process_valid_order_returns_confirmation() {
    let order = Order::new("SKU-001", 3);
    let result = process_order(order);
    assert!(matches!(result, OrderResult::Confirmed { .. }));
}
```

### Общие вспомогательные функции для тестов

Общую настройку держите в `tests/common/mod.rs`, а не в `tests/common.rs`, который среда
сочла бы отдельным тестовым файлом:

```rust
// tests/common/mod.rs
use my_crate::Config;

pub fn test_config() -> Config {
    Config::builder()
        .database_url("sqlite::memory:")
        .build()
        .expect("test config must be valid")
}
```

```rust
// tests/api_tests.rs
mod common;

use my_crate::App;

#[test]
fn app_starts_with_test_config() {
    let config = common::test_config();
    let app = App::new(config);
    assert!(app.is_healthy());
}
```

### Запуск отдельных видов тестов

```bash
cargo test                  # все тесты: модульные и интеграционные
cargo test --lib            # только модульные, как dotnet test --filter Category=Unit
cargo test --test smoke     # только tests/smoke.rs
cargo test --test api_tests # только tests/api_tests.rs
```

**Главное отличие от C#:** файлы интеграционных тестов видят только `pub` API крейта.
Закрытые функции для них невидимы, поэтому проверка идёт через открытый интерфейс.
Обычно это и есть более удачный подход к тестам.

***
