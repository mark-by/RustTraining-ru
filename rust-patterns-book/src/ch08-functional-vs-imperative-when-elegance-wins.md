# 8. Функциональный и императивный стиль: когда элегантность побеждает (а когда нет)

> **Сложность:** 🟡 средний уровень | **Время:** 2–3 часа | **Требования:** [глава 7 — замыкания](ch07-closures-and-higher-order-functions.md)

Rust даёт равные возможности функциональному и императивному стилю. В отличие от Haskell,
где функциональный стиль предписан, и C, где по умолчанию императивный, Rust позволяет
выбирать. Верный выбор зависит от того, что вы выражаете. Глава помогает делать этот выбор
осознанно.

**Главный принцип:** функциональный стиль хорош, когда вы *преобразуете данные через
конвейер*. Императивный стиль хорош, когда вы *управляете переходами состояния
с побочными эффектами*. В настоящем коде есть и то, и другое. Навык — видеть границу.

---

## 8.1 Комбинатор, о котором вы не знали

Многие разработчики пишут так:

```rust
let value = if let Some(x) = maybe_config() {
    x
} else {
    default_config()
};
process(value);
```

Хотя можно написать так:

```rust
process(maybe_config().unwrap_or_else(default_config));
```

Или такой частый приём:

```rust
let display_name = if let Some(name) = user.nickname() {
    name.to_uppercase()
} else {
    "ANONYMOUS".to_string()
};
```

А это:

```rust
let display_name = user.nickname()
    .map(|n| n.to_uppercase())
    .unwrap_or_else(|| "ANONYMOUS".to_string());
```

Функциональный вариант не просто короче. Он говорит, *что* происходит: преобразование,
затем значение по умолчанию. Читающему не нужно прослеживать ветви. В версии с `if let`
приходится читать обе ветви, чтобы понять: они ведут в одно место.

### Семейство комбинаторов Option

Модель мышления такая: `Option<T>` — коллекция из одного элемента или пустая. У каждого
комбинатора `Option` есть аналог среди операций над коллекцией.

| Вы пишете… | Вместо… | Что это сообщает |
|---|---|---|
| `opt.unwrap_or(default)` | `if let Some(x) = opt { x } else { default }` | «Возьми значение или значение по умолчанию» |
| `opt.unwrap_or_else(\|\| expensive())` | `if let Some(x) = opt { x } else { expensive() }` | То же, но значение по умолчанию лениво |
| `opt.map(f)` | `match opt { Some(x) => Some(f(x)), None => None }` | «Преобразуй внутри, сохрани отсутствие» |
| `opt.and_then(f)` | `match opt { Some(x) => f(x), None => None }` | «Соедини операции с возможным отказом», flatmap |
| `opt.filter(\|x\| pred(x))` | `match opt { Some(x) if pred(&x) => Some(x), _ => None }` | «Оставь, только если подходит» |
| `opt.zip(other)` | `if let (Some(a), Some(b)) = (opt, other) { Some((a,b)) } else { None }` | «Оба или ни одного» |
| `opt.or(fallback)` | `if opt.is_some() { opt } else { fallback }` | «Первое доступное» |
| `opt.or_else(\|\| try_another())` | `if opt.is_some() { opt } else { try_another() }` | «Пробуй варианты по порядку» |
| `opt.map_or(default, f)` | `if let Some(x) = opt { f(x) } else { default }` | «Преобразуй или значение по умолчанию» одной строкой |
| `opt.map_or_else(default_fn, f)` | `if let Some(x) = opt { f(x) } else { default_fn() }` | То же, обе стороны замыкания |
| `opt?` | `match opt { Some(x) => x, None => return None }` | «Передай отсутствие наверх» |

### Семейство комбинаторов Result

Тот же приём работает для `Result<T, E>`:

| Вы пишете… | Вместо… | Что это сообщает |
|---|---|---|
| `res.map(f)` | `match res { Ok(x) => Ok(f(x)), Err(e) => Err(e) }` | Преобразование успешного пути |
| `res.map_err(f)` | `match res { Ok(x) => Ok(x), Err(e) => Err(f(e)) }` | Преобразование ошибки |
| `res.and_then(f)` | `match res { Ok(x) => f(x), Err(e) => Err(e) }` | Соединение операций с возможным отказом |
| `res.unwrap_or_else(\|e\| default(e))` | `match res { Ok(x) => x, Err(e) => default(e) }` | Восстановление после ошибки |
| `res.ok()` | `match res { Ok(x) => Some(x), Err(_) => None }` | «Ошибка не важна» |
| `res?` | `match res { Ok(x) => x, Err(e) => return Err(e.into()) }` | Передача ошибки наверх |

### Когда `if let` ЛУЧШЕ

Комбинаторы проигрывают, когда:

- **В ветви `Some` нужно несколько операторов.** Замыкание `map` на пять строк хуже `if let` на пять строк.
- **Управление ходом выполнения и есть цель.** Пример: `if let Some(connection) = pool.try_get() { /* используем */ } else { /* журнал, повтор, оповещение */ }`. Две ветви делают разную работу, это не «преобразование или значение по умолчанию».
- **Побочные эффекты доминируют.** Если обе ветви выполняют ввод-вывод с разной обработкой ошибок, комбинатор скрывает важные различия.

**Правило:** если ветвь `else` даёт *тот же тип*, что ветвь `Some`, а тела — короткие
выражения, применяйте комбинатор. Если ветви делают принципиально разное, применяйте
`if let` или `match`.

---

## 8.2 Комбинаторы bool: `.then()` и `.then_some()`

Ещё один приём, который встречается чаще, чем нужно:

```rust
let label = if is_admin {
    Some("ADMIN")
} else {
    None
};
```

С Rust 1.62 можно писать:

```rust
let label = is_admin.then_some("ADMIN");
```

Или с вычисляемым значением:

```rust
let permissions = is_admin.then(|| compute_admin_permissions());
```

Особенно полезно в цепочках:

```rust
// Императивно
let mut tags = Vec::new();
if user.is_admin { tags.push("admin"); }
if user.is_verified { tags.push("verified"); }
if user.score > 100 { tags.push("power-user"); }

// Функционально
let tags: Vec<&str> = [
    user.is_admin.then_some("admin"),
    user.is_verified.then_some("verified"),
    (user.score > 100).then_some("power-user"),
]
.into_iter()
.flatten()
.collect();
```

Функциональный вариант делает приём явным: «построить список из элементов по условию».
В императивном приходится читать каждый `if`, чтобы убедиться, что все делают одно и то же:
добавляют тег.

---

## 8.3 Цепочки итераторов и циклы: как выбрать

Глава 7 показала механику. Здесь строится суждение.

### Когда итераторы выигрывают

**Конвейеры данных** — преобразование коллекции через несколько шагов:

```rust
// Императивно: 8 строк, 2 изменяемые переменные
let mut results = Vec::new();
for item in inventory {
    if item.category == Category::Server {
        if let Some(temp) = item.last_temperature() {
            if temp > 80.0 {
                results.push((item.id, temp));
            }
        }
    }
}

// Функционально: 6 строк, 0 изменяемых переменных, один конвейер
let results: Vec<_> = inventory.iter()
    .filter(|item| item.category == Category::Server)
    .filter_map(|item| item.last_temperature().map(|t| (item.id, t)))
    .filter(|(_, temp)| *temp > 80.0)
    .collect();
```

Функциональный вариант лучше, потому что:

- Каждый фильтр читается отдельно
- Нет `mut`: данные текут в одну сторону
- Шаг конвейера можно добавить, убрать или переставить без перестройки
- LLVM встраивает адаптеры итераторов в тот же машинный код, что и цикл

**Агрегация** — вычисление одного значения из коллекции:

```rust
// Императивно
let mut total_power = 0.0;
let mut count = 0;
for server in fleet {
    total_power += server.power_draw();
    count += 1;
}
let avg = total_power / count as f64;

// Функционально
let (total_power, count) = fleet.iter()
    .map(|s| s.power_draw())
    .fold((0.0, 0usize), |(sum, n), p| (sum + p, n + 1));
let avg = total_power / count as f64;
```

Или ещё проще, если нужна только сумма:

```rust
let total: f64 = fleet.iter().map(|s| s.power_draw()).sum();
```

### Когда выигрывают циклы

**Ранний выход со сложным состоянием:**

```rust
// Здесь всё ясно и прямо
let mut best_candidate = None;
for server in fleet {
    let score = evaluate(server);
    if score > threshold {
        if server.is_available() {
            best_candidate = Some(server);
            break; // Нашли: сразу останавливаемся
        }
    }
}

// Функциональная версия натянута
let best_candidate = fleet.iter()
    .filter(|s| evaluate(s) > threshold)
    .find(|s| s.is_available());
```

Стоп: эта функциональная версия на самом деле читается неплохо. Возьмём случай, где
функциональный стиль действительно проигрывает.

**Построение нескольких результатов за один проход:**

```rust
// Императивно: ясно, каждая ветвь делает своё
let mut warnings = Vec::new();
let mut errors = Vec::new();
let mut stats = Stats::default();

for event in log_stream {
    match event.severity {
        Severity::Warn => {
            warnings.push(event.clone());
            stats.warn_count += 1;
        }
        Severity::Error => {
            errors.push(event.clone());
            stats.error_count += 1;
            if event.is_critical() {
                alert_oncall(&event);
            }
        }
        _ => stats.other_count += 1,
    }
}

// Функциональная версия: натянутая, неудобная, читать никто не хочет
let (warnings, errors, stats) = log_stream.iter().fold(
    (Vec::new(), Vec::new(), Stats::default()),
    |(mut w, mut e, mut s), event| {
        match event.severity {
            Severity::Warn => { w.push(event.clone()); s.warn_count += 1; }
            Severity::Error => {
                e.push(event.clone()); s.error_count += 1;
                if event.is_critical() { alert_oncall(event); }
            }
            _ => s.other_count += 1,
        }
        (w, e, s)
    },
);
```

Версия с `fold` *длиннее*, *труднее для чтения*, и в ней всё равно есть изменение:
распакованные `mut`-накопители. Цикл выигрывает, потому что:

- Несколько результатов строятся параллельно
- Побочные эффекты, то есть оповещение, встроены в логику
- Тела ветвей — операторы, а не выражения

**Автоматы состояний с вводом-выводом:**

```rust
// Разборщик читает токены: цикл И ЕСТЬ алгоритм
let mut state = ParseState::Start;
loop {
    let token = lexer.next_token()?;
    state = match state {
        ParseState::Start => match token {
            Token::Keyword(k) => ParseState::GotKeyword(k),
            Token::Eof => break,
            _ => return Err(ParseError::UnexpectedToken(token)),
        },
        ParseState::GotKeyword(k) => match token {
            Token::Ident(name) => ParseState::GotName(k, name),
            _ => return Err(ParseError::ExpectedIdentifier),
        },
        // ...другие состояния
    };
}
```

Ни один функциональный вариант не читается чище. Цикл с `match state` — естественное
выражение автомата состояний.

### Схема выбора

```mermaid
flowchart TB
    START{"Что вы делаете?"}

    START -->|"Преобразуете коллекцию<br/>в другую коллекцию"| PIPE["Цепочка итераторов"]
    START -->|"Вычисляете одно значение<br/>из коллекции"| AGG{"Насколько сложно?"}
    START -->|"Строите несколько результатов<br/>за один проход"| LOOP["Цикл for"]
    START -->|"Автомат с вводом-выводом<br/>или побочными эффектами"| LOOP
    START -->|"Одно преобразование Option<br/>или Result и значение по умолчанию"| COMB["Комбинаторы"]

    AGG -->|"Сумма, счёт, минимум, максимум"| BUILTIN["Применяйте .sum(), .count(),<br/>.min(), .max()"]
    AGG -->|"Своё накопление"| FOLD{"В накопителе есть изменение<br/>или побочные эффекты?"}
    FOLD -->|"Нет"| FOLDF["Применяйте .fold()"]
    FOLD -->|"Да"| LOOP

    style PIPE fill:#d4efdf,stroke:#27ae60,color:#000
    style COMB fill:#d4efdf,stroke:#27ae60,color:#000
    style BUILTIN fill:#d4efdf,stroke:#27ae60,color:#000
    style FOLDF fill:#d4efdf,stroke:#27ae60,color:#000
    style LOOP fill:#fef9e7,stroke:#f1c40f,color:#000
```

### Вставка: изменяемость в области видимости

Блоки Rust — выражения. Поэтому изменение можно ограничить этапом построения, а результат
связать неизменяемым:

```rust
use rand::random;

let samples = {
    let mut buf = Vec::with_capacity(10);
    while buf.len() < 10 {
        let reading: f64 = random();
        buf.push(reading);
        if random::<u8>() % 3 == 0 { break; } // Случайный ранний выход
    }
    buf
};
// samples неизменяема: в ней от 1 до 10 элементов
```

Внутренняя `buf` изменяема только внутри блока. После выхода из блока внешняя привязка
`samples` неизменяема, и компилятор отклонит любой поздний `samples.push(...)`.

**Почему не цепочка итераторов?** Можно попробовать:

```rust
let samples: Vec<f64> = std::iter::from_fn(|| Some(random()))
    .take(10)
    .take_while(|_| random::<u8>() % 3 != 0)
    .collect();
```

Но `take_while` *исключает* элемент, не прошедший проверку. Получится от нуля до десяти
элементов вместо гарантированного «хотя бы один», как в императивном варианте. Обойти это
можно через `scan` или `chain`, но императивная версия понятнее.

**Когда изменяемость в области видимости действительно лучше:**

| Случай | Почему итераторы плохо подходят |
|---|---|
| **Сортировка с последующей заморозкой** (`sort_unstable()` и `dedup()`) | Оба возвращают `()`, цепочку не построить. В itertools есть `.sorted().dedup()` |
| **Остановка по состоянию** (условие не связано с данными) | `take_while` теряет пограничный элемент |
| **Пошаговое заполнение структуры** (поля из разных источников) | Нет единого естественного конвейера |

**Честная оценка**: для большинства задач построения коллекции предпочтительны цепочки
итераторов или [itertools](https://docs.rs/itertools). Изменяемость в области видимости
берите, когда в построении есть ветвление, ранний выход или изменение на месте. Такой
код не сводится к одному конвейеру. Настоящая ценность приёма в другом: *область изменения
может быть меньше времени жизни переменной*. Для разработчиков с опытом C++, C# и Python
это неожиданно, но это основа Rust.

---

## 8.4 Оператор `?`: где функциональное встречается с императивным

Оператор `?` — самый элегантный синтез обоих стилей. По сути это `.and_then()` вместе
с ранним возвратом:

```rust
// Эта цепочка and_then...
fn load_config() -> Result<Config, Error> {
    read_file("config.toml")
        .and_then(|contents| parse_toml(&contents))
        .and_then(|table| validate_config(table))
        .and_then(|valid| Config::from_validated(valid))
}

// ...полностью эквивалентна этой
fn load_config() -> Result<Config, Error> {
    let contents = read_file("config.toml")?;
    let table = parse_toml(&contents)?;
    let valid = validate_config(table)?;
    Config::from_validated(valid)
}
```

Обе версии выдержаны в функциональном стиле: ошибки передаются автоматически. Но версия с `?` даёт
именованные промежуточные переменные. Это важно, когда:

- Переменная `contents` нужна позже
- Нужно добавить `.context("while parsing config")?` на каждом шаге
- Вы отлаживаете и хотите видеть промежуточные значения

**Антипаттерн**: длинные цепочки `.and_then()`, когда доступен `?`. Если каждое замыкание
в цепочке имеет вид `|x| next_step(x)`, вы заново изобрели `?` без удобства чтения.

**Когда `.and_then()` ЛУЧШЕ `?`:**

```rust
// Преобразование внутри Option без раннего возврата
let port: Option<u16> = config.get("port")
    .and_then(|v| v.parse::<u16>().ok())
    .filter(|&p| p > 0 && p < 65535);
```

Здесь `?` применить нельзя: нет охватывающей функции, из которой можно вернуться.
Вы строите `Option`, а не передаёте его наверх.

---

## 8.5 Построение коллекций: `collect()` и циклы с push

`collect()` мощнее, чем кажется большинству разработчиков.

### Сбор в Result

```rust
// Императивно: разбираем список, падаем на первой ошибке
let mut numbers = Vec::new();
for s in input_strings {
    let n: i64 = s.parse().map_err(|_| Error::BadInput(s.clone()))?;
    numbers.push(n);
}

// Функционально: собираем в Result<Vec<_>, _>
let numbers: Vec<i64> = input_strings.iter()
    .map(|s| s.parse::<i64>().map_err(|_| Error::BadInput(s.clone())))
    .collect::<Result<_, _>>()?;
```

Приём `collect::<Result<Vec<_>, _>>()` работает, потому что `Result` реализует
`FromIterator`. Сбор завершается на первой ошибке `Err`, как цикл с `?`.

### Сбор в HashMap

```rust
// Императивно
let mut index = HashMap::new();
for server in fleet {
    index.insert(server.id.clone(), server);
}

// Функционально
let index: HashMap<_, _> = fleet.into_iter()
    .map(|s| (s.id.clone(), s))
    .collect();
```

### Сбор в String

```rust
// Императивно
let mut csv = String::new();
for (i, field) in fields.iter().enumerate() {
    if i > 0 { csv.push(','); }
    csv.push_str(field);
}

// Функционально
let csv = fields.join(",");

// Или для более сложного форматирования:
let csv: String = fields.iter()
    .map(|f| format!("\"{f}\""))
    .collect::<Vec<_>>()
    .join(",");
```

### Когда выигрывает цикл

`collect()` выделяет новую коллекцию. Если вы *меняете на месте*, цикл и понятнее,
и быстрее:

```rust
// Изменение на месте: лучшего функционального варианта нет
for server in &mut fleet {
    if server.needs_refresh() {
        server.refresh_telemetry()?;
    }
}
```

Функциональная версия потребовала бы `.iter_mut().for_each(|s| { ... })`: это цикл
с лишним синтаксисом.

---

## 8.6 Сопоставление с образцом как диспетчеризация

`match` в Rust — функциональная конструкция, которую большинство применяет императивно.
Вот функциональный взгляд.

### match как таблица поиска

```rust
// Императивное мышление: «проверяем каждый случай»
fn status_message(code: StatusCode) -> &'static str {
    if code == StatusCode::OK { "Success" }
    else if code == StatusCode::NOT_FOUND { "Not found" }
    else if code == StatusCode::INTERNAL { "Server error" }
    else { "Unknown" }
}

// Функциональное мышление: «отображение из области в значения»
fn status_message(code: StatusCode) -> &'static str {
    match code {
        StatusCode::OK => "Success",
        StatusCode::NOT_FOUND => "Not found",
        StatusCode::INTERNAL => "Server error",
        _ => "Unknown",
    }
}
```

Версия с `match` лучше не только стилем: компилятор проверяет полноту. Добавьте новый
вариант, и каждый `match` без его обработки станет ошибкой компиляции. Цепочка `if/else`
молча провалится в значение по умолчанию.

### match с деструктуризацией как конвейер

```rust
// Разбор команды: каждая ветвь извлекает данные и преобразует
fn execute(cmd: Command) -> Result<Response, Error> {
    match cmd {
        Command::Get { key } => db.get(&key).map(Response::Value),
        Command::Set { key, value } => db.set(key, value).map(|_| Response::Ok),
        Command::Delete { key } => db.delete(&key).map(|_| Response::Ok),
        Command::Batch(cmds) => cmds.into_iter()
            .map(execute)
            .collect::<Result<Vec<_>, _>>()
            .map(Response::Batch),
    }
}
```

Каждая ветвь — выражение, возвращающее один тип. Это сопоставление с образцом как
диспетчеризация: ветви `match` по сути таблица функций с индексом по варианту перечисления.

---

## 8.7 Цепочки методов своих типов

Функциональный стиль выходит за пределы типов стандартной библиотеки. Приём построителя
и текучие API — это функциональное программирование под другим именем:

```rust
// Это цепочка комбинаторов над своим типом
let query = QueryBuilder::new("servers")
    .filter("status", Eq, "active")
    .filter("rack", In, &["A1", "A2", "B1"])
    .order_by("temperature", Desc)
    .limit(50)
    .build();
```

**Главная мысль**: если у типа есть методы, принимающие `self` и возвращающие `Self` или
преобразованный тип, вы построили комбинатор. То же суждение о стиле применимо:

```rust
// Хорошо: цепочка уместна, каждый шаг — простое преобразование
let config = Config::default()
    .with_timeout(Duration::from_secs(30))
    .with_retries(3)
    .with_tls(true);

// Плохо: цепочка возможна, но смешивает несвязанные вещи
let result = processor
    .load_data(path)?       // Ввод-вывод
    .validate()             // Чистая функция
    .transform(rule_set)    // Чистая функция
    .save_to_disk(output)?  // Ввод-вывод
    .notify_downstream()?;  // Побочный эффект

// Лучше: отделяем чистый конвейер от ввода-вывода по краям
let data = load_data(path)?;
let processed = data.validate().transform(rule_set);
save_to_disk(output, &processed)?;
notify_downstream()?;
```

Цепочка проигрывает, когда смешивает чистые преобразования с вводом-выводом. Читающий
не может понять, какие вызовы могут отказать, у каких есть побочные эффекты и где
происходит собственно преобразование данных.

---

## 8.8 Быстродействие: разницы нет

Частое заблуждение: «функциональный стиль медленнее из-за замыканий и выделений памяти».

В Rust **цепочки итераторов компилируются в тот же машинный код, что и написанные вручную
циклы**. LLVM встраивает вызовы замыканий и убирает структуры адаптеров. Часто ассемблер
получается идентичным. Это называется *абстракцией без затрат*, и это не пожелание,
а измеренный факт.

```rust
// В сборке выпуска эти варианты дают идентичный ассемблер:

// Функционально
let sum: i64 = (0..1000).filter(|n| n % 2 == 0).map(|n| n * n).sum();

// Императивно
let mut sum: i64 = 0;
for n in 0..1000 {
    if n % 2 == 0 {
        sum += n * n;
    }
}
```

**Единственное исключение**: `.collect()` выделяет память. Если вы строите цепочку
`.map().collect().iter().map().collect()` с промежуточными коллекциями, вы платите
за выделения, которых цикл избегает. Исправление: уберите промежуточные `collect`,
соединив адаптеры, или примените цикл, если промежуточные коллекции нужны по другим причинам.

---

## 8.9 Проверка вкуса: каталог преобразований

Справочная таблица для частого случая «написал 6 строк, а есть одна»:

| Императивный приём | Функциональный аналог | Когда предпочесть функциональный |
|---|---|---|
| `if let Some(x) = opt { f(x) } else { default }` | `opt.map_or(default, f)` | Короткие выражения с обеих сторон |
| `if let Some(x) = opt { Some(g(x)) } else { None }` | `opt.map(g)` | Всегда: для этого и нужен `map` |
| `if condition { Some(x) } else { None }` | `condition.then_some(x)` | Всегда |
| `if condition { Some(compute()) } else { None }` | `condition.then(compute)` | Всегда |
| `match opt { Some(x) if pred(x) => Some(x), _ => None }` | `opt.filter(pred)` | Всегда |
| `for x in iter { if pred(x) { result.push(f(x)); } }` | `iter.filter(pred).map(f).collect()` | Когда конвейер читается с одного экрана |
| `if a.is_some() && b.is_some() { Some((a?, b?)) }` | `a.zip(b)` | Всегда: `.zip()` делает ровно это |
| `match (a, b) { (Some(x), Some(y)) => x + y, _ => 0 }` | `a.zip(b).map(\|(x,y)\| x + y).unwrap_or(0)` | По обстоятельствам: зависит от сложности |
| `iter.map(f).collect::<Vec<_>>()[0]` | `iter.map(f).next().unwrap()` | Не выделяйте Vec ради одного элемента |
| `let mut v = vec; v.sort(); v` | `{ let mut v = vec; v.sort(); v }` | В std нет `.sorted()`, см. itertools |

---

## 8.10 Антипаттерны

### Избыточная функциональность: цепочка из пяти шагов, которую никто не читает

```rust
// Это не элегантность, а головоломка.
let result = data.iter()
    .filter_map(|x| x.metadata.as_ref())
    .flat_map(|m| m.tags.iter())
    .filter(|t| t.starts_with("env:"))
    .map(|t| t.strip_prefix("env:").unwrap())
    .filter(|env| allowed_envs.contains(env))
    .map(|env| env.to_uppercase())
    .collect::<HashSet<_>>()
    .into_iter()
    .sorted()
    .collect::<Vec<_>>();
```

Когда в цепочке больше примерно четырёх адаптеров, разбейте её на именованные
промежуточные значения или вынесите помощник:

```rust
let env_tags = data.iter()
    .filter_map(|x| x.metadata.as_ref())
    .flat_map(|m| m.tags.iter());

let allowed: Vec<_> = env_tags
    .filter_map(|t| t.strip_prefix("env:"))
    .filter(|env| allowed_envs.contains(env))
    .map(|env| env.to_uppercase())
    .sorted()
    .collect();
```

### Недостаток функциональности: цикл в стиле C, для которого в Rust есть слово

```rust
// Это .any()
let mut found = false;
for item in &list {
    if item.is_expired() {
        found = true;
        break;
    }
}

// Пишите так
let found = list.iter().any(|item| item.is_expired());
```

```rust
// Это .find()
let mut target = None;
for server in &fleet {
    if server.id == target_id {
        target = Some(server);
        break;
    }
}

// Пишите так
let target = fleet.iter().find(|s| s.id == target_id);
```

```rust
// Это .all()
let mut all_healthy = true;
for server in &fleet {
    if !server.is_healthy() {
        all_healthy = false;
        break;
    }
}

// Пишите так
let all_healthy = fleet.iter().all(|s| s.is_healthy());
```

Эти методы в стандартной библиотеке есть не случайно. Выучите словарь, и приёмы станут
очевидными.

---

## Главное

> - **Option и Result — коллекции из одного элемента.** Их комбинаторы (`.map()`, `.and_then()`, `.unwrap_or_else()`, `.filter()`, `.zip()`) заменяют большую часть шаблонного кода `if let` и `match`.
> - **Применяйте `bool::then_some()`**: он заменяет `if cond { Some(x) } else { None }` во всех случаях.
> - **Цепочки итераторов выигрывают в конвейерах данных**: filter, map, collect без изменяемого состояния. Они компилируются в тот же машинный код, что и циклы.
> - **Циклы выигрывают в автоматах с несколькими результатами**: когда вы строите несколько коллекций, делаете ввод-вывод в ветвях или управляете переходом состояния.
> - **Оператор `?` берёт лучшее из двух миров**: функциональная передача ошибок с императивной читаемостью.
> - **Разбивайте цепочки после примерно четырёх адаптеров**: применяйте именованные промежуточные значения. Избыточная функциональность так же плоха, как недостаточная.
> - **Учите словарь стандартной библиотеки**: `.any()`, `.all()`, `.find()`, `.position()`, `.sum()`, `.min_by_key()`. Каждый метод заменяет цикл на несколько строк одним вызовом, раскрывающим намерение.

> **См. также:** [глава 7](ch07-closures-and-higher-order-functions.md) разбирает механику замыканий и иерархию трейтов `Fn`. [Глава 10](ch10-error-handling-patterns.md) объясняет комбинаторы ошибок. [Глава 15](ch15-crate-architecture-and-api-design.md) разбирает проектирование текучих API.

---

### Упражнение: переписать императивный код в функциональный ★★ (около 30 минут)

Перепишите функцию из императивного стиля в функциональный. Затем найдите одно место,
где функциональная версия *хуже*, и объясните почему.

```rust
fn summarize_fleet(fleet: &[Server]) -> FleetSummary {
    let mut healthy = Vec::new();
    let mut degraded = Vec::new();
    let mut failed = Vec::new();
    let mut total_power = 0.0;
    let mut max_temp = f64::NEG_INFINITY;

    for server in fleet {
        match server.health_status() {
            Health::Healthy => healthy.push(server.id.clone()),
            Health::Degraded(reason) => degraded.push((server.id.clone(), reason)),
            Health::Failed(err) => failed.push((server.id.clone(), err)),
        }
        total_power += server.power_draw();
        if server.max_temperature() > max_temp {
            max_temp = server.max_temperature();
        }
    }

    FleetSummary {
        healthy,
        degraded,
        failed,
        avg_power: total_power / fleet.len() as f64,
        max_temp,
    }
}
```

<details>
<summary>🔑 Решение</summary>

`total_power` и `max_temp` чисто переписываются в функциональном стиле:

```rust
fn summarize_fleet(fleet: &[Server]) -> FleetSummary {
    let avg_power: f64 = fleet.iter().map(|s| s.power_draw()).sum::<f64>()
        / fleet.len() as f64;

    let max_temp = fleet.iter()
        .map(|s| s.max_temperature())
        .fold(f64::NEG_INFINITY, f64::max);

    // А тройное разделение ЛУЧШЕ оставить циклом.
    // Функциональная версия потребовала бы трёх проходов
    // или неудобного fold с тремя изменяемыми накопителями.
    let mut healthy = Vec::new();
    let mut degraded = Vec::new();
    let mut failed = Vec::new();

    for server in fleet {
        match server.health_status() {
            Health::Healthy => healthy.push(server.id.clone()),
            Health::Degraded(reason) => degraded.push((server.id.clone(), reason)),
            Health::Failed(err) => failed.push((server.id.clone(), err)),
        }
    }

    FleetSummary { healthy, degraded, failed, avg_power, max_temp }
}
```

**Почему для тройного разделения лучше цикл**: функциональная версия потребовала бы
трёх проходов `.filter().collect()`, то есть трёхкратной итерации, либо `.fold()`
с тремя `mut Vec` в кортеже. Второе — тот же цикл с худшим синтаксисом. Императивный
цикл за один проход понятнее, быстрее и проще расширяется.

</details>

***
