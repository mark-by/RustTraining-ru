## Когда и зачем нужен unsafe

> **Что вы изучите:** что разрешает `unsafe` и зачем он существует, расширения Python на PyO3 (сильное преимущество для разработчиков на Python),
> среду тестирования Rust и pytest, подмену зависимостей через mockall и измерение быстродействия.
>
> **Сложность:** 🔴 продвинутый уровень

`unsafe` в Rust — аварийный выход: он говорит компилятору «я делаю то, что ты проверить
не можешь, но обещаю корректность». В Python аналога нет: Python не даёт прямого доступа
к памяти.

```mermaid
flowchart TB
    subgraph Safe ["Безопасный Rust, 99 % кода"]
        S1["Логика приложения"]
        S2["pub fn safe_api(&self) -> Result"]
    end
    subgraph Unsafe ["Блок unsafe: минимальный, проверенный"]
        U1["Разыменование сырого указателя"]
        U2["Вызов FFI в C или Python"]
    end
    subgraph External ["Внешний код: C, Python, ОС"]
        E1["libc, PyO3, системные вызовы"]
    end
    S1 --> S2
    S2 --> U1
    S2 --> U2
    U1 --> E1
    U2 --> E1
    style Safe fill:#d4edda,stroke:#28a745
    style Unsafe fill:#fff3cd,stroke:#ffc107
    style External fill:#f8d7da,stroke:#dc3545
```

> **Приём**: безопасный API оборачивает небольшой блок `unsafe`. Вызывающий код `unsafe` не видит. В `ctypes` из Python такой границы нет: каждый вызов FFI неявно небезопасен.
>
> 📌 **См. также**: [глава 13 — одновременность](ch13-concurrency.md) разбирает трейты `Send` и `Sync`: это небезопасные автоматические трейты, которые компилятор проверяет для потокобезопасности.

### Что разрешает unsafe
```rust
// unsafe разрешает ПЯТЬ действий, запрещённых в безопасном Rust:
// 1. Разыменовывать сырые указатели
// 2. Вызывать небезопасные функции и методы
// 3. Обращаться к изменяемым статическим переменным
// 4. Реализовывать небезопасные трейты
// 5. Обращаться к полям объединения

// Пример: вызов функции C
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    // БЕЗОПАСНОСТЬ: abs() — определённая функция стандартной библиотеки C.
    let result = unsafe { abs(-42) };  // Безопасный Rust не может проверить код C
    println!("{result}");               // 42
}
```

### Когда нужен unsafe
```rust
// 1. FFI: вызов библиотек C, самая частая причина.
// 2. Критичные по быстродействию внутренние циклы, редко.
// 3. Структуры данных, которые проверка заимствований не выражает, редко.

// Как разработчик на Python, вы встретите unsafe в основном в:
// - внутреннем коде PyO3, мосте между Python и Rust;
// - привязках к библиотекам C;
// - низкоуровневых системных вызовах.

// Правило: в прикладном коде, а не в библиотечном, unsafe почти никогда
// не нужен. Если кажется, что нужен, сначала спросите сообщество Rust:
// обычно есть безопасная альтернатива.
```

***

## PyO3: расширения Rust для Python

PyO3 — мост между Python и Rust. Он позволяет писать функции и классы на Rust,
вызываемые из Python. Это удобно для замены медленных участков Python.

### Создание расширения Python на Rust
```bash
# Настройка
pip install maturin    # Средство сборки расширений Rust для Python
maturin init           # Создаёт структуру проекта

# Структура проекта:
# my_extension/
# ├── Cargo.toml
# ├── pyproject.toml
# └── src/
#     └── lib.rs
```

```toml
# Cargo.toml
[package]
name = "my_extension"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]    # Разделяемая библиотека для Python

[dependencies]
pyo3 = { version = "0.22", features = ["extension-module"] }
```

```rust
// src/lib.rs: функции Rust, вызываемые из Python
use pyo3::prelude::*;

/// Быстрая функция Фибоначчи на Rust.
#[pyfunction]
fn fibonacci(n: u64) -> u64 {
    let (mut a, mut b) = (0u64, 1u64);
    for _ in 0..n {
        let temp = b;
        b = a.wrapping_add(b);
        a = temp;
    }
    a
}

/// Все простые числа до n: решето Эратосфена.
#[pyfunction]
fn primes_up_to(n: usize) -> Vec<usize> {
    let mut is_prime = vec![true; n + 1];
    is_prime[0] = false;
    if n > 0 { is_prime[1] = false; }
    for i in 2..=((n as f64).sqrt() as usize) {
        if is_prime[i] {
            for j in (i * i..=n).step_by(i) {
                is_prime[j] = false;
            }
        }
    }
    (2..=n).filter(|&i| is_prime[i]).collect()
}

/// Класс Rust, применимый из Python.
#[pyclass]
struct Counter {
    value: i64,
}

#[pymethods]
impl Counter {
    #[new]
    fn new(start: i64) -> Self {
        Counter { value: start }
    }

    fn increment(&mut self) {
        self.value += 1;
    }

    fn get_value(&self) -> i64 {
        self.value
    }

    fn __repr__(&self) -> String {
        format!("Counter(value={})", self.value)
    }
}

/// Определение модуля Python.
#[pymodule]
fn my_extension(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(fibonacci, m)?)?;
    m.add_function(wrap_pyfunction!(primes_up_to, m)?)?;
    m.add_class::<Counter>()?;
    Ok(())
}
```

### Применение из Python
```bash
# Сборка и установка:
maturin develop --release   # Собирает и устанавливает в текущую виртуальную среду
```

```python
# Python: расширение применяют как обычный модуль Python
import my_extension

# Вызов функции Rust
result = my_extension.fibonacci(50)
print(result)  # 12586269025: вычислено за микросекунды

# Класс Rust
counter = my_extension.Counter(0)
counter.increment()
counter.increment()
print(counter.get_value())  # 2
print(counter)              # Counter(value=2)

# Сравнение быстродействия:
import time

# Версия Python
def py_primes(n):
    sieve = [True] * (n + 1)
    for i in range(2, int(n**0.5) + 1):
        if sieve[i]:
            for j in range(i*i, n+1, i):
                sieve[j] = False
    return [i for i in range(2, n+1) if sieve[i]]

start = time.perf_counter()
py_result = py_primes(10_000_000)
py_time = time.perf_counter() - start

start = time.perf_counter()
rs_result = my_extension.primes_up_to(10_000_000)
rs_time = time.perf_counter() - start

print(f"Python: {py_time:.3f}s")    # около 3,5 с
print(f"Rust:   {rs_time:.3f}s")    # около 0,05 с: в 70 раз быстрее
print(f"Same results: {py_result == rs_result}")  # True
```

### Краткая справка по PyO3

| Понятие Python | Атрибут PyO3 | Примечание |
|---------------|----------------|-------|
| Функция | `#[pyfunction]` | Доступна из Python |
| Класс | `#[pyclass]` | Класс, видимый в Python |
| Метод | `#[pymethods]` | Методы pyclass |
| `__init__` | `#[new]` | Конструктор |
| `__repr__` | `fn __repr__()` | Строковое представление |
| `__str__` | `fn __str__()` | Строка для вывода |
| `__len__` | `fn __len__()` | Длина |
| `__getitem__` | `fn __getitem__()` | Доступ по индексу |
| Свойство | `#[getter]`, `#[setter]` | Доступ к атрибуту |
| Статический метод | `#[staticmethod]` | Без self |
| Метод класса | `#[classmethod]` | Принимает cls |

### Приёмы безопасности FFI

При передаче Rust в Python через PyO3 или чистый FFI эти правила предотвращают частые ошибки.

1. **Не допускайте паники через границу FFI.** Паника Rust, разматывающаяся в Python или C, даёт **неопределённое поведение**. PyO3 обрабатывает это сам для `#[pyfunction]`, а функции `extern "C"` требуют явной защиты:

    ````rust
    #[no_mangle]
    pub extern "C" fn raw_ffi_function() -> i32 {
        match std::panic::catch_unwind(|| {
            // настоящая логика
            42
        }) {
            Ok(result) => result,
            Err(_) => -1,  // Возвращаем код ошибки вместо паники в C или Python
        }
    }
    ````

2. **`#[repr(C)]` для общих структур.** Если Python или C читает поля структуры напрямую, нужен `#[repr(C)]`: он гарантирует раскладку, совместимую с C. При передаче непрозрачных указателей, как делает PyO3 для `#[pyclass]`, атрибут не нужен.

3. **`extern "C"`.** Нужен функциям чистого FFI, чтобы соглашение о вызовах совпадало с ожиданиями C и Python. В PyO3 это делает `#[pyfunction]`.

> **Преимущество PyO3**: PyO3 закрывает большую часть этих задач: перехват паник, преобразование типов, управление GIL. Предпочитайте PyO3 чистому FFI, если нет особой причины.

***


<!-- ch14a: тесты -->
## Модульные тесты и pytest

### Тестирование Python через pytest
```python
# test_calculator.py
import pytest
from calculator import add, divide

def test_add():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, 1) == 0

def test_divide():
    assert divide(10, 2) == 5.0

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)

# Параметризованные тесты
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (0, 0, 0),
    (-1, -1, -2),
    (100, 200, 300),
])
def test_add_parametrized(a, b, expected):
    assert add(a, b) == expected

# Заготовки данных
@pytest.fixture
def sample_data():
    return [1, 2, 3, 4, 5]

def test_sum(sample_data):
    assert sum(sample_data) == 15
```

```bash
# Запуск тестов
pytest                      # Все тесты
pytest test_calculator.py   # Один файл
pytest -k "test_add"        # Тесты по имени
pytest -v                   # Подробный вывод
pytest --tb=short           # Короткие трассировки
```

### Встроенное тестирование Rust
```rust
// src/calculator.rs: тесты живут в ТОМ ЖЕ файле
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err("Division by zero".to_string())
    } else {
        Ok(a / b)
    }
}

// Тесты в модуле #[cfg(test)]: компилируются только при cargo test
#[cfg(test)]
mod tests {
    use super::*;  // Импорт всего из родительского модуля

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    fn test_add_negative() {
        assert_eq!(add(-1, 1), 0);
    }

    #[test]
    fn test_divide() {
        assert_eq!(divide(10.0, 2.0), Ok(5.0));
    }

    #[test]
    fn test_divide_by_zero() {
        assert!(divide(1.0, 0.0).is_err());
    }

    // Проверка паники, как pytest.raises
    #[test]
    #[should_panic(expected = "out of bounds")]
    fn test_out_of_bounds() {
        let v = vec![1, 2, 3];
        let _ = v[99];  // Паника
    }
}
```

```bash
# Запуск тестов
cargo test                         # Все тесты
cargo test test_add                # Тесты по имени
cargo test -- --nocapture          # Показать вывод println!
cargo test -p my_crate             # Один крейт рабочего пространства
cargo test -- --test-threads=1     # Последовательно, для тестов с побочными эффектами
```

### Краткая справка по тестированию

| pytest | Rust | Примечание |
|--------|------|-------|
| `assert x == y` | `assert_eq!(x, y)` | Равенство |
| `assert x != y` | `assert_ne!(x, y)` | Неравенство |
| `assert condition` | `assert!(condition)` | Логическое условие |
| `assert condition, "msg"` | `assert!(condition, "msg")` | С сообщением |
| `pytest.raises(E)` | `#[should_panic]` | Ожидание паники |
| `@pytest.fixture` | Подготовка в тесте или помощник | Встроенных заготовок нет |
| `@pytest.mark.parametrize` | Крейт `rstest` | Параметризованные тесты |
| `conftest.py` | `tests/common/mod.rs` | Общие помощники тестов |
| `pytest.skip()` | `#[ignore]` | Пропуск теста |
| Заготовка `tmp_path` | Крейт `tempfile` | Временные каталоги |

***

## Параметризованные тесты через rstest
```rust
// Cargo.toml: rstest = "0.23"

use rstest::rstest;

// Аналог @pytest.mark.parametrize
#[rstest]
#[case(1, 2, 3)]
#[case(0, 0, 0)]
#[case(-1, -1, -2)]
#[case(100, 200, 300)]
fn test_add(#[case] a: i32, #[case] b: i32, #[case] expected: i32) {
    assert_eq!(add(a, b), expected);
}

// Аналог @pytest.fixture
use rstest::fixture;

#[fixture]
fn sample_data() -> Vec<i32> {
    vec![1, 2, 3, 4, 5]
}

#[rstest]
fn test_sum(sample_data: Vec<i32>) {
    assert_eq!(sample_data.iter().sum::<i32>(), 15);
}
```

***

## Подмена зависимостей через mockall
```python
# Python: подмена через unittest.mock
from unittest.mock import Mock, patch

def test_fetch_user():
    mock_db = Mock()
    mock_db.get_user.return_value = {"name": "Alice"}

    result = fetch_user_name(mock_db, 1)
    assert result == "Alice"
    mock_db.get_user.assert_called_once_with(1)
```

```rust
// Rust: подмена через крейт mockall
// Cargo.toml: mockall = "0.13"

use mockall::{automock, predicate::*};

#[automock]                          // Создаёт MockDatabase автоматически
trait Database {
    fn get_user(&self, id: i64) -> Option<User>;
}

fn fetch_user_name(db: &dyn Database, id: i64) -> Option<String> {
    db.get_user(id).map(|u| u.name)
}

#[test]
fn test_fetch_user() {
    let mut mock = MockDatabase::new();
    mock.expect_get_user()
        .with(eq(1))                   // assert_called_with(1)
        .times(1)                      // assert_called_once
        .returning(|_| Some(User { name: "Alice".into() }));

    let result = fetch_user_name(&mock, 1);
    assert_eq!(result, Some("Alice".to_string()));
}
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: безопасная обёртка над unsafe</strong> (нажмите, чтобы раскрыть)</summary>

**Задача:** напишите безопасную функцию `split_at_mid`. Она принимает `&mut [i32]` и возвращает два изменяемых среза `(&mut [i32], &mut [i32])`, разделённых посередине. Внутри примените `unsafe` с сырыми указателями, как это делает `split_at_mut`. Снаружи оставьте безопасный API.

<details>
<summary>🔑 Решение</summary>

```rust
fn split_at_mid(slice: &mut [i32]) -> (&mut [i32], &mut [i32]) {
    let mid = slice.len() / 2;
    let ptr = slice.as_mut_ptr();
    let len = slice.len();

    assert!(mid <= len); // Проверка перед unsafe

    // БЕЗОПАСНОСТЬ: mid <= len проверено выше, ptr получен из корректного
    // &mut среза. Оба подсреза в границах и не перекрываются.
    unsafe {
        (
            std::slice::from_raw_parts_mut(ptr, mid),
            std::slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}

fn main() {
    let mut data = vec![1, 2, 3, 4, 5, 6];
    let (left, right) = split_at_mid(&mut data);
    left[0] = 99;
    right[0] = 88;
    println!("left: {left:?}, right: {right:?}");
    // left: [99, 2, 3], right: [88, 5, 6]
}
```

**Главное**: блок `unsafe` небольшой и защищён проверкой `assert!`. Публичный API полностью безопасен: вызывающий код `unsafe` не видит. Это приём Rust: небезопасная внутренняя часть и безопасный интерфейс. `ctypes` в Python таких гарантий не даёт.

</details>
</details>

***
