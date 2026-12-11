## Основные крейты для разработчиков на C#

> **Что вы изучите:** крейты Rust, заменяющие частые библиотеки .NET: serde вместо JSON.NET,
> reqwest вместо HttpClient, tokio вместо Task и async, sqlx вместо Entity Framework,
> а также подробный разбор системы атрибутов serde в сравнении с `System.Text.Json`.
>
> **Сложность:** 🟡 Средний уровень

### Соответствие основных возможностей

```rust
// Зависимости Cargo.toml для разработчика на C#
[dependencies]
# Сериализация, как Newtonsoft.Json или System.Text.Json
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# HTTP-клиент, как HttpClient
reqwest = { version = "0.11", features = ["json"] }

# Асинхронная среда выполнения, как Task.Run и async/await
tokio = { version = "1.0", features = ["full"] }

# Обработка ошибок, как свои исключения
thiserror = "1.0"
anyhow = "1.0"

# Журналирование, как ILogger и Serilog
log = "0.4"
env_logger = "0.10"

# Дата и время, как DateTime
chrono = { version = "0.4", features = ["serde"] }

# UUID, как System.Guid
uuid = { version = "1.0", features = ["v4", "serde"] }

# Коллекции, как List<T> и Dictionary<K,V>.
# Базовые есть в std, для расширенных:
indexmap = "2.0"  # HashMap с сохранением порядка

# Конфигурация, как IConfiguration
config = "0.13"

# База данных, как Entity Framework
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "uuid", "chrono"] }

# Тестирование, как xUnit и NUnit.
# Базовое есть в std, для расширенных возможностей:
rstest = "0.18"  # Параметризованные тесты

# Подмена зависимостей, как Moq
mockall = "0.11"

# Параллельная обработка, как Parallel.ForEach
rayon = "1.7"
```

### Примеры применения

```rust
use serde::{Deserialize, Serialize};
use reqwest;
use tokio;
use thiserror::Error;
use chrono::{DateTime, Utc};
use uuid::Uuid;

// Модели данных, как POCO в C# с атрибутами
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct User {
    pub id: Uuid,
    pub name: String,
    pub email: String,
    #[serde(with = "chrono::serde::ts_seconds")]
    pub created_at: DateTime<Utc>,
}

// Свои типы ошибок, как свои исключения
#[derive(Error, Debug)]
pub enum ApiError {
    #[error("HTTP request failed: {0}")]
    Http(#[from] reqwest::Error),
    
    #[error("Serialization failed: {0}")]
    Serialization(#[from] serde_json::Error),
    
    #[error("User not found: {id}")]
    UserNotFound { id: Uuid },
    
    #[error("Validation failed: {message}")]
    Validation { message: String },
}

// Аналог класса службы
pub struct UserService {
    client: reqwest::Client,
    base_url: String,
}

impl UserService {
    pub fn new(base_url: String) -> Self {
        let client = reqwest::Client::builder()
            .timeout(std::time::Duration::from_secs(30))
            .build()
            .expect("Failed to create HTTP client");
            
        UserService { client, base_url }
    }
    
    // Асинхронный метод, как async Task<User> в C#
    pub async fn get_user(&self, id: Uuid) -> Result<User, ApiError> {
        let url = format!("{}/users/{}", self.base_url, id);
        
        let response = self.client
            .get(&url)
            .send()
            .await?;
        
        if response.status() == 404 {
            return Err(ApiError::UserNotFound { id });
        }
        
        let user = response.json::<User>().await?;
        Ok(user)
    }
    
    // Создание пользователя, как async Task<User> в C#
    pub async fn create_user(&self, name: String, email: String) -> Result<User, ApiError> {
        if name.trim().is_empty() {
            return Err(ApiError::Validation {
                message: "Name cannot be empty".to_string(),
            });
        }
        
        let new_user = User {
            id: Uuid::new_v4(),
            name,
            email,
            created_at: Utc::now(),
        };
        
        let response = self.client
            .post(&format!("{}/users", self.base_url))
            .json(&new_user)
            .send()
            .await?;
        
        let created_user = response.json::<User>().await?;
        Ok(created_user)
    }
}

// Пример применения, как метод Main в C#
#[tokio::main]
async fn main() -> Result<(), ApiError> {
    // Настраиваем журналирование, как ILogger
    env_logger::init();
    
    let service = UserService::new("https://api.example.com".to_string());
    
    // Создаём пользователя
    let user = service.create_user(
        "John Doe".to_string(),
        "john@example.com".to_string(),
    ).await?;
    
    println!("Created user: {:?}", user);
    
    // Читаем пользователя
    let retrieved_user = service.get_user(user.id).await?;
    println!("Retrieved user: {:?}", retrieved_user);
    
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;
    
    #[tokio::test]  // Как [Test] или [Fact] в C#
    async fn test_user_creation() {
        let service = UserService::new("http://localhost:8080".to_string());
        
        let result = service.create_user(
            "Test User".to_string(),
            "test@example.com".to_string(),
        ).await;
        
        assert!(result.is_ok());
        let user = result.unwrap();
        assert_eq!(user.name, "Test User");
        assert_eq!(user.email, "test@example.com");
    }
    
    #[test]
    fn test_validation() {
        // Синхронный тест
        let error = ApiError::Validation {
            message: "Invalid input".to_string(),
        };
        
        assert_eq!(error.to_string(), "Validation failed: Invalid input");
    }
}
```

***

<!-- ch15.1a: подробный разбор serde -->
## Serde подробно: сериализация JSON для разработчика на C#

Разработчик на C# активно применяет `System.Text.Json` или `Newtonsoft.Json`. В Rust
универсальная среда это **serde**, от слов serialize и deserialize. Понимание системы её
атрибутов открывает почти все задачи работы с данными.

### Базовый вывод: отправная точка
```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    name: String,
    age: u32,
    email: String,
}

let user = User { name: "Alice".into(), age: 30, email: "alice@co.com".into() };
let json = serde_json::to_string_pretty(&user)?;
let parsed: User = serde_json::from_str(&json)?;
```

```csharp
// Аналог в C#
public class User
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string Email { get; set; }
}
var json = JsonSerializer.Serialize(user, new JsonSerializerOptions { WriteIndented = true });
var parsed = JsonSerializer.Deserialize<User>(json);
```

### Атрибуты полей, как `[JsonProperty]`

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct ApiResponse {
    // Переименование поля в JSON, как [JsonPropertyName("user_id")]
    #[serde(rename = "user_id")]
    id: u64,

    // Разные имена для сериализации и разбора
    #[serde(rename(serialize = "userName", deserialize = "user_name"))]
    name: String,

    // Полностью пропустить поле, как [JsonIgnore]
    #[serde(skip)]
    internal_cache: Option<String>,

    // Пропускать только при сериализации
    #[serde(skip_serializing)]
    password_hash: String,

    // Значение по умолчанию, если в JSON поля нет
    #[serde(default)]
    is_active: bool,

    // Своё значение по умолчанию
    #[serde(default = "default_role")]
    role: String,

    // Вложенная структура поднимается в родителя, как [JsonExtensionData]
    #[serde(flatten)]
    metadata: Metadata,

    // Пропускать при сериализации, если значение None: null в JSON не попадает
    #[serde(skip_serializing_if = "Option::is_none")]
    nickname: Option<String>,
}

fn default_role() -> String { "viewer".into() }

#[derive(Serialize, Deserialize, Debug)]
struct Metadata {
    created_at: String,
    version: u32,
}
```

```csharp
// Аналоги атрибутов в C#
public class ApiResponse
{
    [JsonPropertyName("user_id")]
    public ulong Id { get; set; }

    [JsonIgnore]
    public string? InternalCache { get; set; }

    [JsonExtensionData]
    public Dictionary<string, JsonElement>? Metadata { get; set; }
}
```

### Представления перечислений, важное отличие от C#

Serde поддерживает **четыре разных представления** перечисления в JSON. В C# прямого
аналога нет, потому что перечисления C# всегда целые числа или строки.

```rust
use serde::{Deserialize, Serialize};

// 1. Внешняя метка, вариант по умолчанию, самый частый
#[derive(Serialize, Deserialize)]
enum Message {
    Text(String),
    Image { url: String, width: u32 },
    Ping,
}
// Вариант Text:  {"Text": "hello"}
// Вариант Image: {"Image": {"url": "...", "width": 100}}
// Вариант Ping:  "Ping"

// 2. Внутренняя метка, как размеченные объединения в других языках
#[derive(Serialize, Deserialize)]
#[serde(tag = "type")]
enum Event {
    Created { id: u64, name: String },
    Deleted { id: u64 },
    Updated { id: u64, fields: Vec<String> },
}
// {"type": "Created", "id": 1, "name": "Alice"}
// {"type": "Deleted", "id": 1}

// 3. Смежная метка: метка и содержимое в разных полях
#[derive(Serialize, Deserialize)]
#[serde(tag = "t", content = "c")]
enum ApiResult {
    Success(UserData),
    Error(String),
}
// {"t": "Success", "c": {"name": "Alice"}}
// {"t": "Error", "c": "not found"}

// 4. Без метки: serde пробует варианты по порядку
#[derive(Serialize, Deserialize)]
#[serde(untagged)]
enum FlexibleValue {
    Integer(i64),
    Float(f64),
    Text(String),
    Bool(bool),
}
// 42, 3.14, "hello", true: serde сам определяет вариант
```

### Своя сериализация, как `JsonConverter`
```rust
use serde::{Deserialize, Deserializer, Serialize, Serializer};

// Своя сериализация отдельного поля
#[derive(Serialize, Deserialize)]
struct Config {
    #[serde(serialize_with = "serialize_duration", deserialize_with = "deserialize_duration")]
    timeout: std::time::Duration,
}

fn serialize_duration<S: Serializer>(dur: &std::time::Duration, s: S) -> Result<S::Ok, S::Error> {
    s.serialize_u64(dur.as_millis() as u64)
}

fn deserialize_duration<'de, D: Deserializer<'de>>(d: D) -> Result<std::time::Duration, D::Error> {
    let ms = u64::deserialize(d)?;
    Ok(std::time::Duration::from_millis(ms))
}
// JSON: {"timeout": 5000}  ↔  Config { timeout: Duration::from_millis(5000) }
```

### Атрибуты уровня контейнера

```rust
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]  // Все поля в JSON получают camelCase
struct UserProfile {
    first_name: String,      // → "firstName"
    last_name: String,       // → "lastName"
    email_address: String,   // → "emailAddress"
}

#[derive(Serialize, Deserialize)]
#[serde(deny_unknown_fields)]  // Отклонять JSON с лишними полями, строгий разбор
struct StrictConfig {
    port: u16,
    host: String,
}
// serde_json::from_str::<StrictConfig>(r#"{"port":8080,"host":"localhost","extra":true}"#)
// → Ошибка: unknown field `extra`
```

### Краткий справочник атрибутов serde

| Атрибут | Уровень | Аналог в C# | Назначение |
|-----------|-------|---------------|---------|
| `#[serde(rename = "...")]` | Поле | `[JsonPropertyName]` | Переименование в JSON |
| `#[serde(skip)]` | Поле | `[JsonIgnore]` | Полностью пропустить |
| `#[serde(default)]` | Поле | Значение по умолчанию | Применить `Default::default()`, если поля нет |
| `#[serde(flatten)]` | Поле | `[JsonExtensionData]` | Поднять вложенную структуру в родителя |
| `#[serde(skip_serializing_if = "...")]` | Поле | `JsonIgnoreCondition` | Условный пропуск |
| `#[serde(rename_all = "camelCase")]` | Контейнер | `JsonSerializerOptions.PropertyNamingPolicy` | Соглашение об именах |
| `#[serde(deny_unknown_fields)]` | Контейнер | Нет аналога | Строгий разбор |
| `#[serde(tag = "type")]` | Перечисление | Шаблон дискриминатора | Внутренняя метка |
| `#[serde(untagged)]` | Перечисление | Нет аналога | Пробовать варианты по порядку |
| `#[serde(with = "...")]` | Поле | `[JsonConverter]` | Своя сериализация и разбор |

### Не только JSON: serde работает везде
```rust
// ОДИН и тот же вывод работает для ВСЕХ форматов: меняется только крейт
let user = User { name: "Alice".into(), age: 30, email: "a@b.com".into() };

let json  = serde_json::to_string(&user)?;        // JSON
let toml  = toml::to_string(&user)?;               // TOML, файлы конфигурации
let yaml  = serde_yaml::to_string(&user)?;          // YAML
let cbor  = serde_cbor::to_vec(&user)?;             // CBOR, двоичный и компактный
let msgpk = rmp_serde::to_vec(&user)?;              // MessagePack, двоичный

// Один #[derive(Serialize, Deserialize)] даёт все форматы
```

***
