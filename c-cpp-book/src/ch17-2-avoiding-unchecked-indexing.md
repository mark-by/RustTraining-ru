## Как избегать индексации без проверки

> **Что вы изучите:** почему `vec[i]` в Rust опасен, он паникует при выходе за границы, и какие есть безопасные замены: `.get()`, итераторы и API `entry()` для `HashMap`. Заменяет неопределённое поведение C++ на явную обработку.

- В C++ `vec[i]` и `map[key]` дают неопределённое поведение либо вставляют ключ при его отсутствии. В Rust `[]` паникует при выходе за границы.
- **Правило**: применяйте `.get()` вместо `[]`, если не можете *доказать* годность индекса.

### Сравнение C++ и Rust
```cpp
// C++: молчаливое неопределённое поведение или вставка
std::vector<int> v = {1, 2, 3};
int x = v[10];        // Неопределённое поведение! operator[] не проверяет границы

std::map<std::string, int> m;
int y = m["missing"]; // Молча вставляет ключ со значением 0!
```

```rust
// Rust: безопасные замены
let v = vec![1, 2, 3];

// Плохо: паника при выходе индекса за границы
// let x = v[10];

// Хорошо: возвращается Option<&i32>
let x = v.get(10);              // None, паники нет
let x = v.get(1).copied().unwrap_or(0);  // 2, либо 0 при отсутствии
```

### Настоящий пример: безопасный разбор байтов из рабочего кода
```rust
// Пример из diagnostics.rs
// Разбираем двоичную запись SEL: буфер может быть короче ожидаемого
let sensor_num = bytes.get(7).copied().unwrap_or(0);
let ppin = cpu_ppin.get(i).map(|s| s.as_str()).unwrap_or("");
```

### Настоящий пример: цепочка безопасных поисков через `.and_then()`
```rust
// Пример из profile.rs: двойной поиск, HashMap и затем Vec
pub fn get_processor(&self, location: &str) -> Option<&Processor> {
    self.processor_by_location
        .get(location)                              // HashMap даёт Option<&usize>
        .and_then(|&idx| self.processors.get(idx))   // Vec даёт Option<&Processor>
}
// Оба поиска возвращают Option: ни паник, ни неопределённого поведения
```

### Настоящий пример: безопасный обход JSON
```rust
// Пример из framework.rs: каждый ключ JSON возвращает Option
let manufacturer = product_fru
    .get("Manufacturer")            // Option<&Value>
    .and_then(|v| v.as_str())       // Option<&str>
    .unwrap_or(UNKNOWN_VALUE)       // &str, безопасное значение по умолчанию
    .to_string();
```
Сравните с приёмом C++: `json["SystemInfo"]["ProductFru"]["Manufacturer"]` даёт исключение `nlohmann::json::out_of_range` при любом отсутствующем ключе.

### Когда `[]` допустим
- **После проверки границ**: `if i < v.len() { v[i] }`
- **В тестах**: там, где паника и есть нужное поведение
- **С константами**: `let first = v[0];` сразу после `assert!(!v.is_empty());`

----

## Безопасное получение значения через unwrap_or

- `unwrap()` паникует при `None` и `Err`. В рабочем коде предпочитайте безопасные замены.

### Семейство unwrap
| **Метод** | **Поведение при None или Err** | **Когда применять** |
|-----------|------------------------|-------------|
| `.unwrap()` | **Паника** | Только в тестах или там, где отказа быть не может |
| `.expect("msg")` | Паника с текстом | Когда паника оправдана, объясните почему |
| `.unwrap_or(default)` | Возвращает `default` | Есть дешёвое значение по умолчанию |
| `.unwrap_or_else(\|\| expr)` | Вызывает замыкание | Значение по умолчанию вычислять дорого |
| `.unwrap_or_default()` | Возвращает `Default::default()` | Тип реализует `Default` |

### Настоящий пример: разбор с безопасными значениями по умолчанию
```rust
// Пример из peripherals.rs
// Группы захвата регулярного выражения могут не совпасть: даём безопасные значения
let bus_hex = caps.get(1).map(|m| m.as_str()).unwrap_or("00");
let fw_status = caps.get(5).map(|m| m.as_str()).unwrap_or("0x0");
let bus = u8::from_str_radix(bus_hex, 16).unwrap_or(0);
```

### Настоящий пример: `unwrap_or_else` со структурой по умолчанию
```rust
// Пример из framework.rs
// Вся функция завёрнута в замыкание, возвращающее Option:
// при любом отказе возвращаем структуру по умолчанию
(|| -> Option<BaseboardFru> {
    let content = std::fs::read_to_string(path).ok()?;
    let json: serde_json::Value = serde_json::from_str(&content).ok()?;
    // ... извлекаем поля цепочкой .get()?
    Some(baseboard_fru)
})()
.unwrap_or_else(|| BaseboardFru {
    manufacturer: String::new(),
    model: String::new(),
    product_part_number: String::new(),
    serial_number: String::new(),
    asset_tag: String::new(),
})
```

### Настоящий пример: `unwrap_or_default` при разборе конфигурации
```rust
// Пример из framework.rs
// Если разбор JSON-конфигурации не удался, берём Default: падения нет
Ok(json) => serde_json::from_str(&json).unwrap_or_default(),
```
В C++ понадобился бы `try` и `catch` вокруг `nlohmann::json::parse()` с ручным созданием значения по умолчанию в блоке `catch`.

----

## Функциональные преобразования: map, map_err, find_map

- Эти методы `Option` и `Result` позволяют преобразовать значение внутри, не разворачивая его. Вложенные `if` и `else` заменяются линейными цепочками.

### Краткий справочник
| **Метод** | **Где** | **Что делает** | **Аналог в C++** |
|-----------|-------|---------|-------------------|
| `.map(\|v\| ...)` | `Option` и `Result` | Преобразует значение `Some` или `Ok` | `if (opt) { *opt = transform(*opt); }` |
| `.map_err(\|e\| ...)` | `Result` | Преобразует значение `Err` | Добавление пояснения в блоке `catch` |
| `.and_then(\|v\| ...)` | `Option` и `Result` | Соединяет операции, возвращающие `Option` или `Result` | Вложенные проверки `if` |
| `.find_map(\|v\| ...)` | Итератор | `find` и `map` за один проход | Цикл с `if` и `break` |
| `.filter(\|v\| ...)` | `Option` и итератор | Оставляет значения, подходящие под условие | `if (!predicate) return nullopt;` |
| `.ok()?` | `Result` | Превращает `Result` в `Option` и передаёт `None` | `if (result.has_error()) return nullopt;` |

### Настоящий пример: цепочка `.and_then()` при извлечении поля JSON
```rust
// Пример из framework.rs: ищем серийный номер с несколькими вариантами
let sys_info = json.get("SystemInfo")?;

// Сначала пробуем BaseboardFru.BoardSerialNumber
if let Some(serial) = sys_info
    .get("BaseboardFru")
    .and_then(|b| b.get("BoardSerialNumber"))
    .and_then(|v| v.as_str())
    .filter(valid_serial)     // принимаем только непустые годные номера
{
    return Some(serial.to_string());
}

// Затем BoardFru.SerialNumber
sys_info
    .get("BoardFru")
    .and_then(|b| b.get("SerialNumber"))
    .and_then(|v| v.as_str())
    .filter(valid_serial)
    .map(|s| s.to_string())   // &str становится String только при Some
```
В C++ это была бы пирамида вида `if (json.contains("BaseboardFru")) { if (json["BaseboardFru"].contains("BoardSerialNumber")) { ... } }`.

### Настоящий пример: `find_map` для поиска и преобразования за один проход
```rust
// Пример из context.rs: ищем запись SDR по датчику и владельцу
pub fn find_for_event(&self, sensor_number: u8, owner_id: u8) -> Option<&SdrRecord> {
    self.by_sensor.get(&sensor_number).and_then(|indices| {
        indices.iter().find_map(|&i| {
            let record = &self.records[i];
            if record.sensor_owner_id() == Some(owner_id) {
                Some(record)
            } else {
                None
            }
        })
    })
}
```
`find_map` объединяет `find` и `map`: останавливается на первом совпадении и преобразует его. В C++ это был бы цикл `for` с `if` и `break`.

### Настоящий пример: `map_err` для пояснения ошибки
```rust
// Пример из main.rs: добавляем пояснение к ошибке перед передачей
let json_str = serde_json::to_string_pretty(&config)
    .map_err(|e| format!("Failed to serialize config: {}", e))?;
```
Преобразует `serde_json::Error` в понятную строку с пояснением, *что именно* отказало.

----

## Работа с JSON: nlohmann::json превращается в serde

- Команды, пишущие на C++, обычно применяют `nlohmann::json` для разбора JSON. В Rust есть **serde** и **serde_json**, и они мощнее: схема JSON записана *в системе типов*.

### Сравнение C++ с nlohmann и Rust с serde

```cpp
// C++ с nlohmann::json: доступ к полям при работе
#include <nlohmann/json.hpp>
using json = nlohmann::json;

struct Fan {
    std::string logical_id;
    std::vector<std::string> sensor_ids;
};

Fan parse_fan(const json& j) {
    Fan f;
    f.logical_id = j.at("LogicalID").get<std::string>();    // даёт исключение при отсутствии
    if (j.contains("SDRSensorIdHexes")) {                   // ручная обработка отсутствия
        f.sensor_ids = j["SDRSensorIdHexes"].get<std::vector<std::string>>();
    }
    return f;
}
```

```rust
// Rust с serde: схема при компиляции, поля сопоставляются сами
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Fan {
    pub logical_id: String,
    #[serde(rename = "SDRSensorIdHexes", default)]  // ключ JSON и поле Rust
    pub sensor_ids: Vec<String>,                     // нет поля, значит пустой Vec
    #[serde(default)]
    pub sensor_names: Vec<String>,                   // нет поля, значит пустой Vec
}

// Одна строка заменяет всю функцию разбора:
let fan: Fan = serde_json::from_str(json_str)?;
```

### Основные атрибуты serde, настоящие примеры из рабочего кода

| **Атрибут** | **Назначение** | **Аналог в C++** |
|--------------|------------|--------------------|
| `#[serde(default)]` | Для отсутствующего поля берётся `Default::default()` | `if (j.contains(key)) { ... } else { default; }` |
| `#[serde(rename = "Key")]` | Сопоставляет ключ JSON с именем поля Rust | Ручной доступ через `j.at("Key")` |
| `#[serde(flatten)]` | Собирает неизвестные ключи в `HashMap` | `for (auto& [k,v] : j.items()) { ... }` |
| `#[serde(skip)]` | Не сериализует и не разбирает поле | Поле не хранится в JSON |
| `#[serde(tag = "type")]` | Перечисление с меткой внутри, то есть поле-дискриминатор | `if (j["type"] == "gpu") { ... }` |

### Настоящий пример: полная структура конфигурации
```rust
// Пример из diag.rs
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DiagConfig {
    pub sku: SkuConfig,
    #[serde(default)]
    pub level: DiagLevel,            // нет поля, значит DiagLevel::default()
    #[serde(default)]
    pub modules: ModuleConfig,       // нет поля, значит ModuleConfig::default()
    #[serde(default)]
    pub output_dir: String,          // нет поля, значит ""
    #[serde(default, flatten)]
    pub options: HashMap<String, serde_json::Value>,  // собирает неизвестные ключи
}

// Загрузка в три строки, в C++ с nlohmann это было бы больше 20:
let content = std::fs::read_to_string(path)?;
let config: DiagConfig = serde_json::from_str(&content)?;
Ok(config)
```

### Разбор перечислений через `#[serde(tag = "type")]`
```rust
// Пример из components.rs
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]                   // JSON: {"type": "Gpu", "product": ...}
pub enum PcieDeviceKind {
    Gpu { product: GpuProduct, manufacturer: GpuManufacturer },
    Nic { product: NicProduct, manufacturer: NicManufacturer },
    NvmeDrive { drive_type: StorageDriveType, capacity_gb: u32 },
    // ... ещё 9 вариантов
}
// serde сам выбирает вариант по полю "type": цепочка if и else не нужна
```
В C++ это выглядело бы так: `if (j["type"] == "Gpu") { parse_gpu(j); } else if (j["type"] == "Nic") { parse_nic(j); } ...`

# Упражнение: разбор JSON через serde

- Объявите структуру `ServerConfig`, которую можно разобрать из такого JSON:
```json
{
    "hostname": "diag-node-01",
    "port": 8080,
    "debug": true,
    "modules": ["accel_diag", "nic_diag", "cpu_diag"]
}
```
- Примените `#[derive(Deserialize)]` и `serde_json::from_str()` для разбора
- Добавьте `#[serde(default)]` к `debug`, чтобы при отсутствии поля получалось `false`
- **Дополнительно**: добавьте поле `enum DiagLevel { Quick, Full, Extended }` с `#[serde(default)]`, где по умолчанию `Quick`

**Начальный код**, нужны `cargo add serde --features derive` и `cargo add serde_json`:
```rust
use serde::Deserialize;

// СДЕЛАТЬ: объявите перечисление DiagLevel с реализацией Default

// СДЕЛАТЬ: объявите структуру ServerConfig с атрибутами serde

fn main() {
    let json_input = r#"{
        "hostname": "diag-node-01",
        "port": 8080,
        "debug": true,
        "modules": ["accel_diag", "nic_diag", "cpu_diag"]
    }"#;

    // СДЕЛАТЬ: разберите и напечатайте конфигурацию
    // СДЕЛАТЬ: попробуйте JSON без поля "debug" и проверьте, что получается false
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize, Default)]
enum DiagLevel {
    #[default]
    Quick,
    Full,
    Extended,
}

#[derive(Debug, Deserialize)]
struct ServerConfig {
    hostname: String,
    port: u16,
    #[serde(default)]       // при отсутствии поля получается false
    debug: bool,
    modules: Vec<String>,
    #[serde(default)]       // при отсутствии поля получается DiagLevel::Quick
    level: DiagLevel,
}

fn main() {
    let json_input = r#"{
        "hostname": "diag-node-01",
        "port": 8080,
        "debug": true,
        "modules": ["accel_diag", "nic_diag", "cpu_diag"]
    }"#;

    let config: ServerConfig = serde_json::from_str(json_input)
        .expect("Failed to parse JSON");
    println!("{config:#?}");

    // Проверяем отсутствие необязательных полей
    let minimal = r#"{
        "hostname": "node-02",
        "port": 9090,
        "modules": []
    }"#;
    let config2: ServerConfig = serde_json::from_str(minimal)
        .expect("Failed to parse minimal JSON");
    println!("debug (default): {}", config2.debug);    // false
    println!("level (default): {:?}", config2.level);  // Quick
}
// Вывод:
// ServerConfig {
//     hostname: "diag-node-01",
//     port: 8080,
//     debug: true,
//     modules: ["accel_diag", "nic_diag", "cpu_diag"],
//     level: Quick,
// }
// debug (default): false
// level (default): Quick
```

</details>

----
