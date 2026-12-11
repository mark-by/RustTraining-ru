# Сводка лучших практик Rust

> **Что вы изучите:** практические правила идиоматичного Rust: организация кода, соглашения об именах, приёмы обработки ошибок и документация. Глава-справочник, к которой вы будете возвращаться часто.

## Организация кода
- **Предпочитайте небольшие функции**: их легче тестировать и понимать
- **Давайте понятные имена**: `calculate_total_price()` вместо `calc()`
- **Группируйте связанную функциональность**: применяйте модули и отдельные файлы
- **Пишите документацию**: для открытых API применяйте `///`

## Обработка ошибок
- **Избегайте `unwrap()`, если отказ невозможен**: применяйте его только при полной уверенности, что паники не будет
```rust
// Плохо: возможна паника
let value = some_option.unwrap();

// Хорошо: обрабатываем случай None
let value = some_option.unwrap_or(default_value);
let value = some_option.unwrap_or_else(|| expensive_computation());
let value = some_option.unwrap_or_default(); // Через трейт Default

// Для Result<T, E>
let value = some_result.unwrap_or(fallback_value);
let value = some_result.unwrap_or_else(|err| {
    eprintln!("Error occurred: {err}");
    default_value
});
```
- **Применяйте `expect()` с понятным текстом**: если unwrap оправдан, объясните почему
```rust
let config = std::env::var("CONFIG_PATH")
    .expect("CONFIG_PATH environment variable must be set");
```
- **Возвращайте `Result<T, E>` из операций, которые могут отказать**: пусть решение принимает вызывающий
- **Берите `thiserror` для своих типов ошибок**: удобнее ручных реализаций
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum MyError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Parse error: {message}")]
    Parse { message: String },
    
    #[error("Value {value} is out of range")]
    OutOfRange { value: i32 },
}
```
- **Передавайте ошибки через оператор `?`**: поднимайте их по стеку вызовов
- **Предпочитайте `thiserror`, а не `anyhow`**: соглашение нашей команды в том, чтобы
  объявлять явные перечисления ошибок через `#[derive(thiserror::Error)]`. Тогда вызывающий
  может сопоставлять конкретные варианты. `anyhow::Error` удобен для быстрых прототипов,
  но стирает тип ошибки, и вызывающему труднее обработать конкретный отказ. Берите
  `thiserror` в библиотеках и рабочем коде. `anyhow` оставьте для одноразовых скриптов
  и верхнеуровневых исполняемых файлов, где ошибку достаточно напечатать.
- **Когда `unwrap()` допустим**:
  - **Модульные тесты**: `assert_eq!(result.unwrap(), expected)`
  - **Прототипы**: быстрый код, который вы замените
  - **Операции без отказа**: когда вы можете доказать, что отказ невозможен
```rust
let numbers = vec![1, 2, 3];
let first = numbers.get(0).unwrap(); // Безопасно: вектор только что создан с элементами

// Лучше: применить expect() с объяснением
let first = numbers.get(0).expect("numbers vec is non-empty by construction");
```
- **Отказывайте рано**: проверяйте предусловия в начале и сразу возвращайте ошибку

## Управление памятью
- **Предпочитайте заимствование клонированию**: где можно, берите `&T`, а не клон
- **Применяйте `Rc<T>` редко**: только когда нужно общее владение
- **Ограничивайте времена жизни**: областями `{}` управляйте моментом уничтожения значений
- **Не выносите `RefCell<T>` в открытый API**: внутренняя изменяемость остаётся внутри

## Производительность
- **Измеряйте до оптимизации**: применяйте `cargo bench` и средства профилирования
- **Предпочитайте итераторы циклам**: читается лучше и часто работает быстрее
- **Берите `&str`, а не `String`**: когда владение не нужно
- **Рассмотрите `Box<T>` для крупных объектов на стеке**: при необходимости переносите их в кучу

## Обязательные трейты

### Основные трейты, которые стоит рассмотреть для каждого типа

Создавая свой тип, подумайте о реализации этих основных трейтов: так тип ведёт себя
естественно для Rust.

#### **Debug и Display**
```rust
use std::fmt;

#[derive(Debug)]  // Автоматическая реализация для отладки
struct Person {
    name: String,
    age: u32,
}

// Ручная реализация Display для вывода пользователю
impl fmt::Display for Person {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} (age {})", self.name, self.age)
    }
}

// Применение:
let person = Person { name: "Alice".to_string(), age: 30 };
println!("{:?}", person);  // Debug: Person { name: "Alice", age: 30 }
println!("{}", person);    // Display: Alice (age 30)
```

#### **Clone и Copy**
```rust
// Copy: неявное дублирование для малых простых типов
#[derive(Debug, Clone, Copy)]
struct Point {
    x: i32,
    y: i32,
}

// Clone: явное дублирование для сложных типов
#[derive(Debug, Clone)]
struct Person {
    name: String,  // String не реализует Copy
    age: u32,
}

let p1 = Point { x: 1, y: 2 };
let p2 = p1;  // Копирование, неявное

let person1 = Person { name: "Bob".to_string(), age: 25 };
let person2 = person1.clone();  // Клонирование, явное
```

#### **PartialEq и Eq**
```rust
#[derive(Debug, PartialEq, Eq)]
struct UserId(u64);

#[derive(Debug, PartialEq)]
struct Temperature {
    celsius: f64,  // f64 не реализует Eq из-за NaN
}

let id1 = UserId(123);
let id2 = UserId(123);
assert_eq!(id1, id2);  // Работает благодаря PartialEq

let temp1 = Temperature { celsius: 20.0 };
let temp2 = Temperature { celsius: 20.0 };
assert_eq!(temp1, temp2);  // Работает с PartialEq
```

#### **PartialOrd и Ord**
```rust
#[derive(Debug, PartialEq, Eq, PartialOrd, Ord)]
struct Priority(u8);

let high = Priority(1);
let low = Priority(10);
assert!(high < low);  // Меньшее число означает больший приоритет

// В коллекциях
let mut priorities = vec![Priority(5), Priority(1), Priority(8)];
priorities.sort();  // Работает, потому что Priority реализует Ord
```

#### **Default**
```rust
#[derive(Debug, Default)]
struct Config {
    debug: bool,           // false, значение по умолчанию
    max_connections: u32,  // 0, значение по умолчанию
    timeout: Option<u64>,  // None, значение по умолчанию
}

// Своя реализация Default
impl Default for Config {
    fn default() -> Self {
        Config {
            debug: false,
            max_connections: 100,  // Своё значение
            timeout: Some(30),     // Своё значение
        }
    }
}

let config = Config::default();
let config = Config { debug: true, ..Default::default() };  // Частичная замена
```

#### **From и Into**
```rust
struct UserId(u64);
struct UserName(String);

// Реализуйте From, и Into появится сам
impl From<u64> for UserId {
    fn from(id: u64) -> Self {
        UserId(id)
    }
}

impl From<String> for UserName {
    fn from(name: String) -> Self {
        UserName(name)
    }
}

impl From<&str> for UserName {
    fn from(name: &str) -> Self {
        UserName(name.to_string())
    }
}

// Применение:
let user_id: UserId = 123u64.into();         // Через Into
let user_id = UserId::from(123u64);          // Через From
let username = UserName::from("alice");      // &str становится UserName
let username: UserName = "bob".into();       // Через Into
```

#### **TryFrom и TryInto**
```rust
use std::convert::TryFrom;

struct PositiveNumber(u32);

#[derive(Debug)]
struct NegativeNumberError;

impl TryFrom<i32> for PositiveNumber {
    type Error = NegativeNumberError;
    
    fn try_from(value: i32) -> Result<Self, Self::Error> {
        if value >= 0 {
            Ok(PositiveNumber(value as u32))
        } else {
            Err(NegativeNumberError)
        }
    }
}

// Применение:
let positive = PositiveNumber::try_from(42)?;     // Ok(PositiveNumber(42))
let error = PositiveNumber::try_from(-5);         // Err(NegativeNumberError)
```

#### **Serde для сериализации**
```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: u64,
    name: String,
    email: String,
}

// Автоматическая сериализация в JSON и разбор оттуда
let user = User {
    id: 1,
    name: "Alice".to_string(),
    email: "alice@example.com".to_string(),
};

let json = serde_json::to_string(&user)?;
let deserialized: User = serde_json::from_str(&json)?;
```

### Список проверки по реализации трейтов

Для каждого нового типа пройдите такой список:

```rust
#[derive(
    Debug,          // [OK] Всегда реализуйте для отладки
    Clone,          // [OK] Если тип должен дублироваться
    PartialEq,      // [OK] Если тип должен сравниваться
    Eq,             // [OK] Если сравнение рефлексивно и транзитивно
    PartialOrd,     // [OK] Если у типа есть порядок
    Ord,            // [OK] Если порядок полный
    Hash,           // [OK] Если тип будет ключом HashMap
    Default,        // [OK] Если есть осмысленное значение по умолчанию
)]
struct MyType {
    // поля...
}

// Ручные реализации, которые стоит рассмотреть:
impl Display for MyType { /* представление для пользователя */ }
impl From<OtherType> for MyType { /* удобное преобразование */ }
impl TryFrom<FallibleType> for MyType { /* преобразование с отказом */ }
```

### Когда трейты реализовывать не нужно

- **Не реализуйте Copy для типов с данными в куче**: `String`, `Vec`, `HashMap` и подобные
- **Не реализуйте Eq, если значения могут быть NaN**: типы с `f32` и `f64`
- **Не реализуйте Default, если осмысленного значения по умолчанию нет**: дескрипторы файлов, сетевые соединения
- **Не реализуйте Clone, если клонирование дорого**: крупные структуры данных, вместо этого рассмотрите `Rc<T>`

### Итог: что дают трейты

| Трейт | Что даёт | Когда реализовывать |
|-------|---------|-------------|
| `Debug` | `println!("{:?}", value)` | Всегда, кроме редких случаев |
| `Display` | `println!("{}", value)` | Типы для пользователя |
| `Clone` | `value.clone()` | Когда явное дублирование осмысленно |
| `Copy` | Неявное дублирование | Малые простые типы |
| `PartialEq` | Операторы `==` и `!=` | Большинство типов |
| `Eq` | Рефлексивное равенство | Когда равенство математически корректно |
| `PartialOrd` | `<`, `>`, `<=`, `>=` | Типы с естественным порядком |
| `Ord` | `sort()`, `BinaryHeap` | Когда порядок полный |
| `Hash` | Ключи `HashMap` | Типы, применяемые как ключи |
| `Default` | `Default::default()` | Типы с очевидным значением по умолчанию |
| `From` и `Into` | Удобные преобразования | Частые преобразования типов |
| `TryFrom` и `TryInto` | Преобразования с отказом | Преобразования, которые могут отказать |

----

----
