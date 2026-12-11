## Частые приёмы C# в Rust

> **Что вы изучите:** как перевести шаблон хранилища, шаблон сборщика, внедрение зависимостей,
> цепочки LINQ, запросы Entity Framework и работу с конфигурацией с C# на идиоматичный Rust.
>
> **Сложность:** 🟡 Средний уровень

```mermaid
graph LR
    subgraph "Приём C#"
        I["interface IRepo&lt;T&gt;"] --> DI["Контейнер DI"]
        EX["try / catch"] --> LOG["ILogger"]
        LINQ["LINQ .Where().Select()"] --> LIST["List&lt;T&gt;"]
    end
    subgraph "Аналог в Rust"
        TR["trait Repo&lt;T&gt;"] --> GEN["Generic&lt;R: Repo&gt;"]
        RES["Result&lt;T, E&gt; и ?"] --> THISERR["thiserror / anyhow"]
        ITER[".iter().filter().map()"] --> VEC["Vec&lt;T&gt;"]
    end
    I -->|"становится"| TR
    EX -->|"становится"| RES
    LINQ -->|"становится"| ITER

    style TR fill:#c8e6c9,color:#000
    style RES fill:#c8e6c9,color:#000
    style ITER fill:#c8e6c9,color:#000
```

### Шаблон хранилища
```csharp
// Шаблон хранилища в C#
public interface IRepository<T> where T : IEntity
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

public class UserRepository : IRepository<User>
{
    private readonly DbContext _context;
    
    public UserRepository(DbContext context)
    {
        _context = context;
    }
    
    public async Task<User> GetByIdAsync(int id)
    {
        return await _context.Users.FindAsync(id);
    }
    
    // ... остальные реализации
}
```

```rust
// Шаблон хранилища в Rust через трейты и обобщённые типы
use async_trait::async_trait;
use std::fmt::Debug;

#[async_trait]
pub trait Repository<T, E> 
where 
    T: Clone + Debug + Send + Sync,
    E: std::error::Error + Send + Sync,
{
    async fn get_by_id(&self, id: u64) -> Result<Option<T>, E>;
    async fn get_all(&self) -> Result<Vec<T>, E>;
    async fn add(&self, entity: T) -> Result<T, E>;
    async fn update(&self, entity: T) -> Result<T, E>;
    async fn delete(&self, id: u64) -> Result<(), E>;
}

#[derive(Debug, Clone)]
pub struct User {
    pub id: u64,
    pub name: String,
    pub email: String,
}

#[derive(Debug)]
pub enum RepositoryError {
    NotFound(u64),
    DatabaseError(String),
    ValidationError(String),
}

impl std::fmt::Display for RepositoryError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            RepositoryError::NotFound(id) => write!(f, "Entity with id {} not found", id),
            RepositoryError::DatabaseError(msg) => write!(f, "Database error: {}", msg),
            RepositoryError::ValidationError(msg) => write!(f, "Validation error: {}", msg),
        }
    }
}

impl std::error::Error for RepositoryError {}

pub struct UserRepository {
    // пул соединений с базой данных и прочее
}

#[async_trait]
impl Repository<User, RepositoryError> for UserRepository {
    async fn get_by_id(&self, id: u64) -> Result<Option<User>, RepositoryError> {
        // Имитируем поиск в базе данных
        if id == 0 {
            return Ok(None);
        }
        
        Ok(Some(User {
            id,
            name: format!("User {}", id),
            email: format!("user{}@example.com", id),
        }))
    }
    
    async fn get_all(&self) -> Result<Vec<User>, RepositoryError> {
        // Здесь реализация
        Ok(vec![])
    }
    
    async fn add(&self, entity: User) -> Result<User, RepositoryError> {
        // Проверка и вставка в базу данных
        if entity.name.is_empty() {
            return Err(RepositoryError::ValidationError("Name cannot be empty".to_string()));
        }
        Ok(entity)
    }
    
    async fn update(&self, entity: User) -> Result<User, RepositoryError> {
        // Здесь реализация
        Ok(entity)
    }
    
    async fn delete(&self, id: u64) -> Result<(), RepositoryError> {
        // Здесь реализация
        Ok(())
    }
}
```

### Шаблон сборщика
```csharp
// Шаблон сборщика в C#, текучий интерфейс
public class HttpClientBuilder
{
    private TimeSpan? _timeout;
    private string _baseAddress;
    private Dictionary<string, string> _headers = new();
    
    public HttpClientBuilder WithTimeout(TimeSpan timeout)
    {
        _timeout = timeout;
        return this;
    }
    
    public HttpClientBuilder WithBaseAddress(string baseAddress)
    {
        _baseAddress = baseAddress;
        return this;
    }
    
    public HttpClientBuilder WithHeader(string name, string value)
    {
        _headers[name] = value;
        return this;
    }
    
    public HttpClient Build()
    {
        var client = new HttpClient();
        if (_timeout.HasValue)
            client.Timeout = _timeout.Value;
        if (!string.IsNullOrEmpty(_baseAddress))
            client.BaseAddress = new Uri(_baseAddress);
        foreach (var header in _headers)
            client.DefaultRequestHeaders.Add(header.Key, header.Value);
        return client;
    }
}

// Применение
var client = new HttpClientBuilder()
    .WithTimeout(TimeSpan.FromSeconds(30))
    .WithBaseAddress("https://api.example.com")
    .WithHeader("Accept", "application/json")
    .Build();
```

```rust
// Шаблон сборщика в Rust, сборщик расходуется
use std::collections::HashMap;
use std::time::Duration;

#[derive(Debug)]
pub struct HttpClient {
    timeout: Duration,
    base_address: String,
    headers: HashMap<String, String>,
}

pub struct HttpClientBuilder {
    timeout: Option<Duration>,
    base_address: Option<String>,
    headers: HashMap<String, String>,
}

impl HttpClientBuilder {
    pub fn new() -> Self {
        HttpClientBuilder {
            timeout: None,
            base_address: None,
            headers: HashMap::new(),
        }
    }
    
    pub fn with_timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }
    
    pub fn with_base_address<S: Into<String>>(mut self, base_address: S) -> Self {
        self.base_address = Some(base_address.into());
        self
    }
    
    pub fn with_header<K: Into<String>, V: Into<String>>(mut self, name: K, value: V) -> Self {
        self.headers.insert(name.into(), value.into());
        self
    }
    
    pub fn build(self) -> Result<HttpClient, String> {
        let base_address = self.base_address.ok_or("Base address is required")?;
        
        Ok(HttpClient {
            timeout: self.timeout.unwrap_or(Duration::from_secs(30)),
            base_address,
            headers: self.headers,
        })
    }
}

// Применение
let client = HttpClientBuilder::new()
    .with_timeout(Duration::from_secs(30))
    .with_base_address("https://api.example.com")
    .with_header("Accept", "application/json")
    .build()?;

// Вариант: трейт Default для частых случаев
impl Default for HttpClientBuilder {
    fn default() -> Self {
        Self::new()
    }
}
```

***

## Соответствие понятий C# и Rust

### Внедрение зависимостей превращается во внедрение через конструктор и трейты
```csharp
// C# с контейнером внедрения зависимостей
services.AddScoped<IUserRepository, UserRepository>();
services.AddScoped<IUserService, UserService>();

public class UserService
{
    private readonly IUserRepository _repository;
    
    public UserService(IUserRepository repository)
    {
        _repository = repository;
    }
}
```

```rust
// Rust: внедрение через конструктор с трейтами
pub trait UserRepository {
    async fn find_by_id(&self, id: Uuid) -> Result<Option<User>, Error>;
    async fn save(&self, user: &User) -> Result<(), Error>;
}

pub struct UserService<R> 
where 
    R: UserRepository,
{
    repository: R,
}

impl<R> UserService<R> 
where 
    R: UserRepository,
{
    pub fn new(repository: R) -> Self {
        Self { repository }
    }
    
    pub async fn get_user(&self, id: Uuid) -> Result<Option<User>, Error> {
        self.repository.find_by_id(id).await
    }
}

// Применение
let repository = PostgresUserRepository::new(pool);
let service = UserService::new(repository);
```

### LINQ превращается в цепочки итераторов
```csharp
// LINQ в C#
var result = users
    .Where(u => u.Age > 18)
    .Select(u => u.Name.ToUpper())
    .OrderBy(name => name)
    .Take(10)
    .ToList();
```

```rust
// Rust: цепочки итераторов без затрат!
let mut result: Vec<String> = users
    .iter()
    .filter(|u| u.age > 18)
    .map(|u| u.name.to_uppercase())
    .collect();
result.sort();
result.truncate(10);

// Или с крейтом itertools для цепочек ближе к LINQ
use itertools::Itertools;

let result: Vec<String> = users
    .iter()
    .filter(|u| u.age > 18)
    .map(|u| u.name.to_uppercase())
    .sorted()
    .take(10)
    .collect();
```

### Entity Framework превращается в SQLx с миграциями
```csharp
// Entity Framework в C#
public class ApplicationDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
}

var user = await context.Users
    .Where(u => u.Email == email)
    .FirstOrDefaultAsync();
```

```rust
// Rust: SQLx с проверкой запросов при компиляции
use sqlx::{PgPool, FromRow};

#[derive(FromRow)]
struct User {
    id: Uuid,
    email: String,
    name: String,
}

// Запрос проверяется при компиляции
let user = sqlx::query_as!(
    User,
    "SELECT id, email, name FROM users WHERE email = $1",
    email
)
.fetch_optional(&pool)
.await?;

// Или динамический запрос
let user = sqlx::query_as::<_, User>(
    "SELECT id, email, name FROM users WHERE email = $1"
)
.bind(email)
.fetch_optional(&pool)
.await?;
```

### Конфигурация превращается в крейты конфигурации
```csharp
// Конфигурация в C#
public class AppSettings
{
    public string DatabaseUrl { get; set; }
    public int Port { get; set; }
}

var config = builder.Configuration.Get<AppSettings>();
```

```rust
// Rust: конфигурация через serde
use config::{Config, ConfigError, Environment, File};
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct AppSettings {
    database_url: String,
    port: u16,
}

impl AppSettings {
    pub fn new() -> Result<Self, ConfigError> {
        let s = Config::builder()
            .add_source(File::with_name("config/default"))
            .add_source(Environment::with_prefix("APP"))
            .build()?;

        s.try_deserialize()
    }
}

// Применение
let settings = AppSettings::new()?;
```

---

## Разборы случаев

### Случай 1. Перенос утилиты командной строки, csvtool

**Исходные данные**: команда поддерживала консольное приложение на C#, `CsvProcessor`, которое
читало большие файлы CSV, применяло преобразования и писало результат. На файлах в 500 МБ
потребление памяти доходило до 4 ГБ, а паузы сборщика мусора давали простой по 30 секунд.

**Как переносили**: переписали на Rust за две недели, по одному модулю за раз.

| Шаг | Что изменилось | C# и Rust |
|------|-------------|-----------|
| 1 | Разбор CSV | `CsvHelper` превратился в крейт `csv` с потоковым `Reader` |
| 2 | Модель данных | `class Record` превратился в `struct Record` на стеке с `#[derive(Deserialize)]` |
| 3 | Преобразования | LINQ `.Select().Where()` превратился в `.iter().map().filter()` |
| 4 | Работа с файлами | `StreamReader` превратился в `BufReader<File>` с передачей ошибок через `?` |
| 5 | Аргументы командной строки | `System.CommandLine` превратился в `clap` с макросами derive |
| 6 | Параллельная обработка | `Parallel.ForEach` превратился в `.par_iter()` из `rayon` |

**Результаты**:
- Память: с 4 ГБ до 12 МБ, потоковая обработка вместо загрузки всего файла
- Скорость: с 45 с до 3 с на файле в 500 МБ
- Размер сборки: один исполняемый файл на 2 МБ без зависимостей среды выполнения

**Главный вывод**: наибольшую выгоду дал не сам Rust, а то, что модель владения *вынудила*
построить потоковую обработку. В C# было легко вызвать `.ToList()` и загрузить всё в память.
В Rust проверка заимствований естественно ведёт к обработке через `Iterator`.

### Случай 2. Замена микросервиса, auth-gateway

**Исходные данные**: шлюз аутентификации на C# ASP.NET Core проверял JWT и ограничивал частоту
запросов для более чем 50 внутренних служб. На 10 тысячах запросов в секунду задержка p99
доходила до 200 мс с всплесками сборщика мусора.

**Как переносили**: заменили службой на Rust с `axum` и `tower`, контракт API оставили прежним.

```rust
// Было в C#:  services.AddAuthentication().AddJwtBearer(...)
// Стало в Rust:  слой промежуточного программного обеспечения tower

use axum::{Router, middleware};
use tower::ServiceBuilder;

let app = Router::new()
    .route("/api/*path", any(proxy_handler))
    .layer(
        ServiceBuilder::new()
            .layer(middleware::from_fn(validate_jwt))
            .layer(middleware::from_fn(rate_limit))
    );
```

| Показатель | C#, ASP.NET Core | Rust, axum |
|--------|-------------------|-------------|
| Задержка p50 | 5 мс | 0,8 мс |
| Задержка p99 | 200 мс, всплески сборщика мусора | 4 мс |
| Память | 300 МБ | 8 МБ |
| Образ Docker | 210 МБ, среда .NET | 12 МБ, статический файл |
| Холодный запуск | 2,1 с | 0,05 с |

**Главные выводы**:
1. **Сохранили контракт API**: клиенты менять не пришлось. Служба на Rust заменила прежнюю без правок.
2. **Начали с горячего пути**: узким местом была проверка JWT. Перенос одного этого слоя дал бы 80% выгоды.
3. **Применили `tower`**: он повторяет схему конвейера промежуточных слоёв ASP.NET Core, поэтому архитектура на Rust показалась разработчикам знакомой.
4. **Улучшение p99** дало устранение пауз сборщика мусора, а не более быстрый код. Установившаяся пропускная способность Rust оказалась лишь вдвое выше. Но без сборщика мусора задержка в хвосте стала предсказуемой.

---

## Упражнения

<details>
<summary><strong>🏋️ Упражнение: перенесите службу с C#</strong> (нажмите, чтобы раскрыть)</summary>

Переведите эту службу с C# на идиоматичный Rust:

```csharp
public interface IUserService
{
    Task<User?> GetByIdAsync(int id);
    Task<List<User>> SearchAsync(string query);
}

public class UserService : IUserService
{
    private readonly IDatabase _db;
    public UserService(IDatabase db) { _db = db; }

    public async Task<User?> GetByIdAsync(int id)
    {
        try { return await _db.QuerySingleAsync<User>(id); }
        catch (NotFoundException) { return null; }
    }

    public async Task<List<User>> SearchAsync(string query)
    {
        return await _db.QueryAsync<User>($"SELECT * WHERE name LIKE '%{query}%'");
    }
}
```

**Подсказки**: примените трейт, `Option<User>` вместо null, `Result` вместо `try` и `catch`
и устраните уязвимость внедрения SQL.

<details>
<summary>🔑 Решение</summary>

```rust
use async_trait::async_trait;

#[derive(Debug, Clone)]
struct User { id: i64, name: String }

#[async_trait]
trait Database: Send + Sync {
    async fn get_user(&self, id: i64) -> Result<Option<User>, sqlx::Error>;
    async fn search_users(&self, query: &str) -> Result<Vec<User>, sqlx::Error>;
}

#[async_trait]
trait UserService: Send + Sync {
    async fn get_by_id(&self, id: i64) -> Result<Option<User>, AppError>;
    async fn search(&self, query: &str) -> Result<Vec<User>, AppError>;
}

struct UserServiceImpl<D: Database> {
    db: D,  // Arc не нужен: владение в Rust решает задачу
}

#[async_trait]
impl<D: Database> UserService for UserServiceImpl<D> {
    async fn get_by_id(&self, id: i64) -> Result<Option<User>, AppError> {
        // Option вместо null, Result вместо try и catch
        Ok(self.db.get_user(id).await?)
    }

    async fn search(&self, query: &str) -> Result<Vec<User>, AppError> {
        // Параметризованный запрос: внедрения SQL нет!
        // sqlx применяет заполнители $1, а не склейку строк
        self.db.search_users(query).await.map_err(Into::into)
    }
}
```

**Главные изменения от C#**:
- `null` заменён на `Option<User>`: безопасность при null на этапе компиляции
- `try` и `catch` заменены на `Result` и `?`: явная передача ошибок
- Уязвимость внедрения SQL устранена: параметризованные запросы вместо склейки строк
- `IDatabase _db` заменён на обобщённый `D: Database`: статическая диспетчеризация без упаковки

</details>
</details>

***
