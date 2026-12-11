## Границы обобщённых типов: where и границы трейтов

> **Что вы изучите:** границы трейтов Rust в сравнении с ограничениями `where` в C#, синтаксис предложения `where`,
> условные реализации трейтов, ассоциированные типы и границы трейтов высшего порядка.
>
> **Сложность:** 🔴 Продвинутый уровень

### Ограничения обобщённых типов в C#
```csharp
// Ограничения обобщённых типов C# через предложение where
public class Repository<T> where T : class, IEntity, new()
{
    public T Create()
    {
        return new T();  // Ограничение new() разрешает конструктор без параметров
    }
    
    public void Save(T entity)
    {
        if (entity.Id == 0)  // Ограничение IEntity даёт свойство Id
        {
            entity.Id = GenerateId();
        }
        // Сохраняем в базу данных
    }
}

// Несколько параметров типа с ограничениями
public class Converter<TInput, TOutput> 
    where TInput : IConvertible
    where TOutput : class, new()
{
    public TOutput Convert(TInput input)
    {
        var output = new TOutput();
        // Логика преобразования через IConvertible
        return output;
    }
}

// Вариантность в обобщённых типах
public interface IRepository<out T> where T : IEntity
{
    IEnumerable<T> GetAll();  // Ковариантность: можно вернуть более производные типы
}

public interface IWriter<in T> where T : IEntity
{
    void Write(T entity);  // Контравариантность: можно принять более базовые типы
}
```

### Границы трейтов в Rust
```rust
use std::fmt::{Debug, Display};
use std::clone::Clone;

// Базовые границы трейтов
pub struct Repository<T> 
where 
    T: Clone + Debug + Default,
{
    items: Vec<T>,
}

impl<T> Repository<T> 
where 
    T: Clone + Debug + Default,
{
    pub fn new() -> Self {
        Repository { items: Vec::new() }
    }
    
    pub fn create(&self) -> T {
        T::default()  // Трейт Default даёт значение по умолчанию
    }
    
    pub fn add(&mut self, item: T) {
        println!("Adding item: {:?}", item);  // Трейт Debug для вывода
        self.items.push(item);
    }
    
    pub fn get_all(&self) -> Vec<T> {
        self.items.clone()  // Трейт Clone для копирования
    }
}

// Несколько границ трейтов, разные формы записи
pub fn process_data<T, U>(input: T) -> U 
where 
    T: Display + Clone,
    U: From<T> + Debug,
{
    println!("Processing: {}", input);  // Трейт Display
    let cloned = input.clone();         // Трейт Clone
    let output = U::from(cloned);       // Трейт From для преобразования
    println!("Result: {:?}", output);   // Трейт Debug
    output
}

// Ассоциированные типы, аналог ограничений обобщённых типов в C#
pub trait Iterator {
    type Item;  // Ассоциированный тип вместо параметра типа
    
    fn next(&mut self) -> Option<Self::Item>;
}

pub trait Collect<T> {
    fn collect<I: Iterator<Item = T>>(iter: I) -> Self;
}

// Границы трейтов высшего порядка, продвинутый уровень
fn apply_to_all<F>(items: &[String], f: F) -> Vec<String>
where 
    F: for<'a> Fn(&'a str) -> String,  // Функция годится для любого времени жизни
{
    items.iter().map(|s| f(s)).collect()
}

// Условные реализации трейтов
impl<T> PartialEq for Repository<T> 
where 
    T: PartialEq + Clone + Debug + Default,
{
    fn eq(&self, other: &Self) -> bool {
        self.items == other.items
    }
}
```

```mermaid
graph TD
    subgraph "Ограничения обобщённых типов C#"
        CS_WHERE["where T : class, IInterface, new()"]
        CS_RUNTIME["[ERROR] Часть проверок типов при работе<br/>Виртуальная диспетчеризация"]
        CS_VARIANCE["[OK] Ковариантность и контравариантность<br/>ключевые слова in и out"]
        CS_REFLECTION["[ERROR] Возможна рефлексия при работе<br/>typeof(T), операторы is и as"]
        CS_BOXING["[ERROR] Упаковка значимых типов<br/>при ограничениях интерфейсов"]
        
        CS_WHERE --> CS_RUNTIME
        CS_WHERE --> CS_VARIANCE
        CS_WHERE --> CS_REFLECTION
        CS_WHERE --> CS_BOXING
    end
    
    subgraph "Границы трейтов Rust"
        RUST_WHERE["where T: Trait + Clone + Debug"]
        RUST_COMPILE["[OK] Разрешение при компиляции<br/>Мономорфизация"]
        RUST_ZERO["[OK] Абстракции нулевой стоимости<br/>Без накладных расходов"]
        RUST_ASSOCIATED["[OK] Ассоциированные типы<br/>Гибче обобщённых параметров"]
        RUST_HKT["[OK] Границы трейтов высшего порядка<br/>Сложные связи типов"]
        
        RUST_WHERE --> RUST_COMPILE
        RUST_WHERE --> RUST_ZERO
        RUST_WHERE --> RUST_ASSOCIATED
        RUST_WHERE --> RUST_HKT
    end
    
    subgraph "Сравнение гибкости"
        CS_FLEX["Гибкость C#<br/>[OK] Вариантность<br/>[OK] Сведения о типах при работе<br/>[ERROR] Затраты производительности"]
        RUST_FLEX["Гибкость Rust<br/>[OK] Нулевая стоимость<br/>[OK] Безопасность при компиляции<br/>[ERROR] Вариантности пока нет"]
    end
    
    style CS_RUNTIME fill:#fff3e0,color:#000
    style CS_BOXING fill:#ffcdd2,color:#000
    style RUST_COMPILE fill:#c8e6c9,color:#000
    style RUST_ZERO fill:#c8e6c9,color:#000
    style CS_FLEX fill:#e3f2fd,color:#000
    style RUST_FLEX fill:#c8e6c9,color:#000
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: обобщённое хранилище</strong> (нажмите, чтобы раскрыть)</summary>

Переведите этот интерфейс обобщённого хранилища с C# на трейты Rust:

```csharp
public interface IRepository<T> where T : IEntity, new()
{
    T GetById(int id);
    IEnumerable<T> Find(Func<T, bool> predicate);
    void Save(T entity);
}
```

Требования:
1. Объявите трейт `Entity` с методом `fn id(&self) -> u64`
2. Объявите трейт `Repository<T>` с границей `T: Entity + Clone`
3. Реализуйте `InMemoryRepository<T>`, который хранит элементы в `Vec<T>`
4. Метод `find` должен принимать `impl Fn(&T) -> bool`

<details>
<summary>🔑 Решение</summary>

```rust
trait Entity: Clone {
    fn id(&self) -> u64;
}

trait Repository<T: Entity> {
    fn get_by_id(&self, id: u64) -> Option<&T>;
    fn find(&self, predicate: impl Fn(&T) -> bool) -> Vec<&T>;
    fn save(&mut self, entity: T);
}

struct InMemoryRepository<T> {
    items: Vec<T>,
}

impl<T: Entity> InMemoryRepository<T> {
    fn new() -> Self { Self { items: Vec::new() } }
}

impl<T: Entity> Repository<T> for InMemoryRepository<T> {
    fn get_by_id(&self, id: u64) -> Option<&T> {
        self.items.iter().find(|item| item.id() == id)
    }
    fn find(&self, predicate: impl Fn(&T) -> bool) -> Vec<&T> {
        self.items.iter().filter(|item| predicate(item)).collect()
    }
    fn save(&mut self, entity: T) {
        if let Some(pos) = self.items.iter().position(|e| e.id() == entity.id()) {
            self.items[pos] = entity;
        } else {
            self.items.push(entity);
        }
    }
}

#[derive(Clone, Debug)]
struct User { user_id: u64, name: String }

impl Entity for User {
    fn id(&self) -> u64 { self.user_id }
}

fn main() {
    let mut repo = InMemoryRepository::new();
    repo.save(User { user_id: 1, name: "Alice".into() });
    repo.save(User { user_id: 2, name: "Bob".into() });

    let found = repo.find(|u| u.name.starts_with('A'));
    assert_eq!(found.len(), 1);
}
```

**Главные отличия от C#**: ограничения `new()` нет, вместо него трейт `Default`.
`Fn(&T) -> bool` заменяет `Func<T, bool>`. Вместо исключения возвращается `Option`.

</details>
</details>

***
