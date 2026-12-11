## Небезопасный Rust

> **Что вы изучите:** что разрешает `unsafe` (сырые указатели, FFI, непроверенные приведения), приёмы безопасных обёрток,
> P/Invoke в C# и FFI в Rust для вызова машинного кода, а также список проверок для блоков `unsafe`.
>
> **Сложность:** 🔴 Продвинутый уровень

Небезопасный Rust позволяет выполнять операции, которые проверка заимствований подтвердить
не может. Применяйте его редко и с ясной документацией.

> **Продвинутые темы**: безопасные абстракции над небезопасным кодом (арена-аллокаторы, структуры без блокировок, свои таблицы виртуальных методов) описаны в курсе [Rust Patterns](../../rust-patterns-book/src/summary.md).

### Когда нужен unsafe

```rust
// 1. Разыменование сырых указателей
let mut value = 42;
let ptr = &mut value as *mut i32;
// БЕЗОПАСНОСТЬ: ptr указывает на годную живую локальную переменную.
unsafe {
    *ptr = 100; // Обязательно внутри блока unsafe
}

// 2. Вызов небезопасных функций
unsafe fn dangerous() {
    // Внутренняя реализация требует, чтобы вызывающий соблюдал инварианты
}

// БЕЗОПАСНОСТЬ: для этой примерной функции инвариантов нет.
unsafe {
    dangerous(); // Ответственность берёт вызывающий
}

// 3. Обращение к изменяемым статическим переменным
static mut COUNTER: u32 = 0;
// БЕЗОПАСНОСТЬ: контекст однопоточный, одновременного доступа к COUNTER нет.
unsafe {
    COUNTER += 1; // Не потокобезопасно: синхронизацию обеспечивает вызывающий
}

// 4. Реализация небезопасных трейтов
unsafe trait UnsafeTrait {
    fn do_something(&self);
}
```

### Сравнение с ключевым словом unsafe в C#

```csharp
// Небезопасный код C#: понятие похожее, область другая
unsafe void UnsafeExample()
{
    int value = 42;
    int* ptr = &value;
    *ptr = 100;
    
    // unsafe в C# это про арифметику указателей
    // unsafe в Rust это про ослабление правил владения и заимствования
}

// fixed в C#: закрепление управляемых объектов
unsafe void PinnedExample()
{
    byte[] buffer = new byte[100];
    fixed (byte* ptr = buffer)
    {
        // ptr годен только внутри этого блока
    }
}
```

### Безопасные обёртки

```rust
/// Ключевой приём: завернуть небезопасный код в безопасный API
pub struct SafeBuffer {
    data: Vec<u8>,
}

impl SafeBuffer {
    pub fn new(size: usize) -> Self {
        SafeBuffer { data: vec![0; size] }
    }
    
    /// Безопасный API: доступ с проверкой границ
    pub fn get(&self, index: usize) -> Option<u8> {
        self.data.get(index).copied()
    }
    
    /// Быстрый доступ без проверки: небезопасен внутри, но обёрнут безопасно
    pub fn get_unchecked_safe(&self, index: usize) -> Option<u8> {
        if index < self.data.len() {
            // БЕЗОПАСНОСТЬ: мы только что проверили, что index в границах
            Some(unsafe { *self.data.get_unchecked(index) })
        } else {
            None
        }
    }
}
```

***

## Взаимодействие с C# через FFI

Rust может экспортировать функции с совместимым с C интерфейсом, которые C# вызывает
через P/Invoke.

```mermaid
graph LR
    subgraph "Процесс C#"
        CS["Код C#"] -->|"P/Invoke"| MI["Слой маршалинга<br/>UTF-16 в UTF-8<br/>раскладка структур"]
    end
    MI -->|"вызов C ABI"| FFI["Граница FFI"]
    subgraph "Rust cdylib (.so или .dll)"
        FFI --> RF["extern #quot;C#quot; fn<br/>#[no_mangle]"]
        RF --> Safe["Безопасные внутренности<br/>Rust"]
    end

    style FFI fill:#fff9c4,color:#000
    style MI fill:#bbdefb,color:#000
    style Safe fill:#c8e6c9,color:#000
```

### Библиотека на Rust, собранная как cdylib

```rust
// src/lib.rs
#[no_mangle]
pub extern "C" fn add_numbers(a: i32, b: i32) -> i32 {
    a + b
}

#[no_mangle]
pub extern "C" fn process_string(input: *const std::os::raw::c_char) -> i32 {
    // БЕЗОПАСНОСТЬ: input не null, проверено ниже, и завершается нулём по договору.
    let c_str = unsafe {
        if input.is_null() {
            return -1;
        }
        std::ffi::CStr::from_ptr(input)
    };
    
    match c_str.to_str() {
        Ok(s) => s.len() as i32,
        Err(_) => -1,
    }
}
```

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib"]
```

### Потребитель на C#, P/Invoke

```csharp
using System.Runtime.InteropServices;

public static class RustInterop
{
    [DllImport("my_rust_lib", CallingConvention = CallingConvention.Cdecl)]
    public static extern int add_numbers(int a, int b);
    
    [DllImport("my_rust_lib", CallingConvention = CallingConvention.Cdecl)]
    public static extern int process_string(
        [MarshalAs(UnmanagedType.LPUTF8Str)] string input);
}

// Применение
int sum = RustInterop.add_numbers(5, 3);  // 8
int len = RustInterop.process_string("Hello from C#!");  // 15
```

### Список проверок для FFI

Когда вы открываете функции Rust для C#, эти правила предотвращают самые частые ошибки.

1. **Всегда применяйте `extern "C"`**: без него Rust использует своё соглашение о вызовах, а P/Invoke в C# ожидает C ABI.

2. **`#[no_mangle]`**: не даёт компилятору Rust исказить имя функции. Без него C# не найдёт символ.

3. **Паника не должна пересекать границу FFI**: паника Rust, разворачивающаяся в C#, это **неопределённое поведение**. Перехватывайте паники на входе FFI:

    ````rust
    #[no_mangle]
    pub extern "C" fn safe_ffi_function() -> i32 {
        match std::panic::catch_unwind(|| {
            // здесь настоящая логика
            42
        }) {
            Ok(result) => result,
            Err(_) => -1,  // Возвращаем код ошибки вместо паники в C#
        }
    }
    ````

4. **Непрозрачные и прозрачные структуры**: если C# держит только указатель, непрозрачный дескриптор, `#[repr(C)]` не нужен. Если C# читает поля структуры через `StructLayout`, `#[repr(C)]` **обязателен**:

    ````rust
    // Непрозрачная: C# держит только IntPtr, #[repr(C)] не нужен
    pub struct Connection { /* поля только для Rust */ }

    // Прозрачная: C# маршалит поля напрямую, #[repr(C)] ОБЯЗАТЕЛЕН
    #[repr(C)]
    pub struct Point { pub x: f64, pub y: f64 }
    ````

5. **Проверка указателей на null**: всегда проверяйте указатели до разыменования. C# может передать `IntPtr.Zero`.

6. **Кодировка строк**: C# внутри использует UTF-16. `MarshalAs(UnmanagedType.LPUTF8Str)` преобразует её в UTF-8 для `CStr` в Rust. Опишите этот договор явно.

### Сквозной пример: непрозрачный дескриптор с управлением временем жизни

Приём частый в рабочем коде: объектом владеет Rust, C# держит непрозрачный дескриптор,
а функции создания и уничтожения управляют временем жизни.

**Сторона Rust** (`src/lib.rs`):

```rust
use std::ffi::{c_char, CStr};

pub struct ImageProcessor {
    width: u32,
    height: u32,
    pixels: Vec<u8>,
}

/// Создаёт обработчик. При неверных размерах возвращает null.
#[no_mangle]
pub extern "C" fn processor_new(width: u32, height: u32) -> *mut ImageProcessor {
    if width == 0 || height == 0 {
        return std::ptr::null_mut();
    }
    let proc = ImageProcessor {
        width,
        height,
        pixels: vec![0u8; (width * height * 4) as usize],
    };
    Box::into_raw(Box::new(proc)) // Выделяем в куче и возвращаем сырой указатель
}

/// Применяет оттенки серого. Возвращает 0 при успехе и -1 при нулевом указателе.
#[no_mangle]
pub extern "C" fn processor_grayscale(ptr: *mut ImageProcessor) -> i32 {
    // БЕЗОПАСНОСТЬ: ptr создан через Box::into_raw, не null и ещё годен.
    let proc = match unsafe { ptr.as_mut() } {
        Some(p) => p,
        None => return -1,
    };
    for chunk in proc.pixels.chunks_exact_mut(4) {
        let gray = (0.299 * chunk[0] as f64
                  + 0.587 * chunk[1] as f64
                  + 0.114 * chunk[2] as f64) as u8;
        chunk[0] = gray;
        chunk[1] = gray;
        chunk[2] = gray;
    }
    0
}

/// Уничтожает обработчик. Вызов с null безопасен.
#[no_mangle]
pub extern "C" fn processor_free(ptr: *mut ImageProcessor) {
    if !ptr.is_null() {
        // БЕЗОПАСНОСТЬ: ptr создан в processor_new через Box::into_raw
        unsafe { drop(Box::from_raw(ptr)); }
    }
}
```

**Сторона C#**:

```csharp
using System.Runtime.InteropServices;

public sealed class ImageProcessor : IDisposable
{
    [DllImport("image_rust", CallingConvention = CallingConvention.Cdecl)]
    private static extern IntPtr processor_new(uint width, uint height);

    [DllImport("image_rust", CallingConvention = CallingConvention.Cdecl)]
    private static extern int processor_grayscale(IntPtr ptr);

    [DllImport("image_rust", CallingConvention = CallingConvention.Cdecl)]
    private static extern void processor_free(IntPtr ptr);

    private IntPtr _handle;

    public ImageProcessor(uint width, uint height)
    {
        _handle = processor_new(width, height);
        if (_handle == IntPtr.Zero)
            throw new ArgumentException("Invalid dimensions");
    }

    public void Grayscale()
    {
        if (processor_grayscale(_handle) != 0)
            throw new InvalidOperationException("Processor is null");
    }

    public void Dispose()
    {
        if (_handle != IntPtr.Zero)
        {
            processor_free(_handle);
            _handle = IntPtr.Zero;
        }
    }
}

// Применение: IDisposable гарантирует освобождение памяти Rust
using var proc = new ImageProcessor(1920, 1080);
proc.Grayscale();
// proc.Dispose() вызывается автоматически, затем processor_free(), затем Rust уничтожает Vec
```

> **Главное**: это аналог шаблона `SafeHandle` из C#. `Box::into_raw` и `Box::from_raw`
> в Rust передают владение через границу FFI, а обёртка `IDisposable` в C# обеспечивает очистку.

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: безопасная обёртка над сырым указателем</strong> (нажмите, чтобы раскрыть)</summary>

Вы получаете сырой указатель из библиотеки на C. Напишите безопасную обёртку на Rust:

```rust
// Имитация API на C
extern "C" {
    fn lib_create_buffer(size: usize) -> *mut u8;
    fn lib_free_buffer(ptr: *mut u8);
}
```

Требования:

1. Создайте структуру `SafeBuffer`, обёртывающую сырой указатель
2. Реализуйте `Drop` с вызовом `lib_free_buffer`
3. Дайте безопасный вид `&[u8]` через `as_slice()`
4. Обеспечьте возврат `None` из `SafeBuffer::new()`, если указатель null

<details>
<summary>🔑 Решение</summary>

```rust,ignore
struct SafeBuffer {
    ptr: *mut u8,
    len: usize,
}

impl SafeBuffer {
    fn new(size: usize) -> Option<Self> {
        // БЕЗОПАСНОСТЬ: lib_create_buffer возвращает годный указатель или null, проверено ниже.
        let ptr = unsafe { lib_create_buffer(size) };
        if ptr.is_null() {
            None
        } else {
            Some(SafeBuffer { ptr, len: size })
        }
    }

    fn as_slice(&self) -> &[u8] {
        // БЕЗОПАСНОСТЬ: ptr не null, проверено в new(), len равен
        // выделенному размеру, и мы единственный владелец.
        unsafe { std::slice::from_raw_parts(self.ptr, self.len) }
    }
}

impl Drop for SafeBuffer {
    fn drop(&mut self) {
        // БЕЗОПАСНОСТЬ: ptr выделен в lib_create_buffer
        unsafe { lib_free_buffer(self.ptr); }
    }
}

// Применение: весь unsafe заперт внутри SafeBuffer
fn process(buf: &SafeBuffer) {
    let data = buf.as_slice(); // полностью безопасный API
    println!("First byte: {}", data[0]);
}
```

**Главный приём**: заприте `unsafe` в небольшом модуле с комментариями `// SAFETY:`
и откройте полностью безопасный API. Так устроена стандартная библиотека Rust: `Vec`,
`String` и `HashMap` внутри содержат unsafe, но дают безопасные интерфейсы.

</details>
</details>

***
