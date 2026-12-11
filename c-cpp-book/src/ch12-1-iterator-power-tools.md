## Справочник по мощным средствам итераторов

> **Что вы изучите:** продвинутые комбинаторы итераторов сверх `filter`, `map` и `collect`: `enumerate`, `zip`, `chain`, `flat_map`, `scan`, `windows` и `chunks`. Нужны, чтобы заменить циклы C с ручными индексами на безопасные и выразительные итераторы Rust.

Базовая цепочка `filter`, `map` и `collect` покрывает много случаев, но библиотека итераторов
Rust гораздо богаче. В этом разделе средства, к которым обращаются ежедневно, особенно при
переносе циклов C с ручным отслеживанием индексов, накоплением результатов и обработкой
данных блоками фиксированного размера.

### Краткая справочная таблица

| Метод | Аналог в C | Что делает | Возвращает |
|--------|-------------|-------------|---------|
| `enumerate()` | `for (int i=0; ...)` | Сопоставляет каждому элементу его индекс | `(usize, T)` |
| `zip(other)` | Параллельные массивы с одним индексом | Соединяет элементы двух итераторов в пары | `(A, B)` |
| `chain(other)` | Обработка массива1, затем массива2 | Соединяет два итератора | `T` |
| `flat_map(f)` | Вложенные циклы | Преобразует и разворачивает на один уровень | `U` |
| `windows(n)` | `for (int i=0; i<len-n+1; i++) &arr[i..i+n]` | Перекрывающиеся срезы размера `n` | `&[T]` |
| `chunks(n)` | Обработка по `n` элементов | Неперекрывающиеся срезы размера `n` | `&[T]` |
| `fold(init, f)` | `int acc = init; for (...) acc = f(acc, x);` | Сводит к одному значению | `Acc` |
| `scan(init, f)` | Накопитель с выдачей | Как `fold`, но выдаёт промежуточные результаты | `Option<B>` |
| `take(n)` и `skip(n)` | Начать цикл со смещения или ограничить | Первые `n` или пропуск первых `n` элементов | `T` |
| `take_while(f)` и `skip_while(f)` | `while (pred) {...}` | Брать или пропускать, пока условие истинно | `T` |
| `peekable()` | Загляд вперёд через `arr[i+1]` | Позволяет `.peek()` без расхода элемента | `T` |
| `step_by(n)` | `for (i=0; i<len; i+=n)` | Берёт каждый `n`-й элемент | `T` |
| `unzip()` | Разделение параллельных массивов | Раскладывает пары в две коллекции | `(A, B)` |
| `sum()` и `product()` | Накопление суммы или произведения | Сводит через `+` или `*` | `T` |
| `min()` и `max()` | Поиск крайних значений | Возвращает `Option<T>` | `Option<T>` |
| `any(f)` и `all(f)` | `bool found = false; for (...) ...` | Логический поиск с обрывом | `bool` |
| `position(f)` | `for (i=0; ...) if (pred) return i;` | Индекс первого совпадения | `Option<usize>` |

### `enumerate`: индекс и значение вместо цикла с индексом

```rust
fn main() {
    let sensors = ["GPU_TEMP", "CPU_TEMP", "FAN_RPM", "PSU_WATT"];

    // В стиле C: for (int i = 0; i < 4; i++) printf("[%d] %s\n", i, sensors[i]);
    for (i, name) in sensors.iter().enumerate() {
        println!("[{i}] {name}");
    }

    // Индекс конкретного датчика
    let gpu_idx = sensors.iter().position(|&s| s == "GPU_TEMP");
    println!("GPU sensor at index: {gpu_idx:?}");  // Some(0)
}
```

### `zip`: параллельный перебор вместо циклов по параллельным массивам

```rust
fn main() {
    let names = ["accel_diag", "nic_diag", "cpu_diag"];
    let statuses = [true, false, true];
    let durations_ms = [1200, 850, 3400];

    // В C: for (int i=0; i<3; i++) printf("%s: %s (%d ms)\n", names[i], ...);
    for ((name, passed), ms) in names.iter().zip(&statuses).zip(&durations_ms) {
        let status = if *passed { "PASS" } else { "FAIL" };
        println!("{name}: {status} ({ms} ms)");
    }
}
```

### `chain`: соединение итераторов

```rust
fn main() {
    let critical = vec!["ECC error", "Thermal shutdown"];
    let warnings = vec!["Link degraded", "Fan slow"];

    // Обрабатываем все события по порядку важности
    let all_events: Vec<_> = critical.iter().chain(warnings.iter()).collect();
    println!("{all_events:?}");
    // ["ECC error", "Thermal shutdown", "Link degraded", "Fan slow"]
}
```

### `flat_map`: разворачивание вложенных результатов

```rust
fn main() {
    let lines = vec!["gpu:42:ok", "nic:99:fail", "cpu:7:ok"];

    // Извлекаем все числа из строк с разделителем-двоеточием
    let numbers: Vec<u32> = lines.iter()
        .flat_map(|line| line.split(':'))
        .filter_map(|token| token.parse::<u32>().ok())
        .collect();
    println!("{numbers:?}");  // [42, 99, 7]
}
```

### `windows` и `chunks`: скользящие и фиксированные группы

```rust
fn main() {
    let temps = [65, 68, 72, 71, 75, 80, 78, 76];

    // windows(3): перекрывающиеся группы по 3, как скользящее среднее
    // В C: for (int i = 0; i <= len-3; i++) avg(arr[i], arr[i+1], arr[i+2]);
    let moving_avg: Vec<f64> = temps.windows(3)
        .map(|w| w.iter().sum::<i32>() as f64 / 3.0)
        .collect();
    println!("Moving avg: {moving_avg:.1?}");

    // chunks(2): неперекрывающиеся группы по 2
    // В C: for (int i = 0; i < len; i += 2) process(arr[i], arr[i+1]);
    for pair in temps.chunks(2) {
        println!("Chunk: {pair:?}");
    }

    // chunks_exact(2): то же, но паникует при наличии остатка
    // Остаток доступен через .remainder()
}
```

### `fold` и `scan`: накопление

```rust
fn main() {
    let values = [10, 20, 30, 40, 50];

    // fold: один итоговый результат, как цикл с накопителем в C
    let sum = values.iter().fold(0, |acc, &x| acc + x);
    println!("Sum: {sum}");  // 150

    // Собираем строку через fold
    let csv = values.iter()
        .fold(String::new(), |acc, x| {
            if acc.is_empty() { format!("{x}") }
            else { format!("{acc},{x}") }
        });
    println!("CSV: {csv}");  // "10,20,30,40,50"

    // scan: как fold, но выдаёт промежуточные результаты
    let running_sum: Vec<i32> = values.iter()
        .scan(0, |state, &x| {
            *state += x;
            Some(*state)
        })
        .collect();
    println!("Running sum: {running_sum:?}");  // [10, 30, 60, 100, 150]
}
```

### Упражнение: конвейер данных датчиков

Даны сырые показания датчиков, по одному в строке, в формате `"sensor_name:value:unit"`.
Напишите конвейер итераторов, который:
1. Разбирает каждую строку в `(name, f64, unit)`
2. Отбрасывает показания ниже порога
3. Группирует по имени датчика через `fold` в `HashMap`
4. Печатает среднее показание по каждому датчику

```rust
// Начальный код
fn main() {
    let raw_data = vec![
        "gpu_temp:72.5:C",
        "cpu_temp:65.0:C",
        "gpu_temp:74.2:C",
        "fan_rpm:1200.0:RPM",
        "cpu_temp:63.8:C",
        "gpu_temp:80.1:C",
        "fan_rpm:1150.0:RPM",
    ];
    let threshold = 70.0;
    // TODO: разберите строки, отбросьте значения ниже threshold,
    // сгруппируйте по имени и посчитайте средние
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use std::collections::HashMap;

fn main() {
    let raw_data = vec![
        "gpu_temp:72.5:C",
        "cpu_temp:65.0:C",
        "gpu_temp:74.2:C",
        "fan_rpm:1200.0:RPM",
        "cpu_temp:63.8:C",
        "gpu_temp:80.1:C",
        "fan_rpm:1150.0:RPM",
    ];
    let threshold = 70.0;

    // Разбор, отбор, группировка, среднее
    let grouped = raw_data.iter()
        .filter_map(|line| {
            let parts: Vec<&str> = line.splitn(3, ':').collect();
            if parts.len() == 3 {
                let value: f64 = parts[1].parse().ok()?;
                Some((parts[0], value, parts[2]))
            } else {
                None
            }
        })
        .filter(|(_, value, _)| *value >= threshold)
        .fold(HashMap::<&str, Vec<f64>>::new(), |mut acc, (name, value, _)| {
            acc.entry(name).or_default().push(value);
            acc
        });

    for (name, values) in &grouped {
        let avg = values.iter().sum::<f64>() / values.len() as f64;
        println!("{name}: avg={avg:.1} ({} readings)", values.len());
    }
}
// Вывод, порядок может меняться:
// gpu_temp: avg=75.6 (3 readings)
// fan_rpm: avg=1175.0 (2 readings)
```

</details>


# Итераторы в Rust
- Трейт ```Iterator``` применяют, чтобы реализовать перебор для своих типов, см. https://doc.rust-lang.org/std/iter/trait.IntoIterator.html
    - В примере реализуем итератор для последовательности Фибоначчи. Она начинается с 1, 1, 2, ..., а каждое следующее число это сумма двух предыдущих
    - ```Ассоциированный тип``` в ```Iterator```, то есть ```type Item = u32;```, задаёт тип, который выдаёт наш итератор, в примере ```u32```
    - Метод ```next()``` содержит логику итератора. Здесь всё состояние хранится в структуре ```Fibonacci```
    - Можно было реализовать и трейт ```IntoIterator```, чтобы получить метод ```into_iter()``` для более специализированных итераторов
    - https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=ab367dc2611e1b5a0bf98f1185b38f3f
