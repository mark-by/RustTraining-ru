# 7. Замыкания и функции высшего порядка 🟢

> **Что вы изучите:**
> - Три трейта замыканий (`Fn`, `FnMut`, `FnOnce`) и как работает захват
> - Передачу замыканий параметрами и возврат из функций
> - Цепочки комбинаторов и адаптеры итераторов для функционального стиля
> - Проектирование своих API высшего порядка с верными границами трейтов

## Fn, FnMut, FnOnce — трейты замыканий

Каждое замыкание Rust реализует один или несколько из трёх трейтов в зависимости от того, как оно захватывает переменные:

```rust
// FnOnce: расходует захваченные значения, вызывается только один раз
let name = String::from("Alice");
let greet = move || {
    println!("Hello, {name}!"); // Забирает name во владение
    drop(name); // name расходуется
};
greet(); // ✅ Первый вызов
// greet(); // ❌ Повторно вызвать нельзя: name уже израсходован

// FnMut: изменяемо заимствует захваченные значения, вызывается многократно
let mut count = 0;
let mut increment = || {
    count += 1; // Изменяемо заимствует count
};
increment(); // count == 1
increment(); // count == 2

// Fn: неизменяемо заимствует захваченные значения, вызывается многократно
let prefix = "Result";
let display = |x: i32| {
    println!("{prefix}: {x}"); // Неизменяемо заимствует prefix
};
display(1);
display(2);
```

**Иерархия**: `Fn` : `FnMut` : `FnOnce`. Каждый трейт — подтрейт следующего:

```text
FnOnce  ← вызывается хотя бы один раз: это умеет всё
 ↑
FnMut   ← вызывается многократно, состояние может меняться
 ↑
Fn      ← вызывается многократно и одновременно, без изменения состояния
```

Если замыкание реализует `Fn`, оно реализует и `FnMut`, и `FnOnce`.

### Замыкания в параметрах и возвращаемых значениях

```rust
// --- Параметры ---

// Статическая диспетчеризация: мономорфизация, самый быстрый вариант
fn apply_twice<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(f(x))
}

// То же через impl Trait:
fn apply_twice_v2(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

// Динамическая диспетчеризация: трейт-объект, гибко, небольшие затраты
fn apply_dyn(f: &dyn Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

// --- Возвращаемые значения ---

// Вернуть замыкание по значению без упаковки нельзя: у него анонимный тип
fn make_adder(n: i32) -> Box<dyn Fn(i32) -> i32> {
    Box::new(move |x| x + n)
}

// Через impl Trait: проще, мономорфизация, но динамики нет
fn make_adder_v2(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}

fn main() {
    let double = |x: i32| x * 2;
    println!("{}", apply_twice(double, 3)); // 12

    let add5 = make_adder(5);
    println!("{}", add5(10)); // 15
}
```

### Цепочки комбинаторов и адаптеры итераторов

Функции высшего порядка раскрываются в итераторах: это идиоматичный Rust:

```rust
// Цикл в стиле C: императивный вариант
let data = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let mut result = Vec::new();
for x in &data {
    if x % 2 == 0 {
        result.push(x * x);
    }
}

// Идиоматичный Rust: цепочка комбинаторов
let result: Vec<i32> = data.iter()
    .filter(|&&x| x % 2 == 0)
    .map(|&x| x * x)
    .collect();

// Быстродействие то же: итераторы ленивы, LLVM их оптимизирует
assert_eq!(result, vec![4, 16, 36, 64, 100]);
```

**Шпаргалка по частым комбинаторам**:

| Комбинатор | Что делает | Пример |
|-----------|-------------|---------|
| `.map(f)` | Преобразует каждый элемент | `.map(\|x\| x * 2)` |
| `.filter(p)` | Оставляет элементы, где предикат истинен | `.filter(\|x\| x > &5)` |
| `.filter_map(f)` | Преобразование и отбор за один шаг, возвращает `Option` | `.filter_map(\|x\| x.parse().ok())` |
| `.flat_map(f)` | Преобразование с разворачиванием вложенных итераторов | `.flat_map(\|s\| s.chars())` |
| `.fold(init, f)` | Сводит к одному значению, как `Aggregate` в C# | `.fold(0, \|acc, x\| acc + x)` |
| `.any(p)` и `.all(p)` | Логическая проверка с ранним выходом | `.any(\|x\| x > 100)` |
| `.enumerate()` | Добавляет индекс | `.enumerate().map(\|(i, x)\| ...)` |
| `.zip(other)` | Соединяет с другим итератором парами | `.zip(labels.iter())` |
| `.take(n)` и `.skip(n)` | Первые N элементов или пропуск N | `.take(10)` |
| `.chain(other)` | Соединяет два итератора | `.chain(extra.iter())` |
| `.peekable()` | Заглядывает вперёд без изъятия | `.peek()` |
| `.collect()` | Собирает в коллекцию | `.collect::<Vec<_>>()` |

### Свои API высшего порядка

Проектируйте API, принимающие замыкания для настройки:

```rust
/// Повторяет операцию по настраиваемой стратегии
fn retry<T, E, F, S>(
    mut operation: F,
    mut should_retry: S,
    max_attempts: usize,
) -> Result<T, E>
where
    F: FnMut() -> Result<T, E>,
    S: FnMut(&E, usize) -> bool, // (ошибка, попытка) → повторить?
{
    for attempt in 1..=max_attempts {
        match operation() {
            Ok(val) => return Ok(val),
            Err(e) if attempt < max_attempts && should_retry(&e, attempt) => {
                continue;
            }
            Err(e) => return Err(e),
        }
    }
    unreachable!()
}

// Применение: логику повтора задаёт вызывающий
```

```rust
# fn connect_to_database() -> Result<(), String> { Ok(()) }
# fn http_get(_url: &str) -> Result<String, String> { Ok(String::new()) }
# trait TransientError { fn is_transient(&self) -> bool; }
# impl TransientError for String { fn is_transient(&self) -> bool { true } }
# let url = "http://example.com";
let result = retry(
    || connect_to_database(),
    |err, attempt| {
        eprintln!("Attempt {attempt} failed: {err}");
        true // Повторять всегда
    },
    3,
);

// Применение: повторяем только определённые ошибки
let result = retry(
    || http_get(url),
    |err, _| err.is_transient(), // Только временные ошибки
    5,
);
```

### Приём `with`: работа с ресурсом в скобках

Иногда нужно гарантировать, что ресурс находится в определённом состоянии на время
операции и восстановлен после неё. Это верно при любом выходе из кода вызывающего:
ранний возврат, `?`, паника. Вместо того чтобы отдавать ресурс напрямую и надеяться,
что вызывающий не забудет настроить и снять настройку, **передайте ресурс через замыкание**:

```text
настроить → вызвать замыкание с ресурсом → восстановить
```

Вызывающий не касается настройки и восстановления. Забыть нельзя, ошибиться нельзя,
удержать ресурс дольше замыкания нельзя.

#### Пример: направление вывода GPIO

Контроллер GPIO управляет выводами с двунаправленным вводом-выводом. Одному вызывающему
вывод нужен на вход, другому на выход. Вместо сырого доступа с надеждой на верную настройку
контроллер даёт методы `with_pin_input` и `with_pin_output`:

```rust
/// Направление вывода GPIO. Не публично: вызывающий его не задаёт.
#[derive(Debug, Clone, Copy, PartialEq)]
enum Direction { In, Out }

/// Дескриптор вывода GPIO, переданный замыканию.
/// Сохранить или клонировать его нельзя: он живёт только на время обратного вызова.
pub struct GpioPin<'a> {
    pin_number: u8,
    _controller: &'a GpioController,
}

impl GpioPin<'_> {
    pub fn read(&self) -> bool {
        // Читаем уровень вывода из регистра оборудования
        println!("  reading pin {}", self.pin_number);
        true // заглушка
    }

    pub fn write(&self, high: bool) {
        // Задаём уровень вывода через регистр оборудования
        println!("  writing pin {} = {high}", self.pin_number);
    }
}

pub struct GpioController {
    current_direction: std::cell::Cell<Option<Direction>>,
}

impl GpioController {
    pub fn new() -> Self {
        GpioController {
            current_direction: std::cell::Cell::new(None),
        }
    }

    /// Настраивает вывод на вход, выполняет замыкание, восстанавливает состояние.
    /// Вызывающий получает GpioPin, который живёт только на время обратного вызова.
    pub fn with_pin_input<R>(
        &self,
        pin: u8,
        mut f: impl FnMut(&GpioPin<'_>) -> R,
    ) -> R {
        let prev = self.current_direction.get();
        self.set_direction(pin, Direction::In);
        let handle = GpioPin { pin_number: pin, _controller: self };
        let result = f(&handle);
        // Восстанавливаем прежнее направление. Политика восстановления это допускает.
        if let Some(dir) = prev {
            self.set_direction(pin, dir);
        }
        result
    }

    /// Настраивает вывод на выход, выполняет замыкание, восстанавливает состояние.
    pub fn with_pin_output<R>(
        &self,
        pin: u8,
        mut f: impl FnMut(&GpioPin<'_>) -> R,
    ) -> R {
        let prev = self.current_direction.get();
        self.set_direction(pin, Direction::Out);
        let handle = GpioPin { pin_number: pin, _controller: self };
        let result = f(&handle);
        if let Some(dir) = prev {
            self.set_direction(pin, dir);
        }
        result
    }

    fn set_direction(&self, pin: u8, dir: Direction) {
        println!("  [hw] pin {pin} → {dir:?}");
        self.current_direction.set(Some(dir));
    }
}

fn main() {
    let gpio = GpioController::new();

    // Вызывающий 1: нужен вход. Как управляется направление, его не касается
    let level = gpio.with_pin_input(4, |pin| {
        pin.read()
    });
    println!("Pin 4 level: {level}");

    // Вызывающий 2: нужен выход. Форма API та же, гарантия другая
    gpio.with_pin_output(4, |pin| {
        pin.write(true);
        // ... другая работа ...
        pin.write(false);
    });

    // Применить дескриптор вне замыкания нельзя:
    // let escaped_pin = gpio.with_pin_input(4, |pin| pin);
    // ❌ ОШИБКА: заимствованное значение живёт недостаточно долго
}
```

**Что гарантирует приём `with`:**

- Направление **всегда задано до** выполнения кода вызывающего
- Направление **всегда восстановлено после**, даже при раннем возврате замыкания
- Дескриптор `GpioPin` **не может выйти** за пределы замыкания: проверка заимствований
  обеспечивает это через время жизни, связанное со ссылкой на контроллер
- Вызывающий не импортирует `Direction` и не вызывает `set_direction`: ошибиться в API нельзя

#### Где встречается этот приём

Приём `with` встречается в стандартной библиотеке Rust и экосистеме:

| API | Настройка | Обратный вызов | Восстановление |
|-----|-------|----------|----------|
| `std::thread::scope` | Создание области | `\|s\| { s.spawn(...) }` | Ожидание всех потоков |
| `Mutex::lock` | Захват блокировки | Работа с `MutexGuard`: RAII, не замыкание, но идея та же | Освобождение при уничтожении |
| `tempfile::tempdir` | Создание каталога | Работа с путём | Удаление при уничтожении |
| `std::io::BufWriter::new` | Буферизация записи | Операции записи | Сброс при уничтожении |
| GPIO `with_pin_*` выше | Задание направления | Работа с дескриптором | Восстановление направления |

Вариант через замыкание сильнее всего, когда:

- **Настройка и восстановление парные**, и забыть любое из них — ошибка
- **Ресурс не должен жить дольше операции**: проверка заимствований обеспечивает это сама
- **Есть несколько конфигураций** (`with_pin_input` и `with_pin_output`): каждый метод
  `with_*` инкапсулирует свою настройку и не показывает её вызывающему

> **`with` и RAII (Drop):** оба гарантируют очистку. RAII и `Drop` применяйте, когда
> вызывающему нужно удерживать ресурс на нескольких операторах и вызовах функций.
> `with` применяйте, когда операция **заключена в скобки**: одна настройка, один блок
> работы, одно восстановление, и вызывающий не должен иметь возможности выйти за скобки.

> **FnMut и Fn в проектировании API**: по умолчанию берите границу `FnMut`: она самая
> гибкая, вызывающий может передать замыкание `Fn` или `FnMut`. Требуйте `Fn`, только если
> замыкание нужно вызывать одновременно, например из нескольких потоков. Требуйте `FnOnce`,
> только если вызов ровно один.

> **Главное — замыкания**
> - `Fn` заимствует, `FnMut` заимствует изменяемо, `FnOnce` расходует. Принимайте самую слабую границу, которой хватает API
> - `impl Fn` в параметрах, `Box<dyn Fn>` для хранения, `impl Fn` в возврате; `Box<dyn Fn>` при необходимости динамики
> - Цепочки комбинаторов (`map`, `filter`, `and_then`) читаются ясно и сводятся к плотным циклам
> - Приём `with` (доступ в скобках через замыкание) гарантирует настройку и восстановление и не даёт ресурсу выйти наружу

> **См. также:** [глава 2 — трейты подробно](ch02-traits-in-depth.md) объясняет связь `Fn`, `FnMut`, `FnOnce` с трейт-объектами. [Глава 8 — функциональный и императивный стиль](ch08-functional-vs-imperative-when-elegance-wins.md) помогает выбрать комбинаторы или циклы. [Глава 15 — проектирование API](ch15-crate-architecture-and-api-design.md) разбирает удобные параметры.

```mermaid
graph TD
    FnOnce["FnOnce<br>(вызов один раз)"]
    FnMut["FnMut<br>(вызов многократно,<br>захваты могут меняться)"]
    Fn["Fn<br>(вызов многократно,<br>захваты неизменяемы)"]

    Fn -->|"реализует"| FnMut
    FnMut -->|"реализует"| FnOnce

    style Fn fill:#d4efdf,stroke:#27ae60,color:#000
    style FnMut fill:#fef9e7,stroke:#f1c40f,color:#000
    style FnOnce fill:#fadbd8,stroke:#e74c3c,color:#000
```

> Каждый `Fn` реализует и `FnMut`, а каждый `FnMut` реализует и `FnOnce`. По умолчанию принимайте `FnMut`: это самая гибкая граница для вызывающего.

---

### Упражнение: конвейер комбинаторов высшего порядка ★★ (около 25 минут)

Создайте структуру `Pipeline` с цепочкой преобразований. Нужны метод `.pipe(f)` для добавления преобразования и `.execute(input)` для запуска всей цепочки.

<details>
<summary>🔑 Решение</summary>

```rust
struct Pipeline<T> {
    transforms: Vec<Box<dyn Fn(T) -> T>>,
}

impl<T: 'static> Pipeline<T> {
    fn new() -> Self {
        Pipeline { transforms: Vec::new() }
    }

    fn pipe(mut self, f: impl Fn(T) -> T + 'static) -> Self {
        self.transforms.push(Box::new(f));
        self
    }

    fn execute(self, input: T) -> T {
        self.transforms.into_iter().fold(input, |val, f| f(val))
    }
}

fn main() {
    let result = Pipeline::new()
        .pipe(|s: String| s.trim().to_string())
        .pipe(|s| s.to_uppercase())
        .pipe(|s| format!(">>> {s} <<<"))
        .execute("  hello world  ".to_string());

    println!("{result}"); // >>> HELLO WORLD <<<

    let result = Pipeline::new()
        .pipe(|x: i32| x * 2)
        .pipe(|x| x + 10)
        .pipe(|x| x * x)
        .execute(5);

    println!("{result}"); // (5*2 + 10)^2 = 400
}
```

</details>

***
