## Ссылки и указатели

> **Что вы изучите:** ссылки Rust в сравнении с указателями и небезопасным кодом C#, основы времён жизни,
> а также почему доказательства безопасности при компиляции надёжнее проверок C# при работе: проверки границ, защита от null.
>
> **Сложность:** 🟡 Средний уровень

### Указатели в C#, небезопасный код
```csharp
// Небезопасные указатели C#, применяются редко
unsafe void UnsafeExample()
{
    int value = 42;
    int* ptr = &value;  // Указатель на value
    *ptr = 100;         // Разыменование и изменение
    Console.WriteLine(value);  // 100
}
```

### Ссылки в Rust, безопасны по умолчанию
```rust
// Ссылки Rust, всегда безопасны
fn safe_example() {
    let mut value = 42;
    let ptr = &mut value;  // Изменяемая ссылка
    *ptr = 100;           // Разыменование и изменение
    println!("{}", value); // 100
}

// Ключевое слово unsafe не нужно: проверка заимствований обеспечивает безопасность
```

### Основы времён жизни для разработчика на C#
```csharp
// C#: можно вернуть ссылку, которая станет негодной
public class LifetimeIssues
{
    public string GetFirstWord(string input)
    {
        return input.Split(' ')[0];  // Возвращается новая строка, безопасно
    }
    
    public unsafe char* GetFirstChar(string input)
    {
        // Это было бы опасно: возврат указателя на управляемую память
        fixed (char* ptr = input)
            return ptr;  // ❌ Плохо: после выхода из метода ptr станет негодным
    }
}
```

```rust
// Rust: проверка времён жизни не даёт висячих ссылок
fn get_first_word(input: &str) -> &str {
    input.split_whitespace().next().unwrap_or("")
    // ✅ Безопасно: у возвращаемой ссылки то же время жизни, что у input
}

fn invalid_reference() -> &str {
    let temp = String::from("hello");
    &temp  // ❌ Ошибка компиляции: temp живёт недостаточно долго
    // temp был бы уничтожен в конце функции
}

fn valid_reference() -> String {
    let temp = String::from("hello");
    temp  // ✅ Работает: владение передано вызывающему
}
```

***

## Безопасность памяти: проверки при работе и доказательства при компиляции

### C#: страховка при работе
```csharp
// C# опирается на проверки при работе и сборщик мусора
public class Buffer
{
    private byte[] data;
    
    public Buffer(int size)
    {
        data = new byte[size];
    }
    
    public void ProcessData(int index)
    {
        // Проверка границ при работе
        if (index >= data.Length)
            throw new IndexOutOfRangeException();
            
        data[index] = 42;  // Безопасно, но проверка идёт при работе
    }
    
    // Утечки памяти всё равно возможны из-за событий и статических ссылок
    public static event Action<string> GlobalEvent;
    
    public void Subscribe()
    {
        GlobalEvent += HandleEvent;  // Может создать утечку памяти
        // Забыли отписаться: объект не будет собран
    }
    
    private void HandleEvent(string message) { /* ... */ }
    
    // Исключения из-за null по-прежнему возможны
    public void ProcessUser(User user)
    {
        Console.WriteLine(user.Name.ToUpper());  // NullReferenceException, если user.Name равен null
    }
    
    // Обращение к массиву может отказать при работе
    public int GetValue(int[] array, int index)
    {
        return array[index];  // Возможен IndexOutOfRangeException
    }
}
```

### Rust: гарантии при компиляции
```rust
struct Buffer {
    data: Vec<u8>,
}

impl Buffer {
    fn new(size: usize) -> Self {
        Buffer {
            data: vec![0; size],
        }
    }
    
    fn process_data(&mut self, index: usize) {
        // Проверку границ компилятор убирает, когда безопасность доказана
        if let Some(item) = self.data.get_mut(index) {
            *item = 42;  // Безопасный доступ, доказанный при компиляции
        }
        // Или индексация с явной проверкой границ:
        // self.data[index] = 42;  // Паника в отладочной сборке, но безопасно для памяти
    }
    
    // Утечки памяти невозможны: система владения их не допускает
    fn process_with_closure<F>(&mut self, processor: F) 
    where F: FnOnce(&mut Vec<u8>)
    {
        processor(&mut self.data);
        // Когда processor выходит из области видимости, он уничтожается автоматически
        // Висячих ссылок и утечек памяти создать нельзя
    }
    
    // Разыменование null-указателя невозможно: null-указателей нет!
    fn process_user(&self, user: &User) {
        println!("{}", user.name.to_uppercase());  // user.name не может быть null
    }
    
    // Обращение к массиву проверяет границы или требует unsafe
    fn get_value(array: &[i32], index: usize) -> Option<i32> {
        array.get(index).copied()  // Возвращает None при выходе за границы
    }
    
    // Или явно unsafe, если вы точно знаете, что делаете:
    /// # Безопасность
    /// `index` должен быть меньше `array.len()`.
    unsafe fn get_value_unchecked(array: &[i32], index: usize) -> i32 {
        *array.get_unchecked(index)  // Быстро, но границы доказывает вызывающий
    }
}

struct User {
    name: String,  // String в Rust не может быть null
}

// Владение не даёт применить освобождённую память
fn ownership_example() {
    let data = vec![1, 2, 3, 4, 5];
    let reference = &data[0];  // Заимствуем data
    
    // drop(data);  // ОШИБКА: нельзя уничтожить, пока есть заимствование
    println!("{}", reference);  // Безопасность гарантирована
}

// Заимствование не даёт возникнуть гонкам данных
fn borrowing_example(data: &mut Vec<i32>) {
    let first = &data[0];  // Неизменяемое заимствование
    // data.push(6);  // ОШИБКА: изменяемо заимствовать при неизменяемом нельзя
    println!("{}", first);  // Гонка данных гарантированно невозможна
}
```

```mermaid
graph TD
    subgraph "Безопасность C# при работе"
        CS_RUNTIME["Проверки при работе"]
        CS_GC["Сборщик мусора"]
        CS_EXCEPTIONS["Обработка исключений"]
        CS_BOUNDS["Проверка границ при работе"]
        CS_NULL["Исключения из-за null"]
        CS_LEAKS["Возможны утечки памяти"]
        CS_OVERHEAD["Накладные расходы производительности"]
        
        CS_RUNTIME --> CS_BOUNDS
        CS_RUNTIME --> CS_NULL
        CS_GC --> CS_LEAKS
        CS_EXCEPTIONS --> CS_OVERHEAD
    end
    
    subgraph "Безопасность Rust при компиляции"
        RUST_OWNERSHIP["Система владения"]
        RUST_BORROWING["Проверка заимствований"]
        RUST_TYPES["Система типов"]
        RUST_ZERO_COST["Абстракции нулевой стоимости"]
        RUST_NO_NULL["Null-указателей нет"]
        RUST_NO_LEAKS["Утечек памяти нет"]
        RUST_FAST["Оптимальная производительность"]
        
        RUST_OWNERSHIP --> RUST_NO_LEAKS
        RUST_BORROWING --> RUST_NO_NULL
        RUST_TYPES --> RUST_ZERO_COST
        RUST_ZERO_COST --> RUST_FAST
    end
    
    style CS_NULL fill:#ffcdd2,color:#000
    style CS_LEAKS fill:#ffcdd2,color:#000
    style CS_OVERHEAD fill:#fff3e0,color:#000
    style RUST_NO_NULL fill:#c8e6c9,color:#000
    style RUST_NO_LEAKS fill:#c8e6c9,color:#000
    style RUST_FAST fill:#c8e6c9,color:#000
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: найдите ошибку безопасности</strong> (нажмите, чтобы раскрыть)</summary>

В этом коде C# есть тонкая ошибка безопасности. Найдите её, напишите эквивалент на Rust
и объясните, почему версия на Rust **не скомпилируется**:

```csharp
public List<int> GetEvenNumbers(List<int> numbers)
{
    var result = new List<int>();
    foreach (var n in numbers)
    {
        if (n % 2 == 0)
        {
            result.Add(n);
            numbers.Remove(n);  // Ошибка: изменение коллекции во время перебора
        }
    }
    return result;
}
```

<details>
<summary>🔑 Решение</summary>

**Ошибка C#**: изменение `numbers` во время перебора даёт `InvalidOperationException`
при *работе*. На рецензии это легко пропустить.

```rust
fn get_even_numbers(numbers: &mut Vec<i32>) -> Vec<i32> {
    let mut result = Vec::new();
    for &n in numbers.iter() {
        if n % 2 == 0 {
            result.push(n);
            // numbers.retain(|&x| x != n);
            // ❌ ОШИБКА: нельзя заимствовать `*numbers` как изменяемое,
            //    потому что оно уже заимствовано как неизменяемое итератором
        }
    }
    result
}

// Идиоматичный Rust: применяйте partition или retain
fn get_even_numbers_idiomatic(numbers: &mut Vec<i32>) -> Vec<i32> {
    let evens: Vec<i32> = numbers.iter().copied().filter(|n| n % 2 == 0).collect();
    numbers.retain(|n| n % 2 != 0); // удаляем чётные после перебора
    evens
}

fn main() {
    let mut nums = vec![1, 2, 3, 4, 5, 6];
    let evens = get_even_numbers_idiomatic(&mut nums);
    assert_eq!(evens, vec![2, 4, 6]);
    assert_eq!(nums, vec![1, 3, 5]);
}
```

**Главное**: проверка заимствований Rust не даёт появиться целой *категории* ошибок
«изменение во время перебора» при компиляции. C# ловит это при работе, а многие языки
не ловят вовсе.

</details>
</details>

***
