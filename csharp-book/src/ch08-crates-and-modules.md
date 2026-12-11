## Модули и крейты: организация кода

> **Что вы изучите:** систему модулей Rust в сравнении с пространствами имён и сборками C#, видимость `pub`, `pub(crate)` и `pub(super)`,
> организацию модулей по файлам, а также соответствие крейтов сборкам .NET.
>
> **Сложность:** 🟢 Начальный уровень

Понимать систему модулей Rust нужно, чтобы организовывать код и управлять зависимостями.
Для разработчика на C# это аналог пространств имён, сборок и пакетов NuGet.

### Модули Rust и пространства имён C#

#### Организация пространств имён в C#
```csharp
// Файл: Models/User.cs
namespace MyApp.Models
{
    public class User
    {
        public string Name { get; set; }
        public int Age { get; set; }
    }
}

// Файл: Services/UserService.cs
using MyApp.Models;

namespace MyApp.Services
{
    public class UserService
    {
        public User CreateUser(string name, int age)
        {
            return new User { Name = name, Age = age };
        }
    }
}

// Файл: Program.cs
using MyApp.Models;
using MyApp.Services;

namespace MyApp
{
    class Program
    {
        static void Main(string[] args)
        {
            var service = new UserService();
            var user = service.CreateUser("Alice", 30);
        }
    }
}
```

#### Организация модулей в Rust
```rust
// Файл: src/models.rs
pub struct User {
    pub name: String,
    pub age: u32,
}

impl User {
    pub fn new(name: String, age: u32) -> User {
        User { name, age }
    }
}

// Файл: src/services.rs
use crate::models::User;

pub struct UserService;

impl UserService {
    pub fn create_user(name: String, age: u32) -> User {
        User::new(name, age)
    }
}

// Файл: src/lib.rs (или main.rs)
pub mod models;
pub mod services;

use models::User;
use services::UserService;

fn main() {
    let service = UserService;
    let user = UserService::create_user("Alice".to_string(), 30);
}
```

### Иерархия модулей и видимость

```mermaid
graph TD
    Crate["crate, корень"] --> ModA["mod data"]
    Crate --> ModB["mod api"]
    ModA --> SubA1["pub struct Repo"]
    ModA --> SubA2["fn helper, закрытая"]
    ModB --> SubB1["pub fn handle()"]
    ModB --> SubB2["pub(crate) fn internal()"]
    ModB --> SubB3["pub(super) fn parent_only()"]

    style SubA1 fill:#c8e6c9,color:#000
    style SubA2 fill:#ffcdd2,color:#000
    style SubB1 fill:#c8e6c9,color:#000
    style SubB2 fill:#fff9c4,color:#000
    style SubB3 fill:#fff9c4,color:#000
```

> 🟢 Зелёный означает открыто везде &nbsp;|&nbsp; 🟡 Жёлтый означает ограниченную видимость &nbsp;|&nbsp; 🔴 Красный означает закрыто

#### Модификаторы видимости C#
```csharp
namespace MyApp.Data
{
    // public доступен отовсюду
    public class Repository
    {
        // private только внутри этого класса
        private string connectionString;
        
        // internal внутри этой сборки
        internal void Connect() { }
        
        // protected этот класс и наследники
        protected virtual void Initialize() { }
        
        // public доступен отовсюду
        public void Save(object data) { }
    }
}
```

#### Правила видимости Rust
```rust
// В Rust всё закрыто по умолчанию
mod data {
    struct Repository {  // Закрытая структура
        connection_string: String,  // Закрытое поле
    }
    
    impl Repository {
        fn new() -> Repository {  // Закрытая функция
            Repository {
                connection_string: "localhost".to_string(),
            }
        }
        
        pub fn connect(&self) {  // Открытый метод
            // Доступен только внутри этого модуля и его потомков
        }
        
        pub(crate) fn initialize(&self) {  // Открыто на уровне крейта
            // Доступно в любом месте этого крейта
        }
        
        pub(super) fn internal_method(&self) {  // Открыто для родительского модуля
            // Доступно в родительском модуле
        }
    }
    
    // Открытая структура: доступна снаружи модуля
    pub struct PublicRepository {
        pub data: String,  // Открытое поле
        private_data: String,  // Закрытое поле, без pub
    }
}

pub use data::PublicRepository;  // Повторный экспорт для внешнего применения
```

### Организация модулей по файлам

#### Структура проекта C#
```text
MyApp/
├── MyApp.csproj
├── Models/
│   ├── User.cs
│   └── Product.cs
├── Services/
│   ├── UserService.cs
│   └── ProductService.cs
├── Controllers/
│   └── ApiController.cs
└── Program.cs
```

#### Структура модулей Rust
```text
my_app/
├── Cargo.toml
└── src/
    ├── main.rs (или lib.rs)
    ├── models/
    │   ├── mod.rs        // Объявление модуля
    │   ├── user.rs
    │   └── product.rs
    ├── services/
    │   ├── mod.rs        // Объявление модуля
    │   ├── user_service.rs
    │   └── product_service.rs
    └── controllers/
        ├── mod.rs
        └── api_controller.rs
```

#### Приёмы объявления модулей
```rust
// src/models/mod.rs
pub mod user;      // Объявляет user.rs как подмодуль
pub mod product;   // Объявляет product.rs как подмодуль

// Повторный экспорт часто применяемых типов
pub use user::User;
pub use product::Product;

// src/main.rs
mod models;     // Объявляет models/ как модуль
mod services;   // Объявляет services/ как модуль

// Импорт конкретных элементов
use models::{User, Product};
use services::UserService;

// Или импорт всего модуля
use models::user::*;  // Импорт всех открытых элементов модуля user
```

***

## Крейты и сборки .NET

### Что такое крейт
В Rust **крейт** это основная единица компиляции и распространения кода, примерно как
**сборка** в .NET.

#### Модель сборок C#
```csharp
// MyLibrary.dll: скомпилированная сборка
namespace MyLibrary
{
    public class Calculator
    {
        public int Add(int a, int b) => a + b;
    }
}

// MyApp.exe: исполняемая сборка, которая ссылается на MyLibrary.dll
using MyLibrary;

class Program
{
    static void Main()
    {
        var calc = new Calculator();
        Console.WriteLine(calc.Add(2, 3));
    }
}
```

#### Модель крейтов Rust
```toml
# Cargo.toml библиотечного крейта
[package]
name = "my_calculator"
version = "0.1.0"
edition = "2021"

[lib]
name = "my_calculator"
```

```rust
// src/lib.rs: библиотечный крейт
pub struct Calculator;

impl Calculator {
    pub fn add(&self, a: i32, b: i32) -> i32 {
        a + b
    }
}
```

```toml
# Cargo.toml исполняемого крейта, который применяет библиотеку
[package]
name = "my_app"
version = "0.1.0"
edition = "2021"

[dependencies]
my_calculator = { path = "../my_calculator" }
```

```rust
// src/main.rs: исполняемый крейт
use my_calculator::Calculator;

fn main() {
    let calc = Calculator;
    println!("{}", calc.add(2, 3));
}
```

### Сравнение видов крейтов

| Понятие C# | Аналог в Rust | Назначение |
|------------|----------------|---------|
| Библиотека классов (.dll) | Библиотечный крейт | Переиспользуемый код |
| Консольное приложение (.exe) | Исполняемый крейт | Исполняемая программа |
| Пакет NuGet | Опубликованный крейт | Единица распространения |
| Сборка (.dll или .exe) | Скомпилированный крейт | Единица компиляции |
| Решение (.sln) | Рабочее пространство | Организация нескольких проектов |

### Рабочее пространство и решение

#### Структура решения C#
```xml
<!-- Структура MySolution.sln -->
<Solution>
    <Project Include="WebApi/WebApi.csproj" />
    <Project Include="Business/Business.csproj" />
    <Project Include="DataAccess/DataAccess.csproj" />
    <Project Include="Tests/Tests.csproj" />
</Solution>
```

#### Структура рабочего пространства Rust
```toml
# Cargo.toml в корне рабочего пространства
[workspace]
members = [
    "web_api",
    "business",
    "data_access",
    "tests"
]

[workspace.dependencies]
serde = "1.0"           # Общие версии зависимостей
tokio = "1.0"
```

```toml
# web_api/Cargo.toml
[package]
name = "web_api"
version = "0.1.0"
edition = "2021"

[dependencies]
business = { path = "../business" }
serde = { workspace = true }    # Берём версию из рабочего пространства
tokio = { workspace = true }
```

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: спроектируйте дерево модулей</strong> (нажмите, чтобы раскрыть)</summary>

Дана такая структура проекта на C#. Спроектируйте эквивалентное дерево модулей Rust:

```csharp
// C#
namespace MyApp.Services { public class AuthService { } }
namespace MyApp.Services { internal class TokenStore { } }
namespace MyApp.Models { public class User { } }
namespace MyApp.Models { public class Session { } }
```

Требования:
1. `AuthService` и обе модели должны быть открытыми
2. `TokenStore` должен быть закрыт внутри модуля `services`
3. Укажите структуру файлов **и** объявления `mod` с `pub` в `lib.rs`

<details>
<summary>🔑 Решение</summary>

Структура файлов:
```
src/
├── lib.rs
├── services/
│   ├── mod.rs
│   ├── auth_service.rs
│   └── token_store.rs
└── models/
    ├── mod.rs
    ├── user.rs
    └── session.rs
```

```rust,ignore
// src/lib.rs
pub mod services;
pub mod models;

// src/services/mod.rs
mod token_store;          // закрыт, как internal в C#
pub mod auth_service;     // открыт

// src/services/auth_service.rs
use super::token_store::TokenStore; // виден внутри модуля

pub struct AuthService;

impl AuthService {
    pub fn login(&self) { /* внутри применяет TokenStore */ }
}

// src/services/token_store.rs
pub(super) struct TokenStore; // виден только родителю, то есть services

// src/models/mod.rs
pub mod user;
pub mod session;

// src/models/user.rs
pub struct User {
    pub name: String,
}

// src/models/session.rs
pub struct Session {
    pub user_id: u64,
}
```

</details>
</details>

***
