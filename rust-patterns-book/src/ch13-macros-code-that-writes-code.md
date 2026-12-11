# 13. Макросы — код, который пишет код 🟡

> **Что вы изучите:**
> - Декларативные макросы (`macro_rules!`) с сопоставлением и повторами
> - Когда макрос — верный инструмент, а когда лучше обобщения и трейты
> - Процедурные макросы: derive, атрибутные и функциональные
> - Свой макрос derive на `syn` и `quote`

## Декларативные макросы (macro_rules!)

Макросы сопоставляют образцы синтаксиса и разворачиваются в код при компиляции:

```rust
// Простой макрос, создающий HashMap
macro_rules! hashmap {
    // Образец: пары ключ => значение через запятую
    ( $( $key:expr => $value:expr ),* $(,)? ) => {
        {
            let mut map = std::collections::HashMap::new();
            $( map.insert($key, $value); )*
            map
        }
    };
}

let scores = hashmap! {
    "Alice" => 95,
    "Bob" => 87,
    "Carol" => 92,
};
// Разворачивается в:
// let mut map = HashMap::new();
// map.insert("Alice", 95);
// map.insert("Bob", 87);
// map.insert("Carol", 92);
// map
```

**Виды фрагментов макроса**:

| Фрагмент | Что сопоставляет | Пример |
|----------|---------|---------|
| `$x:expr` | Любое выражение | `42`, `a + b`, `foo()` |
| `$x:ty` | Тип | `i32`, `Vec<String>` |
| `$x:ident` | Идентификатор | `my_var`, `Config` |
| `$x:pat` | Образец | `Some(x)`, `_` |
| `$x:stmt` | Оператор | `let x = 5;` |
| `$x:tt` | Одно дерево токенов | Что угодно, самый гибкий вариант |
| `$x:literal` | Литерал | `42`, `"hello"`, `true` |

**Повторы**: `$( ... ),*` означает «ноль или больше, через запятую».

```rust
// Автоматически порождаем тестовые функции
macro_rules! test_cases {
    ( $( $name:ident: $input:expr => $expected:expr ),* $(,)? ) => {
        $(
            #[test]
            fn $name() {
                assert_eq!(process($input), $expected);
            }
        )*
    };
}

test_cases! {
    test_empty: "" => "",
    test_hello: "hello" => "HELLO",
    test_trim: "  spaces  " => "SPACES",
}
// Порождает три отдельные функции #[test]
```

### Когда макросы нужны, а когда нет

**Макрос нужен, когда**:

- Нужно убрать шаблонный код, который не покрывают трейты и обобщения: переменное число аргументов, генерация тестов
- Нужен свой мини-язык: `html!`, `sql!`, `vec!`
- Нужна условная генерация кода: `cfg!`, `compile_error!`

**Макрос не нужен, когда**:

- Подходит функция или обобщение: макрос труднее отлаживать, автодополнение не помогает
- Нужна проверка типов внутри макроса: макросы работают с токенами, а не с типами
- Приём применяется один-два раза: абстракция не окупается

```rust
// ❌ Лишний макрос: функция справляется
macro_rules! double {
    ($x:expr) => { $x * 2 };
}

// ✅ Просто функция:
fn double(x: i32) -> i32 { x * 2 }

// ✅ Уместный макрос: переменное число аргументов, функцией не выразить
macro_rules! println {
    ($($arg:tt)*) => { /* строка формата и аргументы */ };
}
```

### Обзор процедурных макросов

Процедурные макросы — функции Rust, которые преобразуют поток токенов. Им нужен отдельный крейт с `proc-macro = true`:

```rust
// Три вида процедурных макросов:

// 1. Макросы derive: #[derive(MyTrait)]
// Порождают реализации трейтов по описанию структуры
#[derive(Debug, Clone, Serialize, Deserialize)]
struct Config {
    name: String,
    port: u16,
}

// 2. Атрибутные макросы: #[my_attribute]
// Преобразуют помеченный элемент
#[route(GET, "/api/users")]
async fn list_users() -> Json<Vec<User>> { /* ... */ }

// 3. Функциональные макросы: my_macro!(...)
// Свой синтаксис
let query = sql!(SELECT * FROM users WHERE id = ?);
```

### Макросы derive на практике

Самый частый вид процедурных макросов. Вот как `#[derive(Debug)]` работает по смыслу:

```rust
// Вход: ваша структура
#[derive(Debug)]
struct Point {
    x: f64,
    y: f64,
}

// Макрос derive порождает:
impl std::fmt::Debug for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("Point")
            .field("x", &self.x)
            .field("y", &self.y)
            .finish()
    }
}
```

**Часто применяемые макросы derive**:

| Derive | Крейт | Что порождает |
|--------|-------|-------------------|
| `Debug` | std | Реализацию `fmt::Debug` для отладочной печати |
| `Clone`, `Copy` | std | Дублирование значения |
| `PartialEq`, `Eq` | std | Сравнение на равенство |
| `Hash` | std | Хеширование для ключей HashMap |
| `Serialize`, `Deserialize` | serde | Кодирование JSON, YAML и других форматов |
| `Error` | thiserror | `std::error::Error` и `Display` |
| `Parser` | `clap` | Разбор аргументов командной строки |
| `Builder` | derive_builder | Приём построителя |

> **Практический совет**: применяйте макросы derive свободно: они убирают подверженный
> ошибкам шаблонный код. Свои процедурные макросы — тема продвинутая. Сначала применяйте
> готовые (`serde`, `thiserror`, `clap`), а свои пишите только при необходимости.

### Гигиена макросов и `$crate`

**Гигиена** означает, что идентификаторы из макроса не конфликтуют с идентификаторами
в области вызова. `macro_rules!` в Rust гигиеничен *частично*:

```rust
macro_rules! make_var {
    () => {
        let x = 42; // Этот x находится в области МАКРОСА
    };
}

fn main() {
    let x = 10;
    make_var!();   // Создаёт другой x: работает гигиена
    println!("{x}"); // Печатает 10, а не 42: x из макроса не выходит наружу
}
```

**`$crate`**: в макросе библиотеки применяйте `$crate` для ссылки на свой крейт.
Имя разрешается верно независимо от того, как пользователь импортировал крейт:

```rust
// В крейте my_diagnostics:

pub fn log_result(msg: &str) {
    println!("[diag] {msg}");
}

#[macro_export]
macro_rules! diag_log {
    ($($arg:tt)*) => {
        // ✅ $crate всегда разрешается в my_diagnostics, даже если пользователь
        // переименовал крейт в своём Cargo.toml
        $crate::log_result(&format!($($arg)*))
    };
}

// ❌ Без $crate:
// my_diagnostics::log_result(...)  ← ломается, если пользователь написал:
//   [dependencies]
//   diag = { package = "my_diagnostics", version = "1" }
```

> **Правило**: в макросах с `#[macro_export]` всегда пишите `$crate::`. Не применяйте
> имя своего крейта напрямую.

### Рекурсивные макросы и разбор `tt`

Рекурсивные макросы обрабатывают вход по одному токену: приём **разбора `tt`**,
то есть деревьев токенов:

```rust
// Считаем число выражений, переданных макросу
macro_rules! count {
    // Базовый случай: токенов не осталось
    () => { 0usize };
    // Рекурсивный случай: берём одно выражение и считаем остальные
    ($head:expr $(, $tail:expr)* $(,)?) => {
        1usize + count!($($tail),*)
    };
}

fn main() {
    let n = count!("a", "b", "c", "d");
    assert_eq!(n, 4);

    // Работает и при компиляции:
    const N: usize = count!(1, 2, 3);
    assert_eq!(N, 3);
}
```

```rust
// Собираем неоднородный кортеж из списка выражений:
macro_rules! tuple_from {
    // База: один элемент
    ($single:expr $(,)?) => { ($single,) };
    // Рекурсия: первый элемент и остальные
    ($head:expr, $($tail:expr),+ $(,)?) => {
        ($head, tuple_from!($($tail),+))
    };
}

let t = tuple_from!(1, "hello", 3.14, true);
// Разворачивается в: (1, ("hello", (3.14, (true,))))
```

**Тонкости спецификаторов фрагментов**:

| Фрагмент | Ловушка |
|----------|--------|
| `$x:expr` | Разбирает жадно: `1 + 2` — ОДНО выражение, а не три токена |
| `$x:ty` | Разбирает жадно: `Vec<String>` — один тип; после него нельзя `+` или `<` |
| `$x:tt` | Сопоставляет РОВНО одно дерево токенов: самый гибкий и наименее проверяемый |
| `$x:ident` | Только простые идентификаторы: не пути вроде `std::io` |
| `$x:pat` | В Rust 2021 сопоставляет образцы `A \| B`; для одного образца пишите `$x:pat_param` |

> **Когда нужен `tt`**: когда токены нужно передать другому макросу, не ограничивая их
> разбором. `$($args:tt)*` — образец «принять всё», его применяют `println!`, `format!`, `vec!`.

### Свой макрос derive на syn и quote

Макросы derive живут в отдельном крейте с `proc-macro = true` и преобразуют поток
токенов через `syn` (разбор Rust) и `quote` (генерация Rust):

```toml
# my_derive/Cargo.toml
[lib]
proc-macro = true

[dependencies]
syn = { version = "2", features = ["full"] }
quote = "1"
proc-macro2 = "1"
```

```rust
// my_derive/src/lib.rs
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput};

/// Макрос derive, который порождает метод describe()
/// с именем структуры и именами полей.
#[proc_macro_derive(Describe)]
pub fn derive_describe(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    let name_str = name.to_string();

    // Извлекаем имена полей: только для структур с именованными полями
    let fields = match &input.data {
        syn::Data::Struct(data) => {
            data.fields.iter()
                .filter_map(|f| f.ident.as_ref())
                .map(|id| id.to_string())
                .collect::<Vec<_>>()
        }
        _ => vec![],
    };

    let field_list = fields.join(", ");

    let expanded = quote! {
        impl #name {
            pub fn describe() -> String {
                format!("{} {{ {} }}", #name_str, #field_list)
            }
        }
    };

    TokenStream::from(expanded)
}
```

```rust
// В крейте приложения:
use my_derive::Describe;

#[derive(Describe)]
struct SensorReading {
    sensor_id: u16,
    value: f64,
    timestamp: u64,
}

fn main() {
    println!("{}", SensorReading::describe());
    // "SensorReading { sensor_id, value, timestamp }"
}
```

**Порядок работы**: `TokenStream` с сырыми токенами → `syn::parse` даёт дерево
синтаксиса → осмотр и преобразование → `quote!` порождает токены → `TokenStream`
возвращается компилятору.

| Крейт | Роль | Ключевые типы |
|-------|------|-----------|
| `proc-macro` | Интерфейс компилятора | `TokenStream` |
| `syn` | Разбор исходного кода в дерево синтаксиса | `DeriveInput`, `ItemFn`, `Type` |
| `quote` | Генерация токенов Rust по шаблону | `quote!{}`, подстановка `#variable` |
| `proc-macro2` | Связка syn и quote с proc-macro | `TokenStream`, `Span` |

> **Практический совет**: прежде чем писать свой макрос, изучите исходники простого derive
> вроде `thiserror` или `derive_more`. Команда `cargo expand` показывает, во что
> разворачивается любой макрос: это очень помогает при отладке.

> **Главное — макросы**
> - `macro_rules!` для простой генерации кода; процедурные макросы (`syn` и `quote`) для сложных derive
> - Предпочитайте обобщения и трейты, когда они подходят: макросы труднее отлаживать и поддерживать
> - `$crate` обеспечивает гигиену; разбор `tt` позволяет рекурсивное сопоставление

> **См. также:** [глава 2 — трейты](ch02-traits-in-depth.md) объясняет, когда трейты и обобщения лучше макросов. [Глава 14 — тестирование](ch14-testing-and-benchmarking-patterns.md) разбирает тестирование кода, порождённого макросами.

```mermaid
flowchart LR
    A["Исходный код"] --> B["macro_rules!<br>сопоставление образцов"]
    A --> C["#[derive(MyMacro)]<br>процедурный макрос"]

    B --> D["Разворачивание токенов"]
    C --> E["syn: разбор дерева"]
    E --> F["Преобразование"]
    F --> G["quote!: генерация токенов"]
    G --> D

    D --> H["Скомпилированный код"]

    style A fill:#e8f4f8,stroke:#2980b9,color:#000
    style B fill:#d4efdf,stroke:#27ae60,color:#000
    style C fill:#fdebd0,stroke:#e67e22,color:#000
    style D fill:#fef9e7,stroke:#f1c40f,color:#000
    style E fill:#fdebd0,stroke:#e67e22,color:#000
    style F fill:#fdebd0,stroke:#e67e22,color:#000
    style G fill:#fdebd0,stroke:#e67e22,color:#000
    style H fill:#d4efdf,stroke:#27ae60,color:#000
```

---

### Упражнение: декларативный макрос `map!` ★ (около 15 минут)

Напишите макрос `map!`, который создаёт `HashMap` из пар ключ-значение:

```rust,ignore
let m = map! {
    "host" => "localhost",
    "port" => "8080",
};
assert_eq!(m.get("host"), Some(&"localhost"));
```

Требования: поддерживать запятую в конце и пустой вызов `map!{}`.

<details>
<summary>🔑 Решение</summary>

```rust
macro_rules! map {
    () => { std::collections::HashMap::new() };
    ( $( $key:expr => $val:expr ),+ $(,)? ) => {{
        let mut m = std::collections::HashMap::new();
        $( m.insert($key, $val); )+
        m
    }};
}

fn main() {
    let config = map! {
        "host" => "localhost",
        "port" => "8080",
        "timeout" => "30",
    };
    assert_eq!(config.len(), 3);
    assert_eq!(config["host"], "localhost");

    let empty: std::collections::HashMap<String, String> = map!();
    assert!(empty.is_empty());

    let scores = map! { 1 => 100, 2 => 200 };
    assert_eq!(scores[&1], 100);
}
```

</details>

***
