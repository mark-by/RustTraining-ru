# Четырнадцать приёмов из практики 🟡

> **Что вы изучите:** четырнадцать приёмов correct-by-construction поменьше: от устранения сигнальных значений и закрытых трейтов до типизации сессий, `Pin`, RAII и `#[must_use]`. Каждый устраняет свой класс ошибок почти без усилий.
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) о закрытых трейтах как развитии главы 2, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о сборщике с типовым состоянием как развитии главы 5, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) о `FromStr` как развитии главы 7

## Четырнадцать приёмов из практики

Восемь основных приёмов глав 2–9 покрывают крупные техники correct-by-construction.
Эта глава собирает четырнадцать **меньших, но ценных приёмов**, которые постоянно
встречаются в рабочем коде на Rust. Каждый устраняет свой класс ошибок без затрат
или почти без затрат.

### Приём 1. Сигнальное значение становится `Option` на границе

Протоколы оборудования полны сигнальных значений: IPMI применяет `0xFF` для
«датчик отсутствует», PCI применяет `0xFFFF` для «устройства нет», SMBIOS применяет
`0x00` для «неизвестно». Если тащить эти значения через код как обычные целые, каждый
потребитель обязан помнить о магическом числе. Достаточно забыть одно сравнение,
и вы получите призрачные 255 °C или ложное совпадение идентификатора изготовителя.

**Правило:** переводите сигнальные значения в `Option` на первой же границе разбора,
а обратно в сигнальное значение — только на границе сериализации.

#### Антиприём, из `pcie_tree/src/lspci.rs`

```rust,ignore
// Сигнальное значение живёт внутри: каждое сравнение обязано помнить о нём
let mut current_vendor_id: u16 = 0xFFFF;
let mut current_device_id: u16 = 0xFFFF;

// ... позже разбор молча не проходит ...
current_vendor_id = u16::from_str_radix(hex, 16)
    .unwrap_or(0xFFFF);  // сигнальное значение скрывает ошибку
```

Каждая функция, принимающая `current_vendor_id`, обязана знать, что `0xFFFF` особенное.
Если кто-то напишет `if vendor_id == target_id` без проверки на `0xFFFF`, отсутствующее
устройство молча совпадёт. Так будет, когда целевое значение тоже окажется `0xFFFF`
из-за плохого ввода.

#### Правильный приём, из `nic_sel/src/events.rs`

```rust,ignore
pub struct ThermalEvent {
    pub record_id: u16,
    pub temperature: Option<u8>,  // None, когда датчик вернул 0xFF
}

impl ThermalEvent {
    pub fn from_raw(record_id: u16, raw_temp: u8) -> Self {
        ThermalEvent {
            record_id,
            temperature: if raw_temp != 0xFF {
                Some(raw_temp)
            } else {
                None
            },
        }
    }
}
```

Теперь каждый потребитель **обязан** обработать `None`, и компилятор это требует:

```rust,ignore
// Безопасно: компилятор следит, чтобы отсутствующая температура была обработана
fn is_overtemp(temp: Option<u8>, threshold: u8) -> bool {
    temp.map_or(false, |t| t > threshold)
}

// Забыть про None нельзя, это ошибка компиляции:
// fn bad_check(temp: Option<u8>, threshold: u8) -> bool {
//     temp > threshold  // ОШИБКА: Option<u8> с u8 не сравнить
// }
```

#### Что это даёт на практике

В `inventory/src/events.rs` тот же приём применён к тепловым тревогам GPU:
```rust,ignore
temperature: if data[1] != 0xFF {
    Some(data[1] as i8)
} else {
    None
},
```

Переделка `pcie_tree/src/lspci.rs` проста: смените `current_vendor_id: u16` на
`current_vendor_id: Option<u16>`, замените `0xFFFF` на `None` и дайте компилятору
найти все места, которые нужно обновить.

| Было | Стало |
|--------|-------|
| `let mut vendor_id: u16 = 0xFFFF` | `let mut vendor_id: Option<u16> = None` |
| `.unwrap_or(0xFFFF)` | `.ok()` (уже возвращает `Option`) |
| `if vendor_id != 0xFFFF { ... }` | `if let Some(vid) = vendor_id { ... }` |
| Сериализация: `vendor_id` | `vendor_id.unwrap_or(0xFFFF)` |

***

### Приём 2. Закрытые трейты

Глава 2 ввела `IpmiCmd` с ассоциированным типом, связывающим команду с ответом.
Но есть лазейка: реализовать `IpmiCmd` может **любой** код. Кто-то напишет
`MaliciousCmd`, у которого `parse_response` возвращает не тот тип или паникует.
Типовая безопасность всей системы опирается на корректность каждой реализации.

**Закрытый трейт** закрывает эту лазейку. Идея проста: потребуйте у трейта
*закрытый* надтрейт, который может реализовать только ваш крейт.

```rust,ignore
// — Закрытый модуль: наружу из крейта не экспортируется —
mod private {
    pub trait Sealed {}
}

// — Открытый трейт: требует Sealed, а его снаружи реализовать нельзя —
pub trait IpmiCmd: private::Sealed {
    type Response;
    fn net_fn(&self) -> u8;
    fn cmd_byte(&self) -> u8;
    fn payload(&self) -> Vec<u8>;
    fn parse_response(&self, raw: &[u8]) -> io::Result<Self::Response>;
}
```

Внутри крейта реализуйте `Sealed` для каждого одобренного вида команд:

```rust,ignore
pub struct ReadTemp { pub sensor_id: u8 }
impl private::Sealed for ReadTemp {}

impl IpmiCmd for ReadTemp {
    type Response = Celsius;
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.sensor_id] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Celsius> {
        if raw.is_empty() { return Err(io::Error::new(io::ErrorKind::InvalidData, "empty")); }
        Ok(Celsius(raw[0] as f64))
    }
}
```

Внешний код видит `IpmiCmd` и может вызывать `execute()`, но реализовать его не может:

```rust,ignore
// В другом крейте:
struct EvilCmd;
// impl private::Sealed for EvilCmd {}  // ОШИБКА: модуль `private` закрыт
// impl IpmiCmd for EvilCmd { ... }     // ОШИБКА: `Sealed` не реализован
```

#### Когда закрывать

| Закрывайте, когда... | Не закрывайте, когда... |
|-----------|-----------------|
| Безопасность зависит от правильной реализации (`IpmiCmd`, `DiagModule`) | Пользователи должны расширять систему, например свои форматтеры отчётов |
| Ассоциированные типы обязаны соблюдать инварианты | Трейт только маркер возможности (`HasIpmi`) |
| Полный набор реализаций принадлежит вам | Сторонние расширения входят в замысел |

#### Кандидаты в рабочем коде

- `IpmiCmd`: неверный разбор испортит типизированные ответы
- `DiagModule`: среда предполагает, что `run()` возвращает годные записи DER
- `SelEventFilter`: сломанный фильтр может проглотить критические события SEL

***

### Приём 3. `#[non_exhaustive]` для развивающихся перечислений

У `SkuVariant` в `inventory/src/types.rs` сегодня пять вариантов:

```rust,ignore
pub enum SkuVariant {
    S1001, S2001, S2002, S2003, S3001,
}
```

Когда выйдет следующее поколение и вы добавите `S4001`, внешний код, который
сопоставляет `SkuVariant` без ветви по умолчанию, **молча перестанет компилироваться**.
В этом весь смысл. А что с внутренним кодом? Без `#[non_exhaustive]` ваш `match`
в том же крейте компилируется без ветви по умолчанию, и новый вариант ломает вашу
собственную сборку.

Пометка `#[non_exhaustive]` обязывает **внешние крейты** добавлять ветвь по умолчанию.
Внутри определяющего крейта пометка не действует: полные `match` писать можно.

**Зачем это нужно:** когда вы публикуете `SkuVariant` из библиотечного крейта или
общего подкрейта рабочего пространства, нижележащий код обязан обрабатывать будущие
неизвестные варианты. Когда вы добавите `S4001` в следующем поколении, нижележащий
код уже компилируется: у него есть ветвь по умолчанию.

```rust,ignore
// В крейте gpu_sel, определяющем тип:
#[non_exhaustive]
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum SkuVariant {
    S1001,
    S2001,
    S2002,
    S2003,
    S3001,
    // Новый SKU добавляется здесь.
    // У внешних потребителей уже есть ветвь по умолчанию: их код не сломается.
}

// Внутри самого gpu_sel полное сопоставление разрешено, ветвь по умолчанию не нужна:
fn diag_path_internal(sku: SkuVariant) -> &'static str {
    match sku {
        SkuVariant::S1001 => "legacy_gen1",
        SkuVariant::S2001 => "gen2_accel_diag",
        SkuVariant::S2002 => "gen2_alt_diag",
        SkuVariant::S2003 => "gen2_alt_hf_diag",
        SkuVariant::S3001 => "gen3_accel_diag",
        // В определяющем крейте ветвь по умолчанию не нужна.
        // Добавление S4001 даст ошибку компиляции в этом match,
        // и это именно то, что нужно: match придётся обновить.
    }
}
```

```rust,ignore
// В исполняемом крейте, который зависит от inventory:
fn diag_path_external(sku: inventory::SkuVariant) -> &'static str {
    match sku {
        inventory::SkuVariant::S1001 => "legacy_gen1",
        inventory::SkuVariant::S2001 => "gen2_accel_diag",
        inventory::SkuVariant::S2002 => "gen2_alt_diag",
        inventory::SkuVariant::S2003 => "gen2_alt_hf_diag",
        inventory::SkuVariant::S3001 => "gen3_accel_diag",
        _ => "generic_diag",  // ТРЕБУЕТСЯ из-за #[non_exhaustive] во внешнем крейте
    }
}
```

> **Замечание о рабочем пространстве:** если весь ваш код в одном крейте,
> `#[non_exhaustive]` не поможет: пометка действует только на границе между крейтами.
> В большом рабочем пространстве проекта держите развивающиеся перечисления в общем
> крейте, `core_lib` или `inventory`, чтобы пометка защищала потребителей в других
> крейтах рабочего пространства.

#### Кандидаты

| Перечисление | Модуль | Почему |
|------|--------|-----|
| `SkuVariant` | `inventory`, `net_inventory` | Новые SKU каждое поколение |
| `SensorType` | `protocol_lib` | Спецификация IPMI резервирует 0xC0–0xFF под OEM |
| `CompletionCode` | `protocol_lib` | Производители BMC добавляют свои коды |
| `Component` | `event_handler` | Новые категории оборудования, недавно добавлен NewSoC |

***

### Приём 4. Сборщик с типовым состоянием

Глава 5 показала типовое состояние для **протоколов**: жизненные циклы сессий,
обучение линии. Та же идея работает для **сборщиков**: структур, у которых `build()`
или `finish()` вызывается только после задания всех обязательных полей.

#### Проблема текучих сборщиков

`DerBuilder` в `diag_framework/src/der.rs` сегодня выглядит так, упрощённо:

```rust,ignore
// Текущий текучий сборщик: finish() доступен всегда
pub struct DerBuilder {
    der: Der,
}

impl DerBuilder {
    pub fn new(marker: &str, fault_code: u32) -> Self { ... }
    pub fn mnemonic(mut self, m: &str) -> Self { ... }
    pub fn fault_class(mut self, fc: &str) -> Self { ... }
    pub fn finish(self) -> Der { self.der }  // ← вызывается всегда!
}
```

Это компилируется, но даёт неполную запись DER:

```rust,ignore
let bad = DerBuilder::new("CSI_ERR", 62691)
    .finish();  // ошибка: нет ни mnemonic, ни fault_class
```

#### Сборщик с типовым состоянием: `finish()` требует оба поля

```rust,ignore
pub struct Missing;
pub struct Set<T>(T);

pub struct DerBuilder<Mnemonic, FaultClass> {
    marker: String,
    fault_code: u32,
    mnemonic: Mnemonic,
    fault_class: FaultClass,
    description: Option<String>,
}

// Конструктор: оба обязательных поля начинают в Missing
impl DerBuilder<Missing, Missing> {
    pub fn new(marker: &str, fault_code: u32) -> Self {
        DerBuilder {
            marker: marker.to_string(),
            fault_code,
            mnemonic: Missing,
            fault_class: Missing,
            description: None,
        }
    }
}

// Задаём mnemonic: работает независимо от состояния fault_class
impl<FC> DerBuilder<Missing, FC> {
    pub fn mnemonic(self, m: &str) -> DerBuilder<Set<String>, FC> {
        DerBuilder {
            marker: self.marker, fault_code: self.fault_code,
            mnemonic: Set(m.to_string()),
            fault_class: self.fault_class,
            description: self.description,
        }
    }
}

// Задаём fault_class: работает независимо от состояния mnemonic
impl<MN> DerBuilder<MN, Missing> {
    pub fn fault_class(self, fc: &str) -> DerBuilder<MN, Set<String>> {
        DerBuilder {
            marker: self.marker, fault_code: self.fault_code,
            mnemonic: self.mnemonic,
            fault_class: Set(fc.to_string()),
            description: self.description,
        }
    }
}

// Необязательные поля доступны в ЛЮБОМ состоянии
impl<MN, FC> DerBuilder<MN, FC> {
    pub fn description(mut self, desc: &str) -> Self {
        self.description = Some(desc.to_string());
        self
    }
}

/// Полностью собранная запись DER.
pub struct Der {
    pub marker: String,
    pub fault_code: u32,
    pub mnemonic: String,
    pub fault_class: String,
    pub description: Option<String>,
}

// finish() доступен ТОЛЬКО когда оба обязательных поля в Set
impl DerBuilder<Set<String>, Set<String>> {
    pub fn finish(self) -> Der {
        Der {
            marker: self.marker,
            fault_code: self.fault_code,
            mnemonic: self.mnemonic.0,
            fault_class: self.fault_class.0,
            description: self.description,
        }
    }
}
```

Теперь ошибочный вызов даёт ошибку компиляции:

```rust,ignore
// ✅ Компилируется: оба обязательных поля заданы, порядок любой
let der = DerBuilder::new("CSI_ERR", 62691)
    .fault_class("GPU Module")   // порядок не важен
    .mnemonic("ACCEL_CARD_ER691")
    .description("Thermal throttle")
    .finish();

// ❌ Ошибка компиляции: у DerBuilder<Set<String>, Missing> нет finish()
let bad = DerBuilder::new("CSI_ERR", 62691)
    .mnemonic("ACCEL_CARD_ER691")
    .finish();  // ОШИБКА: метод `finish` не найден
```

#### Когда нужен сборщик с типовым состоянием

| Нужен, когда... | Не нужен, когда... |
|-----------|-------------------|
| Пропуск поля даёт молчаливую ошибку, например DER без mnemonic | У всех полей есть разумные значения по умолчанию |
| Сборщик входит в открытый API | Сборщик нужен только для тестов |
| Обязательных полей больше двух или трёх | Обязательное поле одно, берите его в `new()` |

***

### Приём 5. `FromStr` как граница проверки

Глава 7 показала `TryFrom<&[u8]>` для двоичных данных: записей FRU, событий SEL.
Для **строковых** входов, файлов конфигурации, аргументов командной строки и полей
JSON, аналог границы — `FromStr`.

#### Проблема

```rust,ignore
// C++ или Rust без проверки: молча проваливается в значение по умолчанию
fn route_diag(level: &str) -> DiagMode {
    if level == "quick" { ... }
    else if level == "standard" { ... }
    else { QuickMode }  // опечатка в конфигурации?  ¯\_(ツ)_/¯
}
```

Файл конфигурации с `"diag_level": "extendedd"` и опечаткой молча получает `QuickMode`.

#### Приём, из `config_loader/src/diag.rs`

```rust,ignore
use std::str::FromStr;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum DiagLevel {
    Quick,
    Standard,
    Extended,
    Stress,
}

impl FromStr for DiagLevel {
    type Err = String;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.to_lowercase().as_str() {
            "quick"    | "1" => Ok(DiagLevel::Quick),
            "standard" | "2" => Ok(DiagLevel::Standard),
            "extended" | "3" => Ok(DiagLevel::Extended),
            "stress"   | "4" => Ok(DiagLevel::Stress),
            other => Err(format!("unknown diag level: '{other}'")),
        }
    }
}
```

Теперь опечатка ловится сразу:

```rust,ignore
let level: DiagLevel = "extendedd".parse()?;
// Err("unknown diag level: 'extendedd'")
```

#### Три выгоды

1. **Быстрый отказ:** плохой ввод ловится на границе разбора, а не тремя слоями глубже в диагностике.
2. **Синонимы явные:** `"MEM"`, `"DIMM"` и `"MEMORY"` дают `Component::Memory`, а ветви `match` документируют соответствие.
3. **`.parse()` удобен:** `FromStr` работает с `str::parse()`, поэтому получается однострочник: `let level: DiagLevel = config["level"].parse()?;`

#### Где это уже применено в проекте

В проекте уже восемь реализаций `FromStr`:

| Тип | Модуль | Заметные синонимы |
|------|--------|----------------|
| `DiagLevel` | `config_loader` | `"1"` это Quick, `"4"` это Stress |
| `Component` | `event_handler` | `"MEM"` и `"DIMM"` дают Memory, `"SSD"` и `"NVME"` дают Disk |
| `SkuVariant` | `net_inventory` | `"Accel-X1"` это S2001, `"Accel-M1"` это S2002, `"Accel-Z1"` это S3001 |
| `SkuVariant` | `inventory` | Те же синонимы: отдельный модуль, тот же приём |
| `FaultStatus` | `config_loader` | Состояния жизненного цикла отказа |
| `DiagAction` | `config_loader` | Виды действий исправления |
| `ActionType` | `config_loader` | Категории действий |
| `DiagMode` | `cluster_diag` | Режимы тестов нескольких узлов |

Сравнение с `TryFrom`:

| | `TryFrom<&[u8]>` | `FromStr` |
|---|---|---|
| Вход | Сырые байты, двоичные протоколы | Строки: конфигурации, командная строка, JSON |
| Типичный источник | IPMI, пространство конфигурации PCIe, FRU | Поля JSON, переменные среды, ввод пользователя |
| Глава | 7 | 11 |
| Общее | `Result`: вызывающий обязан обработать неверный ввод | `Result`: вызывающий обязан обработать неверный ввод |

***

### Приём 6. Константные обобщённые параметры для проверки размеров

Когда у буферов оборудования, блоков регистров и кадров протоколов фиксированные
размеры, константные обобщённые параметры дают компилятору их проверить:

```rust,ignore
/// Блок регистров фиксированного размера. Размер входит в тип.
/// `RegisterBank<256>` и `RegisterBank<4096>` это разные типы.
pub struct RegisterBank<const N: usize> {
    data: [u8; N],
}

impl<const N: usize> RegisterBank<N> {
    /// Читает регистр по смещению.
    /// При компиляции: N известен, размер массива фиксирован.
    /// При работе: проверяется только смещение.
    pub fn read(&self, offset: usize) -> Option<u8> {
        self.data.get(offset).copied()
    }
}

// Обычное пространство конфигурации PCIe: 256 байт
type PciConfigSpace = RegisterBank<256>;

// Расширенное пространство конфигурации PCIe: 4096 байт
type PcieExtConfigSpace = RegisterBank<4096>;

// Это разные типы: передать один вместо другого нельзя:
fn read_extended_cap(config: &PcieExtConfigSpace, offset: usize) -> Option<u8> {
    config.read(offset)
}
// read_extended_cap(&pci_config, 0x100);
//                   ^^^^^^^^^^^ нужен RegisterBank<4096>, получен RegisterBank<256> ❌
```

**Проверки при компиляции с константными параметрами:**

```rust,ignore
/// Команды администрирования NVMe работают с буферами на 4096 байт.
/// Проверяем при компиляции.
pub struct NvmeBuffer<const N: usize> {
    data: Box<[u8; N]>,
}

impl<const N: usize> NvmeBuffer<N> {
    pub fn new() -> Self {
        // Проверка при работе: допустимы только 512 или 4096
        assert!(N == 4096 || N == 512, "NVMe buffers must be 512 or 4096 bytes");
        NvmeBuffer { data: Box::new([0u8; N]) }
    }
}
// NvmeBuffer::<1024>::new();  // в такой форме паникует при работе
// Для настоящей проверки при компиляции см. приём 9, константные утверждения.
```

> **Когда применять:** буферы протоколов фиксированного размера (NVMe, пространство
> конфигурации PCIe), дескрипторы DMA, глубины аппаратных очередей FIFO. Везде, где
> размер — константа оборудования, которая не должна меняться при работе.

***

### Приём 7. Безопасные обёртки вокруг `unsafe`

Сейчас в проекте нет ни одного блока `unsafe`. Но когда вы добавите доступ к регистрам
MMIO, DMA или FFI в accel-mgmt и accel-query, `unsafe` понадобится. Подход
correct-by-construction: **оберните каждый блок `unsafe` в безопасную абстракцию**,
чтобы небезопасность была ограничена и поддавалась проверке.

```rust,ignore
/// Регистр, отображённый в память. Указатель действителен всё время жизни отображения.
/// Весь unsafe заперт в этом модуле, вызывающие применяют безопасные методы.
pub struct MmioRegion {
    base: *mut u8,
    len: usize,
}

impl MmioRegion {
    /// # Безопасность
    /// - `base` должен быть действительным указателем на область MMIO
    /// - Область должна оставаться отображённой всё время жизни этой структуры
    /// - Другой код не должен использовать эту область через другие ссылки
    pub unsafe fn new(base: *mut u8, len: usize) -> Self {
        MmioRegion { base, len }
    }

    /// Безопасное чтение: проверка границ не даёт выйти за область MMIO.
    pub fn read_u32(&self, offset: usize) -> Option<u32> {
        if offset + 4 > self.len { return None; }
        // БЕЗОПАСНОСТЬ: offset проверен выше, base действителен по контракту new()
        Some(unsafe {
            core::ptr::read_volatile(self.base.add(offset) as *const u32)
        })
    }

    /// Безопасная запись: проверка границ не даёт выйти за область MMIO.
    pub fn write_u32(&self, offset: usize, value: u32) -> bool {
        if offset + 4 > self.len { return false; }
        // БЕЗОПАСНОСТЬ: offset проверен выше, base действителен по контракту new()
        unsafe {
            core::ptr::write_volatile(self.base.add(offset) as *mut u32, value);
        }
        true
    }
}
```

**Сочетание с фантомными типами из главы 9 для типизированного MMIO:**

```rust,ignore
use std::marker::PhantomData;

pub struct ReadOnly;
pub struct ReadWrite;

pub struct TypedMmio<Perm> {
    region: MmioRegion,
    _perm: PhantomData<Perm>,
}

impl TypedMmio<ReadOnly> {
    pub fn read_u32(&self, offset: usize) -> Option<u32> {
        self.region.read_u32(offset)
    }
    // Метода записи нет: попытка записать в область ReadOnly даёт ошибку компиляции
}

impl TypedMmio<ReadWrite> {
    pub fn read_u32(&self, offset: usize) -> Option<u32> {
        self.region.read_u32(offset)
    }
    pub fn write_u32(&self, offset: usize, value: u32) -> bool {
        self.region.write_u32(offset, value)
    }
}
```

> **Правила для обёрток `unsafe`:**
>
> | Правило | Зачем |
> |------|-----|
> | Одна функция `unsafe fn new()` с документированными инвариантами в `# Safety` | Вызывающий берёт ответственность один раз |
> | Все остальные методы безопасны | Вызывающий не может вызвать неопределённое поведение |
> | Комментарий `# SAFETY:` у каждого блока `unsafe` | Проверяющий может убедиться локально |
> | Модуль с `#[deny(unsafe_op_in_unsafe_fn)]` | Даже внутри `unsafe fn` отдельные операции требуют `unsafe` |
> | Прогон `cargo +nightly miri test` по обёртке | Проверка соответствия модели памяти |

---

### ✅ Контрольная точка: приёмы 1–7

У вас семь повседневных приёмов. Короткая сводка:

| Приём | Устранённый класс ошибок | Усилия на внедрение |
|:-----:|----------------------|:---------------:|
| 1 | Путаница сигнальных значений, 0xFF | Малые: один `match` на границе |
| 2 | Чужие реализации трейта | Малые: добавить надтрейт `Sealed` |
| 3 | Сломанные потребители после роста перечисления | Малые: один атрибут |
| 4 | Пропущенные поля сборщика | Средние: дополнительные параметры типа |
| 5 | Опечатки в строковых значениях конфигурации | Малые: `impl FromStr` |
| 6 | Неверные размеры буферов | Малые: константный параметр |
| 7 | `unsafe`, разбросанный по коду | Средние: модуль-обёртка |

Приёмы 8–14 **сложнее**: они касаются асинхронности, вычислений при компиляции,
типизации сессий, `Pin` и `Drop`. Здесь можно сделать паузу: приёмы выше уже дают
много пользы за малые усилия, и их можно внедрить завтра.

***

### Приём 8. Асинхронные автоматы с типовым состоянием

Когда драйверы оборудования работают через `async`, типовое состояние тоже работает.
Примеры: асинхронная связь с BMC или ввод-вывод NVMe. Но за владением через
точки `.await` нужно следить:

```rust,ignore
use std::marker::PhantomData;

pub struct Idle;
pub struct Authenticating;
pub struct Active;

pub struct AsyncSession<S> {
    host: String,
    _state: PhantomData<S>,
}

impl AsyncSession<Idle> {
    pub fn new(host: &str) -> Self {
        AsyncSession { host: host.to_string(), _state: PhantomData }
    }

    /// Переход Idle → Authenticating → Active.
    /// Сессия расходуется и перемещается во фьючер через .await.
    pub async fn authenticate(self, user: &str, pass: &str)
        -> Result<AsyncSession<Active>, String>
    {
        // Фаза 1. Отправляем учётные данные, расходуя сессию Idle
        let pending: AsyncSession<Authenticating> = AsyncSession {
            host: self.host,
            _state: PhantomData,
        };

        // Моделируем асинхронную аутентификацию BMC
        // tokio::time::sleep(Duration::from_secs(1)).await;

        // Фаза 2. Возвращаем активную сессию
        Ok(AsyncSession {
            host: pending.host,
            _state: PhantomData,
        })
    }
}

impl AsyncSession<Active> {
    pub async fn send_command(&mut self, cmd: &[u8]) -> Vec<u8> {
        // здесь асинхронный ввод-вывод...
        vec![0x00]
    }
}

// Применение:
// let session = AsyncSession::new("192.168.1.100");
// let mut session = session.authenticate("admin", "pass").await?;
// let resp = session.send_command(&[0x04, 0x2D]).await;
```

**Главные правила для асинхронного типового состояния:**

| Правило | Зачем |
|------|-----|
| Методы перехода принимают `self` по значению, а не `&mut self` | Передача владения работает через `.await` |
| Возвращайте `Result<NextState, (Error, PrevState)>` для восстановимых ошибок | Вызывающий может повторить из предыдущего состояния |
| Не разносите состояние по нескольким фьючерам | Одна сессия принадлежит одному фьючеру |
| Требуйте `Send + 'static` при запуске через `tokio::spawn` | Сессию нужно переносить между потоками |

> **Ограничение:** если на ошибке нужно вернуть *предыдущее* состояние, чтобы
> повторить попытку, возвращайте `Result<AsyncSession<Active>, (Error, AsyncSession<Idle>)>`.
> Без этого неудачный `.await` уничтожит сессию навсегда.

***

### Приём 9. Уточняющие типы через константные утверждения

Когда числовое ограничение является инвариантом компиляции, а не данными при работе,
применяйте вычисление `const`. Это отличается от приёма 6, где различаются размеры
типов: здесь мы **отклоняем недопустимые значения** при компиляции:

```rust,ignore
/// Идентификатор датчика, который обязан быть в диапазоне SDR IPMI (0x01..=0xFE).
/// Ограничение проверяется при компиляции, когда `N` константа.
pub struct SdrSensorId<const N: u8>;

impl<const N: u8> SdrSensorId<N> {
    /// Проверка при компиляции: паника при компиляции, если N вне диапазона.
    pub const fn validate() {
        assert!(N >= 0x01, "Sensor ID must be >= 0x01");
        assert!(N <= 0xFE, "Sensor ID must be <= 0xFE (0xFF is reserved)");
    }

    pub const VALIDATED: () = Self::validate();

    pub const fn value() -> u8 { N }
}

// Применение:
fn read_sensor_const<const N: u8>() -> f64 {
    let _ = SdrSensorId::<N>::VALIDATED;  // проверка при компиляции
    // читаем датчик N...
    42.0
}

// read_sensor_const::<0x20>();   // ✅ компилируется: 0x20 допустим
// read_sensor_const::<0x00>();   // ❌ ошибка компиляции: "Sensor ID must be >= 0x01"
// read_sensor_const::<0xFF>();   // ❌ ошибка компиляции: 0xFF зарезервирован
```

**Простая форма: ограниченные идентификаторы вентиляторов:**

```rust,ignore
pub struct BoundedFanId<const N: u8>;

impl<const N: u8> BoundedFanId<N> {
    pub const VALIDATED: () = assert!(N < 8, "Server has at most 8 fans (0..7)");

    pub const fn id() -> u8 {
        let _ = Self::VALIDATED;
        N
    }
}

// BoundedFanId::<3>::id();   // ✅
// BoundedFanId::<10>::id();  // ❌ ошибка компиляции
```

> **Когда применять:** фиксированные идентификаторы из документации оборудования
> (идентификаторы датчиков, гнёзда вентиляторов, номера слотов PCIe), известные при
> компиляции. Когда значение приходит из данных при работе, из файла конфигурации
> или ввода пользователя, применяйте `TryFrom` или `FromStr` из главы 7 и приёма 5.

***

### Приём 10. Типизация сессий для обмена по каналу

Когда два компонента общаются по каналу, например оркестратор диагностики с рабочим
потоком, **типизация сессий** записывает протокол в систему типов:

```rust,ignore
use std::marker::PhantomData;

// Протокол: клиент отправляет запрос, сервер отправляет ответ, затем конец.
pub struct SendRequest;
pub struct RecvResponse;
pub struct Done;

/// Типизированный конец канала. `S` это текущее состояние протокола.
pub struct Chan<S> {
    // В рабочем коде: обёртка над парой mpsc::Sender и mpsc::Receiver
    _state: PhantomData<S>,
}

impl Chan<SendRequest> {
    /// Отправляет запрос и переходит в состояние RecvResponse.
    pub fn send(self, request: DiagRequest) -> Chan<RecvResponse> {
        // ... отправка в канал ...
        Chan { _state: PhantomData }
    }
}

impl Chan<RecvResponse> {
    /// Принимает ответ и переходит в состояние Done.
    pub fn recv(self) -> (DiagResponse, Chan<Done>) {
        // ... приём из канала ...
        (DiagResponse { passed: true }, Chan { _state: PhantomData })
    }
}

impl Chan<Done> {
    /// Закрыть канал можно только при завершённом протоколе.
    pub fn close(self) { /* drop */ }
}

pub struct DiagRequest { pub test_name: String }
pub struct DiagResponse { pub passed: bool }

// Протокол ОБЯЗАН соблюдаться по порядку:
fn orchestrator(chan: Chan<SendRequest>) {
    let chan = chan.send(DiagRequest { test_name: "gpu_stress".into() });
    let (response, chan) = chan.recv();
    chan.close();
    println!("Result: {}", if response.passed { "PASS" } else { "FAIL" });
}

// Принять до отправки нельзя:
// fn wrong_order(chan: Chan<SendRequest>) {
//     chan.recv();  // ❌ у Chan<SendRequest> нет метода `recv`
// }
```

> **Когда применять:** протоколы диагностики между потоками, последовательности команд
> BMC, любой шаблон запроса и ответа, где важен порядок. Для сложных многошаговых
> протоколов возьмите крейты [`session-types`](https://crates.io/crates/session-types)
> или [`rumpsteak`](https://crates.io/crates/rumpsteak).

***

### Приём 11. `Pin` для автоматов со ссылками на себя

Часть автоматов с типовым состоянием должна держать ссылки внутрь своих данных:
например, разборщик, который отслеживает позицию в собственном буфере. Обычно Rust
это запрещает, потому что перемещение структуры сделает внутренний указатель
недействительным. `Pin<T>` решает задачу, гарантируя, что значение **не будет
перемещено**:

```rust,ignore
use std::pin::Pin;
use std::marker::PhantomPinned;

/// Потоковый разборщик, который держит ссылку внутрь своего буфера.
/// После закрепления его нельзя переместить, и внутренняя ссылка остаётся действительной.
pub struct StreamParser {
    buffer: Vec<u8>,
    /// Указывает внутрь `buffer`. Действителен только пока объект закреплён.
    cursor: *const u8,
    _pin: PhantomPinned,  // отказывается от Unpin: не даёт случайно раскрепить
}

impl StreamParser {
    pub fn new(data: Vec<u8>) -> Pin<Box<Self>> {
        let parser = StreamParser {
            buffer: data,
            cursor: std::ptr::null(),
            _pin: PhantomPinned,
        };
        let mut boxed = Box::pin(parser);

        // Направляем cursor внутрь закреплённого буфера
        let cursor = boxed.buffer.as_ptr();
        // БЕЗОПАСНОСТЬ: у нас исключительный доступ, и разборщик закреплён
        unsafe {
            let mut_ref = Pin::as_mut(&mut boxed);
            Pin::get_unchecked_mut(mut_ref).cursor = cursor;
        }

        boxed
    }

    /// Читает следующий байт: вызывается только через Pin<&mut Self>.
    pub fn next_byte(self: Pin<&mut Self>) -> Option<u8> {
        // Разборщик нельзя переместить, поэтому cursor остаётся действительным
        if self.cursor.is_null() { return None; }
        // ... двигаем cursor по буферу ...
        Some(42) // заглушка
    }
}

// Применение:
// let mut parser = StreamParser::new(vec![0x01, 0x02, 0x03]);
// let byte = parser.as_mut().next_byte();
```

**Главная мысль:** `Pin` и есть решение задачи структуры со ссылкой на себя по принципу
correct-by-construction. Без него нужны `unsafe` и ручное отслеживание времён жизни.
С ним компилятор не даёт переместить значение, и инвариант внутреннего указателя
сохраняется.

| Берите `Pin`, когда... | Не берите `Pin`, когда... |
|-----------------|----------------------|
| Автомат держит ссылки внутрь себя | Все поля владеются независимо |
| Асинхронные фьючеры занимают данные через `.await` | Ссылки на себя не нужны |
| Дескрипторы DMA не должны переезжать в памяти | Данные можно свободно перемещать |
| Кольцевые буферы оборудования с внутренним курсором | Хватает простого перебора по индексу |

***

### Приём 12. RAII и `Drop` как гарантия корректности

Трейт `Drop` в Rust — механизм correct-by-construction: код очистки **невозможно
забыть**, потому что компилятор вставляет его сам. Это особенно ценно для ресурсов
оборудования, которые освобождаются ровно один раз.

```rust,ignore
use std::io;

/// Сессия IPMI, которая ОБЯЗАНА быть закрыта по завершении.
/// Реализация Drop гарантирует очистку даже при панике или раннем возврате `?`.
pub struct IpmiSession {
    handle: u32,
}

impl IpmiSession {
    pub fn open(host: &str) -> io::Result<Self> {
        // ... согласуем сессию IPMI ...
        Ok(IpmiSession { handle: 42 })
    }

    pub fn send_raw(&self, _data: &[u8]) -> io::Result<Vec<u8>> {
        Ok(vec![0x00])
    }
}

impl Drop for IpmiSession {
    fn drop(&mut self) {
        // Команда Close Session: выполняется всегда, даже при панике и раннем возврате.
        // В C забытая CloseSession() утекает слот сессии BMC.
        let _ = self.send_raw(&[0x06, 0x3C]);
        eprintln!("[RAII] session {} closed", self.handle);
    }
}
// Применение:
fn diagnose(host: &str) -> io::Result<()> {
    let session = IpmiSession::open(host)?;
    session.send_raw(&[0x04, 0x2D, 0x20])?;
    // Явно закрывать не нужно: Drop сработает здесь сам
    Ok(())
    // Даже если send_raw вернёт Err(...), сессия всё равно закрывается.
}
```

**Отказ в C и C++, который устраняет RAII:**

```text
C:     session = ipmi_open(host);
       ipmi_send(session, data);
       if (error) return -1;        // 🐛 утечка сессии: забыли close()
       ipmi_close(session);

Rust:  let session = IpmiSession::open(host)?;
       session.send_raw(data)?;     // ✅ Drop сработает при возврате через ?
       // Drop срабатывает всегда: утечка невозможна
```

**Сочетание RAII с типовым состоянием из главы 5 для упорядоченной очистки:**

Специализировать `Drop` по обобщённому параметру нельзя, это ошибка Rust E0366.
Вместо этого применяйте **отдельные типы-обёртки** на каждое состояние:

```rust,ignore
use std::marker::PhantomData;

pub struct Open;
pub struct Locked;

pub struct GpuContext<S> {
    device_id: u32,
    _state: PhantomData<S>,
}

impl GpuContext<Open> {
    pub fn lock_clocks(self) -> LockedGpu {
        // ... фиксируем частоты GPU для стабильного замера ...
        LockedGpu { device_id: self.device_id }
    }
}

/// Отдельный тип для зафиксированного состояния: у него свой Drop.
/// Написать `impl Drop for GpuContext<Locked>` нельзя, E0366,
/// поэтому применяем отдельную обёртку, владеющую зафиксированным ресурсом.
pub struct LockedGpu {
    device_id: u32,
}

impl LockedGpu {
    pub fn run_benchmark(&self) -> f64 {
        // ... замер с зафиксированными частотами ...
        42.0
    }
}

impl Drop for LockedGpu {
    fn drop(&mut self) {
        // Снимаем фиксацию частот при уничтожении: срабатывает только у этой обёртки.
        eprintln!("[RAII] GPU {} clocks unlocked", self.device_id);
    }
}

// У GpuContext<Open> особого Drop нет: фиксацию снимать не нужно.
// LockedGpu снимает фиксацию всегда, даже при панике и раннем возврате.
```

> **Почему не `impl Drop for GpuContext<Locked>`?** Rust требует, чтобы реализация
> `Drop` действовала на *все* конкретизации обобщённого типа. Чтобы очистка зависела
> от состояния, применяйте один из приёмов:
>
> | Подход | Плюсы | Минусы |
> |----------|------|------|
> | Отдельная обёртка, как выше | Чисто, без затрат | Лишнее имя типа |
> | Общий `Drop` и проверка `TypeId` при работе | Один тип | Требует `'static`, затраты при работе |
> | Состояние в `enum` с полным `match` в `Drop` | Один обобщённый тип | Диспетчеризация при работе, меньше типовой безопасности |

> **Когда применять:** сессии BMC, фиксация частот GPU, отображения буферов DMA,
> дескрипторы файлов, стражи мьютексов, любой ресурс с обязательным шагом освобождения.
> Если вы пишете `fn close(&mut self)` или `fn cleanup()`, почти наверняка нужен `Drop`.

***

### Приём 13. Иерархия типов ошибок как корректность

Хорошо продуманные типы ошибок не дают молча проглатывать отказы и обязывают
вызывающих обрабатывать каждый вид отказа подходящим образом. `thiserror` для
структурированных ошибок — приём correct-by-construction: компилятор требует полного
сопоставления.

```toml
# Cargo.toml
[dependencies]
thiserror = "1"
# Для обработки ошибок на уровне приложения, необязательно:
# anyhow = "1"
```

```rust,ignore
use thiserror::Error;

#[derive(Debug, Error)]
pub enum DiagError {
    #[error("IPMI communication failed: {0}")]
    Ipmi(#[from] IpmiError),

    #[error("sensor {sensor_id:#04x} reading out of range: {value}")]
    SensorRange { sensor_id: u8, value: f64 },

    #[error("GPU {gpu_id} not responding")]
    GpuTimeout { gpu_id: u32 },

    #[error("configuration invalid: {0}")]
    Config(String),
}

#[derive(Debug, Error)]
pub enum IpmiError {
    #[error("session authentication failed")]
    AuthFailed,

    #[error("command {net_fn:#04x}/{cmd:#04x} timed out")]
    Timeout { net_fn: u8, cmd: u8 },

    #[error("completion code {0:#04x}")]
    CompletionCode(u8),
}

// Вызывающие ОБЯЗАНЫ обработать каждый вариант: молча проглотить нельзя
fn run_thermal_check() -> Result<(), DiagError> {
    // Если здесь вернётся IpmiError, он автоматически станет DiagError::Ipmi
    // благодаря атрибуту #[from].
    let temp = read_cpu_temp()?;
    if temp > 105.0 {
        return Err(DiagError::SensorRange {
            sensor_id: 0x20,
            value: temp,
        });
    }
    Ok(())
}

# fn read_cpu_temp() -> Result<f64, DiagError> { Ok(42.0) }
```

**Почему это correct-by-construction:**

| Без структурированных ошибок | С перечислениями `thiserror` |
|--------------------------|----------------------|
| `fn op() -> Result<T, String>` | `fn op() -> Result<T, DiagError>` |
| Вызывающий получает непрозрачную строку | Вызывающий сопоставляет конкретные варианты |
| Отказ аутентификации не отличить от тайм-аута | `DiagError::Ipmi(IpmiError::AuthFailed)` и `Timeout` |
| Журналирование проглатывает ошибку | `match` обязывает обработать каждый случай |
| Новый вариант ошибки никто не заметит | Новый вариант даёт предупреждение о неполном `match` |

**Выбор между `anyhow` и `thiserror`:**

| `thiserror`, когда... | `anyhow`, когда... |
|-----------------------|-------------------|
| Пишете библиотеку или крейт | Пишете исполняемый файл или утилиту командной строки |
| Вызывающим нужно сопоставлять варианты ошибок | Вызывающие только пишут в журнал и завершаются |
| Типы ошибок входят в открытый API | Ошибки нужны только внутри |
| `protocol_lib`, `accel_diag`, `thermal_diag` | Основной исполняемый файл `diag_tool` |

> **Когда применять:** каждому крейту рабочего пространства нужен свой тип ошибки
> через `thiserror`. Верхний исполняемый крейт может собирать их через `anyhow`.
> Так вызывающие библиотеку получают гарантии обработки ошибок при компиляции,
> а утилита остаётся удобной.

***

### Приём 14. `#[must_use]` для обязательного применения

Атрибут `#[must_use]` превращает проигнорированные возвращаемые значения
в предупреждения компилятора. Это лёгкий инструмент correct-by-construction,
который подходит ко всем приёмам руководства:

```rust,ignore
/// Токен калибровки, который ОБЯЗАН быть применён: молча его уничтожить значит ошибку.
#[must_use = "calibration token must be passed to calibrate(), not dropped"]
pub struct CalibrationToken {
    _private: (),
}

/// Результат диагностики, который ОБЯЗАН быть проверен: игнорировать отказы значит ошибку.
#[must_use = "diagnostic result must be inspected for failures"]
pub struct DiagResult {
    pub passed: bool,
    pub details: String,
}

/// Функции, возвращающие важные значения, тоже помечают:
#[must_use = "the authenticated session must be used or explicitly closed"]
pub fn authenticate(user: &str, pass: &str) -> Result<Session, AuthError> {
    // ...
#   unimplemented!()
}
#
# pub struct Session;
# pub struct AuthError;
```

**Что скажет компилятор:**

```text
warning: unused `CalibrationToken` that must be used
  --> src/main.rs:5:5
   |
5  |     CalibrationToken { _private: () };
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: calibration token must be passed to calibrate(), not dropped
```

**Где ставить `#[must_use]`:**

| Приём | Что помечать | Зачем |
|---------|-----------------|-----|
| Одноразовые типы, глава 3 | `CalibrationToken`, `FusePayload` | Уничтожение без применения это ошибка логики |
| Токены полномочий, глава 4 | `AdminToken` | Аутентификация с игнорированием токена |
| Переходы типового состояния | Тип возврата `authenticate()`, `activate()` | Сессия создана и не применена |
| Результаты | `DiagResult`, `SensorReading` | Молчаливое проглатывание отказа |
| Стражи RAII, приём 12 | `IpmiSession`, `LockedGpu` | Ресурс открыт и не применён |

> **Практическое правило:** если уничтожение значения без применения всегда ошибка,
> ставьте `#[must_use]`. Если иногда это осознанно, например для `Vec`, не ставьте.
> Префикс `_` в `let _ = foo()` явно подтверждает намерение и снимает предупреждение:
> так и нужно, когда уничтожение осознанно.

## Главное

1. **Сигнальное значение становится `Option` на границе**: переводите магические значения в `Option` при разборе, и компилятор обяжет вызывающих обрабатывать `None`.
2. **Закрытые трейты убирают лазейку с реализациями**: закрытый надтрейт означает, что реализовать трейт может только ваш крейт.
3. **`#[non_exhaustive]` и `#[must_use]` дают много пользы за одну строку**. Ставьте их на развивающиеся перечисления и на значения, которые обязаны быть применены.
4. **Сборщики с типовым состоянием требуют обязательные поля**: `finish()` существует только когда все обязательные параметры типа в состоянии `Set`.
5. **Каждый приём бьёт по своему классу ошибок**: внедряйте их постепенно, ни один не требует переписывать архитектуру.

---
