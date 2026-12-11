## Связь перечислений с Option и Result

> **Что вы изучите:** как Rust заменяет нулевые указатели на `Option<T>`, а исключения на `Result<T, E>`, и как оператор `?` делает передачу ошибок короткой. Это самый характерный приём Rust: ошибки это значения, а не скрытые переходы управления.

- Помните тип `enum` из прошлой главы? `Option` и `Result` в Rust это просто перечисления из стандартной библиотеки:
```rust
// Именно так Option и объявлена в std:
enum Option<T> {
    Some(T),  // Содержит значение
    None,     // Значения нет
}

// А так Result:
enum Result<T, E> {
    Ok(T),    // Успех со значением
    Err(E),   // Ошибка с подробностями
}
```
- Значит всё, что вы узнали о сопоставлении с образцом через `match`, работает и с `Option`, и с `Result`
- В Rust **нет нулевого указателя**: его заменяет `Option<T>`, и компилятор требует обработать случай `None`

### Сравнение с C++: исключения и Result
| **Приём C++** | **Аналог в Rust** | **Преимущество** |
|----------------|--------------------|--------------|
| `throw std::runtime_error(msg)` | `Err(MyError::Runtime(msg))` | Ошибка в типе возврата: забыть обработать нельзя |
| `try { } catch (...) { }` | `match result { Ok(v) => ..., Err(e) => ... }` | Скрытых переходов управления нет |
| `std::optional<T>` | `Option<T>` | Полное сопоставление обязательно: забыть None нельзя |
| Пометка `noexcept` | Поведение по умолчанию: все функции Rust «noexcept» | Исключений не существует |
| `errno` и коды возврата | `Result<T, E>` | Типобезопасно, игнорировать нельзя |

# Тип Option в Rust
- Тип ```Option``` в Rust это ```enum``` всего с двумя вариантами: ```Some<T>``` и ```None```
    - Смысл в том, что это тип, допускающий отсутствие значения: он либо содержит годное значение этого типа, ```Some<T>```, либо годного значения нет, ```None```
    - Тип ```Option``` применяют в API, где операция либо завершается успешно и возвращает годное значение, либо отказывает, но конкретная ошибка не важна. Например, поиск целого числа в строке
```rust
fn main() {
    // Возвращает Option<usize>
    let a = "1234".find("1");
    match a {
        Some(a) => println!("Found 1 at index {a}"),
        None => println!("Couldn't find 1")
    }
}
```

# Тип Option в Rust
- ```Option``` в Rust обрабатывают разными способами
    - ```unwrap()``` паникует, если ```Option<T>``` равна ```None```, иначе возвращает ```T```; это наименее желательный способ
    - ```or()``` возвращает альтернативное значение
    - ```if let``` позволяет проверить ```Some<T>```

> **Рабочие приёмы**: смотрите [Безопасное получение значения через unwrap_or](ch17-2-avoiding-unchecked-indexing.md#безопасное-получение-значения-через-unwrap_or) и [Функциональные преобразования: map, map_err, find_map](ch17-2-avoiding-unchecked-indexing.md#функциональные-преобразования-map-map_err-find_map) о примерах из рабочего кода на Rust.
```rust
fn main() {
  // Возвращает Option<usize>
  let a = "1234".find("1");
  println!("{a:?} {}", a.unwrap());
  let a = "1234".find("5").or(Some(42));
  println!("{a:?}");
  if let Some(a) = "1234".find("1") {
      println!("{a}");
  } else {
    println!("Not found in string");
  }
  // Здесь будет паника
  // "1234".find("5").unwrap();
}
```

# Тип Result в Rust
- Result это ```enum```, похожее на ```Option```, с двумя вариантами: ```Ok<T>``` и ```Err<E>```
    - ```Result``` широко применяют в API Rust, которые могут отказать. Смысл: при успехе функция возвращает ```Ok<T>```, при отказе возвращает конкретную ошибку ```Err<E>```
```rust
  use std::num::ParseIntError;
  fn main() {
  let a : Result<i32, ParseIntError>  = "1234z".parse();
  match a {
      Ok(n) => println!("Parsed {n}"),
      Err(e) => println!("Parsing failed {e:?}"),
  }
  let a : Result<i32, ParseIntError>  = "1234z".parse().or(Ok(-1));
  println!("{a:?}");
  if let Ok(a) = "1234".parse::<i32>() {
    println!("Let OK {a}");  
  }
  // Здесь будет паника
  //"1234z".parse().unwrap();
}
```

## Option и Result: две стороны одной медали

`Option` и `Result` тесно связаны: `Option<T>` по сути это `Result<T, ()>`, то есть результат, в котором ошибка не несёт сведений:

| `Option<T>` | `Result<T, E>` | Смысл |
|-------------|---------------|---------|
| `Some(value)` | `Ok(value)` | Успех: значение есть |
| `None` | `Err(error)` | Отказ: значения нет, либо есть подробности ошибки |

**Преобразование между ними:**

```rust
fn main() {
    let opt: Option<i32> = Some(42);
    let res: Result<i32, &str> = opt.ok_or("value was None");  // Option в Result
    
    let res: Result<i32, &str> = Ok(42);
    let opt: Option<i32> = res.ok();  // Result в Option, ошибка отбрасывается
    
    // У них много общих методов:
    // .map(), .and_then(), .unwrap_or(), .unwrap_or_else(), .is_some() и .is_ok()
}
```

> **Практическое правило**: берите `Option`, когда отсутствие значения это норма, например при поиске по ключу. Берите `Result`, когда отказ требует объяснения: ввод-вывод, разбор данных.

# Упражнение: функция log() через Option

🟢 **Для начала**

- Реализуйте функцию ```log()``` с параметром ```Option<&str>```. Если параметр равен ```None```, напечатайте строку по умолчанию
- Функция должна возвращать ```Result``` с ```()``` и при успехе, и при ошибке; в этом случае ошибки не будет никогда

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
fn log(message: Option<&str>) -> Result<(), ()> {
    match message {
        Some(msg) => println!("LOG: {msg}"),
        None => println!("LOG: (no message provided)"),
    }
    Ok(())
}

fn main() {
    let _ = log(Some("System initialized"));
    let _ = log(None);
    
    // Вариант через unwrap_or:
    let msg: Option<&str> = None;
    println!("LOG: {}", msg.unwrap_or("(default message)"));
}
// Вывод:
// LOG: System initialized
// LOG: (no message provided)
// LOG: (default message)
```

</details>

----
# Обработка ошибок в Rust
 - Ошибки в Rust бывают необратимыми, то есть фатальными, и обратимыми. Фатальные ошибки дают ```panic```
    - Как правило, ситуаций с ```panic``` стоит избегать. ```panic``` возникает из-за ошибок в программе: выход за границы индекса, вызов ```unwrap()``` у ```Option<None>``` и подобное
    - Явные ```panic``` допустимы для условий, которые считаются невозможными. Макросы ```panic!``` и ```assert!``` служат для проверок
```rust
fn main() {
   let x : Option<u32> = None;
   // println!("{x}", x.unwrap()); // Будет паника
   println!("{}", x.unwrap_or(0));  // Можно: напечатает 0
   let x = 41;
   //assert!(x == 42); // Будет паника
   //panic!("Something went wrong"); // Безусловная паника
   let _a = vec![0, 1];
   // println!("{}", a[2]); // Паника выхода за границы; применяйте a.get(2), он вернёт Option<T>
}
```

## Обработка ошибок: C++ и Rust

### Проблемы обработки ошибок через исключения в C++

```cpp
// Обработка ошибок в C++: исключения создают скрытые переходы управления
#include <fstream>
#include <stdexcept>

std::string read_config(const std::string& path) {
    std::ifstream file(path);
    if (!file.is_open()) {
        throw std::runtime_error("Cannot open: " + path);
    }
    std::string content;
    // А если getline даст исключение? Файл корректно закрыт?
    // С RAII да, но что с другими ресурсами?
    std::getline(file, content);
    return content;  // А если вызывающий не написал try и catch?
}

int main() {
    // ОШИБКА: забыли обернуть в try и catch!
    auto config = read_config("nonexistent.txt");
    // Исключение идёт молча, программа падает
    // Ничто в сигнатуре функции нас не предупредило
    return 0;
}
```

```mermaid
graph TD
    subgraph "Проблемы обработки ошибок в C++"
        CF["Вызов функции"]
        CR["throw или код возврата"]
        CIGNORE["[ERROR] Исключение не поймано<br/>или код возврата проигнорирован"]
        CCHECK["try и catch или проверка"]
        CERROR["Скрытые переходы управления<br/>throw не виден в сигнатуре"]
        CERRNO["Проверок при компиляции нет"]
        
        CF --> CR
        CR --> CIGNORE
        CR --> CCHECK
        CCHECK --> CERROR
        CERROR --> CERRNO
        
        CPROBLEMS["[ERROR] Исключения не видны в типах<br/>[ERROR] Скрытые переходы управления<br/>[ERROR] try и catch легко забыть<br/>[ERROR] Безопасность исключений сложна<br/>[ERROR] noexcept задаётся явно"]
    end
    
    subgraph "Система Result в Rust"
        RF["Вызов функции"]
        RR["Result&lt;T, E&gt;<br/>Ok(value) или Err(error)"]
        RMUST["[OK] Обработка обязательна<br/>при игнорировании ошибка компиляции"]
        RMATCH["Сопоставление с образцом<br/>match, if let, ?"]
        RDETAIL["Подробности ошибки<br/>свой типы ошибок"]
        RSAFE["Типобезопасно<br/>глобального состояния нет"]
        
        RF --> RR
        RR --> RMUST
        RMUST --> RMATCH
        RMATCH --> RDETAIL
        RDETAIL --> RSAFE
        
        RBENEFITS["[OK] Обработка ошибок обязательна<br/>[OK] Ошибки типобезопасны<br/>[OK] Подробности ошибки есть<br/>[OK] Складываются через ?<br/>[OK] Ноль затрат при работе"]
    end
    
    style CPROBLEMS fill:#ff6b6b,color:#000
    style RBENEFITS fill:#91e5a3,color:#000
    style CIGNORE fill:#ff6b6b,color:#000
    style RMUST fill:#91e5a3,color:#000
```

### Схема `Result<T, E>`

```rust
// Обработка ошибок в Rust: полная и обязательная
use std::fs::File;
use std::io::Read;

fn read_file_content(filename: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(filename)?;  // ? сам передаёт ошибку дальше
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)  // Случай успеха
}

fn main() {
    match read_file_content("example.txt") {
        Ok(content) => println!("File content: {}", content),
        Err(error) => println!("Failed to read file: {}", error),
        // Компилятор требует обработать оба случая!
    }
}
```

```mermaid
graph TD
    subgraph "Поток Result&lt;T, E&gt;"
        START["Функция начинается"]
        OP1["File::open()"]
        CHECK1{{"Проверка Result"}}
        OP2["file.read_to_string()"]
        CHECK2{{"Проверка Result"}}
        SUCCESS["Ok(contents)"]
        ERROR1["Err(io::Error)"]
        ERROR2["Err(io::Error)"]
        
        START --> OP1
        OP1 --> CHECK1
        CHECK1 -->|"Ok(file)"| OP2
        CHECK1 -->|"Err(e)"| ERROR1
        OP2 --> CHECK2
        CHECK2 -->|"Ok(())"| SUCCESS
        CHECK2 -->|"Err(e)"| ERROR2
        
        ERROR1 --> PROPAGATE["Оператор ?<br/>передаёт ошибку"]
        ERROR2 --> PROPAGATE
        PROPAGATE --> CALLER["Вызывающий обязан<br/>обработать ошибку"]
    end
    
    subgraph "Варианты обработки"
        MATCH["match result"]
        IFLET["if let Ok(val) = result"]
        UNWRAP["result.unwrap()<br/>[WARNING] паника при ошибке"]
        EXPECT["result.expect(msg)<br/>[WARNING] паника с текстом"]
        UNWRAP_OR["result.unwrap_or(default)<br/>[OK] безопасное значение по умолчанию"]
        QUESTION["result?<br/>[OK] ранний возврат"]
        
        MATCH --> SAFE1["[OK] обработаны оба случая"]
        IFLET --> SAFE2["[OK] обработан случай ошибки"]
        UNWRAP_OR --> SAFE3["[OK] значение возвращается всегда"]
        QUESTION --> SAFE4["[OK] ошибка передана вызывающему"]
        UNWRAP --> UNSAFE1["[ERROR] возможна паника"]
        EXPECT --> UNSAFE2["[ERROR] возможна паника"]
    end
    
    style SUCCESS fill:#91e5a3,color:#000
    style ERROR1 fill:#ffa07a,color:#000
    style ERROR2 fill:#ffa07a,color:#000
    style SAFE1 fill:#91e5a3,color:#000
    style SAFE2 fill:#91e5a3,color:#000
    style SAFE3 fill:#91e5a3,color:#000
    style SAFE4 fill:#91e5a3,color:#000
    style UNSAFE1 fill:#ff6b6b,color:#000
    style UNSAFE2 fill:#ff6b6b,color:#000
```

# Обработка ошибок в Rust
- Для обратимых ошибок Rust применяет перечисление ```enum Result<T, E>```
    - Вариант ```Ok<T>``` содержит результат при успехе, а ```Err<E>``` содержит ошибку
```rust
fn main() {
    let x = "1234x".parse::<u32>();
    match x {
        Ok(x) => println!("Parsed number {x}"),
        Err(e) => println!("Parsing error {e:?}"),
    }
    let x  = "1234".parse::<u32>();
    // То же, но с корректным числом
    if let Ok(x) = &x {
        println!("Parsed number {x}")
    } else if let Err(e) = &x {
        println!("Error: {e:?}");
    }
}
```

# Обработка ошибок в Rust
- Оператор-попытка ```?``` это удобное сокращение для шаблона ```match``` с ```Ok``` и ```Err```
    - Заметьте, что метод должен возвращать ```Result<T, E>```, иначе ```?``` не применить
    - Тип ```Result<T, E>``` можно менять. В примере ниже возвращается тот же тип ошибки ```std::num::ParseIntError```, что и у ```str::parse()```
```rust
fn double_string_number(s : &str) -> Result<u32, std::num::ParseIntError> {
   let x = s.parse::<u32>()?; // При ошибке управление возвращается сразу
   Ok(x*2)
}
fn main() {
    let result = double_string_number("1234");
    println!("{result:?}");
    let result = double_string_number("1234x");
    println!("{result:?}");
}
```

# Обработка ошибок в Rust
- Ошибки можно преобразовать в другие типы или в значения по умолчанию, см. https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or_default
```rust
// При ошибке тип ошибки меняется на ()
fn double_string_number(s : &str) -> Result<u32, ()> {
   let x = s.parse::<u32>().map_err(|_|())?; // При ошибке управление возвращается сразу
   Ok(x*2)
}
```
```rust
fn double_string_number(s : &str) -> Result<u32, ()> {
   let x = s.parse::<u32>().unwrap_or_default(); // При ошибке разбора даёт 0
   Ok(x*2)
}
```
```rust
fn double_optional_number(x : Option<u32>) -> Result<u32, ()> {
    // ok_or превращает Option<None> в Result<u32, ()>
    x.ok_or(()).map(|x|x*2) // .map() применяется только к Ok(u32)
}
```

# Упражнение: обработка ошибок

🟡 **Средний уровень**
- Реализуйте функцию ```log()``` с одним параметром u32. Если параметр не равен 42, верните ошибку. Тип ```Result<>``` для успеха и ошибки это ```()```
- Вызовите ```log()``` из функции, которая выходит с тем же типом ```Result<>```, если ```log()``` вернула ошибку. Иначе напечатайте сообщение, что log вызвана успешно

```rust
fn log(x: u32) -> ?? {

}

fn call_log(x: u32) -> ?? {
    // Вызовите log(x), затем сразу выйдите при ошибке
    println!("log was successfully called");
}

fn main() {
    call_log(42);
    call_log(43);
}
``` 

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
fn log(x: u32) -> Result<(), ()> {
    if x == 42 {
        Ok(())
    } else {
        Err(())
    }
}

fn call_log(x: u32) -> Result<(), ()> {
    log(x)?;  // При ошибке log() выходим сразу
    println!("log was successfully called with {x}");
    Ok(())
}

fn main() {
    let _ = call_log(42);  // Печатает: log was successfully called with 42
    let _ = call_log(43);  // Возвращает Err(()), ничего не печатает
}
// Вывод:
// log was successfully called with 42
```

</details>
