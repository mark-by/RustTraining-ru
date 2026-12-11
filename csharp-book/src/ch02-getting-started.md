## Установка и настройка

> **Что вы изучите:** как установить Rust и настроить среду разработки, систему сборки Cargo в сравнении с MSBuild и NuGet,
> первую программу на Rust в сравнении с C#, а также чтение ввода из командной строки.
>
> **Сложность:** 🟢 Начальный уровень

### Установка Rust
```bash
# Установка Rust: работает в Windows, macOS и Linux
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# В Windows можно также скачать установщик: https://rustup.rs/
```

### Инструменты Rust и инструменты C#
| Инструмент C# | Аналог в Rust | Назначение |
|---------|----------------|---------|
| `dotnet new` | `cargo new` | Создать проект |
| `dotnet build` | `cargo build` | Собрать проект |
| `dotnet run` | `cargo run` | Запустить проект |
| `dotnet test` | `cargo test` | Запустить тесты |
| NuGet | Crates.io | Хранилище пакетов |
| MSBuild | Cargo | Система сборки |
| Visual Studio | VS Code и rust-analyzer | Среда разработки |

### Настройка среды разработки
1. **VS Code**, рекомендуется новичкам
   - Установите расширение "rust-analyzer"
   - Установите "CodeLLDB" для отладки

2. **Visual Studio** в Windows
   - Установите расширение поддержки Rust

3. **JetBrains RustRover**, полноценная среда разработки
   - Похожа на Rider для C#

***

## Ваша первая программа на Rust

### Hello World на C#
```csharp
// Program.cs
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```

### Hello World на Rust
```rust
// main.rs
fn main() {
    println!("Hello, World!");
}
```

### Главные различия для разработчика на C#
1. **Классы не нужны**: функции могут существовать на верхнем уровне
2. **Пространств имён нет**: вместо них система модулей
3. **`println!` это макрос**: обратите внимание на `!`
4. **Точка с запятой важна**: без неё в конце оператор становится выражением возврата
5. **Тип возврата не указан**: `main` возвращает `()` (единичный тип)

### Создание первого проекта
```bash
# Создаём проект, как 'dotnet new console'
cargo new hello_rust
cd hello_rust

# Создана такая структура:
# hello_rust/
# ├── Cargo.toml      (как файл .csproj)
# └── src/
#     └── main.rs     (как Program.cs)

# Запускаем проект, как 'dotnet run'
cargo run
```

***

## Cargo в сравнении с NuGet и MSBuild

### Настройка проекта

**C# (.csproj)**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  <PackageReference Include="Serilog" Version="3.0.1" />
</Project>
```

**Rust (Cargo.toml)**
```toml
[package]
name = "hello_rust"
version = "0.1.0"
edition = "2021"

[dependencies]
serde_json = "1.0"    # Как Newtonsoft.Json
log = "0.4"           # Как Serilog
```

### Частые команды Cargo
```bash
# Создание проекта
cargo new my_project
cargo new my_project --lib  # Создание библиотечного проекта

# Сборка и запуск
cargo build          # Как 'dotnet build'
cargo run            # Как 'dotnet run'
cargo test           # Как 'dotnet test'

# Управление пакетами
cargo add serde      # Добавить зависимость, как 'dotnet add package'
cargo update         # Обновить зависимости

# Сборка выпуска
cargo build --release  # Оптимизированная сборка
cargo run --release    # Запуск оптимизированной версии

# Документация
cargo doc --open     # Собрать и открыть документацию
```

### Рабочее пространство и решение

**Решение C# (.sln)**
```text
MySolution/
├── MySolution.sln
├── WebApi/
│   └── WebApi.csproj
├── Business/
│   └── Business.csproj
└── Tests/
    └── Tests.csproj
```

**Рабочее пространство Rust (Cargo.toml)**
```toml
[workspace]
members = [
    "web_api",
    "business", 
    "tests"
]
```

***

## Чтение ввода и аргументов командной строки

Любой разработчик на C# знает `Console.ReadLine()`. Вот как работать с вводом
пользователя, переменными среды и аргументами командной строки в Rust.

### Ввод с консоли
```csharp
// C#: чтение ввода пользователя
Console.Write("Enter your name: ");
string? name = Console.ReadLine();  // В .NET 6+ возвращает string?
Console.WriteLine($"Hello, {name}!");

// Разбор ввода
Console.Write("Enter a number: ");
if (int.TryParse(Console.ReadLine(), out int number))
{
    Console.WriteLine($"You entered: {number}");
}
else
{
    Console.WriteLine("That's not a valid number.");
}
```

```rust
use std::io::{self, Write};

fn main() {
    // Чтение строки ввода
    print!("Enter your name: ");
    io::stdout().flush().unwrap(); // сбрасываем буфер: print! не делает этого сам

    let mut name = String::new();
    io::stdin().read_line(&mut name).expect("Failed to read line");
    let name = name.trim(); // убираем перевод строки в конце
    println!("Hello, {name}!");

    // Разбор ввода
    print!("Enter a number: ");
    io::stdout().flush().unwrap();

    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("Failed to read");
    match input.trim().parse::<i32>() {
        Ok(number) => println!("You entered: {number}"),
        Err(_)     => println!("That's not a valid number."),
    }
}
```

### Аргументы командной строки
```csharp
// C#: чтение аргументов командной строки
static void Main(string[] args)
{
    if (args.Length < 1)
    {
        Console.WriteLine("Usage: program <filename>");
        return;
    }
    string filename = args[0];
    Console.WriteLine($"Processing {filename}");
}
```

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    //  args[0] это имя программы, как имя сборки в C#
    //  args[1..] это сами аргументы

    if args.len() < 2 {
        eprintln!("Usage: {} <filename>", args[0]); // eprintln! пишет в stderr
        std::process::exit(1);
    }
    let filename = &args[1];
    println!("Processing {filename}");
}
```

### Переменные среды
```csharp
// C#
string dbUrl = Environment.GetEnvironmentVariable("DATABASE_URL") ?? "localhost";
```

```rust
use std::env;

let db_url = env::var("DATABASE_URL").unwrap_or_else(|_| "localhost".to_string());
// env::var возвращает Result<String, VarError>: null нет!
```

### Утилиты командной строки на крейте `clap`

Для всего сложнее простого разбора аргументов берите крейт **`clap`**: это аналог
`System.CommandLine` в Rust или библиотек вроде `CommandLineParser`.

```toml
# Cargo.toml
[dependencies]
clap = { version = "4", features = ["derive"] }
```

```rust
use clap::Parser;

/// Простой обработчик файлов: этот комментарий становится текстом справки
#[derive(Parser, Debug)]
#[command(name = "processor", version, about)]
struct Args {
    /// Входной файл для обработки
    #[arg(short, long)]
    input: String,

    /// Выходной файл, по умолчанию стандартный вывод
    #[arg(short, long)]
    output: Option<String>,

    /// Включить подробное журналирование
    #[arg(short, long, default_value_t = false)]
    verbose: bool,

    /// Число рабочих потоков
    #[arg(short = 'j', long, default_value_t = 4)]
    threads: usize,
}

fn main() {
    let args = Args::parse(); // сам разбирает, проверяет и строит --help

    if args.verbose {
        println!("Input:   {}", args.input);
        println!("Output:  {:?}", args.output);
        println!("Threads: {}", args.threads);
    }

    // Используем args.input, args.output и прочие поля
}
```

```bash
# Справка создаётся автоматически:
$ processor --help
A simple file processor

Usage: processor [OPTIONS] --input <INPUT>

Options:
  -i, --input <INPUT>      Input file to process
  -o, --output <OUTPUT>    Output file (defaults to stdout)
  -v, --verbose            Enable verbose logging
  -j, --threads <THREADS>  Number of worker threads [default: 4]
  -h, --help               Print help
  -V, --version            Print version
```

```csharp
// Аналог на C# с System.CommandLine, кода заметно больше:
var inputOption = new Option<string>("--input", "Input file") { IsRequired = true };
var verboseOption = new Option<bool>("--verbose", "Enable verbose logging");
var rootCommand = new RootCommand("A simple file processor");
rootCommand.AddOption(inputOption);
rootCommand.AddOption(verboseOption);
rootCommand.SetHandler((input, verbose) => { /* ... */ }, inputOption, verboseOption);
await rootCommand.InvokeAsync(args);
// Подход clap через макрос derive короче и типобезопаснее
```

| C# | Rust | Замечания |
|----|------|-------|
| `Console.ReadLine()` | `io::stdin().read_line(&mut buf)` | Нужен буфер, возвращается `Result` |
| `int.TryParse(s, out n)` | `s.parse::<i32>()` | Возвращается `Result<i32, ParseIntError>` |
| `args[0]` | `env::args().nth(1)` | В Rust `args[0]` это имя программы |
| `Environment.GetEnvironmentVariable` | `env::var("KEY")` | Возвращается `Result`, а не значение с null |
| `System.CommandLine` | `clap` | Через derive, справка создаётся сама |

***
