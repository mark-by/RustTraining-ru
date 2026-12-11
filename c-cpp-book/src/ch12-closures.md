## Замыкания в Rust

> **Что вы изучите:** замыкания как анонимные функции, три трейта захвата (`Fn`, `FnMut`, `FnOnce`), замыкания с `move` и сравнение замыканий Rust с лямбдами C++: захват анализируется автоматически, а не задаётся вручную через `[&]` и `[=]`.

- Замыкания это анонимные функции, которые могут захватывать окружение
    - Аналог в C++: лямбды, `[&](int x) { return x + 1; }`
    - Главное отличие: у замыканий Rust **три** трейта захвата, `Fn`, `FnMut` и `FnOnce`, и компилятор выбирает нужный сам
    - Режимы захвата C++, `[=]`, `[&]` и `[this]`, задают вручную, и в них легко ошибиться, например получить висячую ссылку при `[&]`
    - Проверка заимствований Rust не даёт висячим захватам появиться при компиляции
- Замыкание узнаётся по символу `||`. Параметры стоят внутри `||`, типы можно выводить
- Замыкания часто применяют вместе с итераторами, это следующая тема
```rust
fn add_one(x: u32) -> u32 {
    x + 1
}
fn main() {
    let add_one_v1 = |x : u32| {x + 1}; // Тип указан явно
    let add_one_v2 = |x| {x + 1};   // Тип выводится из места вызова
    let add_one_v3 = |x| x+1;   // Допустимо для функций из одной строки
    println!("{} {} {} {}", add_one(42), add_one_v1(42), add_one_v2(42), add_one_v3(42) );
}
```


# Упражнение: замыкания и захват

🟡 **Средний уровень**

- Создайте замыкание, которое захватывает `String` из внешней области и дописывает в него текст. Подсказка: примените `move`
- Создайте вектор замыканий `Vec<Box<dyn Fn(i32) -> i32>>` с замыканиями, которые прибавляют 1, умножают на 2 и возводят в квадрат. Переберите вектор и примените каждое замыкание к числу 5

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
fn main() {
    // Часть 1. Замыкание, которое захватывает String и дописывает в него
    let mut greeting = String::from("Hello");
    let mut append = |suffix: &str| {
        greeting.push_str(suffix);
    };
    append(", world");
    append("!");
    println!("{greeting}");  // "Hello, world!"

    // Часть 2. Вектор замыканий
    let operations: Vec<Box<dyn Fn(i32) -> i32>> = vec![
        Box::new(|x| x + 1),      // прибавить 1
        Box::new(|x| x * 2),      // умножить на 2
        Box::new(|x| x * x),      // возвести в квадрат
    ];

    let input = 5;
    for (i, op) in operations.iter().enumerate() {
        println!("Operation {i} on {input}: {}", op(input));
    }
}
// Вывод:
// Hello, world!
// Operation 0 on 5: 6
// Operation 1 on 5: 10
// Operation 2 on 5: 25
```

</details>

# Итераторы в Rust
- Итераторы это одна из самых мощных возможностей Rust. Они дают очень удобные методы для работы с коллекциями: отбор через ```filter()```, преобразование через ```map()```, отбор вместе с преобразованием через ```filter_map()```, поиск через ```find()``` и многое другое
- В примере ниже ```|&x| *x >= 42``` это замыкание, выполняющее сравнение. Запись ```|x| println!("{x}")``` это другое замыкание
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    for x in &a {
        if *x >= 42 {
            println!("{x}");
        }
    }
    // То же самое
    a.iter().filter(|&x| *x >= 42).for_each(|x| println!("{x}"))
}
```

# Итераторы в Rust
- Важное свойство итераторов: большинство из них ```ленивы```, то есть ничего не делают до вычисления. Например, ```a.iter().filter(|&x| *x >= 42);``` не сделал бы *ничего* без ```for_each```. Компилятор Rust выдаёт явное предупреждение в такой ситуации
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    // Прибавляем к каждому элементу единицу и печатаем
    let _ = a.iter().map(|x|x + 1).for_each(|x|println!("{x}"));
    let found = a.iter().find(|&x|*x == 42);
    println!("{found:?}");
    // Считаем элементы
    let count = a.iter().count();
    println!("{count}");
}
```

# Итераторы в Rust
- Метод ```collect()``` собирает результаты в отдельную коллекцию
    - Запись ```_``` в ```Vec<_>``` работает как образец по умолчанию для типа, который возвращает ```map```. Например, ```map``` может вернуть даже ```String```
```rust
fn main() {
    let a = [0, 1, 2, 3, 42, 43];
    let squared_a : Vec<_> = a.iter().map(|x|x*x).collect();
    for x in &squared_a {
        println!("{x}");
    }
    let squared_a_strings : Vec<_> = a.iter().map(|x|(x*x).to_string()).collect();
    // Здесь лежат строковые представления
    for x in &squared_a_strings {
        println!("{x}");
    }
}
```

# Упражнение: итераторы Rust

🟢 **Для начала**
- Создайте массив целых с чётными и нечётными элементами. Переберите массив и разложите элементы в два вектора: чётные и нечётные
- Можно ли сделать это за один проход? Подсказка: примените ```partition()```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
fn main() {
    let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    // Вариант 1. Ручной перебор
    let mut evens = Vec::new();
    let mut odds = Vec::new();
    for n in numbers {
        if n % 2 == 0 {
            evens.push(n);
        } else {
            odds.push(n);
        }
    }
    println!("Evens: {evens:?}");
    println!("Odds:  {odds:?}");

    // Вариант 2. Один проход через partition()
    let (evens, odds): (Vec<i32>, Vec<i32>) = numbers
        .into_iter()
        .partition(|n| *n % 2 == 0);
    println!("Evens (partition): {evens:?}");
    println!("Odds  (partition): {odds:?}");
}
// Вывод:
// Evens: [2, 4, 6, 8, 10]
// Odds:  [1, 3, 5, 7, 9]
// Evens (partition): [2, 4, 6, 8, 10]
// Odds  (partition): [1, 3, 5, 7, 9]
```

</details>

> **Рабочие приёмы**: смотрите [Как разбирать пирамиды проверок через замыкания](ch17-3-collapsing-assignment-pyramids.md#как-разбирать-пирамиды-проверок-через-замыкания) о настоящих цепочках итераторов (`.map().collect()`, `.filter().collect()`, `.find_map()`) из рабочего кода на Rust.

### Мощные средства итераторов: методы вместо циклов C++

Эти адаптеры итераторов *широко* применяют в рабочем коде на Rust. В C++ есть
`<algorithm>` и диапазоны C++20, но цепочки итераторов Rust лучше складываются
и применяются чаще.

#### `enumerate`: индекс и значение вместо `for (int i = 0; ...)`

```rust
let sensors = vec!["temp0", "temp1", "temp2"];
for (idx, name) in sensors.iter().enumerate() {
    println!("Sensor {idx}: {name}");
}
// Sensor 0: temp0
// Sensor 1: temp1
// Sensor 2: temp2
```

Аналог в C++: `for (size_t i = 0; i < sensors.size(); ++i) { auto& name = sensors[i]; ... }`

#### `zip`: пары элементов двух итераторов вместо циклов с общим индексом

```rust
let names = ["gpu0", "gpu1", "gpu2"];
let temps = [72.5, 68.0, 75.3];

let report: Vec<String> = names.iter()
    .zip(temps.iter())
    .map(|(name, temp)| format!("{name}: {temp}°C"))
    .collect();
println!("{report:?}");
// ["gpu0: 72.5°C", "gpu1: 68.0°C", "gpu2: 75.3°C"]

// Останавливается на коротком итераторе: выйти за границы нельзя
```

Аналог в C++: `for (size_t i = 0; i < std::min(names.size(), temps.size()); ++i) { ... }`

#### `flat_map`: преобразование и разворачивание вложенных коллекций

```rust
// У каждого GPU несколько BDF PCIe; собираем все BDF всех GPU
let gpu_bdfs = vec![
    vec!["0000:01:00.0", "0000:02:00.0"],
    vec!["0000:41:00.0"],
    vec!["0000:81:00.0", "0000:82:00.0"],
];

let all_bdfs: Vec<&str> = gpu_bdfs.iter()
    .flat_map(|bdfs| bdfs.iter().copied())
    .collect();
println!("{all_bdfs:?}");
// ["0000:01:00.0", "0000:02:00.0", "0000:41:00.0", "0000:81:00.0", "0000:82:00.0"]
```

Аналог в C++: вложенный цикл `for` с записью в один вектор.

#### `chain`: соединение двух итераторов

```rust
let critical_gpus = vec!["gpu0", "gpu3"];
let warning_gpus = vec!["gpu1", "gpu5"];

// Обрабатываем все помеченные GPU, сначала критические
for gpu in critical_gpus.iter().chain(warning_gpus.iter()) {
    println!("Flagged: {gpu}");
}
```

#### `windows` и `chunks`: скользящие и фиксированные виды на срез

```rust
let temps = [70, 72, 75, 73, 71, 68, 65];

// windows(3): скользящее окно размера 3, ищем тенденцию
let rising = temps.windows(3)
    .any(|w| w[0] < w[1] && w[1] < w[2]);
println!("Rising trend detected: {rising}"); // true, 70 < 72 < 75

// chunks(2): группы фиксированного размера, обработка парами
for pair in temps.chunks(2) {
    println!("Pair: {pair:?}");
}
// Pair: [70, 72]
// Pair: [75, 73]
// Pair: [71, 68]
// Pair: [65]       ← последняя группа может быть меньше
```

Аналог в C++: ручная арифметика индексов с `i` и `i+1` или `i+2`.

#### `fold`: накопление в одно значение вместо `std::accumulate`

```rust
let errors = vec![
    ("gpu0", 3u32),
    ("gpu1", 0),
    ("gpu2", 7),
    ("gpu3", 1),
];

// Считаем общее число ошибок и строим сводку за один проход
let (total, summary) = errors.iter().fold(
    (0u32, String::new()),
    |(count, mut s), (name, errs)| {
        if *errs > 0 {
            s.push_str(&format!("{name}:{errs} "));
        }
        (count + errs, s)
    },
);
println!("Total errors: {total}, details: {summary}");
// Total errors: 11, details: gpu0:3 gpu2:7 gpu3:1
```

#### `scan`: преобразование с состоянием, накопительный итог и разности

```rust
let readings = [100, 105, 103, 110, 108];

// Считаем разности между соседними показаниями
let deltas: Vec<i32> = readings.iter()
    .scan(None::<i32>, |prev, &val| {
        let delta = prev.map(|p| val - p);
        *prev = Some(val);
        Some(delta)
    })
    .flatten()  // Убираем начальное None
    .collect();
println!("Deltas: {deltas:?}"); // [5, -2, 7, -2]
```

#### Краткий справочник: цикл C++ и итератор Rust

| **Приём C++** | **Итератор Rust** | **Пример** |
|----------------|------------------|------------|
| `for (int i = 0; i < v.size(); i++)` | `.enumerate()` | `v.iter().enumerate()` |
| Параллельный перебор с индексом | `.zip()` | `a.iter().zip(b.iter())` |
| Вложенный цикл в плоский результат | `.flat_map()` | `vecs.iter().flat_map(\|v\| v.iter())` |
| Соединение двух контейнеров | `.chain()` | `a.iter().chain(b.iter())` |
| Скользящее окно `v[i..i+n]` | `.windows(n)` | `v.windows(3)` |
| Обработка группами фиксированного размера | `.chunks(n)` | `v.chunks(4)` |
| `std::accumulate` и ручной накопитель | `.fold()` | `.fold(init, \|acc, x\| ...)` |
| Накопительный итог и отслеживание разностей | `.scan()` | `.scan(state, \|s, x\| ...)` |
| `while (it != end && count < n) { ++it; ++count; }` | `.take(n)` | `.iter().take(5)` |
| `while (it != end && !pred(*it)) { ++it; }` | `.skip_while()` | `.skip_while(\|x\| x < &threshold)` |
| `std::any_of` | `.any()` | `.iter().any(\|x\| x > &limit)` |
| `std::all_of` | `.all()` | `.iter().all(\|x\| x.is_valid())` |
| `std::none_of` | `!.any()` | `!iter.any(\|x\| x.failed())` |
| `std::count_if` | `.filter().count()` | `.filter(\|x\| x > &0).count()` |
| `std::min_element` и `std::max_element` | `.min()` и `.max()` | `.iter().max()` даёт `Option<&T>` |
| `std::unique` | `.dedup()` по отсортированным | `v.dedup()` на месте в `Vec` |

### Упражнение: цепочки итераторов

Даны данные датчиков как `Vec<(String, f64)>` с парой «имя, температура». Напишите
**одну цепочку итераторов**, которая:
1. Отбирает датчики с температурой выше 80.0
2. Сортирует их по температуре по убыванию
3. Форматирует каждый как `"{name}: {temp}°C [ALARM]"`
4. Собирает результат в `Vec<String>`

Подсказка: перед `.sort_by()` нужен `.collect()`, потому что сортировка требует `Vec`.

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
fn alarm_report(sensors: &[(String, f64)]) -> Vec<String> {
    let mut hot: Vec<_> = sensors.iter()
        .filter(|(_, temp)| *temp > 80.0)
        .collect();
    hot.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap());
    hot.iter()
        .map(|(name, temp)| format!("{name}: {temp}°C [ALARM]"))
        .collect()
}

fn main() {
    let sensors = vec![
        ("gpu0".to_string(), 72.5),
        ("gpu1".to_string(), 85.3),
        ("gpu2".to_string(), 91.0),
        ("gpu3".to_string(), 78.0),
        ("gpu4".to_string(), 88.7),
    ];
    for line in alarm_report(&sensors) {
        println!("{line}");
    }
}
// Вывод:
// gpu2: 91°C [ALARM]
// gpu4: 88.7°C [ALARM]
// gpu1: 85.3°C [ALARM]
```

</details>

----

# Итераторы в Rust
- Трейт ```Iterator``` применяют, чтобы реализовать перебор для своих типов, см. https://doc.rust-lang.org/std/iter/trait.IntoIterator.html
    - В примере реализуем итератор для последовательности Фибоначчи. Она начинается с 1, 1, 2, ..., а каждое следующее число это сумма двух предыдущих
    - ```Ассоциированный тип``` в ```Iterator```, то есть ```type Item = u32;```, задаёт тип, который выдаёт наш итератор, в примере ```u32```
    - Метод ```next()``` содержит логику итератора. Здесь всё состояние хранится в структуре ```Fibonacci```
    - Можно было реализовать и трейт ```IntoIterator```, чтобы получить метод ```into_iter()``` для более специализированных итераторов
    - [▶ Попробуйте в Rust Playground](https://play.rust-lang.org/)
