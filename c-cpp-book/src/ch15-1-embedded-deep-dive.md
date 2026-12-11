## MMIO и доступ к регистрам через volatile

> **Что вы изучите:** доступ к регистрам оборудования с проверкой типов в embedded-Rust: приёмы MMIO через volatile, крейты абстракции регистров и то, как система типов Rust кодирует права доступа к регистрам, чего не может ключевое слово `volatile` в C.

В прошивке на C к регистрам оборудования обращаются через указатели `volatile` на конкретные
адреса памяти. В Rust есть те же механизмы, но с проверкой типов.

### volatile в C и в Rust

```c
// C: обычный доступ к регистру MMIO
#define GPIO_BASE     0x40020000
#define GPIO_MODER    (*(volatile uint32_t*)(GPIO_BASE + 0x00))
#define GPIO_ODR      (*(volatile uint32_t*)(GPIO_BASE + 0x14))

void toggle_led(void) {
    GPIO_ODR ^= (1 << 5);  // Переключаем вывод 5
}
```

```rust
// Rust: прямой volatile, низкий уровень, применяется редко
use core::ptr;

const GPIO_BASE: usize = 0x4002_0000;
const GPIO_ODR: *mut u32 = (GPIO_BASE + 0x14) as *mut u32;

/// # Безопасность
/// Вызывающий гарантирует, что GPIO_BASE это годный адрес отображённой периферии.
unsafe fn toggle_led() {
    // Безопасность: GPIO_ODR это годный адрес регистра в отображённой памяти
    let current = unsafe { ptr::read_volatile(GPIO_ODR) };
    unsafe { ptr::write_volatile(GPIO_ODR, current ^ (1 << 5)) };
}
```

### svd2rust: доступ к регистрам с проверкой типов

На практике прямые указатели volatile **не пишут никогда**. Вместо них `svd2rust` создаёт
**крейт доступа к периферии**, или PAC, по SVD-файлу микросхемы. Это тот же XML-файл,
который применяет просмотр отладчика в вашей среде разработки:

```rust
// Код PAC, созданный программой; вы его не пишете
// С PAC неверный доступ к регистру становится ошибкой компиляции

// Применение PAC:
use stm32f4::stm32f401;  // Крейт PAC для вашей микросхемы

fn configure_gpio(dp: stm32f401::Peripherals) {
    // Включаем тактирование GPIOA: типы проверяются, магических чисел нет
    dp.RCC.ahb1enr.modify(|_, w| w.gpioaen().enabled());

    // Настраиваем вывод 5 на выход: в поле только для чтения записать нельзя
    dp.GPIOA.moder.modify(|_, w| w.moder5().output());

    // Переключаем вывод 5: доступ к полю проверяется компилятором
    dp.GPIOA.odr.modify(|r, w| {
        // Безопасность: переключаем один бит в годном поле регистра
        unsafe { w.bits(r.bits() ^ (1 << 5)) }
    });
}
```

| Доступ к регистру в C | Аналог в PAC для Rust |
|-------------------|---------------------|
| `#define REG (*(volatile uint32_t*)ADDR)` | Крейт PAC, созданный `svd2rust` |
| `REG |= BITMASK;` | `periph.reg.modify(\|_, w\| w.field().variant())` |
| `value = REG;` | `let val = periph.reg.read().field().bits()` |
| Неверное поле регистра: неопределённое поведение молча | Ошибка компиляции: поля нет |
| Неверная разрядность регистра: неопределённое поведение молча | Проверка типов: u8, u16 или u32 |

## Обработка прерываний и критические секции

Прошивка на C применяет `__disable_irq()` и `__enable_irq()`, а обработчики прерываний
объявляет функциями с типом возврата `void`. В Rust есть аналоги с проверкой типов.

### Приёмы обработки прерываний в C и в Rust

```c
// C: традиционный обработчик прерывания
volatile uint32_t tick_count = 0;

void SysTick_Handler(void) {   // Имя критично: ошибка в имени даёт HardFault
    tick_count++;
}

uint32_t get_ticks(void) {
    __disable_irq();
    uint32_t t = tick_count;   // Чтение внутри критической секции
    __enable_irq();
    return t;
}
```

```rust
// Rust: применяем cortex-m и критические секции
use core::cell::Cell;
use cortex_m::interrupt::{self, Mutex};

// Общее состояние под защитой мьютекса критической секции
static TICK_COUNT: Mutex<Cell<u32>> = Mutex::new(Cell::new(0));

#[cortex_m_rt::exception]     // Атрибут ставит обработчик в нужное место таблицы векторов
fn SysTick() {                // Ошибка компиляции, если имя не совпадает с допустимым исключением
    interrupt::free(|cs| {    // cs это маркер критической секции, доказательство отключённых прерываний
        let count = TICK_COUNT.borrow(cs).get();
        TICK_COUNT.borrow(cs).set(count + 1);
    });
}

fn get_ticks() -> u32 {
    interrupt::free(|cs| TICK_COUNT.borrow(cs).get())
}
```

### RTIC: конкурентность по прерываниям в реальном времени

Для сложной прошивки с несколькими приоритетами прерываний RTIC, ранее RTFM, даёт
**планирование задач при компиляции без накладных расходов**:

```rust
#[rtic::app(device = stm32f4xx_hal::pac, dispatchers = [USART1])]
mod app {
    use stm32f4xx_hal::prelude::*;

    #[shared]
    struct Shared {
        temperature: f32,   // Общее для задач значение, блокировкой управляет RTIC
    }

    #[local]
    struct Local {
        led: stm32f4xx_hal::gpio::Pin<'A', 5, stm32f4xx_hal::gpio::Output>,
    }

    #[init]
    fn init(cx: init::Context) -> (Shared, Local) {
        let dp = cx.device;
        let gpioa = dp.GPIOA.split();
        let led = gpioa.pa5.into_push_pull_output();
        (Shared { temperature: 25.0 }, Local { led })
    }

    // Аппаратная задача: работает по прерыванию SysTick
    #[task(binds = SysTick, shared = [temperature], local = [led])]
    fn tick(mut cx: tick::Context) {
        cx.local.led.toggle();
        cx.shared.temperature.lock(|temp| {
            // RTIC гарантирует исключительный доступ, ручная блокировка не нужна
            *temp += 0.1;
        });
    }
}
```

**Что RTIC даёт разработчику прошивки на C:**
- Аннотация `#[shared]` заменяет ручное управление мьютексами
- Вытеснение по приоритетам настраивается при компиляции, затрат при работе нет
- Взаимные блокировки невозможны по построению: средство доказывает это при компиляции
- Ошибки в именах обработчиков прерываний дают ошибку компиляции, а не HardFault при работе

## Стратегии обработчика паники

В C при сбое прошивки обычно выполняют сброс или мигают светодиодом.
Обработчик паники в Rust даёт управляемую обработку:

```rust
// Стратегия 1: остановка, удобно при отладке: подключаем отладчик и смотрим состояние
use panic_halt as _;  // Бесконечный цикл при панике

// Стратегия 2: сброс микроконтроллера
use panic_reset as _;  // Вызывает сброс системы

// Стратегия 3: вывод через отладочный пробник, для разработки
use panic_probe as _;  // Передаёт сведения о панике через пробник, вместе с defmt

// Стратегия 4: вывод через defmt и остановка
use defmt_panic as _;  // Подробные сообщения о панике через ITM или RTT

// Стратегия 5: свой обработчик для готовой прошивки
use core::panic::PanicInfo;

#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    // 1. Отключаем прерывания, чтобы не навредить дальше
    cortex_m::interrupt::disable();

    // 2. Пишем сведения о панике в зарезервированную область ОЗУ, она переживает сброс
    // Безопасность: PANIC_LOG это зарезервированная область из скрипта компоновки
    unsafe {
        let log = 0x2000_0000 as *mut [u8; 256];
        // Записываем усечённое сообщение о панике
        use core::fmt::Write;
        let mut writer = FixedWriter::new(&mut *log);
        let _ = write!(writer, "{}", info);
    }

    // 3. Выполняем сброс сторожевым таймером или мигаем светодиодом ошибки
    loop {
        cortex_m::asm::wfi();  // Ждём прерывания: низкое потребление, пока стоим
    }
}
```

## Скрипты компоновки и раскладка памяти

Разработчики прошивок на C пишут скрипты компоновки, чтобы задать области FLASH и RAM.
В embedded-Rust применяют то же понятие через файл `memory.x`:

```ld
/* memory.x лежит в корне крейта, его читает cortex-m-rt */
MEMORY
{
  /* Значения для STM32F401, замените на свои */
  FLASH : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   : ORIGIN = 0x20000000, LENGTH = 96K
}

/* Необязательно: место под журнал паники, см. обработчик паники выше */
_panic_log_start = ORIGIN(RAM);
_panic_log_size  = 256;
```

```toml
# .cargo/config.toml: задаём цель и ключи компоновщика
[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F401RE"  # прошиваем и запускаем через отладочный пробник
rustflags = [
    "-C", "link-arg=-Tlink.x",              # скрипт компоновки cortex-m-rt
]

[build]
target = "thumbv7em-none-eabihf"            # Cortex-M4F с аппаратным блоком плавающей точки
```

| Скрипт компоновки в C | Аналог в Rust |
|-----------------|-----------------|
| `MEMORY { FLASH ..., RAM ... }` | Файл `memory.x` в корне крейта |
| `__attribute__((section(".data")))` | `#[link_section = ".data"]` |
| `-T linker.ld` в Makefile | `-C link-arg=-Tlink.x` в `.cargo/config.toml` |
| `__bss_start__`, `__bss_end__` | Обрабатывает `cortex-m-rt` автоматически |
| Ассемблер запуска, `startup.s` | Макрос `#[entry]` из `cortex-m-rt` |

## Как писать драйверы под `embedded-hal`

Крейт `embedded-hal` задаёт трейты для SPI, I2C, GPIO, UART и другого. Драйвер,
написанный под эти трейты, работает на **любом микроконтроллере**. Это главное
преимущество Rust для повторного применения кода в embedded.

### Драйвер датчика температуры в C и в Rust

```c
// C: драйвер жёстко связан с HAL от STM32
#include "stm32f4xx_hal.h"

float read_temperature(I2C_HandleTypeDef* hi2c, uint8_t addr) {
    uint8_t buf[2];
    HAL_I2C_Mem_Read(hi2c, addr << 1, 0x00, I2C_MEMADD_SIZE_8BIT,
                     buf, 2, HAL_MAX_DELAY);
    int16_t raw = ((int16_t)buf[0] << 4) | (buf[1] >> 4);
    return raw * 0.0625;
}
// Проблема: драйвер работает только с HAL от STM32. Перенос на Nordic означает переписывание.
```

```rust
// Rust: драйвер работает на любом микроконтроллере с реализацией embedded-hal
use embedded_hal::i2c::I2c;

pub struct Tmp102<I2C> {
    i2c: I2C,
    address: u8,
}

impl<I2C: I2c> Tmp102<I2C> {
    pub fn new(i2c: I2C, address: u8) -> Self {
        Self { i2c, address }
    }

    pub fn read_temperature(&mut self) -> Result<f32, I2C::Error> {
        let mut buf = [0u8; 2];
        self.i2c.write_read(self.address, &[0x00], &mut buf)?;
        let raw = ((buf[0] as i16) << 4) | ((buf[1] as i16) >> 4);
        Ok(raw as f32 * 0.0625)
    }
}

// Работает на STM32, Nordic nRF, ESP32, RP2040 и любом чипе с реализацией I2C из embedded-hal
```

```mermaid
graph TD
    subgraph "C Driver Architecture"
        CD["Temperature Driver"]
        CD --> STM["STM32 HAL"]
        CD -.->|"Port = REWRITE"| NRF["Nordic HAL"]
        CD -.->|"Port = REWRITE"| ESP["ESP-IDF"]
    end
    
    subgraph "Rust embedded-hal Architecture"
        RD["Temperature Driver<br/>impl&lt;I2C: I2c&gt;"]
        RD --> EHAL["embedded-hal::I2c trait"]
        EHAL --> STM2["stm32f4xx-hal"]
        EHAL --> NRF2["nrf52-hal"]
        EHAL --> ESP2["esp-hal"]
        EHAL --> RP2["rp2040-hal"]
        NOTE["Write driver ONCE,<br/>runs on ALL chips"]
    end
    
    style CD fill:#ffa07a,color:#000
    style RD fill:#91e5a3,color:#000
    style EHAL fill:#91e5a3,color:#000
    style NOTE fill:#91e5a3,color:#000
```

## Настройка глобального аллокатора

Крейт `alloc` даёт `Vec`, `String` и `Box`, но нужно указать Rust, откуда берётся память
в куче. Это аналог реализации `malloc()` для вашей платформы:

```rust
#![no_std]
extern crate alloc;

use alloc::vec::Vec;
use alloc::string::String;
use embedded_alloc::LlffHeap as Heap;

#[global_allocator]
static HEAP: Heap = Heap::empty();

#[cortex_m_rt::entry]
fn main() -> ! {
    // Инициализируем аллокатор областью памяти:
    // обычно это часть ОЗУ, не занятая стеком и статическими данными
    {
        const HEAP_SIZE: usize = 4096;
        static mut HEAP_MEM: [u8; HEAP_SIZE] = [0; HEAP_SIZE];
        // Безопасность: HEAP_MEM доступна только здесь, при инициализации, до выделений
        unsafe { HEAP.init(HEAP_MEM.as_ptr() as usize, HEAP_SIZE) }
    }

    // Теперь можно применять типы в куче
    let mut log_buffer: Vec<u8> = Vec::with_capacity(256);
    let name: String = String::from("sensor_01");
    // ...

    loop {}
}
```

| Настройка кучи в C | Аналог в Rust |
|-------------|-----------------|
| `_sbrk()` или свой `malloc()` | `#[global_allocator]` и `Heap::init()` |
| `configTOTAL_HEAP_SIZE` в FreeRTOS | Константа `HEAP_SIZE` |
| `pvPortMalloc()` | `alloc::vec::Vec::new()`, автоматически |
| Куча исчерпана и поведение не определено | `alloc_error_handler` и управляемая паника |

## Рабочие пространства из `no_std` и `std`

В настоящих проектах, например в большом рабочем пространстве Rust, часто есть:
- крейты библиотек `no_std` с логикой, переносимой между платами;
- крейты программ `std` для прикладного слоя в Linux.

```text
workspace_root/
├── Cargo.toml              # [workspace] members = [...]
├── protocol/               # no_std: протокол обмена, разбор
│   ├── Cargo.toml          # без default-features, без std
│   └── src/lib.rs          # #![no_std]
├── driver/                 # no_std: абстракция оборудования
│   ├── Cargo.toml
│   └── src/lib.rs          # #![no_std], применяет трейты embedded-hal
├── firmware/               # no_std: программа для микроконтроллера
│   ├── Cargo.toml          # зависит от protocol и driver
│   └── src/main.rs         # #![no_std] #![no_main]
└── host_tool/              # std: программа командной строки для Linux
    ├── Cargo.toml          # зависит от protocol, от того же крейта
    └── src/main.rs         # Применяет std::fs, std::net и другое
```

Главный приём: крейт `protocol` объявлен как `#![no_std]`, поэтому собирается **и** для
прошивки микроконтроллера, **и** для программы в Linux. Один код, без дублирования.

```toml
# protocol/Cargo.toml
[package]
name = "protocol"

[features]
default = []
std = []  # Необязательно: включает возможности std при сборке для компьютера

[dependencies]
serde = { version = "1", default-features = false, features = ["derive"] }
# Замечание: default-features = false убирает зависимость serde от std
```

```rust
// protocol/src/lib.rs
#![cfg_attr(not(feature = "std"), no_std)]

#[cfg(feature = "std")]
extern crate std;

extern crate alloc;
use alloc::vec::Vec;
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct DiagPacket {
    pub sensor_id: u16,
    pub value: i32,
    pub fault_code: u16,
}

// Эта функция работает и в no_std, и в std
pub fn parse_packet(data: &[u8]) -> Result<DiagPacket, &'static str> {
    if data.len() < 8 {
        return Err("packet too short");
    }
    Ok(DiagPacket {
        sensor_id: u16::from_le_bytes([data[0], data[1]]),
        value: i32::from_le_bytes([data[2], data[3], data[4], data[5]]),
        fault_code: u16::from_le_bytes([data[6], data[7]]),
    })
}
```

## Упражнение: драйвер уровня абстракции оборудования

Напишите драйвер `no_std` для учебного контроллера светодиодов, который обменивается
данными по SPI. Драйвер должен быть обобщённым по любой реализации SPI из `embedded-hal`.

**Требования:**
1. Объявите структуру `LedController<SPI>`
2. Реализуйте `new()`, `set_brightness(led: u8, brightness: u8)` и `all_off()`
3. Протокол SPI: передавайте `[led_index, brightness_value]` одной передачей из двух байт
4. Напишите тесты с подменной реализацией SPI

```rust
// Начальный код
#![no_std]
use embedded_hal::spi::SpiDevice;

pub struct LedController<SPI> {
    spi: SPI,
    num_leds: u8,
}

// СДЕЛАТЬ: реализуйте new(), set_brightness() и all_off()
// СДЕЛАТЬ: создайте MockSpi для тестов
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
#![no_std]
use embedded_hal::spi::SpiDevice;

pub struct LedController<SPI> {
    spi: SPI,
    num_leds: u8,
}

impl<SPI: SpiDevice> LedController<SPI> {
    pub fn new(spi: SPI, num_leds: u8) -> Self {
        Self { spi, num_leds }
    }

    pub fn set_brightness(&mut self, led: u8, brightness: u8) -> Result<(), SPI::Error> {
        if led >= self.num_leds {
            return Ok(()); // Номер вне диапазона: молча пропускаем
        }
        self.spi.write(&[led, brightness])
    }

    pub fn all_off(&mut self) -> Result<(), SPI::Error> {
        for led in 0..self.num_leds {
            self.spi.write(&[led, 0])?;
        }
        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    // Подменный SPI, записывает все передачи
    struct MockSpi {
        transactions: Vec<Vec<u8>>,
    }

    // Минимальный тип ошибки для подмены
    #[derive(Debug)]
    struct MockError;
    impl embedded_hal::spi::Error for MockError {
        fn kind(&self) -> embedded_hal::spi::ErrorKind {
            embedded_hal::spi::ErrorKind::Other
        }
    }

    impl embedded_hal::spi::ErrorType for MockSpi {
        type Error = MockError;
    }

    impl SpiDevice for MockSpi {
        fn write(&mut self, buf: &[u8]) -> Result<(), Self::Error> {
            self.transactions.push(buf.to_vec());
            Ok(())
        }
        fn read(&mut self, _buf: &mut [u8]) -> Result<(), Self::Error> { Ok(()) }
        fn transfer(&mut self, _r: &mut [u8], _w: &[u8]) -> Result<(), Self::Error> { Ok(()) }
        fn transfer_in_place(&mut self, _buf: &mut [u8]) -> Result<(), Self::Error> { Ok(()) }
        fn transaction(&mut self, _ops: &mut [embedded_hal::spi::Operation<'_, u8>]) -> Result<(), Self::Error> { Ok(()) }
    }

    #[test]
    fn test_set_brightness() {
        let mock = MockSpi { transactions: vec![] };
        let mut ctrl = LedController::new(mock, 4);
        ctrl.set_brightness(2, 128).unwrap();
        assert_eq!(ctrl.spi.transactions, vec![vec![2, 128]]);
    }

    #[test]
    fn test_all_off() {
        let mock = MockSpi { transactions: vec![] };
        let mut ctrl = LedController::new(mock, 3);
        ctrl.all_off().unwrap();
        assert_eq!(ctrl.spi.transactions, vec![
            vec![0, 0], vec![1, 0], vec![2, 0],
        ]);
    }

    #[test]
    fn test_out_of_range_led() {
        let mock = MockSpi { transactions: vec![] };
        let mut ctrl = LedController::new(mock, 2);
        ctrl.set_brightness(5, 255).unwrap(); // Номер вне диапазона, пропущен
        assert!(ctrl.spi.transactions.is_empty());
    }
}
```

</details>

## Отладка embedded-Rust: probe-rs, defmt и VS Code

Разработчики прошивок на C обычно отлаживают через OpenOCD с GDB или в среде от
производителя: Keil, IAR, Segger Ozone. В экосистеме embedded-Rust сложился единый
интерфейс отладочных пробников **probe-rs**: он заменяет связку OpenOCD и GDB одним
инструментом на Rust.

### probe-rs: универсальный инструмент отладочного пробника

`probe-rs` заменяет сочетание OpenOCD и GDB. Он сразу поддерживает CMSIS-DAP,
ST-Link, J-Link и другие отладочные пробники:

```bash
# Устанавливаем probe-rs вместе с cargo-flash и cargo-embed
cargo install probe-rs-tools

# Прошиваем и запускаем прошивку
cargo flash --chip STM32F401RE --release

# Прошиваем, запускаем и открываем консоль RTT, передачи в реальном времени
cargo embed --chip STM32F401RE
```

**probe-rs и связка OpenOCD с GDB**:

| Сторона | OpenOCD и GDB | probe-rs |
|--------|--------------|----------|
| Установка | Два отдельных пакета и скрипты | `cargo install probe-rs-tools` |
| Настройка | Файлы `.cfg` для каждой платы и пробника | Ключ `--chip` или файл `Embed.toml` |
| Вывод консоли | Semihosting, очень медленно | RTT, примерно в 10 раз быстрее |
| Средство журналирования | `printf` | `defmt`, структурированный и почти без затрат |
| Алгоритм прошивки | XML-файлы пакетов | Встроен для более чем 1000 чипов |
| Поддержка GDB | Своя | Адаптер `probe-rs gdb` |

### `Embed.toml`: настройка проекта

Вместо набора файлов `.cfg` и `.gdbinit` probe-rs применяет один файл настройки:

```toml
# Embed.toml лежит в корне проекта
[default.general]
chip = "STM32F401RETx"

[default.rtt]
enabled = true           # Включаем консоль RTT
channels = [
    { up = 0, mode = "BlockIfFull", name = "Terminal" },
]

[default.flashing]
enabled = true           # Прошиваем перед запуском
restore_unwritten_bytes = false

[default.reset]
halt_afterwards = false  # После прошивки и сброса сразу запускаем

[default.gdb]
enabled = false          # Поставьте true, чтобы открыть сервер GDB на порту 1337
gdb_connection_string = "127.0.0.1:1337"
```

```bash
# С файлом Embed.toml достаточно одной команды:
cargo embed              # Прошивка и консоль RTT, ключи не нужны
cargo embed --release    # Сборка с оптимизацией
```

### defmt: отложенное форматирование для журналов в embedded

`defmt`, то есть отложенное форматирование, заменяет отладку через `printf`. Строки формата
хранятся в файле ELF, а не во flash, поэтому вызов журнала на целевом устройстве передаёт
только индекс и байты аргументов. Журналирование становится **в 10–100 раз быстрее**
`printf` и занимает малую часть flash:

```rust
#![no_std]
#![no_main]

use defmt::{info, warn, error, debug, trace};
use defmt_rtt as _; // Транспорт RTT: связывает вывод defmt с probe-rs

#[cortex_m_rt::entry]
fn main() -> ! {
    info!("Boot complete, firmware v{}", env!("CARGO_PKG_VERSION"));

    let sensor_id: u16 = 0x4A;
    let temperature: f32 = 23.5;

    // Строки формата остаются в ELF, а не во flash: затраты почти нулевые
    debug!("Sensor {:#06X}: {:.1}°C", sensor_id, temperature);

    if temperature > 80.0 {
        warn!("Overtemp on sensor {:#06X}: {:.1}°C", sensor_id, temperature);
    }

    loop {
        cortex_m::asm::wfi(); // Ждём прерывания
    }
}

// Свои типы: выводим defmt::Format вместо Debug
#[derive(defmt::Format)]
struct SensorReading {
    id: u16,
    value: i32,
    status: SensorStatus,
}

#[derive(defmt::Format)]
enum SensorStatus {
    Ok,
    Warning,
    Fault(u8),
}

// Применение:
// info!("Reading: {:?}", reading);  // <-- применяет defmt::Format, а НЕ std Debug
```

**defmt, `printf` и крейт `log`**:

| Свойство | `printf` в C через semihosting | Крейт `log` в Rust | `defmt` |
|---------|-------------------------|-------------------|---------|
| Скорость | Около 100 мс на вызов | Неприменимо, нужен `std` | Около 1 мкс на вызов |
| Занятая flash | Полные строки формата | Полные строки формата | Только индекс, байты |
| Транспорт | Semihosting, останавливает процессор | Последовательный порт или UART | RTT, без блокировки |
| Структурированный вывод | Нет | Только текст | Типизированный, в двоичном виде |
| `no_std` | Через semihosting | Только фасад, реализациям нужен `std` | ✅ Полная поддержка |
| Фильтрация уровней | Вручную через `#ifdef` | `RUST_LOG=debug` | `defmt::println` и возможности |

### Настройка отладки в VS Code

С расширением `probe-rs` для VS Code вы получаете полную графическую отладку:
точки останова, просмотр переменных, стек вызовов и просмотр регистров:

```jsonc
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "probe-rs-debug",
            "request": "launch",
            "name": "Flash & Debug (probe-rs)",
            "chip": "STM32F401RETx",
            "coreConfigs": [
                {
                    "programBinary": "target/thumbv7em-none-eabihf/debug/${workspaceFolderBasename}",
                    "rttEnabled": true,
                    "rttChannelFormats": [
                        {
                            "channelNumber": 0,
                            "dataFormat": "Defmt",
                            "showTimestamps": true
                        }
                    ]
                }
            ],
            "connectUnderReset": true,
            "speed": 4000
        }
    ]
}
```

Установите расширение:
```rust
ext install probe-rs.probe-rs-debugger
```

### Отладка в C и отладка embedded-Rust

```mermaid
graph LR
    subgraph "C Workflow (Traditional)"
        C1["Write code"] --> C2["make flash"]
        C2 --> C3["openocd -f board.cfg"]
        C3 --> C4["arm-none-eabi-gdb<br/>target remote :3333"]
        C4 --> C5["printf via semihosting<br/>(~100ms per call, halts CPU)"]
    end
    
    subgraph "Rust Workflow (probe-rs)"
        R1["Write code"] --> R2["cargo embed"]
        R2 --> R3["Flash + RTT console<br/>in one command"]
        R3 --> R4["defmt logs stream<br/>in real-time (~1μs)"]
        R2 -.->|"Or"| R5["VS Code F5<br/>Full GUI debugger"]
    end
    
    style C5 fill:#ffa07a,color:#000
    style R3 fill:#91e5a3,color:#000
    style R4 fill:#91e5a3,color:#000
    style R5 fill:#91e5a3,color:#000
```

| Действие при отладке в C | Аналог в Rust |
|---------------|-----------------|
| `openocd -f board/st_nucleo_f4.cfg` | `probe-rs info`, сам находит пробник и чип |
| `arm-none-eabi-gdb -x .gdbinit` | `probe-rs gdb --chip STM32F401RE` |
| `target remote :3333` | GDB подключается к `localhost:1337` |
| `monitor reset halt` | `probe-rs reset --chip ...` |
| `load firmware.elf` | `cargo flash --chip ...` |
| `printf("debug: %d\n", val)` через semihosting | `defmt::info!("debug: {}", val)` через RTT |
| Графический отладчик Keil или IAR | VS Code с расширением `probe-rs-debugger` |
| Segger SystemView | Просмотр RTT в `defmt` и `probe-rs` |

> **Смотрите также**: о сложных приёмах `unsafe` в драйверах embedded, таких как
> проекции закрепления и свои аллокаторы арены и слэба, читайте в пособии
> *Rust Patterns*, разделы «Pin Projections — Structural Pinning»
> и «Custom Allocators — Arena and Slab Patterns».

---
