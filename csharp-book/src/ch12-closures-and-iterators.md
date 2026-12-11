## Замыкания в Rust

> **Что вы изучите:** замыкания с захватом, учитывающим владение (`Fn`, `FnMut`, `FnOnce`), в сравнении с лямбдами C#,
> итераторы Rust как замена LINQ без затрат, ленивые и немедленные вычисления,
> а также параллельный перебор с `rayon`.
>
> **Сложность:** 🟡 Средний уровень

Замыкания в Rust похожи на лямбды и делегаты C#, но захват в них учитывает владение.

### Лямбды и делегаты C#
```csharp
// C#: лямбды захватывают по ссылке
Func<int, int> doubler = x => x * 2;
Action<string> printer = msg => Console.WriteLine(msg);

// Замыкание, захватывающее внешние переменные
int multiplier = 3;
Func<int, int> multiply = x => x * multiplier;
Console.WriteLine(multiply(5)); // 15

// LINQ широко применяет лямбды
var evens = numbers.Where(n => n % 2 == 0).ToList();
```

### Замыкания Rust
```rust
// Замыкания Rust учитывают владение
let doubler = |x: i32| x * 2;
let printer = |msg: &str| println!("{}", msg);

// Замыкание с захватом по ссылке, обычный случай для неизменяемых данных
let multiplier = 3;
let multiply = |x: i32| x * multiplier; // заимствует multiplier
println!("{}", multiply(5)); // 15
println!("{}", multiplier); // всё ещё доступна

// Замыкание с захватом перемещением
let data = vec![1, 2, 3];
let owns_data = move || {
    println!("{:?}", data); // data перемещена в замыкание
};
owns_data();
// println!("{:?}", data); // ОШИБКА: data перемещена

// Замыкания в итераторах
let numbers = vec![1, 2, 3, 4, 5];
let evens: Vec<&i32> = numbers.iter().filter(|&&n| n % 2 == 0).collect();
```

### Виды замыканий
```rust
// Fn заимствует захваченные значения неизменяемо
fn apply_fn(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

// FnMut заимствует захваченные значения изменяемо
fn apply_fn_mut(mut f: impl FnMut(i32), values: &[i32]) {
    for &v in values {
        f(v);
    }
}

// FnOnce забирает владение захваченными значениями
fn apply_fn_once(f: impl FnOnce() -> Vec<i32>) -> Vec<i32> {
    f() // вызвать можно только один раз
}

fn main() {
    // Пример Fn
    let multiplier = 3;
    let result = apply_fn(|x| x * multiplier, 5);
    
    // Пример FnMut
    let mut sum = 0;
    apply_fn_mut(|x| sum += x, &[1, 2, 3, 4, 5]);
    println!("Sum: {}", sum); // 15
    
    // Пример FnOnce
    let data = vec![1, 2, 3];
    let result = apply_fn_once(move || data); // перемещает data
}
```

***

## LINQ и итераторы Rust

### LINQ в C#
```csharp
// LINQ в C#: декларативная обработка данных
var numbers = new[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

var result = numbers
    .Where(n => n % 2 == 0)           // Отбираем чётные
    .Select(n => n * n)               // Возводим в квадрат
    .Where(n => n > 10)               // Отбираем больше 10
    .OrderByDescending(n => n)        // Сортируем по убыванию
    .Take(3)                          // Берём первые 3
    .ToList();                        // Материализуем

// LINQ со сложными объектами
var users = GetUsers();
var activeAdults = users
    .Where(u => u.IsActive && u.Age >= 18)
    .GroupBy(u => u.Department)
    .Select(g => new {
        Department = g.Key,
        Count = g.Count(),
        AverageAge = g.Average(u => u.Age)
    })
    .OrderBy(x => x.Department)
    .ToList();

// Асинхронный LINQ, с дополнительными библиотеками
var results = await users
    .ToAsyncEnumerable()
    .WhereAwait(async u => await IsActiveAsync(u.Id))
    .SelectAwait(async u => await EnrichUserAsync(u))
    .ToListAsync();
```

### Итераторы Rust
```rust
// Итераторы Rust: ленивые абстракции нулевой стоимости
let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let result: Vec<i32> = numbers
    .iter()
    .filter(|&&n| n % 2 == 0)        // Отбираем чётные
    .map(|&n| n * n)                 // Возводим в квадрат
    .filter(|&n| n > 10)             // Отбираем больше 10
    .collect::<Vec<_>>()             // Собираем в Vec
    .into_iter()
    .rev()                           // Меняем порядок перебора
    .take(3)                         // Берём первые 3
    .collect();                      // Материализуем

// Сложные цепочки итераторов
use std::collections::HashMap;

#[derive(Debug, Clone)]
struct User {
    name: String,
    age: u32,
    department: String,
    is_active: bool,
}

fn process_users(users: Vec<User>) -> HashMap<String, (usize, f64)> {
    users
        .into_iter()
        .filter(|u| u.is_active && u.age >= 18)
        .fold(HashMap::new(), |mut acc, user| {
            let entry = acc.entry(user.department.clone()).or_insert((0, 0.0));
            entry.0 += 1;  // число сотрудников
            entry.1 += user.age as f64;  // сумма возрастов
            acc
        })
        .into_iter()
        .map(|(dept, (count, sum))| (dept, (count, sum / count as f64)))  // среднее
        .collect()
}

// Параллельная обработка через rayon
use rayon::prelude::*;

fn parallel_processing(numbers: Vec<i32>) -> Vec<i32> {
    numbers
        .par_iter()                  // Параллельный итератор
        .filter(|&&n| n % 2 == 0)
        .map(|&n| expensive_computation(n))
        .collect()
}

fn expensive_computation(n: i32) -> i32 {
    // Имитируем тяжёлое вычисление
    (0..1000).fold(n, |acc, _| acc + 1)
}
```

```mermaid
graph TD
    subgraph "Свойства LINQ в C#"
        CS_LINQ["Выражение LINQ"]
        CS_EAGER["Часто немедленные вычисления<br/>(ToList(), ToArray())"]
        CS_REFLECTION["[ERROR] Иногда рефлексия при работе<br/>Деревья выражений"]
        CS_ALLOCATIONS["[ERROR] Промежуточные коллекции<br/>Давление на сборщик мусора"]
        CS_ASYNC["[OK] Поддержка асинхронности<br/>с дополнительными библиотеками"]
        CS_SQL["[OK] Интеграция с LINQ to SQL и EF"]
        
        CS_LINQ --> CS_EAGER
        CS_LINQ --> CS_REFLECTION
        CS_LINQ --> CS_ALLOCATIONS
        CS_LINQ --> CS_ASYNC
        CS_LINQ --> CS_SQL
    end
    
    subgraph "Свойства итераторов Rust"
        RUST_ITER["Цепочка итераторов"]
        RUST_LAZY["[OK] Ленивые вычисления<br/>Работа только в .collect()"]
        RUST_ZERO["[OK] Абстракции нулевой стоимости<br/>Компилируются в оптимальные циклы"]
        RUST_NO_ALLOC["[OK] Промежуточных выделений нет<br/>Обработка на стеке"]
        RUST_PARALLEL["[OK] Простое распараллеливание<br/>крейт rayon"]
        RUST_FUNCTIONAL["[OK] Функциональный стиль<br/>Неизменяемость по умолчанию"]
        
        RUST_ITER --> RUST_LAZY
        RUST_ITER --> RUST_ZERO
        RUST_ITER --> RUST_NO_ALLOC
        RUST_ITER --> RUST_PARALLEL
        RUST_ITER --> RUST_FUNCTIONAL
    end
    
    subgraph "Сравнение производительности"
        CS_PERF["Производительность LINQ в C#<br/>[ERROR] Накладные расходы выделения<br/>[ERROR] Виртуальная диспетчеризация<br/>[OK] Достаточно для большинства задач"]
        RUST_PERF["Производительность итераторов Rust<br/>[OK] Скорость ручной оптимизации<br/>[OK] Выделений нет<br/>[OK] Оптимизация при компиляции"]
    end
    
    style CS_REFLECTION fill:#ffcdd2,color:#000
    style CS_ALLOCATIONS fill:#fff3e0,color:#000
    style RUST_ZERO fill:#c8e6c9,color:#000
    style RUST_LAZY fill:#c8e6c9,color:#000
    style RUST_NO_ALLOC fill:#c8e6c9,color:#000
    style CS_PERF fill:#fff3e0,color:#000
    style RUST_PERF fill:#c8e6c9,color:#000
```

***

<details>
<summary><strong>🏋️ Упражнение: перевод LINQ в итераторы</strong> (нажмите, чтобы раскрыть)</summary>

**Задача**: переведите эту цепочку LINQ на C# в идиоматичные итераторы Rust.

```csharp
// C#: переведите на Rust
record Employee(string Name, string Dept, int Salary);

var result = employees
    .Where(e => e.Salary > 50_000)
    .GroupBy(e => e.Dept)
    .Select(g => new {
        Department = g.Key,
        Count = g.Count(),
        AvgSalary = g.Average(e => e.Salary)
    })
    .OrderByDescending(x => x.AvgSalary)
    .ToList();
```

<details>
<summary>🔑 Решение</summary>

```rust
use std::collections::HashMap;

struct Employee { name: String, dept: String, salary: u32 }

#[derive(Debug)]
struct DeptStats { department: String, count: usize, avg_salary: f64 }

fn department_stats(employees: &[Employee]) -> Vec<DeptStats> {
    let mut by_dept: HashMap<&str, Vec<u32>> = HashMap::new();
    for e in employees.iter().filter(|e| e.salary > 50_000) {
        by_dept.entry(&e.dept).or_default().push(e.salary);
    }

    let mut stats: Vec<DeptStats> = by_dept
        .into_iter()
        .map(|(dept, salaries)| {
            let count = salaries.len();
            let avg = salaries.iter().sum::<u32>() as f64 / count as f64;
            DeptStats { department: dept.to_string(), count, avg_salary: avg }
        })
        .collect();

    stats.sort_by(|a, b| b.avg_salary.partial_cmp(&a.avg_salary).unwrap());
    stats
}
```

**Главное**:
- Встроенного `group_by` у итераторов Rust нет: обычный приём это `HashMap` и `fold` или цикл
- Крейт `itertools` добавляет `.group_by()` для синтаксиса ближе к LINQ
- Цепочки итераторов ничего не стоят: компилятор превращает их в простые циклы

</details>
</details>


<!-- ch12.0a: itertools, мощные операции LINQ -->
## itertools: недостающие операции LINQ

Стандартные итераторы Rust покрывают `map`, `filter`, `fold`, `take` и `collect`. Но разработчик
на C#, привыкший к `GroupBy`, `Zip`, `Chunk`, `SelectMany` и `Distinct`, сразу заметит пробелы.
Их закрывает крейт **`itertools`**.

```toml
# Cargo.toml
[dependencies]
itertools = "0.12"
```

### Сравнение: LINQ и itertools

```csharp
// C#: GroupBy
var byDept = employees.GroupBy(e => e.Department)
    .Select(g => new { Dept = g.Key, Count = g.Count() });

// C#: Chunk, разбиение на пачки
var batches = items.Chunk(100);  // IEnumerable<T[]>

// C#: Distinct и DistinctBy
var unique = users.DistinctBy(u => u.Email);

// C#: SelectMany, разворачивание
var allTags = posts.SelectMany(p => p.Tags);

// C#: Zip
var pairs = names.Zip(scores, (n, s) => new { Name = n, Score = s });

// C#: скользящее окно
var windows = data.Zip(data.Skip(1), data.Skip(2))
    .Select(triple => (triple.First + triple.Second + triple.Third) / 3.0);
```

```rust
use itertools::Itertools;

// Rust: group_by, нужен отсортированный вход
let by_dept = employees.iter()
    .sorted_by_key(|e| &e.department)
    .group_by(|e| &e.department);
for (dept, group) in &by_dept {
    println!("{}: {} employees", dept, group.count());
}

// Rust: chunks, разбиение на пачки
let batches = items.iter().chunks(100);
for batch in &batches {
    process_batch(batch.collect::<Vec<_>>());
}

// Rust: unique и unique_by
let unique: Vec<_> = users.iter().unique_by(|u| &u.email).collect();

// Rust: flat_map, аналог SelectMany, есть в стандартной библиотеке
let all_tags: Vec<&str> = posts.iter().flat_map(|p| &p.tags).collect();

// Rust: zip, есть в стандартной библиотеке
let pairs: Vec<_> = names.iter().zip(scores.iter()).collect();

// Rust: tuple_windows, скользящее окно
let moving_avg: Vec<f64> = data.iter()
    .tuple_windows::<(_, _, _)>()
    .map(|(a, b, c)| (*a + *b + *c) as f64 / 3.0)
    .collect();
```

### Краткий справочник itertools

| Метод LINQ | Аналог в itertools | Замечания |
|------------|---------------------|-------|
| `GroupBy(key)` | `.sorted_by_key().group_by()` | Требует отсортированный вход, в отличие от LINQ |
| `Chunk(n)` | `.chunks(n)` | Возвращает итератор итераторов |
| `Distinct()` | `.unique()` | Требует `Eq` и `Hash` |
| `DistinctBy(key)` | `.unique_by(key)` | |
| `SelectMany()` | `.flat_map()` | Есть в стандартной библиотеке |
| `Zip()` | `.zip()` | Есть в стандартной библиотеке |
| `Aggregate()` | `.fold()` | Есть в стандартной библиотеке |
| `Any()` и `All()` | `.any()` и `.all()` | Есть в стандартной библиотеке |
| `First()` и `Last()` | `.next()` и `.last()` | Есть в стандартной библиотеке |
| `Skip(n)` и `Take(n)` | `.skip(n)` и `.take(n)` | Есть в стандартной библиотеке |
| `OrderBy()` | `.sorted()` и `.sorted_by()` | Из `itertools`, в стандартной библиотеке нет |
| `ThenBy()` | `.sorted_by(\|a,b\| a.x.cmp(&b.x).then(a.y.cmp(&b.y)))` | Цепочка `Ordering::then` |
| `Intersect()` | пересечение `HashSet` | Прямого метода итератора нет |
| `Concat()` | `.chain()` | Есть в стандартной библиотеке |
| Скользящее окно | `.tuple_windows()` | Кортежи фиксированного размера |
| Декартово произведение | `.cartesian_product()` | Из `itertools` |
| Чередование | `.interleave()` | Из `itertools` |
| Перестановки | `.permutations(k)` | Из `itertools` |

### Практический пример: конвейер разбора журнала

```rust
use itertools::Itertools;
use std::collections::HashMap;

#[derive(Debug)]
struct LogEntry { level: String, module: String, message: String }

fn analyze_logs(entries: &[LogEntry]) {
    // Пять самых шумных модулей, как GroupBy с OrderByDescending и Take в LINQ
    let noisy: Vec<_> = entries.iter()
        .into_group_map_by(|e| &e.module) // itertools: сразу группирует в HashMap
        .into_iter()
        .sorted_by(|a, b| b.1.len().cmp(&a.1.len()))
        .take(5)
        .collect();

    for (module, entries) in &noisy {
        println!("{}: {} entries", module, entries.len());
    }

    // Доля ошибок на окно в 100 записей, скользящее окно
    let error_rates: Vec<f64> = entries.iter()
        .map(|e| if e.level == "ERROR" { 1.0 } else { 0.0 })
        .collect::<Vec<_>>()
        .windows(100)  // метод срезов из стандартной библиотеки
        .map(|w| w.iter().sum::<f64>() / 100.0)
        .collect();

    // Убираем подряд идущие одинаковые сообщения
    let deduped: Vec<_> = entries.iter().dedup_by(|a, b| a.message == b.message).collect();
    println!("Deduped {} → {} entries", entries.len(), deduped.len());
}
```

***
