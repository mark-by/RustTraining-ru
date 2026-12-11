### Небезопасный Rust

> **Что вы изучите:** когда и как применять `unsafe`: разыменование сырых указателей, FFI, то есть интерфейс внешних функций, для вызова C из Rust и наоборот, `CString` и `CStr` для передачи строк, а также как писать безопасные обёртки над небезопасным кодом.

- ```unsafe``` открывает доступ к возможностям, которые компилятор Rust обычно запрещает
    - Разыменование сырых указателей
    - Обращение к *изменяемым* статическим переменным
    - https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html
- Большая сила требует большой ответственности
    - ```unsafe``` говорит компилятору: «я, программист, отвечаю за соблюдение инвариантов, которые обычно обеспечивает компилятор»
    - Нужно гарантировать отсутствие пересекающихся изменяемых и неизменяемых ссылок, висячих указателей, негодных ссылок и прочего
    - Применение ```unsafe``` стоит ограничивать наименьшей возможной областью
    - Весь код с ```unsafe``` должен иметь комментарий о безопасности с описанием допущений

### Примеры небезопасного Rust
```rust
unsafe fn harmless() {}
fn main() {
    // Безопасность: вызываем безвредную небезопасную функцию
    unsafe {
        harmless();
    }
    let a = 42u32;
    let p = &a as *const u32;
    // Безопасность: p это годный указатель на переменную, которая остаётся в области видимости
    unsafe {
        println!("{}", *p);
    }
    // Безопасность: так делать нельзя, пример только для иллюстрации
    let dangerous_buffer = 0xb8000 as *mut u32;
    unsafe {
        println!("About to go kaboom!!!");
        *dangerous_buffer = 0; // На большинстве современных машин будет SEGV
    }
}
```

### Простой пример FFI: функция библиотеки Rust, которую вызывает C

## Строки в FFI: CString и CStr

FFI расшифровывается как *Foreign Function Interface*, то есть интерфейс внешних функций:
механизм, которым Rust вызывает функции из других языков, например из C, и наоборот.

При работе с кодом C типы `String` и `&str` в Rust, то есть UTF-8 без завершающего нуля,
несовместимы напрямую со строками C, которые являются массивами байтов с завершающим нулём.
Для этого в `std::ffi` есть `CString` во владении и `CStr` заимствованный:

| Тип | Аналог | Когда применять |
|------|-------------|----------|
| `CString` | `String` во владении | Создание строки C из данных Rust |
| `&CStr` | `&str` заимствованная | Приём строки C из внешнего кода |

```rust
use std::ffi::{CString, CStr};
use std::os::raw::c_char;

fn demo_ffi_strings() {
    // Создаём строку, совместимую с C: добавляется завершающий нуль
    let c_string = CString::new("Hello from Rust").expect("CString::new failed");
    let ptr: *const c_char = c_string.as_ptr();

    // Преобразуем строку C обратно в Rust: небезопасно, потому что доверяем указателю
    // Безопасность: ptr годен и завершается нулём, мы только что его создали
    let back_to_rust: &CStr = unsafe { CStr::from_ptr(ptr) };
    let rust_str: &str = back_to_rust.to_str().expect("Invalid UTF-8");
    println!("{}", rust_str);
}
```

> **Предупреждение**: `CString::new()` вернёт ошибку, если во входных данных есть внутренний нулевой байт `\0`. Всегда обрабатывайте `Result`. В примерах FFI ниже `CStr` встречается часто.

- Методы ```FFI``` нужно помечать ```#[no_mangle]```, чтобы компилятор не исказил имя
- Крейт собираем как статическую библиотеку
    ````
    #[no_mangle] 
    pub extern "C" fn add(left: u64, right: u64) -> u64 {
        left + right
    }
    ````
- Скомпилируем такой код C и скомпонуем его с нашей статической библиотекой.
    ````
    #include <stdio.h>
    #include <stdint.h>
    extern uint64_t add(uint64_t, uint64_t);
    int main() {
        printf("Add returned %llu\n", add(21, 21));
    }
    ```` 

### Сложный пример FFI
- В примерах ниже создадим интерфейс журналирования на Rust и откроем его для
[PYTHON] и ```C```
    - Увидим, как один и тот же интерфейс применяется из самого Rust и из C
    - Рассмотрим применение средств вроде ```cbindgen``` для создания заголовочных файлов ```C```
    - Увидим, как обёртки ```unsafe``` служат мостом к безопасному коду Rust

## Вспомогательные функции журнала
```rust
fn create_or_open_log_file(log_file: &str, overwrite: bool) -> Result<File, String> {
    if overwrite {
        File::create(log_file).map_err(|e| e.to_string())
    } else {
        OpenOptions::new()
            .write(true)
            .append(true)
            .open(log_file)
            .map_err(|e| e.to_string())
    }
}

fn log_to_file(file_handle: &mut File, message: &str) -> Result<(), String> {
    file_handle
        .write_all(message.as_bytes())
        .map_err(|e| e.to_string())
}
```

## Структура журнала
```rust
struct SimpleLogger {
    log_level: LogLevel,
    file_handle: File,
}

impl SimpleLogger {
    fn new(log_file: &str, overwrite: bool, log_level: LogLevel) -> Result<Self, String> {
        let file_handle = create_or_open_log_file(log_file, overwrite)?;
        Ok(Self {
            file_handle,
            log_level,
        })
    }

    fn log_message(&mut self, log_level: LogLevel, message: &str) -> Result<(), String> {
        if log_level as u32 <= self.log_level as u32 {
            let timestamp = Local::now().format("%Y-%m-%d %H:%M:%S").to_string();
            let message = format!("Simple: {timestamp} {log_level} {message}\n");
            log_to_file(&mut self.file_handle, &message)
        } else {
            Ok(())
        }
    }
}
```

## Тестирование
- Проверять поведение на Rust очень просто
    - Методы тестов помечают ```#[test]```, и они не попадают в готовый файл
    - Подменные методы для тестов создавать легко
```rust
#[test]
fn testfunc() -> Result<(), String> {
    let mut logger = SimpleLogger::new("test.log", false, LogLevel::INFO)?;
    logger.log_message(LogLevel::TRACELEVEL1, "Hello world")?;
    logger.log_message(LogLevel::CRITICAL, "Critical message")?;
    Ok(()) // Компилятор сам уничтожит logger здесь
}
```
```bash
cargo test
```

## FFI между C и Rust
- cbindgen отлично создаёт заголовочные файлы для экспортируемых функций Rust
    - Устанавливается через cargo
```bash
cargo install cbindgen
cbindgen 
```
- Функции и структуры экспортируются через ```#[no_mangle]``` и ```#[repr(C)]```
    - Примем общий приём интерфейса: передаём `**` на настоящую реализацию и возвращаем 0 при успехе и ненулевое значение при ошибке
    - **Непрозрачные и прозрачные структуры**: наш `SimpleLogger` передаётся как *непрозрачный указатель* `*mut SimpleLogger`, сторона C никогда не обращается к его полям, поэтому `#[repr(C)]` **не** нужен. `#[repr(C)]` берите, когда код C читает или пишет поля структуры напрямую:

```rust
// Непрозрачная: C держит только указатель и не смотрит поля. #[repr(C)] не нужен.
struct SimpleLogger { /* поля только для Rust */ }

// Прозрачная: C читает и пишет поля напрямую. #[repr(C)] ОБЯЗАТЕЛЕН.
#[repr(C)]
pub struct Point {
    pub x: f64,
    pub y: f64,
}
```
```c
typedef struct SimpleLogger SimpleLogger;
uint32_t create_simple_logger(const char *file_name, struct SimpleLogger **out_logger);
uint32_t log_entry(struct SimpleLogger *logger, const char *message);
uint32_t drop_logger(struct SimpleLogger *logger);
```

- Заметьте, что нужно много проверок корректности
- Приходится явно удерживать память, чтобы Rust не освободил её сам
```rust
#[no_mangle] 
pub extern "C" fn create_simple_logger(file_name: *const std::os::raw::c_char, out_logger: *mut *mut SimpleLogger) -> u32 {
    use std::ffi::CStr;
    // Убеждаемся, что указатель не NULL
    if file_name.is_null() || out_logger.is_null() {
        return 1;
    }
    // Безопасность: переданный указатель либо NULL, либо завершается нулём по договору
    let file_name = unsafe {
        CStr::from_ptr(file_name)
    };
    let file_name = file_name.to_str();
    // Убеждаемся, что в file_name нет мусорных символов
    if file_name.is_err() {
        return 1;
    }
    let file_name = file_name.unwrap();
    // Берём значения по умолчанию: в рабочем коде их передают
    let new_logger = SimpleLogger::new(file_name, true, LogLevel::CRITICAL);
    // Проверяем, что журнал создан
    if new_logger.is_err() {
        return 1;
    }
    let new_logger = Box::new(new_logger.unwrap());
    // Это не даёт уничтожить Box при выходе из области видимости
    let logger_ptr: *mut SimpleLogger = Box::leak(new_logger);
    // Безопасность: logger не null, а logger_ptr годен
    unsafe {
        *out_logger = logger_ptr;
    }
    return 0;
}
```

- В ```log_entry()``` такие же проверки ошибок
```rust
#[no_mangle]
pub extern "C" fn log_entry(logger: *mut SimpleLogger, message: *const std::os::raw::c_char) -> u32 {
    use std::ffi::CStr;
    if message.is_null() || logger.is_null() {
        return 1;
    }
    // Безопасность: message не null
    let message = unsafe {
        CStr::from_ptr(message)
    };
    let message = message.to_str();
    // Убеждаемся, что в message нет мусорных символов
    if message.is_err() {
        return 1;
    }
    // Безопасность: logger годен, ранее создан в create_simple_logger()
    unsafe {
        (*logger).log_message(LogLevel::CRITICAL, message.unwrap()).is_err() as u32
    }
}

#[no_mangle]
pub extern "C" fn drop_logger(logger: *mut SimpleLogger) -> u32 {
    if logger.is_null() {
        return 1;
    }
    // Безопасность: logger годен, ранее создан в create_simple_logger()
    unsafe {
        // Здесь создаётся Box<SimpleLogger>, который уничтожается при выходе из области
        let _ = Box::from_raw(logger);
    }
    0
}
```

- Проверить FFI можно на Rust или программой на C
```rust
#[test]
fn test_c_logger() {
    // Запись c".." создаёт строку с завершающим NULL
    let file_name = c"test.log".as_ptr() as *const std::os::raw::c_char;
    let mut c_logger: *mut SimpleLogger = std::ptr::null_mut();
    assert_eq!(create_simple_logger(file_name, &mut c_logger), 0);
    // Так строку c"..." создают вручную
    let message = b"message from C\0".as_ptr() as *const std::os::raw::c_char;
    assert_eq!(log_entry(c_logger, message), 0);
    drop_logger(c_logger);
}
```
```c
#include "logger.h"
...
int main() {
    SimpleLogger *logger = NULL;
    if (create_simple_logger("test.log", &logger) == 0) {
        log_entry(logger, "Hello from C");
        drop_logger(logger); /*Нужно, чтобы закрыть дескриптор и прочее*/
    } 
    ...
}
```

## Как обеспечить корректность небезопасного кода
- Кратко: ```unsafe``` требует обдуманных решений
    - Всегда описывайте допущения о безопасности и проверяйте код со специалистами
    - Применяйте средства вроде cbindgen, Miri и Valgrind, они помогают проверить корректность
    - **Паника не должна разворачиваться через границу FFI**: это неопределённое поведение. Перехватывайте её через `std::panic::catch_unwind` на входе FFI или задайте `panic = "abort"` в профиле
    - Если структура передаётся через FFI, помечайте её `#[repr(C)]`, чтобы гарантировать совместимую с C раскладку памяти
    - Смотрите https://doc.rust-lang.org/nomicon/intro.html, это «Rustonomicon», тёмные искусства небезопасного Rust
    - Обращайтесь за помощью к внутренним специалистам

### Средства проверки: Miri и Valgrind

Разработчику на C++ знакомы Valgrind и санитайзеры. В Rust есть они же **и** Miri, который
для неопределённого поведения, специфичного для Rust, гораздо точнее:

| | **Miri** | **Valgrind** | **Санитайзеры C++ (ASan, MSan, UBSan)** |
|---|---------|-------------|--------------------------------------|
| **Что ловит** | Неопределённое поведение Rust: наложенные заимствования, негодные дискриминанты `enum`, чтение неинициализированной памяти, нарушения наложения ссылок | Утечки памяти, использование после освобождения, негодные чтения и записи, неинициализированную память | Переполнение буфера, использование после освобождения, гонки данных, неопределённое поведение |
| **Как работает** | Исполняет MIR, промежуточное представление Rust, без машинного кода | Инструментирует собранный файл при работе | Инструментирует при компиляции |
| **FFI** | ❌ Границу FFI не пересекает, вызовы C пропускает | ✅ Работает с любым собранным файлом, включая FFI | ✅ Работает, если код C тоже собран с санитайзерами |
| **Скорость** | Примерно в 100 раз медленнее обычной работы | Примерно в 10–50 раз медленнее | Примерно в 2–5 раз медленнее |
| **Когда применять** | Чистый `unsafe` в Rust, инварианты структур данных | Код FFI, интеграционные тесты всего файла | Сторона C и C++ в FFI, тесты с требованиями к скорости |
| **Ловит ошибки наложения ссылок** | ✅ Модель Stacked Borrows | ❌ | Частично, TSan для гонок данных |

**Рекомендация**: применяйте **оба**: Miri для чистого `unsafe` в Rust, Valgrind для
интеграции FFI.

- **Miri** ловит неопределённое поведение Rust, которого Valgrind не видит: нарушения наложения ссылок, негодные значения перечислений, наложенные заимствования:
    ````
    rustup +nightly component add miri
    cargo +nightly miri test                    # Все тесты под Miri
    cargo +nightly miri test -- test_name       # Конкретный тест
    ````
    > ⚠️ Miri требует nightly и не выполняет вызовы FFI. Выносите небезопасную логику Rust в отдельные тестируемые единицы.

- **Valgrind**: знакомое средство, работает с собранным файлом, включая FFI:
    ````
    sudo apt install valgrind
    cargo install cargo-valgrind
    cargo valgrind test                         # Все тесты под Valgrind
    ````
    > Ловит утечки в приёмах `Box::leak` и `Box::from_raw`, частых в коде FFI.

- **cargo-careful** запускает тесты с дополнительными проверками при работе, между обычными тестами и Miri:
    ````
    cargo install cargo-careful
    cargo +nightly careful test
    ````

## Итоги по небезопасному Rust
- ```cbindgen``` отлично подходит для FFI из C в Rust
    - Для интерфейсов FFI в другую сторону применяйте ```bindgen```, смотрите его обширную документацию
- **Не считайте свой небезопасный код верным и не считайте, что его можно применять из безопасного Rust. Ошибиться очень легко, и даже код, который явно работает правильно, может быть неверным по тонким причинам**
    - Применяйте средства проверки корректности
    - Если сомнения остаются, обращайтесь к специалистам
- Следите, чтобы у кода ```unsafe``` были комментарии с явным описанием допущений и объяснением, почему код верен
    - У мест вызова ```unsafe``` тоже должны быть комментарии о безопасности, а ограничения нужно соблюдать

# Упражнение: безопасная обёртка над FFI

🔴 **Сложный уровень**: требует понимания блоков `unsafe`, сырых указателей и проектирования безопасного API

- Напишите безопасную обёртку на Rust вокруг небезопасной функции в стиле FFI. Упражнение моделирует вызов функции C, которая пишет форматированную строку в буфер, предоставленный вызывающим.
- **Шаг 1**. Реализуйте небезопасную функцию `unsafe_greet`, которая пишет приветствие в сырой буфер `*mut u8`
- **Шаг 2**. Напишите безопасную обёртку `safe_greet`, которая выделяет `Vec<u8>`, вызывает небезопасную функцию и возвращает `String`
- **Шаг 3**. Добавьте комментарии `// Safety:` к каждому блоку `unsafe`

**Начальный код:**
```rust
use std::fmt::Write as _;

/// Моделирует функцию C: пишет "Hello, <name>!" в buffer.
/// Возвращает число записанных байт без завершающего нуля.
/// # Безопасность
/// - `buf` должен указывать как минимум на `buf_len` записываемых байт
/// - `name` должен быть годным указателем на строку C с завершающим нулём
unsafe fn unsafe_greet(buf: *mut u8, buf_len: usize, name: *const u8) -> isize {
    // СДЕЛАТЬ: создайте приветствие, скопируйте байты в buf, верните длину
    // Подсказка: применяйте std::ffi::CStr::from_ptr или перебирайте байты вручную
    todo!()
}

/// Безопасная обёртка: в открытом API нет unsafe
fn safe_greet(name: &str) -> Result<String, String> {
    // СДЕЛАТЬ: выделите буфер Vec<u8>, создайте имя с завершающим нулём,
    // вызовите unsafe_greet в блоке unsafe с комментарием о безопасности
    // и преобразуйте результат обратно в String
    todo!()
}

fn main() {
    match safe_greet("Rustacean") {
        Ok(msg) => println!("{msg}"),
        Err(e) => eprintln!("Error: {e}"),
    }
    // Ожидаемый вывод: Hello, Rustacean!
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use std::ffi::CStr;

/// Моделирует функцию C: пишет "Hello, <name>!" в buffer.
/// Возвращает число записанных байт или -1, если буфер мал.
/// # Безопасность
/// - `buf` должен указывать как минимум на `buf_len` записываемых байт
/// - `name` должен быть годным указателем на строку C с завершающим нулём
unsafe fn unsafe_greet(buf: *mut u8, buf_len: usize, name: *const u8) -> isize {
    // Безопасность: вызывающий гарантирует, что name это годная строка с завершающим нулём
    let name_cstr = unsafe { CStr::from_ptr(name as *const std::os::raw::c_char) };
    let name_str = match name_cstr.to_str() {
        Ok(s) => s,
        Err(_) => return -1,
    };
    let greeting = format!("Hello, {}!", name_str);
    if greeting.len() > buf_len {
        return -1;
    }
    // Безопасность: buf указывает как минимум на buf_len записываемых байт по гарантии вызывающего
    unsafe {
        std::ptr::copy_nonoverlapping(greeting.as_ptr(), buf, greeting.len());
    }
    greeting.len() as isize
}

/// Безопасная обёртка: в открытом API нет unsafe
fn safe_greet(name: &str) -> Result<String, String> {
    let mut buffer = vec![0u8; 256];
    // Создаём версию name с завершающим нулём для API C
    let name_with_null: Vec<u8> = name.bytes().chain(std::iter::once(0)).collect();

    // Безопасность: в buffer 256 записываемых байт, name_with_null завершается нулём
    let bytes_written = unsafe {
        unsafe_greet(buffer.as_mut_ptr(), buffer.len(), name_with_null.as_ptr())
    };

    if bytes_written < 0 {
        return Err("Buffer too small or invalid name".to_string());
    }

    String::from_utf8(buffer[..bytes_written as usize].to_vec())
        .map_err(|e| format!("Invalid UTF-8: {e}"))
}

fn main() {
    match safe_greet("Rustacean") {
        Ok(msg) => println!("{msg}"),
        Err(e) => eprintln!("Error: {e}"),
    }
}
// Вывод:
// Hello, Rustacean!
```

</details>

----
