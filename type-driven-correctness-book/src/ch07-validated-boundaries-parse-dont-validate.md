# Проверенные границы: разбирай, а не проверяй 🟡

> **Что вы изучите:** как проверять данные ровно один раз на границе системы, нести доказательство годности в отдельном типе и больше не проверять повторно. Приём показан на записях FRU в IPMI из плоских байтов, JSON в Redfish из структурированных документов и записях SEL в IPMI из полиморфного двоичного формата с вложенной диспетчеризацией, с полным сквозным разбором.
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) о типизированных командах, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) о типах размерностей, [глава 11](ch11-fourteen-tricks-from-the-trenches.md) о приёме 2, закрытых трейтах, приёме 3, `#[non_exhaustive]`, и приёме 5, `FromStr`, [глава 14](ch14-testing-type-level-guarantees.md) о proptest

## Проблема: проверки, разбросанные по коду

В обычном коде проверки размазаны повсюду. Каждая функция, получающая данные,
перепроверяет их «на всякий случай»:

```c
// C: проверки разбросаны по всему коду
int process_fru_data(uint8_t *data, int len) {
    if (data == NULL) return -1;          // проверка: не NULL
    if (len < 8) return -1;              // проверка: минимальная длина
    if (data[0] != 0x01) return -1;      // проверка: версия формата
    if (checksum(data, len) != 0) return -1; // проверка: контрольная сумма

    // ... ещё 10 функций повторяют те же проверки ...
}
```

У этого подхода два изъяна:
1. **Повторы**: одни и те же проверки стоят в десятках мест
2. **Неполнота**: забыли одну проверку в одной функции и получили ошибку

## Разбирай, а не проверяй

Подход correct-by-construction: **проверьте один раз на границе, а доказательство
годности несите в типе**.

```rust,ignore
/// Сырые байты из линии: ещё не проверены.
#[derive(Debug)]
pub struct RawFruData(Vec<u8>);
```

### Разбор: данные FRU в IPMI

```rust,ignore
# #[derive(Debug)]
# pub struct RawFruData(Vec<u8>);

/// Проверенные данные FRU в IPMI. Создать можно только через TryFrom,
/// который проверяет все инварианты. Получив ValidFru,
/// вы знаете, что все данные корректны.
#[derive(Debug)]
pub struct ValidFru {
    format_version: u8,
    internal_area_offset: u8,
    chassis_area_offset: u8,
    board_area_offset: u8,
    product_area_offset: u8,
    data: Vec<u8>,
}

#[derive(Debug)]
pub enum FruError {
    TooShort { actual: usize, minimum: usize },
    BadFormatVersion(u8),
    ChecksumMismatch { expected: u8, actual: u8 },
    InvalidAreaOffset { area: &'static str, offset: u8 },
}

impl std::fmt::Display for FruError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::TooShort { actual, minimum } =>
                write!(f, "FRU data too short: {actual} bytes (minimum {minimum})"),
            Self::BadFormatVersion(v) =>
                write!(f, "unsupported FRU format version: {v}"),
            Self::ChecksumMismatch { expected, actual } =>
                write!(f, "checksum mismatch: expected 0x{expected:02X}, got 0x{actual:02X}"),
            Self::InvalidAreaOffset { area, offset } =>
                write!(f, "invalid {area} area offset: {offset}"),
        }
    }
}

impl TryFrom<RawFruData> for ValidFru {
    type Error = FruError;

    fn try_from(raw: RawFruData) -> Result<Self, FruError> {
        let data = raw.0;

        // 1. Проверка длины
        if data.len() < 8 {
            return Err(FruError::TooShort {
                actual: data.len(),
                minimum: 8,
            });
        }

        // 2. Версия формата
        if data[0] != 0x01 {
            return Err(FruError::BadFormatVersion(data[0]));
        }

        // 3. Контрольная сумма: заголовок это первые 8 байт, сумма в байте 7
        let checksum: u8 = data[..8].iter().fold(0u8, |acc, &b| acc.wrapping_add(b));
        if checksum != 0 {
            return Err(FruError::ChecksumMismatch {
                expected: 0,
                actual: checksum,
            });
        }

        // 4. Смещения областей должны быть в границах
        for (name, idx) in [
            ("internal", 1), ("chassis", 2),
            ("board", 3), ("product", 4),
        ] {
            let offset = data[idx];
            if offset != 0 && (offset as usize * 8) >= data.len() {
                return Err(FruError::InvalidAreaOffset {
                    area: name,
                    offset,
                });
            }
        }

        // Все проверки пройдены: создаём проверенный тип
        Ok(ValidFru {
            format_version: data[0],
            internal_area_offset: data[1],
            chassis_area_offset: data[2],
            board_area_offset: data[3],
            product_area_offset: data[4],
            data,
        })
    }
}

impl ValidFru {
    /// Проверка не нужна: тип гарантирует корректность.
    pub fn board_area(&self) -> Option<&[u8]> {
        if self.board_area_offset == 0 {
            return None;
        }
        let start = self.board_area_offset as usize * 8;
        Some(&self.data[start..])  // безопасно: границы проверены при разборе
    }

    pub fn product_area(&self) -> Option<&[u8]> {
        if self.product_area_offset == 0 {
            return None;
        }
        let start = self.product_area_offset as usize * 8;
        Some(&self.data[start..])
    }

    pub fn format_version(&self) -> u8 {
        self.format_version
    }
}
```

Любая функция, принимающая `&ValidFru`, **знает**, что данные корректны.
Повторные проверки не нужны:

```rust,ignore
# pub struct ValidFru { board_area_offset: u8, data: Vec<u8> }
# impl ValidFru {
#     pub fn board_area(&self) -> Option<&[u8]> { None }
# }

/// Этой функции проверять данные FRU НЕ нужно.
/// Сигнатура гарантирует, что они уже годны.
fn extract_board_serial(fru: &ValidFru) -> Option<String> {
    let board = fru.board_area()?;
    // ... разбираем серийный номер из области платы ...
    // Проверки границ не нужны: ValidFru гарантирует смещения в пределах
    Some("ABC123".to_string()) // заглушка
}

fn extract_board_manufacturer(fru: &ValidFru) -> Option<String> {
    let board = fru.board_area()?;
    // Проверка по-прежнему не нужна: гарантия та же
    Some("Acme Corp".to_string()) // заглушка
}
```

## Проверенный JSON в Redfish

Тот же приём работает для ответов API Redfish. Разберите один раз и несите годность
в типе:

```rust,ignore
use std::collections::HashMap;

/// Сырая строка JSON из точки Redfish.
pub struct RawRedfishResponse(pub String);

/// Проверенный тепловой ответ Redfish.
/// Все обязательные поля гарантированно есть и попадают в допустимые пределы.
#[derive(Debug)]
pub struct ValidThermalResponse {
    pub temperatures: Vec<ValidTemperatureReading>,
    pub fans: Vec<ValidFanReading>,
}

#[derive(Debug)]
pub struct ValidTemperatureReading {
    pub name: String,
    pub reading_celsius: f64,     // гарантированно не NaN и в пределах датчика
    pub upper_critical: f64,
    pub status: HealthStatus,
}

#[derive(Debug)]
pub struct ValidFanReading {
    pub name: String,
    pub reading_rpm: u32,        // гарантированно больше 0 для имеющихся вентиляторов
    pub status: HealthStatus,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum HealthStatus {
    Ok,
    Warning,
    Critical,
}

#[derive(Debug)]
pub enum RedfishValidationError {
    MissingField(&'static str),
    OutOfRange { field: &'static str, value: f64 },
    InvalidStatus(String),
}

impl std::fmt::Display for RedfishValidationError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::MissingField(name) => write!(f, "missing required field: {name}"),
            Self::OutOfRange { field, value } =>
                write!(f, "field {field} out of range: {value}"),
            Self::InvalidStatus(s) => write!(f, "invalid health status: {s}"),
        }
    }
}

// После проверки нижележащий код не перепроверяет ничего:
fn check_thermal_health(thermal: &ValidThermalResponse) -> bool {
    // Проверять отсутствующие поля и NaN не нужно.
    // ValidThermalResponse гарантирует разумность всех показаний.
    thermal.temperatures.iter().all(|t| {
        t.reading_celsius < t.upper_critical && t.status != HealthStatus::Critical
    }) && thermal.fans.iter().all(|f| {
        f.reading_rpm > 0 && f.status != HealthStatus::Critical
    })
}
```

## Полиморфная проверка: записи SEL в IPMI

В первых двух разборах структуры были **плоскими**: фиксированная раскладка байтов
в FRU и известная схема JSON в Redfish. Данные в реальности часто **полиморфны**:
смысл следующих байтов зависит от предыдущих. Записи журнала системных событий SEL
в IPMI — классический пример.

### Форма задачи

Каждая запись SEL ровно 16 байт. Но что эти байты *значат*, зависит от цепочки
диспетчеризации:

```
Байт 2: тип записи
  ├─ 0x02 → системное событие
  │    Байт 10[6:4]: тип события
  │      ├─ 0x01       → событие порога (показание и порог в байтах данных 2-3)
  │      ├─ 0x02-0x0C  → дискретное событие (бит в поле смещения)
  │      └─ 0x6F       → зависит от датчика (смысл задаёт тип датчика в байте 7)
  │           Байт 7: тип датчика
  │             ├─ 0x01 → события температуры
  │             ├─ 0x02 → события напряжения
  │             ├─ 0x04 → события вентиляторов
  │             ├─ 0x07 → события процессора
  │             ├─ 0x0C → события памяти
  │             ├─ 0x08 → события блока питания
  │             └─ ...  → (42 типа датчиков в таблице 42-3 IPMI 2.0)
  ├─ 0xC0-0xDF → OEM с меткой времени
  └─ 0xE0-0xFF → OEM без метки времени
```

В C это `switch` внутри `switch` внутри `switch`, и каждый уровень делит один и тот же
указатель `uint8_t *data`. Забыть уровень, неверно прочитать таблицу спецификации или
взять не тот байт — и ошибка молчит.

```c
// C: задача полиморфного разбора
void process_sel_entry(uint8_t *data, int len) {
    if (data[2] == 0x02) {  // системное событие
        uint8_t event_type = (data[10] >> 4) & 0x07;
        if (event_type == 0x01) {  // порог
            uint8_t reading = data[11];   // 🐛 или это data[13]?
            uint8_t threshold = data[12]; // 🐛 по спецификации байт 12 это условие, а не порог
            printf("Temp: %d crossed %d\n", reading, threshold);
        } else if (event_type == 0x6F) {  // зависит от датчика
            uint8_t sensor_type = data[7];
            if (sensor_type == 0x0C) {  // память
                // 🐛 забыли проверить смещение в байте данных 1
                printf("Memory ECC error\n");
            }
            // 🐛 ветви else нет: 30 с лишним других типов датчиков молча отброшены
        }
    }
    // 🐛 типы записей OEM молча игнорируются
}
```

### Шаг 1. Разбор внешнего кадра

Первый `TryFrom` выбирает ветвь по типу записи: самый внешний слой объединения:

```rust,ignore
/// Сырая запись SEL на 16 байт прямо из команды `Get SEL Entry`, код 0x43 в IPMI.
pub struct RawSelRecord(pub [u8; 16]);

/// Проверенная запись SEL: тип записи разобран, все поля проверены.
pub enum ValidSelRecord {
    SystemEvent(SystemEventRecord),
    OemTimestamped(OemTimestampedRecord),
    OemNonTimestamped(OemNonTimestampedRecord),
}

#[derive(Debug)]
pub struct OemTimestampedRecord {
    pub record_id: u16,
    pub timestamp: u32,
    pub manufacturer_id: [u8; 3],
    pub oem_data: [u8; 6],
}

#[derive(Debug)]
pub struct OemNonTimestampedRecord {
    pub record_id: u16,
    pub oem_data: [u8; 13],
}

#[derive(Debug)]
pub enum SelParseError {
    UnknownRecordType(u8),
    UnknownSensorType(u8),
    UnknownEventType(u8),
    InvalidEventData { reason: &'static str },
}

impl std::fmt::Display for SelParseError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::UnknownRecordType(t) => write!(f, "unknown record type: 0x{t:02X}"),
            Self::UnknownSensorType(t) => write!(f, "unknown sensor type: 0x{t:02X}"),
            Self::UnknownEventType(t) => write!(f, "unknown event type: 0x{t:02X}"),
            Self::InvalidEventData { reason } => write!(f, "invalid event data: {reason}"),
        }
    }
}

impl TryFrom<RawSelRecord> for ValidSelRecord {
    type Error = SelParseError;

    fn try_from(raw: RawSelRecord) -> Result<Self, SelParseError> {
        let d = &raw.0;
        let record_id = u16::from_le_bytes([d[0], d[1]]);

        match d[2] {
            0x02 => {
                let system = parse_system_event(record_id, d)?;
                Ok(ValidSelRecord::SystemEvent(system))
            }
            0xC0..=0xDF => {
                Ok(ValidSelRecord::OemTimestamped(OemTimestampedRecord {
                    record_id,
                    timestamp: u32::from_le_bytes([d[3], d[4], d[5], d[6]]),
                    manufacturer_id: [d[7], d[8], d[9]],
                    oem_data: [d[10], d[11], d[12], d[13], d[14], d[15]],
                }))
            }
            0xE0..=0xFF => {
                Ok(ValidSelRecord::OemNonTimestamped(OemNonTimestampedRecord {
                    record_id,
                    oem_data: [d[3], d[4], d[5], d[6], d[7], d[8], d[9],
                               d[10], d[11], d[12], d[13], d[14], d[15]],
                }))
            }
            other => Err(SelParseError::UnknownRecordType(other)),
        }
    }
}
```

После этой границы каждый потребитель сопоставляет перечисление. Компилятор требует
обработать все три вида записей: «забыть» записи OEM нельзя.

### Шаг 2. Разбор системного события: тип датчика и типизированное событие

Внутренняя диспетчеризация превращает байты данных события в сумму типов с индексом
по типу датчика. Здесь `switch` в `switch` из C становится вложенным перечислением:

```rust,ignore
#[derive(Debug)]
pub struct SystemEventRecord {
    pub record_id: u16,
    pub timestamp: u32,
    pub generator: GeneratorId,
    pub sensor_type: SensorType,
    pub sensor_number: u8,
    pub event_direction: EventDirection,
    pub event: TypedEvent,      // ← ключ: данные события ТИПИЗИРОВАНЫ
}

#[derive(Debug)]
pub enum GeneratorId {
    Software(u8),
    Ipmb { slave_addr: u8, channel: u8, lun: u8 },
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum EventDirection { Assertion, Deassertion }

// ──── Иерархия типов датчиков и событий ────

/// Типы датчиков из таблицы 42-3 IPMI. Перечисление неполное, потому что
/// будущие редакции IPMI и диапазоны OEM добавят варианты, см. приём 3 главы 11.
#[non_exhaustive]
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum SensorType {
    Temperature,    // 0x01
    Voltage,        // 0x02
    Current,        // 0x03
    Fan,            // 0x04
    PhysicalSecurity, // 0x05
    Processor,      // 0x07
    PowerSupply,    // 0x08
    Memory,         // 0x0C
    SystemEvent,    // 0x12
    Watchdog2,      // 0x23
}

/// Полиморфная полезная нагрузка: каждый вариант несёт свои типизированные данные.
#[derive(Debug)]
pub enum TypedEvent {
    Threshold(ThresholdEvent),
    SensorSpecific(SensorSpecificEvent),
    Discrete { offset: u8, event_data: [u8; 3] },
}

/// Событие порога несёт показание в момент срабатывания и значение порога.
/// Оба значения сырые, до линеаризации, поэтому хранятся как u8.
/// После линеаризации SDR они становятся типами размерностей, глава 6.
#[derive(Debug)]
pub struct ThresholdEvent {
    pub crossing: ThresholdCrossing,
    pub trigger_reading: u8,
    pub threshold_value: u8,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ThresholdCrossing {
    LowerNonCriticalLow,
    LowerNonCriticalHigh,
    LowerCriticalLow,
    LowerCriticalHigh,
    LowerNonRecoverableLow,
    LowerNonRecoverableHigh,
    UpperNonCriticalLow,
    UpperNonCriticalHigh,
    UpperCriticalLow,
    UpperCriticalHigh,
    UpperNonRecoverableLow,
    UpperNonRecoverableHigh,
}

/// События, зависящие от датчика: каждому типу датчика свой вариант
/// с полным перечислением его определённых событий.
#[derive(Debug)]
pub enum SensorSpecificEvent {
    Temperature(TempEvent),
    Voltage(VoltageEvent),
    Fan(FanEvent),
    Processor(ProcessorEvent),
    PowerSupply(PowerSupplyEvent),
    Memory(MemoryEvent),
    PhysicalSecurity(PhysicalSecurityEvent),
    Watchdog(WatchdogEvent),
}

// ──── Перечисления событий по типам датчиков из таблицы 42-3 IPMI ────

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum MemoryEvent {
    CorrectableEcc,
    UncorrectableEcc,
    Parity,
    MemoryBoardScrubFailed,
    MemoryDeviceDisabled,
    CorrectableEccLogLimit,
    PresenceDetected,
    ConfigurationError,
    Spare,
    Throttled,
    CriticalOvertemperature,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum PowerSupplyEvent {
    PresenceDetected,
    Failure,
    PredictiveFailure,
    InputLost,
    InputOutOfRange,
    InputLostOrOutOfRange,
    ConfigurationError,
    InactiveStandby,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum TempEvent {
    UpperNonCritical,
    UpperCritical,
    UpperNonRecoverable,
    LowerNonCritical,
    LowerCritical,
    LowerNonRecoverable,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum VoltageEvent {
    UpperNonCritical,
    UpperCritical,
    UpperNonRecoverable,
    LowerNonCritical,
    LowerCritical,
    LowerNonRecoverable,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum FanEvent {
    UpperNonCritical,
    UpperCritical,
    UpperNonRecoverable,
    LowerNonCritical,
    LowerCritical,
    LowerNonRecoverable,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ProcessorEvent {
    Ierr,
    ThermalTrip,
    Frb1BistFailure,
    Frb2HangInPost,
    Frb3ProcessorStartupFailure,
    ConfigurationError,
    UncorrectableMachineCheck,
    PresenceDetected,
    Disabled,
    TerminatorPresenceDetected,
    Throttled,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum PhysicalSecurityEvent {
    ChassisIntrusion,
    DriveIntrusion,
    IOCardAreaIntrusion,
    ProcessorAreaIntrusion,
    LanLeashedLost,
    UnauthorizedDocking,
    FanAreaIntrusion,
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum WatchdogEvent {
    BiosReset,
    OsReset,
    OsShutdown,
    OsPowerDown,
    OsPowerCycle,
    BiosNmi,
    Timer,
}
```

### Шаг 3. Связывание разборщика

```rust,ignore
fn parse_system_event(record_id: u16, d: &[u8]) -> Result<SystemEventRecord, SelParseError> {
    let timestamp = u32::from_le_bytes([d[3], d[4], d[5], d[6]]);

    let generator = if d[7] & 0x01 == 0 {
        GeneratorId::Ipmb {
            slave_addr: d[7] & 0xFE,
            channel: (d[8] >> 4) & 0x0F,
            lun: d[8] & 0x03,
        }
    } else {
        GeneratorId::Software(d[7])
    };

    let sensor_type = parse_sensor_type(d[10])?;
    let sensor_number = d[11];
    let event_direction = if d[12] & 0x80 != 0 {
        EventDirection::Deassertion
    } else {
        EventDirection::Assertion
    };

    let event_type_code = d[12] & 0x7F;
    let event_data = [d[13], d[14], d[15]];

    let event = match event_type_code {
        0x01 => {
            // Порог: байт данных 2 это показание, байт 3 это порог
            let offset = event_data[0] & 0x0F;
            TypedEvent::Threshold(ThresholdEvent {
                crossing: parse_threshold_crossing(offset)?,
                trigger_reading: event_data[1],
                threshold_value: event_data[2],
            })
        }
        0x6F => {
            // Зависит от датчика: выбираем ветвь по типу датчика
            let offset = event_data[0] & 0x0F;
            let specific = parse_sensor_specific(&sensor_type, offset)?;
            TypedEvent::SensorSpecific(specific)
        }
        0x02..=0x0C => {
            // Общее дискретное событие
            TypedEvent::Discrete { offset: event_data[0] & 0x0F, event_data }
        }
        other => return Err(SelParseError::UnknownEventType(other)),
    };

    Ok(SystemEventRecord {
        record_id,
        timestamp,
        generator,
        sensor_type,
        sensor_number,
        event_direction,
        event,
    })
}

fn parse_sensor_type(code: u8) -> Result<SensorType, SelParseError> {
    match code {
        0x01 => Ok(SensorType::Temperature),
        0x02 => Ok(SensorType::Voltage),
        0x03 => Ok(SensorType::Current),
        0x04 => Ok(SensorType::Fan),
        0x05 => Ok(SensorType::PhysicalSecurity),
        0x07 => Ok(SensorType::Processor),
        0x08 => Ok(SensorType::PowerSupply),
        0x0C => Ok(SensorType::Memory),
        0x12 => Ok(SensorType::SystemEvent),
        0x23 => Ok(SensorType::Watchdog2),
        other => Err(SelParseError::UnknownSensorType(other)),
    }
}

fn parse_threshold_crossing(offset: u8) -> Result<ThresholdCrossing, SelParseError> {
    match offset {
        0x00 => Ok(ThresholdCrossing::LowerNonCriticalLow),
        0x01 => Ok(ThresholdCrossing::LowerNonCriticalHigh),
        0x02 => Ok(ThresholdCrossing::LowerCriticalLow),
        0x03 => Ok(ThresholdCrossing::LowerCriticalHigh),
        0x04 => Ok(ThresholdCrossing::LowerNonRecoverableLow),
        0x05 => Ok(ThresholdCrossing::LowerNonRecoverableHigh),
        0x06 => Ok(ThresholdCrossing::UpperNonCriticalLow),
        0x07 => Ok(ThresholdCrossing::UpperNonCriticalHigh),
        0x08 => Ok(ThresholdCrossing::UpperCriticalLow),
        0x09 => Ok(ThresholdCrossing::UpperCriticalHigh),
        0x0A => Ok(ThresholdCrossing::UpperNonRecoverableLow),
        0x0B => Ok(ThresholdCrossing::UpperNonRecoverableHigh),
        _ => Err(SelParseError::InvalidEventData {
            reason: "threshold offset out of range",
        }),
    }
}

fn parse_sensor_specific(
    sensor_type: &SensorType,
    offset: u8,
) -> Result<SensorSpecificEvent, SelParseError> {
    match sensor_type {
        SensorType::Memory => {
            let ev = match offset {
                0x00 => MemoryEvent::CorrectableEcc,
                0x01 => MemoryEvent::UncorrectableEcc,
                0x02 => MemoryEvent::Parity,
                0x03 => MemoryEvent::MemoryBoardScrubFailed,
                0x04 => MemoryEvent::MemoryDeviceDisabled,
                0x05 => MemoryEvent::CorrectableEccLogLimit,
                0x06 => MemoryEvent::PresenceDetected,
                0x07 => MemoryEvent::ConfigurationError,
                0x08 => MemoryEvent::Spare,
                0x09 => MemoryEvent::Throttled,
                0x0A => MemoryEvent::CriticalOvertemperature,
                _ => return Err(SelParseError::InvalidEventData {
                    reason: "unknown memory event offset",
                }),
            };
            Ok(SensorSpecificEvent::Memory(ev))
        }
        SensorType::PowerSupply => {
            let ev = match offset {
                0x00 => PowerSupplyEvent::PresenceDetected,
                0x01 => PowerSupplyEvent::Failure,
                0x02 => PowerSupplyEvent::PredictiveFailure,
                0x03 => PowerSupplyEvent::InputLost,
                0x04 => PowerSupplyEvent::InputOutOfRange,
                0x05 => PowerSupplyEvent::InputLostOrOutOfRange,
                0x06 => PowerSupplyEvent::ConfigurationError,
                0x07 => PowerSupplyEvent::InactiveStandby,
                _ => return Err(SelParseError::InvalidEventData {
                    reason: "unknown power supply event offset",
                }),
            };
            Ok(SensorSpecificEvent::PowerSupply(ev))
        }
        SensorType::Processor => {
            let ev = match offset {
                0x00 => ProcessorEvent::Ierr,
                0x01 => ProcessorEvent::ThermalTrip,
                0x02 => ProcessorEvent::Frb1BistFailure,
                0x03 => ProcessorEvent::Frb2HangInPost,
                0x04 => ProcessorEvent::Frb3ProcessorStartupFailure,
                0x05 => ProcessorEvent::ConfigurationError,
                0x06 => ProcessorEvent::UncorrectableMachineCheck,
                0x07 => ProcessorEvent::PresenceDetected,
                0x08 => ProcessorEvent::Disabled,
                0x09 => ProcessorEvent::TerminatorPresenceDetected,
                0x0A => ProcessorEvent::Throttled,
                _ => return Err(SelParseError::InvalidEventData {
                    reason: "unknown processor event offset",
                }),
            };
            Ok(SensorSpecificEvent::Processor(ev))
        }
        // Образец повторяется для температуры, напряжения, вентиляторов и прочих.
        // Каждый тип датчика сопоставляет свои смещения отдельному перечислению.
        _ => Err(SelParseError::InvalidEventData {
            reason: "sensor-specific dispatch not implemented for this sensor type",
        }),
    }
}
```

### Шаг 4. Работа с типизированными записями SEL

После разбора нижележащий код сопоставляет вложенные перечисления. Компилятор требует
полноты: ни молчаливого проваливания, ни забытого типа датчика.

```rust,ignore
/// Определяет, должно ли событие SEL вызвать тревогу оборудования.
/// Компилятор следит, чтобы каждый вариант был обработан.
fn should_alert(record: &ValidSelRecord) -> bool {
    match record {
        ValidSelRecord::SystemEvent(sys) => match &sys.event {
            TypedEvent::Threshold(t) => {
                // Любое критическое или невосстановимое пересечение порога даёт тревогу
                matches!(t.crossing,
                    ThresholdCrossing::UpperCriticalLow
                    | ThresholdCrossing::UpperCriticalHigh
                    | ThresholdCrossing::LowerCriticalLow
                    | ThresholdCrossing::LowerCriticalHigh
                    | ThresholdCrossing::UpperNonRecoverableLow
                    | ThresholdCrossing::UpperNonRecoverableHigh
                    | ThresholdCrossing::LowerNonRecoverableLow
                    | ThresholdCrossing::LowerNonRecoverableHigh
                )
            }
            TypedEvent::SensorSpecific(ss) => match ss {
                SensorSpecificEvent::Memory(m) => matches!(m,
                    MemoryEvent::UncorrectableEcc
                    | MemoryEvent::Parity
                    | MemoryEvent::CriticalOvertemperature
                ),
                SensorSpecificEvent::PowerSupply(p) => matches!(p,
                    PowerSupplyEvent::Failure
                    | PowerSupplyEvent::InputLost
                ),
                SensorSpecificEvent::Processor(p) => matches!(p,
                    ProcessorEvent::Ierr
                    | ProcessorEvent::ThermalTrip
                    | ProcessorEvent::UncorrectableMachineCheck
                ),
                // Появился новый вариант типа датчика в будущей версии?
                // ❌ Ошибка компиляции: сопоставление неполное
                _ => false,
            },
            TypedEvent::Discrete { .. } => false,
        },
        // Записи OEM по этой политике тревогу не вызывают
        ValidSelRecord::OemTimestamped(_) => false,
        ValidSelRecord::OemNonTimestamped(_) => false,
    }
}

/// Строит описание для человека.
/// Каждая ветвь даёт конкретное сообщение, запасного «неизвестного события» нет.
fn describe(record: &ValidSelRecord) -> String {
    match record {
        ValidSelRecord::SystemEvent(sys) => {
            let sensor = format!("{:?} sensor #{}", sys.sensor_type, sys.sensor_number);
            let dir = match sys.event_direction {
                EventDirection::Assertion => "asserted",
                EventDirection::Deassertion => "deasserted",
            };
            match &sys.event {
                TypedEvent::Threshold(t) => {
                    format!("{sensor}: {:?} {dir} (reading: 0x{:02X}, threshold: 0x{:02X})",
                        t.crossing, t.trigger_reading, t.threshold_value)
                }
                TypedEvent::SensorSpecific(ss) => {
                    format!("{sensor}: {ss:?} {dir}")
                }
                TypedEvent::Discrete { offset, .. } => {
                    format!("{sensor}: discrete offset {offset:#x} {dir}")
                }
            }
        }
        ValidSelRecord::OemTimestamped(oem) =>
            format!("OEM record 0x{:04X} (mfr {:02X}{:02X}{:02X})",
                oem.record_id,
                oem.manufacturer_id[0], oem.manufacturer_id[1], oem.manufacturer_id[2]),
        ValidSelRecord::OemNonTimestamped(oem) =>
            format!("OEM non-ts record 0x{:04X}", oem.record_id),
    }
}
```

### Разбор: сквозная обработка SEL

Полный поток от сырых байтов из линии до решения о тревоге, со всеми типизированными
переходами:

```rust,ignore
/// Обрабатывает все записи SEL с BMC и порождает типизированные тревоги.
fn process_sel_log(raw_entries: &[[u8; 16]]) -> Vec<String> {
    let mut alerts = Vec::new();

    for (i, raw_bytes) in raw_entries.iter().enumerate() {
        // ─── Граница: сырые байты становятся проверенной записью ───
        let raw = RawSelRecord(*raw_bytes);
        let record = match ValidSelRecord::try_from(raw) {
            Ok(r) => r,
            Err(e) => {
                eprintln!("SEL entry {i}: parse error: {e}");
                continue;
            }
        };

        // ─── Дальше всё типизировано ───

        // 1. Описываем событие: сопоставление полное, охвачены все варианты
        let description = describe(&record);
        println!("SEL[{i}]: {description}");

        // 2. Проверяем политику тревог: сопоставление полное, компилятор доказывает
        if should_alert(&record) {
            alerts.push(description);
        }

        // 3. Извлекаем размерные показания из событий порога
        if let ValidSelRecord::SystemEvent(sys) = &record {
            if let TypedEvent::Threshold(t) = &sys.event {
                // Компилятор знает, что t.trigger_reading это показание события порога,
                // а не произвольный байт. После линеаризации SDR, глава 6, это станет:
                //   let temp: Celsius = linearize(t.trigger_reading, &sdr);
                // И тогда Celsius не сравнить с Rpm.
                println!(
                    "  → raw reading: 0x{:02X}, raw threshold: 0x{:02X}",
                    t.trigger_reading, t.threshold_value
                );
            }
        }
    }

    alerts
}

fn main() {
    // Пример: две записи SEL, составлены для иллюстрации
    let sel_data: Vec<[u8; 16]> = vec![
        // Запись 1: системное событие, датчик памяти #3, зависит от датчика,
        //            смещение 0x00 это CorrectableEcc, утверждение
        [
            0x01, 0x00,       // идентификатор записи: 1
            0x02,             // тип записи: системное событие
            0x00, 0x00, 0x00, 0x00, // метка времени (заглушка)
            0x20,             // генератор: адрес ведомого IPMB 0x20
            0x00,             // канал и LUN
            0x04,             // редакция формата сообщения о событии
            0x0C,             // тип датчика: память (0x0C)
            0x03,             // номер датчика: 3
            0x6F,             // направление: утверждение, тип события: зависит от датчика
            0x00,             // данные 1: смещение 0x00 это CorrectableEcc
            0x00, 0x00,       // данные 2-3
        ],
        // Запись 2: системное событие, датчик температуры #1, порог,
        //            смещение 0x09 это UpperCriticalHigh, показание 95, порог 90
        [
            0x02, 0x00,       // идентификатор записи: 2
            0x02,             // тип записи: системное событие
            0x00, 0x00, 0x00, 0x00, // метка времени (заглушка)
            0x20,             // генератор
            0x00,             // канал и LUN
            0x04,             // редакция формата сообщения о событии
            0x01,             // тип датчика: температура (0x01)
            0x01,             // номер датчика: 1
            0x01,             // направление: утверждение, тип события: порог (0x01)
            0x09,             // данные 1: смещение 0x09 это UpperCriticalHigh
            0x5F,             // данные 2: показание 95 в сыром виде
            0x5A,             // данные 3: порог 90 в сыром виде
        ],
    ];

    let alerts = process_sel_log(&sel_data);
    println!("\n=== ALERTS ({}) ===", alerts.len());
    for alert in &alerts {
        println!("  🚨 {alert}");
    }
}
```

**Ожидаемый вывод:**

```text
SEL[0]: Memory sensor #3: Memory(CorrectableEcc) asserted
SEL[1]: Temperature sensor #1: UpperCriticalHigh asserted (reading: 0x5F, threshold: 0x5A)
  → raw reading: 0x5F, raw threshold: 0x5A

=== ALERTS (1) ===
  🚨 Temperature sensor #1: UpperCriticalHigh asserted (reading: 0x5F, threshold: 0x5A)
```

Запись 0, исправимая ошибка ECC, попадает в журнал без тревоги. Запись 1, критическая
температура, вызывает тревогу. Оба решения обеспечены полным сопоставлением: компилятор
доказывает, что обработаны все типы датчиков и все пересечения порогов.

### От разобранных событий к состоянию здоровья в Redfish: конвейер потребителя

Разбор выше заканчивается тревогами, но в настоящей BMC разобранные записи SEL идут
в свёртку состояния здоровья Redfish, [глава 18](ch18-redfish-server-walkthrough.md).
Сейчас передача теряет сведения и сводится к `bool`:

```rust,ignore
// ❌ С потерями: детали по подсистемам отброшены
pub struct SelSummary {
    pub has_critical_events: bool,
    pub total_entries: u32,
}
```

Так теряется всё, что только что дала система типов: какая подсистема затронута, какова
степень серьёзности и несёт ли показание размерные данные. Соберём полный конвейер.

#### Шаг 1. Линеаризация SDR: сырые байты становятся типами размерностей, глава 6

События порога в SEL несут сырые показания датчика в байтах данных 2-3. Формулу
линеаризации даёт запись данных датчика SDR в IPMI. После линеаризации сырой байт
становится типом размерности:

```rust,ignore
/// Коэффициенты линеаризации SDR для одного датчика.
/// Полная формула в разделе 36.3 спецификации IPMI.
pub struct SdrLinearization {
    pub sensor_type: SensorType,
    pub m: i16,        // множитель
    pub b: i16,        // смещение
    pub r_exp: i8,     // показатель степени результата, степень десяти
    pub b_exp: i8,     // показатель степени для B
}

/// Линеаризованное показание датчика вместе с единицей.
/// Тип результата зависит от типа датчика: компилятор
/// следит, чтобы датчик температуры давал градусы Цельсия, а не обороты.
#[derive(Debug, Clone)]
pub enum LinearizedReading {
    Temperature(Celsius),
    Voltage(Volts),
    Fan(Rpm),
    Current(Amps),
    Power(Watts),
}

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Amps(pub f64);

impl SdrLinearization {
    /// Применяет формулу линеаризации IPMI:
    ///   y = (M × raw + B × 10^B_exp) × 10^R_exp
    /// Возвращает тип размерности по типу датчика.
    pub fn linearize(&self, raw: u8) -> LinearizedReading {
        let y = (self.m as f64 * raw as f64
                + self.b as f64 * 10_f64.powi(self.b_exp as i32))
                * 10_f64.powi(self.r_exp as i32);

        match self.sensor_type {
            SensorType::Temperature => LinearizedReading::Temperature(Celsius(y)),
            SensorType::Voltage     => LinearizedReading::Voltage(Volts(y)),
            SensorType::Fan         => LinearizedReading::Fan(Rpm(y as u32)),
            SensorType::Current     => LinearizedReading::Current(Amps(y)),
            SensorType::PowerSupply => LinearizedReading::Power(Watts(y)),
            // Прочие типы датчиков добавляются по необходимости
            _ => LinearizedReading::Temperature(Celsius(y)),
        }
    }
}
```

Теперь сырой байт `0x5F`, то есть 95 в десятичном виде, из разбора SEL становится
`Celsius(95.0)`, и компилятор не даёт сравнить его с `Rpm` или `Watts`.

#### Шаг 2. Классификация состояния здоровья по подсистемам

Вместо сведения всего к `has_critical_events: bool` классифицируйте каждое разобранное
событие SEL в свой раздел состояния здоровья:

```rust,ignore
/// Худшее значение состояния здоровья: Ord даёт `.max()` бесплатно.
/// Полное определение в главе 18, здесь повторено для конвейера SEL.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum HealthValue { OK, Warning, Critical }

/// Вклад одного события SEL в состояние здоровья, с разбивкой по подсистемам.
#[derive(Debug, Clone)]
pub enum SubsystemHealth {
    Processor(HealthValue),
    Memory(HealthValue),
    PowerSupply(HealthValue),
    Thermal(HealthValue),
    Fan(HealthValue),
    Storage(HealthValue),
    Security(HealthValue),
}

/// Классифицирует типизированное событие SEL в состояние здоровья подсистемы.
/// Полное сопоставление следит, чтобы каждый тип датчика дал вклад.
fn classify_event_health(record: &SystemEventRecord) -> SubsystemHealth {
    match &record.event {
        TypedEvent::Threshold(t) => {
            // Серьёзность порога зависит от уровня пересечения
            let health = match t.crossing {
                // Некритический уровень даёт Warning
                ThresholdCrossing::UpperNonCriticalLow
                | ThresholdCrossing::UpperNonCriticalHigh
                | ThresholdCrossing::LowerNonCriticalLow
                | ThresholdCrossing::LowerNonCriticalHigh => HealthValue::Warning,

                // Критический и невосстановимый дают Critical
                ThresholdCrossing::UpperCriticalLow
                | ThresholdCrossing::UpperCriticalHigh
                | ThresholdCrossing::LowerCriticalLow
                | ThresholdCrossing::LowerCriticalHigh
                | ThresholdCrossing::UpperNonRecoverableLow
                | ThresholdCrossing::UpperNonRecoverableHigh
                | ThresholdCrossing::LowerNonRecoverableLow
                | ThresholdCrossing::LowerNonRecoverableHigh => HealthValue::Critical,
            };

            // Направляем в подсистему по типу датчика
            match record.sensor_type {
                SensorType::Temperature => SubsystemHealth::Thermal(health),
                SensorType::Voltage     => SubsystemHealth::PowerSupply(health),
                SensorType::Current     => SubsystemHealth::PowerSupply(health),
                SensorType::Fan         => SubsystemHealth::Fan(health),
                SensorType::Processor   => SubsystemHealth::Processor(health),
                SensorType::PowerSupply => SubsystemHealth::PowerSupply(health),
                SensorType::Memory      => SubsystemHealth::Memory(health),
                _                       => SubsystemHealth::Thermal(health),
            }
        }

        TypedEvent::SensorSpecific(ss) => match ss {
            SensorSpecificEvent::Memory(m) => {
                let health = match m {
                    MemoryEvent::UncorrectableEcc
                    | MemoryEvent::Parity
                    | MemoryEvent::CriticalOvertemperature => HealthValue::Critical,

                    MemoryEvent::CorrectableEccLogLimit
                    | MemoryEvent::MemoryBoardScrubFailed
                    | MemoryEvent::Throttled => HealthValue::Warning,

                    MemoryEvent::CorrectableEcc
                    | MemoryEvent::PresenceDetected
                    | MemoryEvent::MemoryDeviceDisabled
                    | MemoryEvent::ConfigurationError
                    | MemoryEvent::Spare => HealthValue::OK,
                };
                SubsystemHealth::Memory(health)
            }

            SensorSpecificEvent::PowerSupply(p) => {
                let health = match p {
                    PowerSupplyEvent::Failure
                    | PowerSupplyEvent::InputLost => HealthValue::Critical,

                    PowerSupplyEvent::PredictiveFailure
                    | PowerSupplyEvent::InputOutOfRange
                    | PowerSupplyEvent::InputLostOrOutOfRange
                    | PowerSupplyEvent::ConfigurationError => HealthValue::Warning,

                    PowerSupplyEvent::PresenceDetected
                    | PowerSupplyEvent::InactiveStandby => HealthValue::OK,
                };
                SubsystemHealth::PowerSupply(health)
            }

            SensorSpecificEvent::Processor(p) => {
                let health = match p {
                    ProcessorEvent::Ierr
                    | ProcessorEvent::ThermalTrip
                    | ProcessorEvent::UncorrectableMachineCheck => HealthValue::Critical,

                    ProcessorEvent::Frb1BistFailure
                    | ProcessorEvent::Frb2HangInPost
                    | ProcessorEvent::Frb3ProcessorStartupFailure
                    | ProcessorEvent::ConfigurationError
                    | ProcessorEvent::Disabled => HealthValue::Warning,

                    ProcessorEvent::PresenceDetected
                    | ProcessorEvent::TerminatorPresenceDetected
                    | ProcessorEvent::Throttled => HealthValue::OK,
                };
                SubsystemHealth::Processor(health)
            }

            SensorSpecificEvent::PhysicalSecurity(_) =>
                SubsystemHealth::Security(HealthValue::Warning),

            SensorSpecificEvent::Watchdog(_) =>
                SubsystemHealth::Processor(HealthValue::Warning),

            // События температуры, напряжения и вентиляторов по типу датчика
            SensorSpecificEvent::Temperature(_) =>
                SubsystemHealth::Thermal(HealthValue::Warning),
            SensorSpecificEvent::Voltage(_) =>
                SubsystemHealth::PowerSupply(HealthValue::Warning),
            SensorSpecificEvent::Fan(_) =>
                SubsystemHealth::Fan(HealthValue::Warning),
        },

        TypedEvent::Discrete { .. } => {
            // Общее дискретное событие: классифицируем по типу датчика как Warning
            match record.sensor_type {
                SensorType::Processor => SubsystemHealth::Processor(HealthValue::Warning),
                SensorType::Memory    => SubsystemHealth::Memory(HealthValue::Warning),
                _                     => SubsystemHealth::Thermal(HealthValue::OK),
            }
        }
    }
}
```

Каждая ветвь `match` полная: добавьте вариант `MemoryEvent`, и компилятор заставит
решить его серьёзность. Добавьте вариант `SensorSpecificEvent`, и каждый потребитель
обязан его классифицировать. В этом и выгода дерева перечислений из раздела о разборе.

#### Шаг 3. Сведение в типизированную сводку SEL

Замените `bool` с потерями структурой, сохраняющей состояние здоровья по подсистемам:

```rust,ignore
use std::collections::HashMap;

/// Подробная сводка SEL: состояние здоровья по подсистемам, выведенное из
/// типизированных событий. Именно её получает сервер Redfish из главы 18
/// для свёртки здоровья.
#[derive(Debug, Clone)]
pub struct TypedSelSummary {
    pub total_entries: u32,
    pub processor_health: HealthValue,
    pub memory_health: HealthValue,
    pub power_health: HealthValue,
    pub thermal_health: HealthValue,
    pub fan_health: HealthValue,
    pub storage_health: HealthValue,
    pub security_health: HealthValue,
    /// Размерные показания из событий порога, после линеаризации.
    pub threshold_readings: Vec<LinearizedThresholdEvent>,
}

/// Событие порога с линеаризованными показаниями.
#[derive(Debug, Clone)]
pub struct LinearizedThresholdEvent {
    pub sensor_type: SensorType,
    pub sensor_number: u8,
    pub crossing: ThresholdCrossing,
    pub trigger_reading: LinearizedReading,
    pub threshold_value: LinearizedReading,
}

/// Строит TypedSelSummary из разобранных записей SEL.
/// Это конвейер потребителя: разбор выше, затем классификация и сведение.
pub fn summarize_sel(
    records: &[ValidSelRecord],
    sdr_table: &HashMap<u8, SdrLinearization>,
) -> TypedSelSummary {
    let mut processor = HealthValue::OK;
    let mut memory = HealthValue::OK;
    let mut power = HealthValue::OK;
    let mut thermal = HealthValue::OK;
    let mut fan = HealthValue::OK;
    let mut storage = HealthValue::OK;
    let mut security = HealthValue::OK;
    let mut threshold_readings = Vec::new();
    let mut count = 0u32;

    for record in records {
        count += 1;

        let ValidSelRecord::SystemEvent(sys) = record else {
            continue; // записи OEM в состояние здоровья не входят
        };

        // ── Классификация события в состояние здоровья подсистемы ──
        let health = classify_event_health(sys);
        match &health {
            SubsystemHealth::Processor(h) => processor = processor.max(*h),
            SubsystemHealth::Memory(h)    => memory = memory.max(*h),
            SubsystemHealth::PowerSupply(h) => power = power.max(*h),
            SubsystemHealth::Thermal(h)   => thermal = thermal.max(*h),
            SubsystemHealth::Fan(h)       => fan = fan.max(*h),
            SubsystemHealth::Storage(h)   => storage = storage.max(*h),
            SubsystemHealth::Security(h)  => security = security.max(*h),
        }

        // ── Линеаризация показаний порога при наличии SDR ──
        if let TypedEvent::Threshold(t) = &sys.event {
            if let Some(sdr) = sdr_table.get(&sys.sensor_number) {
                threshold_readings.push(LinearizedThresholdEvent {
                    sensor_type: sys.sensor_type,
                    sensor_number: sys.sensor_number,
                    crossing: t.crossing,
                    trigger_reading: sdr.linearize(t.trigger_reading),
                    threshold_value: sdr.linearize(t.threshold_value),
                });
            }
        }
    }

    TypedSelSummary {
        total_entries: count,
        processor_health: processor,
        memory_health: memory,
        power_health: power,
        thermal_health: thermal,
        fan_health: fan,
        storage_health: storage,
        security_health: security,
        threshold_readings,
    }
}
```

#### Шаг 4. Полный конвейер: сырые байты дают состояние здоровья Redfish

Полный конвейер потребителя со всеми типизированными переходами от сырых байтов SEL
до значений здоровья, готовых для Redfish:

```mermaid
flowchart LR
    RAW["Сырые записи SEL<br/>[u8; 16]"]
    PARSE["TryFrom:<br/>ValidSelRecord<br/>(дерево перечислений)"]
    CLASSIFY["classify_event_health<br/>(полное сопоставление)"]
    LINEARIZE["Линеаризация SDR:<br/>сырое значение в Celsius/Rpm/Watts"]
    SUMMARY["TypedSelSummary<br/>(здоровье по подсистемам<br/>и размерные показания)"]
    REDFISH["Глава 18: свёртка здоровья<br/>в JSON Status.Health"]

    RAW -->|"разбор из этой главы"| PARSE
    PARSE -->|"типизированные события"| CLASSIFY
    PARSE -->|"байты порогов"| LINEARIZE
    CLASSIFY -->|"SubsystemHealth"| SUMMARY
    LINEARIZE -->|"LinearizedReading"| SUMMARY
    SUMMARY -->|"TypedSelSummary"| REDFISH

    style RAW fill:#fff3e0,color:#000
    style PARSE fill:#e1f5fe,color:#000
    style CLASSIFY fill:#f3e5f5,color:#000
    style LINEARIZE fill:#e8f5e9,color:#000
    style SUMMARY fill:#c8e6c9,color:#000
    style REDFISH fill:#bbdefb,color:#000
```

```rust,ignore
use std::collections::HashMap;

fn full_sel_pipeline() {
    // ── Сырые данные SEL с BMC ──
    let raw_entries: Vec<[u8; 16]> = vec![
        // Исправимая ошибка ECC памяти на датчике #3
        [0x01,0x00, 0x02, 0x00,0x00,0x00,0x00,
         0x20,0x00, 0x04, 0x0C, 0x03, 0x6F, 0x00, 0x00,0x00],
        // Верхний критический уровень температуры на датчике #1, показание 95, порог 90
        [0x02,0x00, 0x02, 0x00,0x00,0x00,0x00,
         0x20,0x00, 0x04, 0x01, 0x01, 0x01, 0x09, 0x5F,0x5A],
        // Отказ блока питания на датчике #5
        [0x03,0x00, 0x02, 0x00,0x00,0x00,0x00,
         0x20,0x00, 0x04, 0x08, 0x05, 0x6F, 0x01, 0x00,0x00],
    ];

    // ── Шаг 0. Разбор на границе через TryFrom из этой главы ──
    let records: Vec<ValidSelRecord> = raw_entries.iter()
        .filter_map(|raw| ValidSelRecord::try_from(RawSelRecord(*raw)).ok())
        .collect();

    // ── Шаги 1-3. Классификация, линеаризация, сведение ──
    let mut sdr_table = HashMap::new();
    sdr_table.insert(1u8, SdrLinearization {
        sensor_type: SensorType::Temperature,
        m: 1, b: 0, r_exp: 0, b_exp: 0,  // в этом примере соответствие один к одному
    });

    let summary = summarize_sel(&records, &sdr_table);

    // ── Результат: структурированный, типизированный, готовый для Redfish ──
    println!("SEL Summary:");
    println!("  Total entries: {}", summary.total_entries);
    println!("  Processor:  {:?}", summary.processor_health);  // OK
    println!("  Memory:     {:?}", summary.memory_health);      // OK: исправимая даёт OK
    println!("  Power:      {:?}", summary.power_health);       // Critical: отказ блока питания
    println!("  Thermal:    {:?}", summary.thermal_health);     // Critical: верхний критический
    println!("  Fan:        {:?}", summary.fan_health);         // OK
    println!("  Security:   {:?}", summary.security_health);    // OK

    // Размерные показания сохранены из событий порога:
    for r in &summary.threshold_readings {
        println!("  Threshold: sensor {:?} #{} — {:?} crossed {:?}",
            r.sensor_type, r.sensor_number,
            r.trigger_reading, r.crossing);
        // trigger_reading это LinearizedReading::Temperature(Celsius(95.0)),
        // а не сырой байт и не f64 без единицы
    }

    // ── Эта сводка напрямую идёт в свёртку здоровья из главы 18 ──
    // compute_system_health() теперь может брать значения по подсистемам
    // вместо одного `has_critical_events: bool`
}
```

**Ожидаемый вывод:**

```text
SEL Summary:
  Total entries: 3
  Processor:  OK
  Memory:     OK
  Power:      Critical
  Thermal:    Critical
  Fan:        OK
  Security:   OK
  Threshold: sensor Temperature #1 — Temperature(Celsius(95.0)) crossed UpperCriticalHigh
```

#### Что доказывает конвейер потребителя

| Этап | Приём | Что обеспечено |
|-------|---------|-----------------|
| Разбор | Проверенная граница, глава 7 | Каждый потребитель работает с типизированными перечислениями, а не с сырыми байтами |
| Классификация | Полное сопоставление | Каждый тип датчика и каждый вариант события даёт значение здоровья, забыть нельзя |
| Линеаризация | Анализ размерностей, глава 6 | Сырой байт 0x5F становится `Celsius(95.0)`, а не `f64`: с оборотами не спутать |
| Сведение | Типизированная свёртка | Здоровье подсистем берётся через `HealthValue::max()`, `Ord` обеспечивает корректность |
| Передача | Структурированная сводка | Глава 18 получает `TypedSelSummary` с семью значениями по подсистемам, а не `bool` |

Сравните с конвейером на C без типов:

| Шаг | C | Rust |
|------|---|------|
| Разбор типа записи | `switch` с возможным проваливанием | `match` по перечислению: полнота |
| Классификация серьёзности | ручная цепочка `if`, блок питания забыт | полный `match`: ошибка компиляции при пропуске варианта |
| Линеаризация показания | `double` без единицы | `Celsius`, `Rpm`, `Watts`: разные типы |
| Сведение здоровья | `bool has_critical` | семь типизированных полей по подсистемам |
| Передача в Redfish | `json_object_set("Health", "OK")` без типов | `TypedSelSummary` в типизированную свёртку здоровья, глава 18 |

Конвейер на Rust не просто предотвращает больше ошибок: он **даёт более богатый
результат**. Конвейер на C теряет сведения на каждом шаге: полиморфное становится
плоским, размерное становится безразмерным, состояние по подсистемам сводится к одному
`bool`. Конвейер на Rust сохраняет всё, потому что системе типов **проще сохранить
структуру, чем её выбросить**.

### Что доказывает компилятор

| Ошибка в C | Как её не даёт допустить Rust |
|----------|---------------------|
| Забыли проверить тип записи | `match` по `ValidSelRecord` требует обработать все три варианта |
| Неверный индекс байта для показания | Значение разобрано один раз в `ThresholdEvent.trigger_reading`, потребители сырых байтов не касаются |
| Нет ветви `case` для типа датчика | `match` по `SensorSpecificEvent` полный: ошибка компиляции при пропуске варианта |
| Записи OEM молча отброшены | Вариант перечисления существует: его обрабатывают или явно игнорируют через `_ =>` |
| Показание порога в °C сравнили со смещением вентилятора | После линеаризации SDR `Celsius` не равно `Rpm`, глава 6 |
| Добавили тип датчика и забыли логику тревог | `#[non_exhaustive]` и полный `match` дают ошибку компиляции в нижележащих крейтах |
| Данные события разбираются по-разному в двух местах | Одна граница `parse_system_event()`, один источник истины |

### Приём трёх тактов

Оглядываясь на три разбора этой главы, обратите внимание на **нарастающую дугу**:

| Разбор | Форма входа | Сложность разбора | Ключевой приём |
|---|---|---|---|
| **FRU**, байты | Плоская, фиксированная раскладка | Один `TryFrom`, проверка полей | Тип проверенной границы |
| **Redfish**, JSON | Структурированная, известная схема | Один `TryFrom`, проверка полей и вложенности | Тот же приём, другой транспорт |
| **SEL**, полиморфные байты | Вложенное размеченное объединение | Цепочка диспетчеризации: тип записи, тип события, тип датчика | Дерево перечислений и полное сопоставление |

Принцип во всех трёх один: **проверяй один раз на границе, неси доказательство в типе,
не проверяй повторно.** Разбор SEL показывает, что принцип масштабируется на сколь угодно
сложные полиморфные данные: система типов обрабатывает вложенную диспетчеризацию так же
естественно, как плоскую проверку полей.

## Композиция проверенных типов

Проверенные типы складываются: структура из проверенных полей сама проверена:

```rust,ignore
# #[derive(Debug)]
# pub struct ValidFru { format_version: u8 }
# #[derive(Debug)]
# pub struct ValidThermalResponse { }

/// Полностью проверенный снимок системы.
/// Каждое поле проверено отдельно, и составной тип тоже годен.
#[derive(Debug)]
pub struct ValidSystemSnapshot {
    pub fru: ValidFru,
    pub thermal: ValidThermalResponse,
    // Каждое поле несёт собственную гарантию годности.
    // Функция «validate_snapshot()» не нужна.
}

/// ValidSystemSnapshot составлен из проверенных частей,
/// поэтому любая функция, которая его получает, доверяет ВСЕМ данным.
fn generate_health_report(snapshot: &ValidSystemSnapshot) {
    println!("FRU version: {}", snapshot.fru.format_version);
    // Проверка не нужна: тип гарантирует всё
}
```

### Главная мысль

> **Проверяй на границе. Неси доказательство в типе. Не проверяй повторно.**

Это устраняет целый класс ошибок: «забыли проверить в одной функции». Если функция
принимает `&ValidFru`, данные ГОДНЫ. Точка.

### Когда нужны типы проверенных границ

| Источник данных | Нужен тип проверенной границы? |
|------------|:------:|
| Данные FRU из BMC | ✅ Всегда: сложный двоичный формат |
| Ответы JSON в Redfish | ✅ Всегда: много обязательных полей |
| Пространство конфигурации PCIe | ✅ Всегда: раскладка регистров строгая |
| Таблицы SMBIOS | ✅ Всегда: версионированный формат с контрольными суммами |
| Параметры теста от пользователя | ✅ Всегда: защита от внедрения |
| Внутренние вызовы функций | ❌ Обычно нет: типы уже ограничивают |
| Сообщения журнала | ❌ Нет: достаточно лучших усилий, это не критично для безопасности |

## Поток проверки на границе

```mermaid
flowchart LR
    RAW["Сырые байты или JSON"] -->|"TryFrom или serde"| V{"Годно?"}
    V -->|Да| VT["ValidFru или ValidRedfish"]
    V -->|Нет| E["Err(ParseError)"]
    VT -->|"&ValidFru"| F1["fn process()"] & F2["fn report()"] & F3["fn store()"]
    style RAW fill:#fff3e0,color:#000
    style V fill:#e1f5fe,color:#000
    style VT fill:#c8e6c9,color:#000
    style E fill:#ffcdd2,color:#000
    style F1 fill:#e8f5e9,color:#000
    style F2 fill:#e8f5e9,color:#000
    style F3 fill:#e8f5e9,color:#000
```

## Упражнение: проверенная таблица SMBIOS

Спроектируйте тип `ValidSmbiosType17` для записей типа 17 SMBIOS, устройство памяти:
- Вход `&[u8]`; минимальная длина 21 байт, байт 0 обязан быть 0x11.
- Поля: `handle: u16`, `size_mb: u16`, `speed_mhz: u16`.
- Примените `TryFrom<&[u8]>`, чтобы все нижележащие функции принимали `&ValidSmbiosType17`.

<details>
<summary>Решение</summary>

```rust,ignore
#[derive(Debug)]
pub struct ValidSmbiosType17 {
    pub handle: u16,
    pub size_mb: u16,
    pub speed_mhz: u16,
}

impl TryFrom<&[u8]> for ValidSmbiosType17 {
    type Error = String;
    fn try_from(raw: &[u8]) -> Result<Self, Self::Error> {
        if raw.len() < 21 {
            return Err(format!("too short: {} < 21", raw.len()));
        }
        if raw[0] != 0x11 {
            return Err(format!("wrong type: 0x{:02X} != 0x11", raw[0]));
        }
        Ok(ValidSmbiosType17 {
            handle: u16::from_le_bytes([raw[1], raw[2]]),
            size_mb: u16::from_le_bytes([raw[12], raw[13]]),
            speed_mhz: u16::from_le_bytes([raw[19], raw[20]]),
        })
    }
}

// Нижележащие функции принимают проверенный тип и ничего не перепроверяют
pub fn report_dimm(dimm: &ValidSmbiosType17) -> String {
    format!("DIMM handle 0x{:04X}: {}MB @ {}MHz",
        dimm.handle, dimm.size_mb, dimm.speed_mhz)
}
```

</details>

## Главное

1. **Разбирайте один раз на границе**: `TryFrom` проверяет сырые данные ровно один раз, а весь нижележащий код доверяет типу.
2. **Убирайте разбросанные проверки**: если функция принимает `&ValidFru`, данные ГОДНЫ. Точка.
3. **Приём масштабируется с плоского на полиморфное**: FRU с плоскими байтами, Redfish со структурированным JSON и SEL с вложенным размеченным объединением применяют одну технику с нарастающей сложностью.
4. **Полное сопоставление и есть проверка**: для полиморфных данных вроде SEL проверка полноты перечисления не даёт классу ошибок «забыли тип датчика» появиться, без затрат при работе.
5. **Конвейер потребителя сохраняет структуру**: разбор, классификация, линеаризация и сведение сохраняют состояние здоровья по подсистемам и размерные показания, тогда как в C всё сводится к одному `bool`. Система типов делает сохранение сведений проще их выбрасывания.
6. **`serde` это естественная граница**: `#[derive(Deserialize)]` вместе с `#[serde(try_from)]` проверяет JSON при разборе.
7. **Складывайте проверенные типы**: `ValidServerHealth` может требовать `ValidFru`, `ValidThermal` и `ValidPower`.
8. **Сочетайте с proptest из главы 14**: фазьте границу `TryFrom`, чтобы годный ввод не отклонялся, а негодный не проходил.
9. **Приёмы складываются в полные сценарии Redfish**: глава 17 применяет проверенные границы на стороне клиента. Она разбирает ответы JSON в типизированные структуры. Глава 18 обращает приём на стороне сервера: типовое состояние сборщика обеспечивает наличие всех обязательных полей до сериализации. Построенный здесь конвейер потребителя SEL напрямую питает свёртку здоровья `TypedSelSummary` из главы 18.

---
