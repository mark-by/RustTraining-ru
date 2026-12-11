# Анализ размерностей: компилятор проверяет единицы измерения 🟢

> **Что вы изучите:** как обёртки-newtype и крейт `uom` превращают компилятор в средство проверки единиц. Это исключает класс ошибок, который стоил 328 миллионов долларов и одного космического аппарата.
>
> **Связанные главы:** [глава 2](ch02-typed-command-interfaces-request-determi.md) о типизированных командах, которые применяют эти типы, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) о проверенных границах, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) об интеграции

## Mars Climate Orbiter

В 1999 году NASA потеряла аппарат Mars Climate Orbiter: одна группа передавала данные
о тяге в **фунт-силах на секунду**, а навигационная группа ожидала **ньютон-секунды**.
Аппарат вошёл в атмосферу на высоте 57 км вместо 226 км и разрушился.
Стоимость потери: 327,6 миллиона долларов.

Причина: **оба значения имели тип `double`**. Компилятор не мог их различить.

Тот же класс ошибок есть в любой диагностике оборудования, работающей с физическими
величинами:

```c
// C: всюду double, единицы не проверяются
double read_temperature(int sensor_id);   // Цельсий? Фаренгейт? Кельвин?
double read_voltage(int channel);          // Вольты? Милливольты?
double read_fan_speed(int fan_id);         // Обороты в минуту? Радианы в секунду?

// Ошибка: сравнение градусов Цельсия с градусами Фаренгейта
if (read_temperature(0) > read_temperature(1)) { ... }  // единицы могут различаться!
```

## Newtype для физических величин

Простейший приём correct-by-construction: **обернуть каждую единицу в свой тип**.

```rust,ignore
use std::fmt;

/// Температура в градусах Цельсия.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Celsius(pub f64);

/// Температура в градусах Фаренгейта.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Fahrenheit(pub f64);

/// Напряжение в вольтах.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Volts(pub f64);

/// Напряжение в милливольтах.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Millivolts(pub f64);

/// Частота вращения вентилятора в оборотах в минуту.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Rpm(pub f64);

// Преобразования явные:
impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self {
        Fahrenheit(c.0 * 9.0 / 5.0 + 32.0)
    }
}

impl From<Fahrenheit> for Celsius {
    fn from(f: Fahrenheit) -> Self {
        Celsius((f.0 - 32.0) * 5.0 / 9.0)
    }
}

impl From<Volts> for Millivolts {
    fn from(v: Volts) -> Self {
        Millivolts(v.0 * 1000.0)
    }
}

impl From<Millivolts> for Volts {
    fn from(mv: Millivolts) -> Self {
        Volts(mv.0 / 1000.0)
    }
}

impl fmt::Display for Celsius {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:.1}°C", self.0)
    }
}

impl fmt::Display for Rpm {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:.0} RPM", self.0)
    }
}
```

Теперь компилятор ловит несовпадение единиц:

```rust,ignore
# #[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
# pub struct Celsius(pub f64);
# #[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
# pub struct Volts(pub f64);

fn check_thermal_limit(temp: Celsius, limit: Celsius) -> bool {
    temp > limit  // ✅ единицы совпадают: компилируется
}

// fn bad_comparison(temp: Celsius, voltage: Volts) -> bool {
//     temp > voltage  // ❌ ОШИБКА: несовпадение типов, Celsius и Volts
// }
```

**Затрат при работе нет**: newtype компилируется в обычный `f64`. Обёртка существует
только в системе типов.

## Макрос newtype для величин оборудования

Писать newtype вручную утомительно. Макрос убирает повторение:

```rust,ignore
/// Порождает newtype для физической величины.
macro_rules! quantity {
    ($Name:ident, $unit:expr) => {
        #[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
        pub struct $Name(pub f64);

        impl $Name {
            pub fn new(value: f64) -> Self { $Name(value) }
            pub fn value(self) -> f64 { self.0 }
        }

        impl std::fmt::Display for $Name {
            fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
                write!(f, "{:.2} {}", self.0, $unit)
            }
        }

        impl std::ops::Add for $Name {
            type Output = Self;
            fn add(self, rhs: Self) -> Self { $Name(self.0 + rhs.0) }
        }

        impl std::ops::Sub for $Name {
            type Output = Self;
            fn sub(self, rhs: Self) -> Self { $Name(self.0 - rhs.0) }
        }
    };
}

// Применение:
quantity!(Celsius, "°C");
quantity!(Fahrenheit, "°F");
quantity!(Volts, "V");
quantity!(Millivolts, "mV");
quantity!(Rpm, "RPM");
quantity!(Watts, "W");
quantity!(Amperes, "A");
quantity!(Pascals, "Pa");
quantity!(Hertz, "Hz");
quantity!(Bytes, "B");
```

Каждая строка порождает полный тип с Display, Add, Sub и операторами сравнения.
**Всё без затрат при работе.**

> **Замечание по физике:** макрос порождает `Add` для *всех* величин, включая
> `Celsius`. Складывать абсолютные температуры (`25°C + 30°C = 55°C`) физически
> бессмысленно: для разностей нужен отдельный тип `TemperatureDelta`.
> Крейт `uom`, описанный ниже, решает это правильно. В простой диагностике
> датчиков, где нужны только сравнение и вывод, можно не порождать `Add`
> и `Sub` для температур, а оставить их там, где сложение осмысленно:
> ватты, вольты, байты. Если нужна арифметика разностей, заведите
> `CelsiusDelta(f64)` и `impl Add<CelsiusDelta> for Celsius`.

## Пример: конвейер датчиков

Типичная диагностика читает сырые значения АЦП, переводит их в физические единицы
и сравнивает с порогами. С типами размерностей каждый шаг проверяется компилятором:

```rust,ignore
# macro_rules! quantity {
#     ($Name:ident, $unit:expr) => {
#         #[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
#         pub struct $Name(pub f64);
#         impl $Name {
#             pub fn new(value: f64) -> Self { $Name(value) }
#             pub fn value(self) -> f64 { self.0 }
#         }
#         impl std::fmt::Display for $Name {
#             fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
#                 write!(f, "{:.2} {}", self.0, $unit)
#             }
#         }
#     };
# }
# quantity!(Celsius, "°C");
# quantity!(Volts, "V");
# quantity!(Rpm, "RPM");

/// Сырое значение АЦП: ещё не физическая величина.
#[derive(Debug, Clone, Copy)]
pub struct AdcReading {
    pub channel: u8,
    pub raw: u16,   // 12-битное значение АЦП (0–4095)
}

/// Коэффициенты калибровки для перевода АЦП в физическую величину.
pub struct TemperatureCalibration {
    pub offset: f64,
    pub scale: f64,   // °C на единицу АЦП
}

pub struct VoltageCalibration {
    pub reference_mv: f64,
    pub divider_ratio: f64,
}

impl TemperatureCalibration {
    /// Переводит АЦП в градусы Цельсия. Тип возврата гарантирует единицу.
    pub fn convert(&self, adc: AdcReading) -> Celsius {
        Celsius::new(adc.raw as f64 * self.scale + self.offset)
    }
}

impl VoltageCalibration {
    /// Переводит АЦП в вольты. Тип возврата гарантирует единицу.
    pub fn convert(&self, adc: AdcReading) -> Volts {
        Volts::new(adc.raw as f64 * self.reference_mv / 4096.0 / self.divider_ratio / 1000.0)
    }
}

/// Проверка порогов: компилируется, только если единицы совпадают.
pub struct Threshold<T: PartialOrd> {
    pub warning: T,
    pub critical: T,
}

#[derive(Debug, PartialEq)]
pub enum ThresholdResult {
    Normal,
    Warning,
    Critical,
}

impl<T: PartialOrd> Threshold<T> {
    pub fn check(&self, value: &T) -> ThresholdResult {
        if *value >= self.critical {
            ThresholdResult::Critical
        } else if *value >= self.warning {
            ThresholdResult::Warning
        } else {
            ThresholdResult::Normal
        }
    }
}

fn sensor_pipeline_example() {
    let temp_cal = TemperatureCalibration { offset: -50.0, scale: 0.0625 };
    let temp_threshold = Threshold {
        warning: Celsius::new(85.0),
        critical: Celsius::new(100.0),
    };

    let adc = AdcReading { channel: 0, raw: 2048 };
    let temp: Celsius = temp_cal.convert(adc);

    let result = temp_threshold.check(&temp);
    println!("Temperature: {temp}, Status: {result:?}");

    // Этот код не компилируется: значение Celsius нельзя проверить
    // по порогу в вольтах.
    // let volt_threshold = Threshold {
    //     warning: Volts::new(11.4),
    //     critical: Volts::new(10.8),
    // };
    // volt_threshold.check(&temp);  // ❌ ОШИБКА: нужен &Volts, получен &Celsius
}
```

**Весь конвейер** проверяется статически:
- Значения АЦП остаются счётными значениями без единиц
- Калибровка даёт типизированные величины: `Celsius`, `Volts`
- Пороги обобщены по типу величины
- Сравнение градусов Цельсия с вольтами даёт **ошибку компиляции**

## Крейт uom

Для рабочего кода крейт [`uom`](https://crates.io/crates/uom) даёт полную систему анализа
размерностей: сотни единиц, автоматическое преобразование, отсутствие затрат при работе:

```rust,ignore
// Cargo.toml: uom = { version = "0.36", features = ["f64"] }
//
// use uom::si::f64::*;
// use uom::si::thermodynamic_temperature::degree_celsius;
// use uom::si::electric_potential::volt;
// use uom::si::power::watt;
//
// let temp = ThermodynamicTemperature::new::<degree_celsius>(85.0);
// let voltage = ElectricPotential::new::<volt>(12.0);
// let power = Power::new::<watt>(250.0);
//
// // temp + voltage;  // ❌ ошибка компиляции: температуру с напряжением не сложить
// // power > temp;    // ❌ ошибка компиляции: мощность с температурой не сравнить
```

Берите `uom`, когда нужны производные единицы, например ватт = вольт × ампер.
Пишите newtype вручную, когда нужны простые величины без арифметики производных единиц.

### Когда нужны типы размерностей

| Сценарий | Рекомендация |
|----------|---------------|
| Показания датчиков: температура, напряжение, вентилятор | ✅ Всегда: не даёт перепутать единицы |
| Сравнение с порогами | ✅ Всегда: обобщённый `Threshold<T>` |
| Обмен данными между подсистемами | ✅ Всегда: проверяет контракт на границе API |
| Внутренние вычисления в одной единице | ⚠️ Необязательно: ошибок меньше и так |
| Форматирование в текст | ❌ Реализуйте Display для типа величины |

## Поток типов в конвейере датчиков

```mermaid
flowchart LR
    RAW["raw: &[u8]"] -->|"разбор"| C["Celsius(f64)"]
    RAW -->|"разбор"| R["Rpm(u32)"]
    RAW -->|"разбор"| V["Volts(f64)"]
    C -->|"проверка порога"| TC["Threshold<Celsius>"]
    R -->|"проверка порога"| TR["Threshold<Rpm>"]
    C -.->|"C + R"| ERR["❌ несовпадение типов"]
    style RAW fill:#e1f5fe,color:#000
    style C fill:#c8e6c9,color:#000
    style R fill:#fff3e0,color:#000
    style V fill:#e8eaf6,color:#000
    style TC fill:#c8e6c9,color:#000
    style TR fill:#fff3e0,color:#000
    style ERR fill:#ffcdd2,color:#000
```

## Упражнение: калькулятор бюджета мощности

Создайте newtype `Watts(f64)` и `Amperes(f64)`. Реализуйте:
- `Watts::from_vi(volts: Volts, amps: Amperes) -> Watts` по формуле P = V × I
- `PowerBudget`, который считает суммарные ватты и отклоняет добавление сверх заданного предела
- Сложение `Watts + Celsius` должно давать ошибку компиляции.

<details>
<summary>Решение</summary>

```rust,ignore
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Watts(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Amperes(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Volts(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Celsius(pub f64);

impl Watts {
    pub fn from_vi(volts: Volts, amps: Amperes) -> Self {
        Watts(volts.0 * amps.0)
    }
}

impl std::ops::Add for Watts {
    type Output = Watts;
    fn add(self, rhs: Watts) -> Watts {
        Watts(self.0 + rhs.0)
    }
}

pub struct PowerBudget {
    total: Watts,
    limit: Watts,
}

impl PowerBudget {
    pub fn new(limit: Watts) -> Self {
        PowerBudget { total: Watts(0.0), limit }
    }
    pub fn add(&mut self, w: Watts) -> Result<(), String> {
        let new_total = Watts(self.total.0 + w.0);
        if new_total > self.limit {
            return Err(format!("budget exceeded: {:?} > {:?}", new_total, self.limit));
        }
        self.total = new_total;
        Ok(())
    }
}

// ❌ Ошибка компиляции: Watts + Celsius даёт "mismatched types"
// let bad = Watts(100.0) + Celsius(50.0);
```

</details>

## Главное

1. **Newtype исключает путаницу единиц без затрат**: внутри и `Celsius`, и `Rpm` — это `f64`, но компилятор считает их разными типами.
2. **Ошибка Mars Climate Orbiter невозможна**: передача фунтов там, где нужны ньютоны, даёт ошибку компиляции.
3. **Макрос `quantity!` убирает повторение**: он порождает Display, арифметику и логику порогов для каждой единицы.
4. **Крейт `uom` поддерживает производные единицы**: берите его, когда нужно автоматически получить ватт = вольт × ампер.
5. **`Threshold` обобщён по величине**: `Threshold<Celsius>` не сравнить случайно с `Threshold<Rpm>`.

---
