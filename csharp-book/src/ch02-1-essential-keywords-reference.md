## Ключевые слова Rust для разработчиков на C#

> **Что вы изучите:** краткий справочник соответствия ключевых слов Rust и C#:
> модификаторы видимости, ключевые слова владения, управляющие конструкции, объявления типов и синтаксис сопоставления с образцом.
>
> **Сложность:** 🟢 Начальный уровень

Понимание ключевых слов Rust и их назначения помогает разработчику на C# быстрее
ориентироваться в языке.

### Ключевые слова видимости и доступа

#### Модификаторы доступа C#
```csharp
public class Example
{
    public int PublicField;           // Доступно везде
    private int privateField;        // Только внутри этого класса
    protected int protectedField;    // Этот класс и наследники
    internal int internalField;      // Внутри этой сборки
    protected internal int protectedInternalField; // Сочетание
}
```

#### Ключевые слова видимости Rust
```rust
// pub делает элемент открытым, как public в C#
pub struct PublicStruct {
    pub public_field: i32,           // Открытое поле
    private_field: i32,              // Закрыто по умолчанию, слово не нужно
}

pub mod my_module {
    pub(crate) fn crate_public() {}     // Открыто внутри крейта, как internal
    pub(super) fn parent_public() {}    // Открыто для родительского модуля
    pub(self) fn self_public() {}       // Открыто внутри текущего модуля, то же что закрытое
    
    pub use super::PublicStruct;        // Повторный экспорт, как псевдоним using
}

// Прямого аналога protected в C# нет: применяйте композицию
```

### Ключевые слова памяти и владения

#### Ключевые слова памяти C#
```csharp
// ref передаёт по ссылке
public void Method(ref int value) { value = 10; }

// out объявляет выходной параметр
public bool TryParse(string input, out int result) { /* */ }

// in передаёт ссылку только для чтения, C# 7.2+
public void ReadOnly(in LargeStruct data) { /* Изменять data нельзя */ }
```

#### Ключевые слова владения Rust
```rust
// & это неизменяемая ссылка, как параметр in в C#
fn read_only(data: &Vec<i32>) {
    println!("Length: {}", data.len()); // Читать можно, изменять нельзя
}

// &mut это изменяемая ссылка, как параметр ref в C#
fn modify(data: &mut Vec<i32>) {
    data.push(42); // Изменять можно
}

// move заставляет замыкание захватывать данные перемещением
let data = vec![1, 2, 3];
let closure = move || {
    println!("{:?}", data); // data перемещена в замыкание
};
// Здесь data больше недоступна

// Box выделяет память в куче, как new для ссылочных типов в C#
let boxed_data = Box::new(42); // Выделение в куче
```

### Ключевые слова управляющих конструкций

#### Управляющие конструкции C#
```csharp
// return завершает функцию со значением
public int GetValue() { return 42; }

// yield return реализует итератор
public IEnumerable<int> GetNumbers()
{
    yield return 1;
    yield return 2;
}

// break и continue управляют циклом
foreach (var item in items)
{
    if (item == null) continue;
    if (item.Stop) break;
}
```

#### Ключевые слова управляющих конструкций Rust
```rust
// return завершает функцию явно, обычно не нужно
fn get_value() -> i32 {
    return 42; // Явный возврат
    // Или просто: 42, неявный возврат
}

// break и continue управляют циклом, break может вернуть значение
fn find_value() -> Option<i32> {
    loop {
        let value = get_next();
        if value < 0 { continue; }
        if value > 100 { break None; }      // Выход со значением
        if value == 42 { break Some(value); } // Выход с успехом
    }
}

// loop это бесконечный цикл, как while(true)
loop {
    if condition { break; }
}

// while это цикл с условием
while condition {
    // код
}

// for это перебор итератора
for item in collection {
    // код
}
```

### Ключевые слова объявления типов

#### Ключевые слова типов C#
```csharp
// class объявляет ссылочный тип
public class MyClass { }

// struct объявляет значимый тип
public struct MyStruct { }

// interface объявляет контракт
public interface IMyInterface { }

// enum объявляет перечисление
public enum MyEnum { Value1, Value2 }

// delegate объявляет указатель на функцию
public delegate void MyDelegate(int value);
```

#### Ключевые слова типов Rust
```rust
// struct объявляет структуру данных, вместе class и struct из C#
struct MyStruct {
    field: i32,
}

// enum объявляет алгебраический тип данных, гораздо мощнее перечисления C#
enum MyEnum {
    Variant1,
    Variant2(i32),              // Может нести данные
    Variant3 { x: i32, y: i32 }, // Вариант в виде структуры
}

// trait объявляет интерфейс, как interface в C#, но мощнее
trait MyTrait {
    fn method(&self);
    
    // Реализация по умолчанию, как методы интерфейса по умолчанию в C# 8+
    fn default_method(&self) {
        println!("Default implementation");
    }
}

// type объявляет псевдоним типа, как using alias в C#
type UserId = u32;
type Result<T> = std::result::Result<T, MyError>;

// impl открывает блок реализации: в C# аналога нет, методы объявляют отдельно
impl MyStruct {
    fn new() -> MyStruct {
        MyStruct { field: 0 }
    }
}

impl MyTrait for MyStruct {
    fn method(&self) {
        println!("Implementation");
    }
}
```

### Ключевые слова объявления функций

#### Ключевые слова функций C#
```csharp
// static объявляет метод класса
public static void StaticMethod() { }

// virtual разрешает переопределение
public virtual void VirtualMethod() { }

// override переопределяет метод базового класса
public override void VirtualMethod() { }

// abstract требует реализации в наследнике
public abstract void AbstractMethod();

// async объявляет асинхронный метод
public async Task<int> AsyncMethod() { return await SomeTask(); }
```

#### Ключевые слова функций Rust
```rust
// fn объявляет функцию, как метод в C#, но отдельно от типа
fn regular_function() {
    println!("Hello");
}

// const fn объявляет функцию, вычисляемую при компиляции
const fn compile_time_function() -> i32 {
    42 // Может быть вычислено при компиляции
}

// async fn объявляет асинхронную функцию, как async в C#
async fn async_function() -> i32 {
    some_async_operation().await
}

// unsafe fn объявляет функцию, которая может нарушить безопасность памяти
unsafe fn unsafe_function() {
    // Может выполнять небезопасные операции
}

// extern fn объявляет функцию для вызова из другого языка
extern "C" fn c_compatible_function() {
    // Может быть вызвана из C
}
```

### Ключевые слова объявления переменных

#### Ключевые слова переменных C#
```csharp
// var выводит тип
var name = "John"; // Выведен как string

// const объявляет константу времени компиляции
const int MaxSize = 100;

// readonly объявляет константу времени выполнения, только для полей
// readonly DateTime createdAt = DateTime.Now;

// static объявляет переменную уровня класса
static int instanceCount = 0;
```

#### Ключевые слова переменных Rust
```rust
// let связывает переменную, как var в C#
let name = "John"; // Неизменяема по умолчанию

// let mut связывает изменяемую переменную
let mut count = 0; // Можно менять
count += 1;

// const объявляет константу времени компиляции, как const в C#
const MAX_SIZE: usize = 100;

// static объявляет глобальную переменную, как static в C#
static INSTANCE_COUNT: std::sync::atomic::AtomicUsize = 
    std::sync::atomic::AtomicUsize::new(0);
```

### Ключевые слова сопоставления с образцом

#### Сопоставление с образцом в C#, начиная с C# 8
```csharp
// выражение switch
string result = value switch
{
    1 => "One",
    2 => "Two",
    _ => "Other"
};

// образец is
if (obj is string str)
{
    Console.WriteLine(str.Length);
}
```

#### Ключевые слова сопоставления с образцом Rust
```rust
// match сопоставляет с образцом, как switch в C#, но мощнее
let result = match value {
    1 => "One",
    2 => "Two",
    3..=10 => "Between 3 and 10", // Образцы диапазона
    _ => "Other", // Образец по умолчанию, как _ в C#
};

// if let выполняет условное сопоставление
if let Some(value) = optional {
    println!("Got value: {}", value);
}

// while let выполняет цикл с сопоставлением
while let Some(item) = iterator.next() {
    println!("Item: {}", item);
}

// let с образцами выполняет деструктуризацию
let (x, y) = point; // Разбираем кортеж
let Some(value) = optional else {
    return; // Ранний выход, если образец не совпал
};
```

### Ключевые слова безопасности памяти

#### Ключевые слова памяти C#
```csharp
// unsafe отключает проверки безопасности
unsafe
{
    int* ptr = &variable;
    *ptr = 42;
}

// fixed закрепляет управляемую память
unsafe
{
    fixed (byte* ptr = array)
    {
        // Используем ptr
    }
}
```

#### Ключевые слова безопасности Rust
```rust
// unsafe отключает проверку заимствований, применяйте редко
unsafe {
    let ptr = &variable as *const i32;
    let value = *ptr; // Разыменовываем сырой указатель
}

// Типы сырых указателей, в C# аналога нет, обычно не нужны
let ptr: *const i32 = &42;  // Сырой указатель только для чтения
let ptr: *mut i32 = &mut 42; // Изменяемый сырой указатель
```

### Ключевые слова Rust без аналога в C#

```rust
// where задаёт ограничения обобщённых типов, гибче where в C#
fn generic_function<T>() 
where 
    T: Clone + Send + Sync,
{
    // T обязан реализовать трейты Clone, Send и Sync
}

// dyn объявляет динамический объект трейта, как object в C#, но типобезопасно
let drawable: Box<dyn Draw> = Box::new(Circle::new());

// Self ссылается на реализующий тип, как this в C#, но для типов
impl MyStruct {
    fn new() -> Self { // Self это MyStruct
        Self { field: 0 }
    }
}

// self это получатель метода
impl MyStruct {
    fn method(&self) { }        // Неизменяемое заимствование
    fn method_mut(&mut self) { } // Изменяемое заимствование
    fn consume(self) { }        // Забирает владение
}

// crate ссылается на корень текущего крейта
use crate::models::User; // Абсолютный путь от корня крейта

// super ссылается на родительский модуль
use super::utils; // Импорт из родительского модуля
```

### Сводка ключевых слов для разработчика на C#

| Назначение | C# | Rust | Главное различие |
|---------|----|----|----------------|
| Видимость | `public`, `private`, `internal` | `pub`, по умолчанию закрыто | Больше вариантов, есть `pub(crate)` |
| Переменные | `var`, `readonly`, `const` | `let`, `let mut`, `const` | Неизменяемы по умолчанию |
| Функции | `method()` | `fn` | Функции существуют отдельно от типов |
| Типы | `class`, `struct`, `interface` | `struct`, `enum`, `trait` | Перечисления это алгебраические типы |
| Обобщённые типы | `<T> where T : IFoo` | `<T> where T: Foo` | Ограничения гибче |
| Ссылки | `ref`, `out`, `in` | `&`, `&mut` | Проверка заимствований при компиляции |
| Образцы | `switch`, `is` | `match`, `if let` | Требуется полное сопоставление |

***
