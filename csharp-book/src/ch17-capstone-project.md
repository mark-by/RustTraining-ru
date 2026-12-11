## Итоговый проект: утилита погоды в командной строке

> **Что вы изучите:** как соединить всё вместе: структуры, трейты, обработку ошибок, асинхронность, модули,
> serde и разбор аргументов командной строки в работающее приложение на Rust. Это повторяет инструмент,
> который разработчик на C# собрал бы на `HttpClient`, `System.Text.Json` и `System.CommandLine`.
>
> **Сложность:** 🟡 Средний уровень

Итоговый проект сводит понятия из всех частей книги. Вы соберёте `weather-cli`, утилиту командной
строки, которая получает данные о погоде из API и показывает их. Проект устроен как небольшой
крейт с правильной раскладкой модулей, типами ошибок и тестами.

### Обзор проекта

```mermaid
graph TD
    CLI["main.rs<br/>разбор командной строки через clap"] --> Client["client.rs<br/>reqwest и tokio"]
    Client -->|"HTTP GET"| API["API погоды"]
    Client -->|"JSON в структуру"| Model["weather.rs<br/>Deserialize из serde"]
    Model --> Display["display.rs<br/>fmt::Display"]
    CLI --> Err["error.rs<br/>thiserror"]
    Client --> Err

    style CLI fill:#bbdefb,color:#000
    style Err fill:#ffcdd2,color:#000
    style Model fill:#c8e6c9,color:#000
```

**Что вы соберёте:**
```
$ weather-cli --city "Seattle"
🌧  Seattle: 12°C, Overcast clouds
    Humidity: 82%  Wind: 5.4 m/s
```

**Какие понятия задействованы:**
| Глава книги | Что применяется здесь |
|---|---|
| Глава 5, структуры | Типы данных `WeatherReport` и `Config` |
| Глава 8, модули | `src/lib.rs`, `src/client.rs`, `src/display.rs` |
| Глава 9, ошибки | Свой `WeatherError` через `thiserror` |
| Глава 10, трейты | Реализация `Display` для форматированного вывода |
| Глава 11, From и Into | Разбор JSON через `serde` |
| Глава 12, итераторы | Обработка массивов в ответе API |
| Глава 13, асинхронность | `reqwest` и `tokio` для HTTP-запросов |
| Глава 14-1, тесты | Модульные тесты и интеграционный тест |

---

### Шаг 1. Создание проекта

```bash
cargo new weather-cli
cd weather-cli
```

Добавьте зависимости в `Cargo.toml`:
```toml
[package]
name = "weather-cli"
version = "0.1.0"
edition = "2021"

[dependencies]
clap = { version = "4", features = ["derive"] }   # аргументы командной строки, как System.CommandLine
reqwest = { version = "0.12", features = ["json"] } # HTTP-клиент, как HttpClient
serde = { version = "1", features = ["derive"] }    # сериализация, как System.Text.Json
serde_json = "1"
thiserror = "2"                                      # типы ошибок
tokio = { version = "1", features = ["full"] }       # асинхронная среда выполнения
```

```csharp
// Эквивалентные зависимости в C#:
// dotnet add package System.CommandLine
// dotnet add package System.Net.Http.Json
// System.Text.Json и HttpClient входят в стандартную поставку
```

### Шаг 2. Объявление типов данных

Создайте `src/weather.rs`:
```rust
use serde::Deserialize;

/// Сырой ответ API, повторяет форму JSON
#[derive(Deserialize, Debug)]
pub struct ApiResponse {
    pub main: MainData,
    pub weather: Vec<WeatherCondition>,
    pub wind: WindData,
    pub name: String,
}

#[derive(Deserialize, Debug)]
pub struct MainData {
    pub temp: f64,
    pub humidity: u32,
}

#[derive(Deserialize, Debug)]
pub struct WeatherCondition {
    pub description: String,
    pub icon: String,
}

#[derive(Deserialize, Debug)]
pub struct WindData {
    pub speed: f64,
}

/// Наш тип предметной области: чистый, не связанный с API
#[derive(Debug, Clone)]
pub struct WeatherReport {
    pub city: String,
    pub temp_celsius: f64,
    pub description: String,
    pub humidity: u32,
    pub wind_speed: f64,
}

impl From<ApiResponse> for WeatherReport {
    fn from(api: ApiResponse) -> Self {
        let description = api.weather
            .first()
            .map(|w| w.description.clone())
            .unwrap_or_else(|| "Unknown".to_string());

        WeatherReport {
            city: api.name,
            temp_celsius: api.main.temp,
            description,
            humidity: api.main.humidity,
            wind_speed: api.wind.speed,
        }
    }
}
```

```csharp
// Эквивалент в C#:
// public record ApiResponse(MainData Main, List<WeatherCondition> Weather, ...);
// public record WeatherReport(string City, double TempCelsius, ...);
// Сопоставление вручную или через AutoMapper
```

**Главное отличие:** `#[derive(Deserialize)]` и реализация `From` заменяют
`JsonSerializer.Deserialize<T>()` и AutoMapper из C#. В Rust и то, и другое работает
при компиляции, без рефлексии.

### Шаг 3. Тип ошибки

Создайте `src/error.rs`:
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum WeatherError {
    #[error("HTTP request failed: {0}")]
    Http(#[from] reqwest::Error),

    #[error("City not found: {0}")]
    CityNotFound(String),

    #[error("API key not set — export WEATHER_API_KEY")]
    MissingApiKey,
}

pub type Result<T> = std::result::Result<T, WeatherError>;
```

### Шаг 4. HTTP-клиент

Создайте `src/client.rs`:
```rust
use crate::error::{WeatherError, Result};
use crate::weather::{ApiResponse, WeatherReport};

pub struct WeatherClient {
    api_key: String,
    http: reqwest::Client,
}

impl WeatherClient {
    pub fn new(api_key: String) -> Self {
        WeatherClient {
            api_key,
            http: reqwest::Client::new(),
        }
    }

    pub async fn get_weather(&self, city: &str) -> Result<WeatherReport> {
        let url = format!(
            "https://api.openweathermap.org/data/2.5/weather?q={}&appid={}&units=metric",
            city, self.api_key
        );

        let response = self.http.get(&url).send().await?;

        if response.status() == reqwest::StatusCode::NOT_FOUND {
            return Err(WeatherError::CityNotFound(city.to_string()));
        }

        let api_data: ApiResponse = response.json().await?;
        Ok(WeatherReport::from(api_data))
    }
}
```

```csharp
// Эквивалент в C#:
// var response = await _httpClient.GetAsync(url);
// if (response.StatusCode == HttpStatusCode.NotFound)
//     throw new CityNotFoundException(city);
// var data = await response.Content.ReadFromJsonAsync<ApiResponse>();
```

**Главные отличия:**
- Оператор `?` заменяет `try` и `catch`: ошибки передаются сами через `Result`
- `WeatherReport::from(api_data)` применяет трейт `From` вместо AutoMapper
- `IHttpClientFactory` не нужен: `reqwest::Client` сам держит пул соединений

### Шаг 5. Форматирование вывода

Создайте `src/display.rs`:
```rust
use std::fmt;
use crate::weather::WeatherReport;

impl fmt::Display for WeatherReport {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let icon = weather_icon(&self.description);
        writeln!(f, "{}  {}: {:.0}°C, {}",
            icon, self.city, self.temp_celsius, self.description)?;
        write!(f, "    Humidity: {}%  Wind: {:.1} m/s",
            self.humidity, self.wind_speed)
    }
}

fn weather_icon(description: &str) -> &str {
    let desc = description.to_lowercase();
    if desc.contains("clear") { "☀️" }
    else if desc.contains("cloud") { "☁️" }
    else if desc.contains("rain") || desc.contains("drizzle") { "🌧" }
    else if desc.contains("snow") { "❄️" }
    else if desc.contains("thunder") { "⛈" }
    else { "🌡" }
}
```

### Шаг 6. Соединение частей

`src/lib.rs`:
```rust
pub mod client;
pub mod display;
pub mod error;
pub mod weather;
```

`src/main.rs`:
```rust
use clap::Parser;
use weather_cli::{client::WeatherClient, error::WeatherError};

#[derive(Parser)]
#[command(name = "weather-cli", about = "Fetch weather from the command line")]
struct Cli {
    /// Название города для запроса
    #[arg(short, long)]
    city: String,
}

#[tokio::main]
async fn main() {
    let cli = Cli::parse();

    let api_key = match std::env::var("WEATHER_API_KEY") {
        Ok(key) => key,
        Err(_) => {
            eprintln!("Error: {}", WeatherError::MissingApiKey);
            std::process::exit(1);
        }
    };

    let client = WeatherClient::new(api_key);

    match client.get_weather(&cli.city).await {
        Ok(report) => println!("{report}"),
        Err(WeatherError::CityNotFound(city)) => {
            eprintln!("City not found: {city}");
            std::process::exit(1);
        }
        Err(e) => {
            eprintln!("Error: {e}");
            std::process::exit(1);
        }
    }
}
```

### Шаг 7. Тесты

```rust
// В src/weather.rs или tests/weather_test.rs
#[cfg(test)]
mod tests {
    use super::*;

    fn sample_api_response() -> ApiResponse {
        serde_json::from_str(r#"{
            "main": {"temp": 12.3, "humidity": 82},
            "weather": [{"description": "overcast clouds", "icon": "04d"}],
            "wind": {"speed": 5.4},
            "name": "Seattle"
        }"#).unwrap()
    }

    #[test]
    fn api_response_to_weather_report() {
        let report = WeatherReport::from(sample_api_response());
        assert_eq!(report.city, "Seattle");
        assert!((report.temp_celsius - 12.3).abs() < 0.01);
        assert_eq!(report.description, "overcast clouds");
    }

    #[test]
    fn display_format_includes_icon() {
        let report = WeatherReport {
            city: "Test".into(),
            temp_celsius: 20.0,
            description: "clear sky".into(),
            humidity: 50,
            wind_speed: 3.0,
        };
        let output = format!("{report}");
        assert!(output.contains("☀️"));
        assert!(output.contains("20°C"));
    }

    #[test]
    fn empty_weather_array_defaults_to_unknown() {
        let json = r#"{
            "main": {"temp": 0.0, "humidity": 0},
            "weather": [],
            "wind": {"speed": 0.0},
            "name": "Nowhere"
        }"#;
        let api: ApiResponse = serde_json::from_str(json).unwrap();
        let report = WeatherReport::from(api);
        assert_eq!(report.description, "Unknown");
    }
}
```

---

### Итоговая структура файлов

```
weather-cli/
├── Cargo.toml
├── src/
│   ├── main.rs        # точка входа, разбор командной строки через clap
│   ├── lib.rs         # объявления модулей
│   ├── client.rs      # HTTP-клиент на reqwest и tokio
│   ├── weather.rs     # типы данных, реализация From и тесты
│   ├── display.rs     # форматирование через Display
│   └── error.rs       # WeatherError и псевдоним Result
└── tests/
    └── integration.rs # интеграционные тесты
```

Сравните с эквивалентом на C#:
```
WeatherCli/
├── WeatherCli.csproj
├── Program.cs
├── Services/
│   └── WeatherClient.cs
├── Models/
│   ├── ApiResponse.cs
│   └── WeatherReport.cs
└── Tests/
    └── WeatherTests.cs
```

**Структура версии на Rust очень похожа.** Главные отличия:
- Объявления `mod` вместо пространств имён
- `Result<T, E>` вместо исключений
- Трейт `From` вместо AutoMapper
- Явный `#[tokio::main]` вместо встроенной асинхронной среды

### Дополнительно: заготовка интеграционного теста

Создайте `tests/integration.rs`, чтобы проверить открытый API без обращения к настоящему серверу:

```rust
// tests/integration.rs
use weather_cli::weather::WeatherReport;

#[test]
fn weather_report_display_roundtrip() {
    let report = WeatherReport {
        city: "Seattle".into(),
        temp_celsius: 12.3,
        description: "overcast clouds".into(),
        humidity: 82,
        wind_speed: 5.4,
    };

    let output = format!("{report}");
    assert!(output.contains("Seattle"));
    assert!(output.contains("12°C"));
    assert!(output.contains("82%"));
}
```

Запустите `cargo test`: Rust сам находит тесты и в `src/` в модулях `#[cfg(test)]`,
и в `tests/` как интеграционные. Настройка среды тестирования не нужна, сравните это
с подключением xUnit или NUnit в C#.

---

### Задачи для развития

Когда всё заработает, попробуйте эти задачи, чтобы углубить навыки.

1. **Добавьте кэширование**: сохраняйте последний ответ API в файл. При запуске проверяйте, что файлу меньше 10 минут, и пропускайте HTTP-запрос. Здесь работают `std::fs`, `serde_json::to_writer` и `SystemTime`.

2. **Добавьте несколько городов**: принимайте `--city "Seattle,Portland,Vancouver"` и запрашивайте все сразу через `tokio::join!`. Здесь применяется параллельная асинхронность.

3. **Добавьте флаг `--format json`**: выводите отчёт в JSON вместо текста для человека через `serde_json::to_string_pretty`. Здесь применяется условное форматирование и `Serialize`.

4. **Напишите интеграционный тест**: создайте `tests/integration.rs`, который проверяет весь сценарий с подменным HTTP-сервером через `wiremock`. Здесь закрепляется приём каталога `tests/` из главы 14-1.

***
