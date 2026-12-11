# Примеси возможностей: контракты оборудования при компиляции 🟡

> **Что вы изучите:** как трейты-ингредиенты (возможности шин) вместе с трейтами-примесями и общими реализациями убирают дублирование диагностического кода и гарантируют выполнение всех зависимостей от оборудования при компиляции.
>
> **Связанные главы:** [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах полномочий, [глава 9](ch09-phantom-types-for-resource-tracking.md) о фантомных типах, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) об интеграции

## Проблема: дублирование диагностического кода

Серверные платформы повторяют диагностические приёмы в разных подсистемах.
Диагностика вентиляторов, наблюдение за температурой и порядок включения питания
идут похожими путями, но работают с разными шинами оборудования. Без абстракции
получается копирование:

```c
// C: логика размножается по подсистемам
int run_fan_diag(spi_bus_t *spi, i2c_bus_t *i2c) {
    // ... 50 строк чтения датчика по SPI ...
    // ... 30 строк проверки регистров по I2C ...
    // ... 20 строк сравнения с порогами (как в диагностике процессора) ...
}

int run_cpu_temp_diag(i2c_bus_t *i2c, gpio_t *gpio) {
    // ... 30 строк проверки регистров по I2C (как в диагностике вентиляторов) ...
    // ... 15 строк проверки сигнала тревоги GPIO ...
    // ... 20 строк сравнения с порогами (как в диагностике вентиляторов) ...
}
```

Логика сравнения с порогами одинакова, но вынести её нельзя: типы шин разные.
С примесями возможностей каждая шина оборудования становится **трейтом-ингредиентом**,
а диагностические поведения появляются автоматически, когда есть нужные ингредиенты.

## Трейты-ингредиенты: возможности оборудования

Каждая шина или периферийное устройство — ассоциированный тип в трейте.
Контроллер диагностики объявляет, какие шины у него есть:

```rust,ignore
/// Возможность шины SPI.
pub trait HasSpi {
    type Spi: SpiBus;
    fn spi(&self) -> &Self::Spi;
}

/// Возможность шины I2C.
pub trait HasI2c {
    type I2c: I2cBus;
    fn i2c(&self) -> &Self::I2c;
}

/// Возможность работы с выводами GPIO.
pub trait HasGpio {
    type Gpio: GpioController;
    fn gpio(&self) -> &Self::Gpio;
}

/// Возможность работы с IPMI.
pub trait HasIpmi {
    type Ipmi: IpmiClient;
    fn ipmi(&self) -> &Self::Ipmi;
}

// Описания трейтов шин:
pub trait SpiBus {
    fn transfer(&self, data: &[u8]) -> Vec<u8>;
}

pub trait I2cBus {
    fn read_register(&self, addr: u8, reg: u8) -> u8;
    fn write_register(&self, addr: u8, reg: u8, value: u8);
}

pub trait GpioController {
    fn read_pin(&self, pin: u32) -> bool;
    fn set_pin(&self, pin: u32, value: bool);
}

pub trait IpmiClient {
    fn send_raw(&self, netfn: u8, cmd: u8, data: &[u8]) -> Vec<u8>;
}
```

## Трейты-примеси: диагностические поведения

Примесь даёт поведение **автоматически** любому типу с нужными возможностями:

```rust,ignore
# pub trait SpiBus { fn transfer(&self, data: &[u8]) -> Vec<u8>; }
# pub trait I2cBus {
#     fn read_register(&self, addr: u8, reg: u8) -> u8;
#     fn write_register(&self, addr: u8, reg: u8, value: u8);
# }
# pub trait GpioController { fn read_pin(&self, pin: u32) -> bool; }
# pub trait IpmiClient { fn send_raw(&self, netfn: u8, cmd: u8, data: &[u8]) -> Vec<u8>; }
# pub trait HasSpi { type Spi: SpiBus; fn spi(&self) -> &Self::Spi; }
# pub trait HasI2c { type I2c: I2cBus; fn i2c(&self) -> &Self::I2c; }
# pub trait HasGpio { type Gpio: GpioController; fn gpio(&self) -> &Self::Gpio; }
# pub trait HasIpmi { type Ipmi: IpmiClient; fn ipmi(&self) -> &Self::Ipmi; }

/// Примесь диагностики вентиляторов: реализуется сама для всех с SPI и I2C.
pub trait FanDiagMixin: HasSpi + HasI2c {
    fn read_fan_speed(&self, fan_id: u8) -> u32 {
        // Читаем тахометр по SPI
        let cmd = [0x80 | fan_id, 0x00];
        let response = self.spi().transfer(&cmd);
        u32::from_be_bytes([0, 0, response[0], response[1]])
    }

    fn set_fan_pwm(&self, fan_id: u8, duty_percent: u8) {
        // Задаём ШИМ через контроллер I2C
        self.i2c().write_register(0x2E, fan_id, duty_percent);
    }

    fn run_fan_diagnostic(&self) -> bool {
        // Полная диагностика: читаем все вентиляторы, сверяем с порогами
        for fan_id in 0..6 {
            let speed = self.read_fan_speed(fan_id);
            if speed < 1000 || speed > 20000 {
                println!("Fan {fan_id}: FAIL ({speed} RPM)");
                return false;
            }
        }
        true
    }
}

// Общая реализация: любой тип с SPI и I2C получает FanDiagMixin бесплатно
impl<T: HasSpi + HasI2c> FanDiagMixin for T {}

/// Примесь наблюдения за температурой: нужны I2C и GPIO.
pub trait TempMonitorMixin: HasI2c + HasGpio {
    fn read_temperature(&self, sensor_addr: u8) -> f64 {
        let raw = self.i2c().read_register(sensor_addr, 0x00);
        raw as f64 * 0.5  // 0,5 °C на единицу младшего разряда
    }

    fn check_thermal_alert(&self, alert_pin: u32) -> bool {
        self.gpio().read_pin(alert_pin)
    }

    fn run_thermal_diagnostic(&self) -> bool {
        for addr in [0x48, 0x49, 0x4A] {
            let temp = self.read_temperature(addr);
            if temp > 95.0 {
                println!("Sensor 0x{addr:02X}: CRITICAL ({temp}°C)");
                return false;
            }
            if self.check_thermal_alert(addr as u32) {
                println!("Sensor 0x{addr:02X}: ALERT pin asserted");
                return false;
            }
        }
        true
    }
}

impl<T: HasI2c + HasGpio> TempMonitorMixin for T {}

/// Примесь порядка включения питания: нужны I2C и IPMI.
pub trait PowerSeqMixin: HasI2c + HasIpmi {
    fn read_voltage_rail(&self, rail: u8) -> f64 {
        let raw = self.i2c().read_register(0x40, rail);
        raw as f64 * 0.01  // 10 мВ на единицу младшего разряда
    }

    fn check_power_good(&self) -> bool {
        let resp = self.ipmi().send_raw(0x04, 0x2D, &[0x01]);
        !resp.is_empty() && resp[0] == 0x00
    }
}

impl<T: HasI2c + HasIpmi> PowerSeqMixin for T {}
```

## Конкретный контроллер: набор возможностей

Конкретный контроллер диагностики объявляет свои возможности и **автоматически
получает** все подходящие примеси:

```rust,ignore
# pub trait SpiBus { fn transfer(&self, data: &[u8]) -> Vec<u8>; }
# pub trait I2cBus {
#     fn read_register(&self, addr: u8, reg: u8) -> u8;
#     fn write_register(&self, addr: u8, reg: u8, value: u8);
# }
# pub trait GpioController {
#     fn read_pin(&self, pin: u32) -> bool;
#     fn set_pin(&self, pin: u32, value: bool);
# }
# pub trait IpmiClient { fn send_raw(&self, netfn: u8, cmd: u8, data: &[u8]) -> Vec<u8>; }
# pub trait HasSpi { type Spi: SpiBus; fn spi(&self) -> &Self::Spi; }
# pub trait HasI2c { type I2c: I2cBus; fn i2c(&self) -> &Self::I2c; }
# pub trait HasGpio { type Gpio: GpioController; fn gpio(&self) -> &Self::Gpio; }
# pub trait HasIpmi { type Ipmi: IpmiClient; fn ipmi(&self) -> &Self::Ipmi; }
# pub trait FanDiagMixin: HasSpi + HasI2c {}
# impl<T: HasSpi + HasI2c> FanDiagMixin for T {}
# pub trait TempMonitorMixin: HasI2c + HasGpio {}
# impl<T: HasI2c + HasGpio> TempMonitorMixin for T {}
# pub trait PowerSeqMixin: HasI2c + HasIpmi {}
# impl<T: HasI2c + HasIpmi> PowerSeqMixin for T {}

// Конкретные реализации шин: заглушки для примера
pub struct LinuxSpi { bus: u8 }
impl SpiBus for LinuxSpi {
    fn transfer(&self, data: &[u8]) -> Vec<u8> { vec![0; data.len()] }
}

pub struct LinuxI2c { bus: u8 }
impl I2cBus for LinuxI2c {
    fn read_register(&self, _addr: u8, _reg: u8) -> u8 { 42 }
    fn write_register(&self, _addr: u8, _reg: u8, _value: u8) {}
}

pub struct LinuxGpio;
impl GpioController for LinuxGpio {
    fn read_pin(&self, _pin: u32) -> bool { false }
    fn set_pin(&self, _pin: u32, _value: bool) {}
}

pub struct IpmiToolClient;
impl IpmiClient for IpmiToolClient {
    fn send_raw(&self, _netfn: u8, _cmd: u8, _data: &[u8]) -> Vec<u8> { vec![0x00] }
}

/// BaseBoardController имеет все шины, поэтому получает все примеси.
pub struct BaseBoardController {
    spi: LinuxSpi,
    i2c: LinuxI2c,
    gpio: LinuxGpio,
    ipmi: IpmiToolClient,
}

impl HasSpi for BaseBoardController {
    type Spi = LinuxSpi;
    fn spi(&self) -> &LinuxSpi { &self.spi }
}

impl HasI2c for BaseBoardController {
    type I2c = LinuxI2c;
    fn i2c(&self) -> &LinuxI2c { &self.i2c }
}

impl HasGpio for BaseBoardController {
    type Gpio = LinuxGpio;
    fn gpio(&self) -> &LinuxGpio { &self.gpio }
}

impl HasIpmi for BaseBoardController {
    type Ipmi = IpmiToolClient;
    fn ipmi(&self) -> &IpmiToolClient { &self.ipmi }
}

// BaseBoardController теперь автоматически имеет:
// - FanDiagMixin     (есть HasSpi + HasI2c)
// - TempMonitorMixin (есть HasI2c + HasGpio)
// - PowerSeqMixin    (есть HasI2c + HasIpmi)
// Ручная реализация не нужна: всё делают общие реализации.
```

## Свойство correct-by-construction

Приём примесей работает по принципу correct-by-construction:

1. **`read_fan_speed()` не вызвать без SPI**: метод есть только у типов, реализующих `HasSpi + HasI2c`
2. **Шину нельзя забыть**: если убрать `HasSpi` из `BaseBoardController`, методы `FanDiagMixin` исчезнут при компиляции
3. **Тестирование с подменой работает само**: замените `LinuxSpi` на `MockSpi`, и вся логика примесей заработает с подменой
4. **Новая платформа только объявляет возможности**. Дочерняя плата GPU с одним I2C получает `TempMonitorMixin`, если есть ещё GPIO. `FanDiagMixin` она не получает, так как нет SPI

### Когда нужны примеси возможностей

| Сценарий | Примеси? |
|----------|:------:|
| Сквозные диагностические поведения | ✅ Да: не дают копировать код |
| Контроллеры с несколькими шинами | ✅ Да: объявите возможности, получите поведения |
| Испытательные стенды для платформ | ✅ Да: подменяйте возможности в тестах |
| Простые устройства с одной шиной | ⚠️ Накладные расходы могут не окупиться |
| Чистая бизнес-логика без оборудования | ❌ Хватит более простых приёмов |

## Архитектура трейтов-примесей

```mermaid
flowchart TD
    subgraph "Трейты-ингредиенты"
        SPI["HasSpi"]
        I2C["HasI2c"]
        GPIO["HasGpio"]
    end
    subgraph "Трейты-примеси (общие реализации)"
        FAN["FanDiagMixin"]
        TEMP["TempMonitorMixin"]
    end
    SPI & I2C -->|"нужны оба"| FAN
    I2C & GPIO -->|"нужны оба"| TEMP
    subgraph "Конкретные типы"
        BBC["BaseBoardController"]
    end
    BBC -->|"impl HasSpi + HasI2c + HasGpio"| FAN & TEMP
    style SPI fill:#e1f5fe,color:#000
    style I2C fill:#e1f5fe,color:#000
    style GPIO fill:#e1f5fe,color:#000
    style FAN fill:#c8e6c9,color:#000
    style TEMP fill:#c8e6c9,color:#000
    style BBC fill:#fff3e0,color:#000
```

## Упражнение: примеси сетевой диагностики

Спроектируйте систему примесей для сетевой диагностики:
- Трейты-ингредиенты: `HasEthernet`, `HasIpmi`
- Примесь `LinkHealthMixin` с `check_link_status(&self)`, требует `HasEthernet`
- Примесь `RemoteDiagMixin` с `remote_health_check(&self)`, требует `HasEthernet + HasIpmi`
- Конкретный тип `NicController`, реализующий оба ингредиента.

<details>
<summary>Решение</summary>

```rust,ignore
pub trait HasEthernet {
    fn eth_link_up(&self) -> bool;
}

pub trait HasIpmi {
    fn ipmi_ping(&self) -> bool;
}

pub trait LinkHealthMixin: HasEthernet {
    fn check_link_status(&self) -> &'static str {
        if self.eth_link_up() { "link: UP" } else { "link: DOWN" }
    }
}
impl<T: HasEthernet> LinkHealthMixin for T {}

pub trait RemoteDiagMixin: HasEthernet + HasIpmi {
    fn remote_health_check(&self) -> &'static str {
        if self.eth_link_up() && self.ipmi_ping() {
            "remote: HEALTHY"
        } else {
            "remote: DEGRADED"
        }
    }
}
impl<T: HasEthernet + HasIpmi> RemoteDiagMixin for T {}

pub struct NicController;
impl HasEthernet for NicController {
    fn eth_link_up(&self) -> bool { true }
}
impl HasIpmi for NicController {
    fn ipmi_ping(&self) -> bool { true }
}
// NicController автоматически получает оба метода примесей
```

</details>

## Главное

1. **Трейты-ингредиенты объявляют возможности оборудования**: `HasSpi`, `HasI2c`, `HasGpio` — трейты с ассоциированными типами.
2. **Трейты-примеси дают поведение через общие реализации**: `impl<T: HasSpi + HasI2c> FanDiagMixin for T {}`.
3. **Новая платформа — это список её возможностей**: компилятор сам даёт все подходящие методы примесей.
4. **Убрали шину — получили ошибки везде, где она нужна**: забыть обновить зависимый код нельзя.
5. **Подмена в тестах бесплатна**: замените `LinuxSpi` на `MockSpi`, и логика примесей не изменится.

---
