## Как избегать лишних вызовов clone()

> **Что вы изучите:** почему `.clone()` в Rust это признак проблемы, как перестроить владение и убрать лишние копии, а также какие приёмы указывают на ошибку в проектировании владения.

- Придя из C++, `.clone()` кажется безопасным выбором: «просто скопируем». Но лишнее клонирование скрывает проблемы владения и вредит производительности.
- **Практическое правило**: если вы клонируете, чтобы удовлетворить проверку заимствований, скорее всего нужно перестроить владение.

### Когда clone() неверен

```rust
// ПЛОХО: клонируем String только чтобы передать в функцию, которая лишь читает
fn log_message(msg: String) {  // Забирает владение без нужды
    println!("[LOG] {}", msg);
}
let message = String::from("GPU test passed");
log_message(message.clone());  // Расточительно: выделяется целая новая String
log_message(message);           // Исходное значение израсходовано, клон был бесполезен
```

```rust
// ХОРОШО: принимаем заимствование, выделения нет
fn log_message(msg: &str) {    // Заимствует, не владеет
    println!("[LOG] {}", msg);
}
let message = String::from("GPU test passed");
log_message(&message);          // Ни клона, ни выделения
log_message(&message);          // Можно вызвать снова: message не израсходован
```

### Настоящий пример: возврат `&str` вместо клонирования
```rust
// Пример из healthcheck.rs: возвращается заимствованный вид, выделения нет
pub fn serial_or_unknown(&self) -> &str {
    self.serial.as_deref().unwrap_or(UNKNOWN_VALUE)
}

pub fn model_or_unknown(&self) -> &str {
    self.model.as_deref().unwrap_or(UNKNOWN_VALUE)
}
```
В C++ вернули бы `const std::string&` или `std::string_view`, но в C++ ни то, ни другое не
проверяется по времени жизни. В Rust проверка заимствований гарантирует, что возвращённый
`&str` не переживёт `self`.

### Настоящий пример: статические срезы строк без кучи
```rust
// Пример из healthcheck.rs: таблицы строк известны при компиляции
const HBM_SCREEN_RECIPES: &[&str] = &[
    "hbm_ds_ntd", "hbm_ds_ntd_gfx", "hbm_dt_ntd", "hbm_dt_ntd_gfx",
    "hbm_burnin_8h", "hbm_burnin_24h",
];
```
В C++ здесь обычно был бы `std::vector<std::string>` с выделением памяти при первом обращении.
`&'static [&'static str]` в Rust лежит в памяти только для чтения, затрат при работе нет.

### Когда clone() уместен

| **Ситуация** | **Почему клон допустим** | **Пример** |
|--------------|--------------------|-----------|
| `Arc::clone()` для потоков | Увеличивает счётчик ссылок, около 1 нс, данные не копируются | `let flag = stop_flag.clone();` |
| Передача данных в запущенный поток | Потоку нужна своя копия | `let ctx = ctx.clone(); thread::spawn(move \|\| { ... })` |
| Извлечение из полей `&self` | Забрать значение из заимствования нельзя | `self.name.clone()` при возврате `String` во владении |
| Малые типы `Copy` внутри `Option` | `.copied()` яснее `.clone()` | `opt.get(0).copied()` для `Option<&u32>` даёт `Option<u32>` |

### Настоящий пример: Arc::clone для обмена между потоками
```rust
// Пример из workload.rs: Arc::clone дешёв, это только увеличение счётчика
let stop_flag = Arc::new(AtomicBool::new(false));
let stop_flag_clone = stop_flag.clone();   // около 1 нс, данные не копируются
let ctx_clone = ctx.clone();               // Клон контекста для перемещения в поток

let sensor_handle = thread::spawn(move || {
    // ...применяет stop_flag_clone и ctx_clone
});
```

### Список проверки: нужен ли клон?
1. **Можно принять `&str` или `&T` вместо `String` или `T`?** Тогда заимствуйте, не клонируйте
2. **Можно перестроить код без двух владельцев?** Передавайте по ссылке или применяйте области видимости
3. **Это `Arc::clone()`?** Тогда всё в порядке, стоимость постоянная
4. **Данные перемещаются в поток или замыкание?** Тогда клон необходим
5. **Клон в горячем цикле?** Измерьте и рассмотрите заимствование или `Cow<T>`

----

## `Cow<'a, T>`: клонирование при записи

`Cow`, от Clone on Write, это перечисление, которое хранит **либо** заимствованную ссылку,
**либо** значение во владении. Это приём Rust «не выделяй память, пока можешь, но выдели,
если нужно изменить». В C++ прямого аналога нет; ближайший случай это функция, которая иногда
возвращает `const std::string&`, а иногда `std::string`.

### Зачем нужен `Cow`

```rust
// Без Cow приходится выбирать: всегда заимствовать или всегда клонировать
fn normalize(s: &str) -> String {          // Всегда выделяет память!
    if s.contains(' ') {
        s.replace(' ', "_")               // Новая String, выделение нужно
    } else {
        s.to_string()                     // Лишнее выделение!
    }
}

// С Cow заимствуем без изменений и выделяем только при правке
use std::borrow::Cow;

fn normalize(s: &str) -> Cow<'_, str> {
    if s.contains(' ') {
        Cow::Owned(s.replace(' ', "_"))    // Выделяет: нужно изменить
    } else {
        Cow::Borrowed(s)                   // Выделения нет, передача как есть
    }
}
```

### Как работает `Cow`

```rust
use std::borrow::Cow;

// Cow<'a, str> по сути выглядит так:
// enum Cow<'a, str> {
//     Borrowed(&'a str),     // Ссылка без затрат
//     Owned(String),          // Значение во владении в куче
// }

fn greet(name: &str) -> Cow<'_, str> {
    if name.is_empty() {
        Cow::Borrowed("stranger")         // Статическая строка, выделения нет
    } else if name.starts_with(' ') {
        Cow::Owned(name.trim().to_string()) // Изменение, выделение нужно
    } else {
        Cow::Borrowed(name)               // Передача как есть, выделения нет
    }
}

fn main() {
    let g1 = greet("Alice");     // Cow::Borrowed("Alice")
    let g2 = greet("");          // Cow::Borrowed("stranger")
    let g3 = greet(" Bob ");     // Cow::Owned("Bob")
    
    // Cow<str> реализует Deref<Target = str>, поэтому применима как &str:
    println!("Hello, {g1}!");    // Работает: Cow сама разыменовывается в &str
    println!("Hello, {g2}!");
    println!("Hello, {g3}!");
}
```

### Рабочий случай: нормализация значения конфигурации

```rust
use std::borrow::Cow;

/// Нормализует имя SKU: убирает пробелы по краям и приводит к нижнему регистру.
/// Возвращает Cow::Borrowed, если значение уже нормализовано, без выделения.
fn normalize_sku(sku: &str) -> Cow<'_, str> {
    let trimmed = sku.trim();
    if trimmed == sku && sku.chars().all(|c| c.is_lowercase() || !c.is_alphabetic()) {
        Cow::Borrowed(sku)   // Уже нормализовано, выделения нет
    } else {
        Cow::Owned(trimmed.to_lowercase())  // Нужна правка, выделяем
    }
}

fn main() {
    let s1 = normalize_sku("server-x1");   // Заимствование, выделения нет
    let s2 = normalize_sku("  Server-X1 "); // Владение, выделение нужно
    println!("{s1}, {s2}"); // "server-x1, server-x1"
}
```

### Когда применять `Cow`

| **Ситуация** | **`Cow`?** |
|--------------|---------------|
| Функция в большинстве случаев возвращает вход без изменений | ✅ Да: не будет лишних клонов |
| Разбор и нормализация строк: обрезка, нижний регистр, замена | ✅ Да: часто вход уже годен |
| Изменение всегда, каждый путь выделяет память | ❌ Нет: просто возвращайте `String` |
| Простая передача без изменений | ❌ Нет: просто возвращайте `&str` |
| Данные надолго сохраняются в структуре | ❌ Нет: берите `String` во владении |

> **Сравнение с C++**: `Cow<str>` похож на функцию, возвращающую `std::variant<std::string_view, std::string>`,
> но с автоматическим разыменованием и без обвязки для доступа к значению.

----

## `Weak<T>`: разрыв циклических ссылок

`Weak<T>` это аналог `std::weak_ptr<T>` в C++. Он держит ссылку на значение `Rc<T>` или
`Arc<T>`, не владея им. Значение может быть освобождено, пока ссылки `Weak` ещё есть:
вызов `upgrade()` вернёт `None`, если значения уже нет.

### Зачем нужен `Weak`

`Rc<T>` и `Arc<T>` дают циклические ссылки, если два значения указывают друг на друга:
ни одно не доходит до нуля ссылок, ни одно не уничтожается, память утекает.
`Weak` разрывает цикл:

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: String,
    parent: RefCell<Weak<Node>>,      // Weak не мешает уничтожить родителя
    children: RefCell<Vec<Rc<Node>>>,  // Сильная ссылка: родитель владеет детьми
}

impl Node {
    fn new(value: &str) -> Rc<Node> {
        Rc::new(Node {
            value: value.to_string(),
            parent: RefCell::new(Weak::new()),
            children: RefCell::new(Vec::new()),
        })
    }

    fn add_child(parent: &Rc<Node>, child: &Rc<Node>) {
        // Потомок получает слабую ссылку на родителя, цикла нет
        *child.parent.borrow_mut() = Rc::downgrade(parent);
        // Родитель получает сильную ссылку на потомка
        parent.children.borrow_mut().push(Rc::clone(child));
    }
}

fn main() {
    let root = Node::new("root");
    let child = Node::new("child");
    Node::add_child(&root, &child);

    // Обращаемся к родителю из потомка через upgrade()
    if let Some(parent) = child.parent.borrow().upgrade() {
        println!("Child's parent: {}", parent.value); // "root"
    }
    
    println!("Root strong count: {}", Rc::strong_count(&root));  // 1
    println!("Root weak count: {}", Rc::weak_count(&root));      // 1
}
```

### Сравнение с C++

```cpp
// C++: weak_ptr разрывает цикл shared_ptr
struct Node {
    std::string value;
    std::weak_ptr<Node> parent;                  // Слабая ссылка, владения нет
    std::vector<std::shared_ptr<Node>> children;  // Сильная ссылка, владеет детьми

    static auto create(const std::string& v) {
        return std::make_shared<Node>(Node{v, {}, {}});
    }
};

auto root = Node::create("root");
auto child = Node::create("child");
child->parent = root;          // Присваивание weak_ptr
root->children.push_back(child);

if (auto p = child->parent.lock()) {   // lock() даёт shared_ptr или null
    std::cout << "Parent: " << p->value << std::endl;
}
```

| C++ | Rust | Замечания |
|-----|------|-------|
| `shared_ptr<T>` | `Rc<T>` для одного потока, `Arc<T>` для многих | Семантика та же |
| `weak_ptr<T>` | `Weak<T>` из `Rc::downgrade()` или `Arc::downgrade()` | Семантика та же |
| `weak_ptr::lock()` даёт `shared_ptr` или null | `Weak::upgrade()` даёт `Option<Rc<T>>` | `None`, если уничтожено |
| `shared_ptr::use_count()` | `Rc::strong_count()` | Смысл тот же |

### Когда применять `Weak`

| **Ситуация** | **Приём** |
|--------------|-----------|
| Связи родитель и потомок в дереве | Родитель держит `Rc<Child>`, потомок держит `Weak<Parent>` |
| Наблюдатели и подписчики событий | Источник событий держит `Weak<Observer>`, наблюдатель держит `Rc<Source>` |
| Кэш, который не мешает освобождению | `HashMap<Key, Weak<Value>>`; записи устаревают сами |
| Разрыв циклов в графах | Перекрёстные связи через `Weak`, рёбра дерева через `Rc` или `Arc` |

> **В новом коде предпочитайте арену** из случая 2, а не `Rc` с `Weak`, для структур дерева.
> `Vec<T>` с индексами проще, быстрее и без подсчёта ссылок. `Rc` и `Weak` берите, когда нужно
> общее владение с меняющимся временем жизни.

----

## Copy и Clone, PartialEq и Eq: что выводить

- **Copy примерно как тривиально копируемый тип C++**, без своих конструктора копирования и деструктора. Для `int`, `enum` и простых POD-структур компилятор сам делает побитовое `memcpy`. В Rust идея та же: присваивание `let b = a;` неявно копирует биты, и обе переменные остаются годными.
- **Clone** примерно как конструктор копирования или оператор присваивания с глубоким копированием. Если у класса C++ есть свой конструктор копирования, например для `std::vector`, в Rust это реализация `Clone`. Вызывать `.clone()` нужно явно: Rust не скрывает дорогую копию за `=`.
- **Главное различие:** в C++ и тривиальная копия, и глубокая происходят неявно одним синтаксисом `=`. Rust заставляет выбрать: типы `Copy` копируются молча и дёшево, типы без `Copy` по умолчанию **перемещаются**, а дорогую копию вы включаете сами через `.clone()`.
- Так же `operator==` в C++ не различает типы, где `a == a` всегда верно, как у целых, и типы, где это не так, например `float` с NaN. В Rust это различие задано в `PartialEq` и `Eq`.

### Copy и Clone

| | **Copy** | **Clone** |
|---|---------|----------|
| **Как работает** | Побитовое memcpy, неявно | Своя логика, явный `.clone()` |
| **Когда происходит** | При присваивании: `let b = a;` | Только при вызове `.clone()` |
| **После копии или клона** | И `a`, и `b` годны | И `a`, и `b` годны |
| **Без них** | `let b = a;` **перемещает** `a`, и `a` больше нет | `let b = a;` **перемещает** `a`, и `a` больше нет |
| **Допустимо для** | Типов без данных в куче | Любых типов |
| **Аналогия в C++** | Тривиально копируемые и POD-типы без своего конструктора копирования | Свой конструктор копирования с глубоким копированием |

### Настоящий пример: Copy для простого перечисления
```rust
// Из fan_diag/src/sensor.rs: все варианты без данных, хватает одного байта
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, Default)]
pub enum FanStatus {
    #[default]
    Normal,
    Low,
    High,
    Missing,
    Failed,
    Unknown,
}

let status = FanStatus::Normal;
let copy = status;   // Неявная копия: status остаётся годным
println!("{:?} {:?}", status, copy);  // Работают оба
```

### Настоящий пример: Copy для перечисления с целыми данными
```rust
// Пример из healthcheck.rs: значения u32 копируются, значит и всё перечисление тоже
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum HealthcheckStatus {
    Pass,
    ProgramError(u32),
    DmesgError(u32),
    RasError(u32),
    OtherError(u32),
    Unknown,
}
```

### Настоящий пример: только Clone для структуры с данными в куче
```rust
// Пример из components.rs: из-за String тип не может быть Copy
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct FruData {
    pub technology: DeviceTechnology,
    pub physical_location: String,      // ← String в куче, Copy невозможен
    pub expected: bool,
    pub removable: bool,
}
// let a = fru_data;   → ПЕРЕМЕЩЕНИЕ, a больше нет
// let a = fru_data.clone();  → КЛОН: fru_data годен, выделена новая память
```

### Правило: может ли тип быть Copy
```text
Содержит ли тип String, Vec, Box, HashMap,
Rc, Arc или другой тип, владеющий кучей?
    ДА  → только Clone, Copy невозможен
    НЕТ → Copy вывести МОЖНО, и стоит, если тип мал
```

### PartialEq и Eq

| | **PartialEq** | **Eq** |
|---|--------------|-------|
| **Что даёт** | Операторы `==` и `!=` | Маркер: «равенство рефлексивно» |
| **Рефлексивно? (a == a)** | Не гарантировано | **Гарантировано** |
| **Почему это важно** | `f32::NAN != f32::NAN` | Ключи `HashMap` **требуют** `Eq` |
| **Когда выводить** | Почти всегда | Когда в типе нет полей `f32` и `f64` |
| **Аналогия в C++** | `operator==` | Прямого аналога нет, в C++ это не проверяется |

### Настоящий пример: Eq для ключа HashMap
```rust
// Из hms_trap/src/cpu_handler.rs: Hash требует Eq
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum CpuFaultType {
    InvalidFaultType,
    CpuCperFatalErr,
    CpuLpddr5UceErr,
    CpuC2CUceFatalErr,
    // ...
}
// Применяется как HashMap<CpuFaultType, FaultHandler>.
// Ключи HashMap обязаны быть Eq и Hash: одного PartialEq мало
```

### Настоящий пример: Eq невозможен, в типе есть f32
```rust
// Пример из types.rs: из-за f32 тип не может быть Eq
#[derive(Debug, Clone, Serialize, Deserialize, Default)]
pub struct TemperatureSensors {
    pub warning_threshold: Option<f32>,   // ← у f32 NaN не равен NaN
    pub critical_threshold: Option<f32>,  // ← Eq вывести нельзя
    pub sensor_names: Vec<String>,
}
// Ключом HashMap быть не может. Eq вывести нельзя.
// Причина: f32::NAN == f32::NAN ложно, рефлексивность нарушена
```

### PartialOrd и Ord

| | **PartialOrd** | **Ord** |
|---|---------------|--------|
| **Что даёт** | `<`, `>`, `<=`, `>=` | `.sort()`, ключи `BTreeMap` |
| **Полный порядок?** | Нет, часть пар может быть несравнима | **Да**, сравнима любая пара |
| **f32 и f64** | Только PartialOrd: NaN ломает порядок | Ord вывести нельзя |

### Настоящий пример: Ord для ранжирования важности
```rust
// Из hms_trap/src/fault.rs: порядок вариантов задаёт важность
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum FaultSeverity {
    Info,      // низшая, дискриминант 0
    Warning,   //          дискриминант 1
    Error,     //          дискриминант 2
    Critical,  // высшая,  дискриминант 3
}
// FaultSeverity::Info < FaultSeverity::Critical даёт true
// Позволяет писать if severity >= FaultSeverity::Error { escalate(); }
```

### Настоящий пример: Ord для уровней диагностики
```rust
// Пример из orchestration.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Default)]
pub enum GpuDiagLevel {
    #[default]
    Quick,     // низший
    Standard,
    Extended,
    Full,      // высший
}
// Позволяет писать if requested_level >= GpuDiagLevel::Extended { run_extended_tests(); }
```

### Дерево решений по выводу трейтов

```text
                        Ваш новый тип
                            │
                   Есть String или Vec или Box?
                      /              \
                    ДА                НЕТ
                     │                  │
              только Clone        Clone и Copy
                     │                  │
              Есть f32 или f64?   Есть f32 или f64?
                /          \         /          \
              ДА           НЕТ     ДА           НЕТ
               │             │      │             │
         только         PartialEq  только     PartialEq
         PartialEq      и Eq       PartialEq  и Eq
                          │                      │
                    Нужна сортировка?      Нужна сортировка?
                      /       \               /       \
                    ДА        НЕТ            ДА        НЕТ
                     │          │              │          │
               PartialOrd    готово        PartialOrd    готово
               и Ord                     и Ord
                     │                        │
               Нужен ключ                Нужен ключ
               словаря?                  словаря?
                  │                        │
                и Hash                   и Hash
```

### Краткий справочник: частые наборы вывода из рабочего кода

| **Вид типа** | **Обычный вывод** | **Пример** |
|-------------------|--------------------|------------|
| Простое перечисление состояний | `Copy, Clone, PartialEq, Eq, Default` | `FanStatus` |
| Перечисление как ключ HashMap | `Copy, Clone, PartialEq, Eq, Hash` | `CpuFaultType`, `SelComponent` |
| Сортируемое перечисление важности | `Copy, Clone, PartialEq, Eq, PartialOrd, Ord` | `FaultSeverity`, `GpuDiagLevel` |
| Структура данных со строками | `Clone, Debug, Serialize, Deserialize` | `FruData`, `OverallSummary` |
| Сериализуемая конфигурация | `Clone, Debug, Default, Serialize, Deserialize` | `DiagConfig` |

----
