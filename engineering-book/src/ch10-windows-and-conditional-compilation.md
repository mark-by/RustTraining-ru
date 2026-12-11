# Windows и условная компиляция 🟡

> **Что вы изучите:**
> - Приёмы поддержки Windows: крейты `windows-sys` и `windows`, `cargo-xwin`
> - Условную компиляцию через `#[cfg]`: её проверяет компилятор, а не препроцессор
> - Устройство абстракции платформы: когда достаточно блоков `#[cfg]`, а когда нужны трейты
> - Кросс-компиляцию для Windows из Linux
>
> **Связанные главы:** [`no_std` и возможности](ch09-no-std-and-feature-verification.md) — `cargo-hack` и проверка возможностей · [кросс-компиляция](ch02-cross-compilation-one-source-many-target.md) — общая настройка кросс-сборки · [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md) — флаги `cfg` из `build.rs`

### Поддержка Windows: абстракции платформы

Атрибуты `#[cfg()]` и возможности Cargo позволяют одному коду собираться и для Linux, и для Windows. Проект уже применяет этот приём в `platform::run_command`:

```rust
// Рабочий приём из проекта: запуск оболочки зависит от платформы
pub fn exec_cmd(cmd: &str, timeout_secs: Option<u64>) -> Result<CommandResult, CommandError> {
    #[cfg(windows)]
    let mut child = Command::new("cmd")
        .args(["/C", cmd])
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()?;

    #[cfg(not(windows))]
    let mut child = Command::new("sh")
        .args(["-c", cmd])
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()?;

    // ... дальше код не зависит от платформы ...
}
```

**Доступные условия `cfg`:**

```rust
// Операционная система
#[cfg(target_os = "linux")]         // Только Linux
#[cfg(target_os = "windows")]       // Windows
#[cfg(target_os = "macos")]         // macOS
#[cfg(unix)]                        // Linux, macOS, BSD и другие
#[cfg(windows)]                     // Windows, краткая форма

// Архитектура
#[cfg(target_arch = "x86_64")]      // x86 64 бита
#[cfg(target_arch = "aarch64")]     // ARM 64 бита
#[cfg(target_arch = "x86")]         // x86 32 бита

// Разрядность указателя: переносимый вариант вместо архитектуры
#[cfg(target_pointer_width = "64")] // Любая 64-битная платформа
#[cfg(target_pointer_width = "32")] // Любая 32-битная платформа

// Окружение и библиотека C
#[cfg(target_env = "gnu")]          // glibc
#[cfg(target_env = "musl")]         // musl libc
#[cfg(target_env = "msvc")]         // MSVC в Windows

// Порядок байтов
#[cfg(target_endian = "little")]
#[cfg(target_endian = "big")]

// Комбинации через any(), all(), not()
#[cfg(all(target_os = "linux", target_arch = "x86_64"))]
#[cfg(any(target_os = "linux", target_os = "macos"))]
#[cfg(not(windows))]
```

### Крейты `windows-sys` и `windows`

Для прямых вызовов API Windows:

```toml
# Cargo.toml: windows-sys даёт низкоуровневый FFI без абстракций
[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.59", features = [
    "Win32_Foundation",
    "Win32_System_Services",
    "Win32_System_Registry",
    "Win32_System_Power",
] }
# Примечание: выпуски windows-sys несовместимы по semver:
# 0.48 → 0.52 → 0.59. Фиксируйте одну младшую версию:
# новый выпуск может удалить или переименовать привязки.
# Перед новым проектом проверьте актуальную версию
# на https://github.com/microsoft/windows-rs.

# Или крейт windows: безопасные обёртки, тяжелее и удобнее
# windows = { version = "0.59", features = [...] }
```

```rust
// src/platform/windows.rs
#[cfg(windows)]
mod win {
    use windows_sys::Win32::System::Power::{
        GetSystemPowerStatus, SYSTEM_POWER_STATUS,
    };

    pub fn get_battery_status() -> Option<u8> {
        let mut status = SYSTEM_POWER_STATUS::default();
        // БЕЗОПАСНОСТЬ: GetSystemPowerStatus пишет в переданный буфер.
        // Размер и выравнивание буфера корректны.
        let ok = unsafe { GetSystemPowerStatus(&mut status) };
        if ok != 0 {
            Some(status.BatteryLifePercent)
        } else {
            None
        }
    }
}
```

**`windows-sys` и крейт `windows`:**

| Свойство | `windows-sys` | `windows` |
|--------|---------------|----------|
| Стиль API | Низкоуровневый FFI, вызовы `unsafe` | Безопасные обёртки Rust |
| Размер файла | Минимальный: только объявления extern | Больше: код обёрток |
| Время компиляции | Быстро | Медленнее |
| Удобство | Стиль C, безопасность вручную | Идиоматично для Rust |
| Обработка ошибок | Сырые `BOOL` и `HRESULT` | `Result<T, windows::core::Error>` |
| Когда применять | Критичный код, тонкая обёртка | Прикладной код, удобство |

### Кросс-компиляция для Windows из Linux

```bash
# Вариант 1. MinGW, ABI GNU
rustup target add x86_64-pc-windows-gnu
sudo apt install gcc-mingw-w64-x86-64
cargo build --target x86_64-pc-windows-gnu
# Создаёт .exe для Windows с линковкой на msvcrt

# Вариант 2. ABI MSVC через xwin: полная совместимость с MSVC
cargo install cargo-xwin
cargo xwin build --target x86_64-pc-windows-msvc
# Применяет CRT и заголовки SDK от Microsoft, скачивает их сам

# Вариант 3. Кросс-компиляция через Zig
cargo zigbuild --target x86_64-pc-windows-gnu
```

**ABI GNU и MSVC в Windows:**

| Свойство | `x86_64-pc-windows-gnu` | `x86_64-pc-windows-msvc` |
|--------|-------------------------|---------------------------|
| Линковщик | `ld` из MinGW | `link.exe` или `lld-link` из MSVC |
| Библиотека C | `msvcrt.dll`, универсальная | `ucrtbase.dll`, современная |
| Связь с C++ | ABI GCC | ABI MSVC |
| Кросс-компиляция из Linux | Просто, MinGW | Возможно, `cargo-xwin` |
| Поддержка API Windows | Полная | Полная |
| Формат отладочной информации | DWARF | PDB |
| Рекомендуется для | Простых инструментов, CI | Полной интеграции с Windows |

### Приёмы условной компиляции

**Приём 1: выбор модуля платформы**

```rust
// src/platform/mod.rs: разные модули для разных ОС
#[cfg(target_os = "linux")]
mod linux;
#[cfg(target_os = "linux")]
pub use linux::*;

#[cfg(target_os = "windows")]
mod windows;
#[cfg(target_os = "windows")]
pub use windows::*;

// Оба модуля дают один публичный API:
// pub fn get_cpu_temperature() -> Result<f64, PlatformError>
// pub fn list_pci_devices() -> Result<Vec<PciDevice>, PlatformError>
```

**Приём 2: поддержка платформы через возможность**

```toml
# Cargo.toml
[features]
default = ["linux"]
linux = []              # Доступ к оборудованию Linux
windows = ["dep:windows-sys"]  # API Windows

[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.59", features = [...], optional = true }
```

```rust
// Ошибка компиляции, если собирать для Windows без нужной возможности
#[cfg(all(target_os = "windows", not(feature = "windows")))]
compile_error!("Enable the 'windows' feature to build for Windows");
```

**Приём 3: абстракция платформы через трейт**

```rust
/// Интерфейс доступа к оборудованию, не зависящий от платформы.
pub trait HardwareAccess {
    type Error: std::error::Error;

    fn read_cpu_temperature(&self) -> Result<f64, Self::Error>;
    fn read_gpu_temperature(&self, gpu_index: u32) -> Result<f64, Self::Error>;
    fn list_pci_devices(&self) -> Result<Vec<PciDevice>, Self::Error>;
    fn send_ipmi_command(&self, cmd: &IpmiCmd) -> Result<IpmiResponse, Self::Error>;
}

#[cfg(target_os = "linux")]
pub struct LinuxHardware;

#[cfg(target_os = "linux")]
impl HardwareAccess for LinuxHardware {
    type Error = LinuxHwError;

    fn read_cpu_temperature(&self) -> Result<f64, Self::Error> {
        // Читаем из /sys/class/thermal/thermal_zone0/temp
        let raw = std::fs::read_to_string("/sys/class/thermal/thermal_zone0/temp")?;
        Ok(raw.trim().parse::<f64>()? / 1000.0)
    }
    // ...
}

#[cfg(target_os = "windows")]
pub struct WindowsHardware;

#[cfg(target_os = "windows")]
impl HardwareAccess for WindowsHardware {
    type Error = WindowsHwError;

    fn read_cpu_temperature(&self) -> Result<f64, Self::Error> {
        // Читаем через WMI (Win32_TemperatureProbe) или Open Hardware Monitor
        todo!("WMI temperature query")
    }
    // ...
}

/// Создаёт реализацию для текущей платформы
pub fn create_hardware() -> impl HardwareAccess {
    #[cfg(target_os = "linux")]
    { LinuxHardware }
    #[cfg(target_os = "windows")]
    { WindowsHardware }
}
```

### Устройство абстракции платформы

Для проекта с несколькими платформами код делят на три слоя:

```text
┌──────────────────────────────────────────────────┐
│ Прикладная логика, не зависит от платформы        │
│  diag_tool, accel_diag, network_diag, event_log   │
│  Применяет только трейт абстракции платформы      │
├──────────────────────────────────────────────────┤
│ Слой абстракции: объявления трейтов                │
│  trait HardwareAccess { ... }                     │
│  trait CommandRunner { ... }                      │
│  trait FileSystem { ... }                         │
├──────────────────────────────────────────────────┤
│ Реализации платформы, включаются через cfg        │
│  ┌──────────────┐  ┌──────────────┐              │
│  │ Реализация   │  │ Реализация   │              │
│  │ Linux        │  │ Windows      │              │
│  │ /sys, /proc  │  │ WMI, реестр  │              │
│  │ ipmitool     │  │ ipmiutil     │              │
│  │ lspci        │  │ devcon       │              │
│  └──────────────┘  └──────────────┘              │
└──────────────────────────────────────────────────┘
```

**Проверка абстракции.** Для модульных тестов подменяйте трейт платформы:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    struct MockHardware {
        cpu_temp: f64,
        gpu_temps: Vec<f64>,
    }

    impl HardwareAccess for MockHardware {
        type Error = std::io::Error;

        fn read_cpu_temperature(&self) -> Result<f64, Self::Error> {
            Ok(self.cpu_temp)
        }

        fn read_gpu_temperature(&self, index: u32) -> Result<f64, Self::Error> {
            self.gpu_temps.get(index as usize)
                .copied()
                .ok_or_else(|| std::io::Error::new(
                    std::io::ErrorKind::NotFound,
                    format!("GPU {index} not found")
                ))
        }

        fn list_pci_devices(&self) -> Result<Vec<PciDevice>, Self::Error> {
            Ok(vec![]) // Подмена возвращает пустой список
        }

        fn send_ipmi_command(&self, _cmd: &IpmiCmd) -> Result<IpmiResponse, Self::Error> {
            Ok(IpmiResponse::default())
        }
    }

    #[test]
    fn test_thermal_check_with_mock() {
        let hw = MockHardware {
            cpu_temp: 75.0,
            gpu_temps: vec![82.0, 84.0],
        };
        let result = run_thermal_diagnostic(&hw);
        assert!(result.is_ok());
    }
}
```

### Применение: сначала Linux, затем Windows

Проект уже частично готов к Windows. Применяйте [`cargo-hack`](ch09-no-std-and-feature-verification.md) для проверки всех комбинаций возможностей и [кросс-компиляцию](ch02-cross-compilation-one-source-many-target.md) для проверки в Windows из Linux.

**Уже сделано:**

- `platform::run_command` выбирает оболочку через `#[cfg(windows)]`
- Тесты выбирают команды платформы через `#[cfg(windows)]` и `#[cfg(not(windows))]`

**Рекомендуемый путь развития поддержки Windows:**

```text
Этап 1. Выделить трейт абстракции платформы: 2 недели
  ├─ Объявить трейт HardwareAccess в core_lib
  ├─ Обернуть текущий код Linux в реализацию LinuxHardware
  └─ Все модули диагностики зависят от трейта, а не от Linux

Этап 2. Добавить заготовки для Windows: 2 недели
  ├─ Реализовать WindowsHardware с заглушками TODO
  ├─ CI собирает для x86_64-pc-windows-msvc: только проверка компиляции
  └─ Тесты проходят с MockHardware на всех платформах

Этап 3. Реализация Windows: постоянно
  ├─ IPMI через ipmiutil.exe или драйвер OpenIPMI для Windows
  ├─ Видеокарта через accel-mgmt и accel-api.dll: тот же API, что в Linux
  ├─ PCIe через Setup API Windows (SetupDiEnumDeviceInfo)
  └─ Сетевые карты через WMI (Win32_NetworkAdapter)
```

**Дополнение для кросс-платформенного CI:**

```yaml
# Добавить в матрицу CI
- target: x86_64-pc-windows-msvc
  os: windows-latest
  name: windows-x86_64
```

Так код компилируется для Windows ещё до полной реализации. Ошибки в `cfg` находятся рано.

> **Главное:** абстракция не обязана быть идеальной с первого дня. Начните с блоков `#[cfg]` в листовых функциях, как уже сделано в `exec_cmd`. Переходите к трейтам, когда реализаций платформы станет две или больше. Преждевременная абстракция хуже блоков `#[cfg]`.

### Схема выбора условной компиляции

```mermaid
flowchart TD
    START["Код зависит от платформы?"] --> HOW_MANY{"Сколько платформ?"}

    HOW_MANY -->|"Две: Linux и Windows"| CFG_BLOCKS["Блоки #[cfg]<br/>в листовых функциях"]
    HOW_MANY -->|"Три и больше"| TRAIT_APPROACH["Трейт платформы<br/>и реализация на каждую"]

    CFG_BLOCKS --> WINAPI{"Нужны API Windows?"}
    WINAPI -->|"Минимум"| WIN_SYS["windows-sys<br/>Низкоуровневые привязки"]
    WINAPI -->|"Много функций, COM"| WIN_RS["Крейт windows<br/>Безопасные обёртки"]
    WINAPI -->|"Не нужны,<br/>только #[cfg]"| NATIVE["cfg(windows)<br/>cfg(unix)"]

    TRAIT_APPROACH --> CI_CHECK["cargo-hack<br/>--each-feature"]
    CFG_BLOCKS --> CI_CHECK
    CI_CHECK --> XCOMPILE["Кросс-сборка в CI:<br/>cargo-xwin или<br/>родные машины"]

    style CFG_BLOCKS fill:#91e5a3,color:#000
    style TRAIT_APPROACH fill:#ffd43b,color:#000
    style WIN_SYS fill:#e3f2fd,color:#000
    style WIN_RS fill:#e3f2fd,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: модуль с условием платформы

Создайте модуль с реализациями `get_hostname()` под `#[cfg(unix)]` и `#[cfg(windows)]`. Проверьте компиляцию обеих через `cargo check` и `cargo check --target x86_64-pc-windows-msvc`.

<details>
<summary>Решение</summary>

```rust
// src/hostname.rs
#[cfg(unix)]
pub fn get_hostname() -> String {
    use std::fs;
    fs::read_to_string("/etc/hostname")
        .unwrap_or_else(|_| "unknown".to_string())
        .trim()
        .to_string()
}

#[cfg(windows)]
pub fn get_hostname() -> String {
    use std::env;
    env::var("COMPUTERNAME").unwrap_or_else(|_| "unknown".to_string())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn hostname_is_not_empty() {
        let name = get_hostname();
        assert!(!name.is_empty());
    }
}
```

```bash
# Проверка компиляции для Linux
cargo check

# Проверка компиляции для Windows
rustup target add x86_64-pc-windows-msvc
cargo check --target x86_64-pc-windows-msvc
```
</details>

#### 🟡 Упражнение 2: кросс-компиляция для Windows через cargo-xwin

Установите `cargo-xwin` и соберите простой двоичный файл для `x86_64-pc-windows-msvc` из Linux. Проверьте, что получился `.exe`.

<details>
<summary>Решение</summary>

```bash
cargo install cargo-xwin
rustup target add x86_64-pc-windows-msvc

cargo xwin build --release --target x86_64-pc-windows-msvc
# Заголовки и библиотеки SDK Windows скачиваются автоматически

file target/x86_64-pc-windows-msvc/release/my-binary.exe
# Вывод: PE32+ executable (console) x86-64, for MS Windows

# Можно проверить через Wine:
wine target/x86_64-pc-windows-msvc/release/my-binary.exe
```
</details>

### Главное

- Начните с блоков `#[cfg]` в листовых функциях. Переходите к трейтам, когда платформ станет три или больше
- `windows-sys` даёт низкоуровневый FFI. Крейт `windows` даёт безопасные и идиоматичные обёртки
- `cargo-xwin` собирает под ABI MSVC из Linux: машина Windows не нужна
- Всегда проверяйте `--target x86_64-pc-windows-msvc` в CI, даже если поставка только для Linux
- Сочетайте `#[cfg]` с возможностями Cargo для необязательной поддержки платформы: `feature = "windows"`

---
