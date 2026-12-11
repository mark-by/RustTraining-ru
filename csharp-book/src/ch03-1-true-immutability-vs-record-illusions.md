## Настоящая неизменяемость и иллюзии записей

> **Что вы изучите:** почему записи `record` в C# не являются по-настоящему неизменяемыми (изменяемые поля, обход через рефлексию),
> как Rust обеспечивает настоящую неизменяемость при компиляции и когда применять приёмы внутренней изменяемости.
>
> **Сложность:** 🟡 Средний уровень

### Записи C#: театр неизменяемости
```csharp
// Записи C# выглядят неизменяемыми, но у них есть лазейки
public record Person(string Name, int Age, List<string> Hobbies);

var person = new Person("John", 30, new List<string> { "reading" });

// Всё это «выглядит» как создание новых экземпляров:
var older = person with { Age = 31 };  // Новая запись
var renamed = person with { Name = "Jonathan" };  // Новая запись

// Но ссылочные типы остаются изменяемыми!
person.Hobbies.Add("gaming");  // Изменяет исходную запись!
Console.WriteLine(older.Hobbies.Count);  // 2: затронута и запись older!
Console.WriteLine(renamed.Hobbies.Count); // 2: затронута и запись renamed!

// Свойства только для инициализации всё равно можно задать через рефлексию
typeof(Person).GetProperty("Age")?.SetValue(person, 25);

// Выражения коллекций помогают, но не решают основную проблему
public record BetterPerson(string Name, int Age, IReadOnlyList<string> Hobbies);

var betterPerson = new BetterPerson("Jane", 25, new List<string> { "painting" });
// Изменение всё равно возможно через приведение: 
((List<string>)betterPerson.Hobbies).Add("hacking the system");

// Даже «неизменяемые» коллекции не вполне неизменяемы
using System.Collections.Immutable;
public record SafePerson(string Name, int Age, ImmutableList<string> Hobbies);
// Это лучше, но требует дисциплины и стоит производительности
```

### Rust: настоящая неизменяемость по умолчанию
```rust
#[derive(Debug, Clone)]
struct Person {
    name: String,
    age: u32,
    hobbies: Vec<String>,
}

let person = Person {
    name: "John".to_string(),
    age: 30,
    hobbies: vec!["reading".to_string()],
};

// Это просто не скомпилируется:
// person.age = 31;  // ОШИБКА: нельзя присвоить неизменяемому полю
// person.hobbies.push("gaming".to_string());  // ОШИБКА: нельзя заимствовать как изменяемое

// Чтобы изменить, нужно явно разрешить через 'mut':
let mut older_person = person.clone();
older_person.age = 31;  // Теперь видно, что это изменение

// Или применяйте приёмы функционального обновления:
let renamed = Person {
    name: "Jonathan".to_string(),
    ..person  // Копирует остальные поля, работает семантика перемещения
};

// Исходное значение гарантированно не изменилось, пока не перемещено:
println!("{:?}", person.hobbies);  // Всегда ["reading"]: неизменяемо

// Структурное разделение с эффективными неизменяемыми структурами данных
use std::rc::Rc;

#[derive(Debug, Clone)]
struct EfficientPerson {
    name: String,
    age: u32,
    hobbies: Rc<Vec<String>>,  // Общая неизменяемая ссылка
}

// Новые версии разделяют данные эффективно
let person1 = EfficientPerson {
    name: "Alice".to_string(),
    age: 30,
    hobbies: Rc::new(vec!["reading".to_string(), "cycling".to_string()]),
};

let person2 = EfficientPerson {
    name: "Bob".to_string(),
    age: 25,
    hobbies: Rc::clone(&person1.hobbies),  // Общая ссылка, глубокой копии нет
};
```

```mermaid
graph TD
    subgraph "Записи C#: неизменяемость поверхности"
        CS_RECORD["record Person(...)"]
        CS_WITH["выражения with"]
        CS_SHALLOW["⚠️ Неизменяем только верхний уровень"]
        CS_REF_MUT["❌ Ссылочные типы остаются изменяемыми"]
        CS_REFLECTION["❌ Рефлексия обходит защиту"]
        CS_RUNTIME["❌ Сюрпризы при выполнении"]
        CS_DISCIPLINE["😓 Нужна дисциплина команды"]
        
        CS_RECORD --> CS_WITH
        CS_WITH --> CS_SHALLOW
        CS_SHALLOW --> CS_REF_MUT
        CS_RECORD --> CS_REFLECTION
        CS_REF_MUT --> CS_RUNTIME
        CS_RUNTIME --> CS_DISCIPLINE
    end
    
    subgraph "Rust: настоящая неизменяемость"
        RUST_STRUCT["struct Person { ... }"]
        RUST_DEFAULT["✅ Неизменяемо по умолчанию"]
        RUST_COMPILE["✅ Проверка при компиляции"]
        RUST_MUT["🔒 Нужно явное 'mut'"]
        RUST_MOVE["🔄 Семантика перемещения"]
        RUST_ZERO["⚡ Без затрат при работе"]
        RUST_SAFE["🛡️ Безопасность памяти"]
        
        RUST_STRUCT --> RUST_DEFAULT
        RUST_DEFAULT --> RUST_COMPILE
        RUST_COMPILE --> RUST_MUT
        RUST_MUT --> RUST_MOVE
        RUST_MOVE --> RUST_ZERO
        RUST_ZERO --> RUST_SAFE
    end
    
    style CS_REF_MUT fill:#ffcdd2,color:#000
    style CS_REFLECTION fill:#ffcdd2,color:#000
    style CS_RUNTIME fill:#ffcdd2,color:#000
    style RUST_COMPILE fill:#c8e6c9,color:#000
    style RUST_ZERO fill:#c8e6c9,color:#000
    style RUST_SAFE fill:#c8e6c9,color:#000
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: докажите неизменяемость</strong> (нажмите, чтобы раскрыть)</summary>

Коллега, пишущий на C#, утверждает, что его `record` неизменяем. Переведите этот код C#
на Rust и объясните, почему версия на Rust действительно неизменяема:

```csharp
public record Config(string Host, int Port, List<string> AllowedOrigins);

var config = new Config("localhost", 8080, new List<string> { "example.com" });
// «Неизменяемая» запись... но:
config.AllowedOrigins.Add("evil.com"); // Компилируется! List изменяем.
```

1. Создайте эквивалентную структуру Rust, которая **действительно** неизменяема
2. Покажите, что попытка изменить `allowed_origins` даёт **ошибку компиляции**
3. Напишите функцию, создающую изменённую копию с новым хостом без изменения исходной

<details>
<summary>🔑 Решение</summary>

```rust
#[derive(Debug, Clone)]
struct Config {
    host: String,
    port: u16,
    allowed_origins: Vec<String>,
}

impl Config {
    fn with_host(&self, host: impl Into<String>) -> Self {
        Config {
            host: host.into(),
            ..self.clone()
        }
    }
}

fn main() {
    let config = Config {
        host: "localhost".into(),
        port: 8080,
        allowed_origins: vec!["example.com".into()],
    };

    // config.allowed_origins.push("evil.com".into());
    // ❌ ОШИБКА: нельзя заимствовать `config.allowed_origins` как изменяемое

    let production = config.with_host("prod.example.com");
    println!("Dev: {:?}", config);       // исходное значение не изменилось
    println!("Prod: {:?}", production);  // новая копия с другим хостом
}
```

**Главное:** в Rust запись `let config = ...` без `mut` делает неизменяемым *всё дерево
значения*, включая вложенный `Vec`. Записи C# делают неизменяемой только *ссылку*,
а не содержимое.

</details>
</details>

***
