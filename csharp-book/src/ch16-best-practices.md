## Лучшие практики для разработчиков на C#

> **Что вы изучите:** пять важнейших сдвигов в мышлении (от сборщика мусора к владению, от исключений к Result, от наследования к композиции),
> идиоматичную организацию проекта, стратегию обработки ошибок, приёмы тестирования и самые частые
> ошибки разработчиков на C# в Rust.
>
> **Сложность:** 🟡 Средний уровень

### 1. **Сдвиги в мышлении**
- **От сборщика мусора к владению**: думайте, кому принадлежат данные и когда они освобождаются
- **От исключений к Result**: делайте обработку ошибок явной и видимой
- **От наследования к композиции**: соединяйте поведение через трейты
- **От null к Option**: делайте отсутствие значения явным в системе типов

### 2. **Организация кода**
```rust
// Структура проекта похожа на решение C#
src/
├── main.rs          // аналог Program.cs
├── lib.rs           // точка входа библиотеки
├── models/          // как папка Models/ в C#
│   ├── mod.rs
│   ├── user.rs
│   └── product.rs
├── services/        // как папка Services/
│   ├── mod.rs
│   ├── user_service.rs
│   └── product_service.rs
├── controllers/     // как Controllers/, для веб-приложений
├── repositories/    // как Repositories/
└── utils/          // как Utilities/
```

### 3. **Стратегия обработки ошибок**
```rust
// Объявите общий тип Result для приложения
pub type AppResult<T> = Result<T, AppError>;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),
    
    #[error("HTTP error: {0}")]
    Http(#[from] reqwest::Error),
    
    #[error("Validation error: {message}")]
    Validation { message: String },
    
    #[error("Business logic error: {message}")]
    Business { message: String },
}

// Применяйте по всему приложению
pub async fn create_user(data: CreateUserRequest) -> AppResult<User> {
    validate_user_data(&data)?;  // Возвращает AppError::Validation
    let user = repository.create_user(data).await?;  // Возвращает AppError::Database
    Ok(user)
}
```

### 4. **Приёмы тестирования**
```rust
// Структура тестов похожа на модульные тесты C#
#[cfg(test)]
mod tests {
    use super::*;
    use rstest::*;  // Параметризованные тесты, как [Theory] в C#
    
    #[test]
    fn test_basic_functionality() {
        // Arrange
        let input = "test data";
        
        // Act
        let result = process_data(input);
        
        // Assert
        assert_eq!(result, "expected output");
    }
    
    #[rstest]
    #[case(1, 2, 3)]
    #[case(5, 5, 10)]
    #[case(0, 0, 0)]
    fn test_addition(#[case] a: i32, #[case] b: i32, #[case] expected: i32) {
        assert_eq!(add(a, b), expected);
    }
    
    #[tokio::test]  // Для асинхронных тестов
    async fn test_async_functionality() {
        let result = async_function().await;
        assert!(result.is_ok());
    }
}
```

### 5. **Частые ошибки, которых стоит избегать**
```rust
// [ERROR] Не пытайтесь реализовать наследование
// Вместо:
// struct Manager : Employee  // В Rust такого нет

// [OK] Применяйте композицию через трейты
trait Employee {
    fn get_salary(&self) -> u32;
}

trait Manager: Employee {
    fn get_team_size(&self) -> usize;
}

// [ERROR] Не применяйте unwrap() везде, это как игнорировать исключения
let value = might_fail().unwrap();  // Может дать панику!

// [OK] Обрабатывайте ошибки правильно
let value = match might_fail() {
    Ok(v) => v,
    Err(e) => {
        log::error!("Operation failed: {}", e);
        return Err(e.into());
    }
};

// [ERROR] Не клонируйте всё подряд, это как копировать объекты без нужды
let data = expensive_data.clone();  // Дорого!

// [OK] Применяйте заимствование, когда возможно
let data = &expensive_data;  // Просто ссылка

// [ERROR] Не применяйте RefCell везде, это как делать всё изменяемым
struct Data {
    value: RefCell<i32>,  // Внутренняя изменяемость: применяйте редко
}

// [OK] Предпочитайте владеемые или заимствованные данные
struct Data {
    value: i32,  // Просто и ясно
}
```

Этот материал даёт разработчику на C# целостное понимание переноса знаний на Rust.
Он показывает как сходства, так и принципиальные различия подходов. Главное: ограничения
Rust, например владение, существуют, чтобы не дать появиться целым классам ошибок. Цена —
некоторая начальная сложность.

---

### 6. **Как избегать лишних вызовов `clone()`** 🟡

Разработчик на C# клонирует данные по привычке, потому что платит за это сборщик мусора.
В Rust каждый `.clone()` это явное выделение памяти. Большинство из них можно убрать
заимствованием.

```rust
// [ERROR] Привычка из C#: клонировать строки при передаче
fn greet(name: String) {
    println!("Hello, {name}");
}

let user_name = String::from("Alice");
greet(user_name.clone());  // лишнее выделение
greet(user_name.clone());  // и ещё раз

// [OK] Заимствуйте: выделения нет
fn greet(name: &str) {
    println!("Hello, {name}");
}

let user_name = String::from("Alice");
greet(&user_name);  // заимствование
greet(&user_name);  // снова заимствование, без затрат
```

**Когда клонирование уместно:**
- Данные перемещаются в поток или в замыкание `'static`; `Arc::clone` дёшев, он увеличивает счётчик
- Кэширование: вам действительно нужна независимая копия
- Прототип: сначала пусть работает, клоны уберёте позже

**Список решений:**
1. Можно передать `&T` или `&str`? Тогда так и делайте
2. Вызывающему нужно владение? Передавайте перемещением, а не копией
3. Данные общие между потоками? Берите `Arc<T>`, его клонирование только увеличивает счётчик
4. Ничего из перечисленного? Тогда `clone()` оправдан

---

### 7. **Как избегать `unwrap()` в рабочем коде** 🟡

Разработчик на C#, игнорирующий исключения, в Rust пишет `.unwrap()` повсюду. И то, и другое
одинаково опасно.

```rust
// [ERROR] Ловушка «потом исправлю»
let config = std::fs::read_to_string("config.toml").unwrap();
let port: u16 = config_value.parse().unwrap();
let conn = db_pool.get().await.unwrap();

// [OK] Передавайте ошибку через ? в коде приложения
let config = std::fs::read_to_string("config.toml")?;
let port: u16 = config_value.parse()?;
let conn = db_pool.get().await?;

// [OK] Применяйте expect() только когда отказ действительно ошибка программы
let home = std::env::var("HOME")
    .expect("HOME environment variable must be set");  // документирует инвариант
```

**Практическое правило:**
| Метод | Когда применять |
|--------|------------|
| `?` | Код приложения и библиотеки: передать ошибку вызывающему |
| `expect("причина")` | Проверки при запуске, инварианты, которые обязаны выполняться |
| `unwrap()` | Только в тестах или после проверки `is_some()` и `is_ok()` |
| `unwrap_or(значение)` | Когда есть разумное значение по умолчанию |
| `unwrap_or_else(\|\| ...)` | Когда значение по умолчанию вычислять дорого |

---

### 8. **Борьба с проверкой заимствований и как её прекратить** 🟡

Каждый разработчик на C# проходит этап, когда проверка заимствований отклоняет код, который
кажется верным. Исправление обычно структурное, а не обходное.

```rust
// [ERROR] Попытка изменять во время перебора, шаблон foreach с изменением из C#
let mut items = vec![1, 2, 3, 4, 5];
for item in &items {
    if *item > 3 {
        items.push(*item * 2);  // ОШИБКА: нельзя заимствовать items как изменяемое
    }
}

// [OK] Сначала соберите, потом изменяйте
let extras: Vec<i32> = items.iter()
    .filter(|&&x| x > 3)
    .map(|&x| x * 2)
    .collect();
items.extend(extras);
```

```rust
// [ERROR] Возврат ссылки на локальное значение, в C# ссылки возвращать можно благодаря сборщику мусора
fn get_greeting() -> &str {
    let s = String::from("hello");
    &s  // ОШИБКА: s уничтожается в конце функции
}

// [OK] Возвращайте значение во владении
fn get_greeting() -> String {
    String::from("hello")  // им владеет вызывающий
}
```

**Частые приёмы, снимающие конфликты с проверкой заимствований:**

| Привычка C# | Решение в Rust |
|----------|--------------|
| Хранить ссылки в структурах | Берите владеемые данные или добавьте параметры времени жизни |
| Свободно изменять общее состояние | Берите `Arc<Mutex<T>>` или перестройте код без общего состояния |
| Возвращать ссылки на локальные значения | Возвращайте владеемые значения |
| Изменять коллекцию во время перебора | Соберите изменения, затем примените |
| Несколько изменяемых ссылок | Разделите структуру на независимые части |

---

### 9. **Как разбирать пирамиды проверок** 🟢

Разработчик на C# пишет цепочки вида `if (x != null) { if (x.Value > 0) { ... } }`. В Rust
`match`, `if let` и `?` разбирают их в плоский вид.

```rust
// [ERROR] Вложенные проверки в стиле C#
fn process(input: Option<String>) -> Option<usize> {
    match input {
        Some(s) => {
            if !s.is_empty() {
                match s.parse::<usize>() {
                    Ok(n) => {
                        if n > 0 {
                            Some(n * 2)
                        } else {
                            None
                        }
                    }
                    Err(_) => None,
                }
            } else {
                None
            }
        }
        None => None,
    }
}

// [OK] Плоская запись через комбинаторы
fn process(input: Option<String>) -> Option<usize> {
    input
        .filter(|s| !s.is_empty())
        .and_then(|s| s.parse::<usize>().ok())
        .filter(|&n| n > 0)
        .map(|n| n * 2)
}
```

**Комбинаторы, которые стоит знать каждому разработчику на C#:**

| Комбинатор | Что делает | Аналог в C# |
|-----------|-------------|---------------|
| `map` | Преобразует внутреннее значение | `Select` и условный оператор `?.` |
| `and_then` | Соединяет операции, возвращающие Option или Result | `SelectMany` и `?.Method()` |
| `filter` | Оставляет значение, только если условие выполняется | `Where` |
| `unwrap_or` | Даёт значение по умолчанию | `?? defaultValue` |
| `ok()` | Преобразует `Result` в `Option`, отбрасывая ошибку | Нет аналога |
| `transpose` | Меняет `Option<Result>` на `Result<Option>` | Нет аналога |
