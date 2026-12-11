# `no_std`: Rust без стандартной библиотеки

> **Что вы изучите:** как писать Rust для платформ без операционной системы и для встроенных систем с `#![no_std]`, а также разделение крейтов `core` и `alloc`, обработчик паники и сравнение с встроенным C без `libc`.

Если вы пришли из встроенного C, вы привыкли работать без `libc` или с минимальной средой
выполнения. В Rust есть полноценный аналог: атрибут **`#![no_std]`**.

## Что такое `no_std`

Когда вы добавляете `#![no_std]` в корень крейта, компилятор убирает неявный
`extern crate std;` и компонует только с **`core`**, при необходимости ещё с **`alloc`**.

| Слой | Что даёт | Нужна операционная система или куча? |
|-------|-----------------|---------------------|
| `core` | Примитивные типы, `Option`, `Result`, `Iterator`, математика, `slice`, `str`, атомарные операции, `fmt` | **Нет**, работает без операционной системы |
| `alloc` | `Vec`, `String`, `Box`, `Rc`, `Arc`, `BTreeMap` | Нужен глобальный аллокатор, но **не** операционная система |
| `std` | `HashMap`, `fs`, `net`, `thread`, `io`, `env`, `process` | **Да**, нужна операционная система |

> **Практическое правило для встроенных систем:** если проект на C компонуется с `-lc`
> и применяет `malloc`, вам, скорее всего, хватит `core` и `alloc`. Если он работает без
> операционной системы и без `malloc`, берите только `core`.

## Объявление `no_std`

```rust
// src/lib.rs или src/main.rs для исполняемого файла с #![no_main]
#![no_std]

// Всё содержимое `core` остаётся доступным:
use core::fmt;
use core::result::Result;
use core::option::Option;

// Если есть аллокатор, подключаем типы в куче:
extern crate alloc;
use alloc::vec::Vec;
use alloc::string::String;
```

Для исполняемого файла без операционной системы нужны ещё `#![no_main]` и обработчик паники:

```rust
#![no_std]
#![no_main]

use core::panic::PanicInfo;

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {} // зависаем при панике; замените сбросом платы или миганием светодиода
}

// Точка входа зависит от HAL и скрипта компоновки
```

## Что теряется и чем заменить

| Возможность `std` | Замена в `no_std` |
|---------------|---------------------|
| `println!` | `core::write!` в UART или `defmt` |
| `HashMap` | `heapless::FnvIndexMap` с фиксированной ёмкостью или `BTreeMap` с `alloc` |
| `Vec` | `heapless::Vec` на стеке с фиксированной ёмкостью |
| `String` | `heapless::String` или `&str` |
| `std::io::Read` и `Write` | `embedded_io::Read` и `Write` |
| `thread::spawn` | Обработчики прерываний, задачи RTIC |
| `std::time` | Аппаратные таймеры |
| `std::fs` | Драйверы флеш-памяти и EEPROM |

## Известные крейты `no_std` для встроенных систем

| Крейт | Назначение | Замечания |
|-------|---------|-------|
| [`heapless`](https://crates.io/crates/heapless) | `Vec`, `String`, `Queue`, `Map` фиксированной ёмкости | Аллокатор не нужен, всё на стеке |
| [`defmt`](https://crates.io/crates/defmt) | Экономное журналирование через probe и ITM | Как `printf`, но форматирование отложено на хост |
| [`embedded-hal`](https://crates.io/crates/embedded-hal) | Трейты абстракции оборудования: SPI, I²C, GPIO, UART | Реализуйте один раз, работает на любом микроконтроллере |
| [`cortex-m`](https://crates.io/crates/cortex-m) | Встроенные функции и доступ к регистрам ARM Cortex-M | Низкий уровень, как CMSIS |
| [`cortex-m-rt`](https://crates.io/crates/cortex-m-rt) | Среда выполнения и код запуска для Cortex-M | Заменяет ваш `startup.s` |
| [`rtic`](https://crates.io/crates/rtic) | Параллелизм на прерываниях реального времени | Планирование задач при компиляции, без затрат |
| [`embassy`](https://crates.io/crates/embassy-executor) | Асинхронный исполнитель для встроенных систем | `async/await` без операционной системы |
| [`postcard`](https://crates.io/crates/postcard) | Сериализация serde для `no_std` в двоичном виде | Заменяет `serde_json`, когда строки не по карману |
| [`thiserror`](https://crates.io/crates/thiserror) | Макрос вывода для трейта `Error` | Работает в `no_std` с версии 2; предпочтительнее `anyhow` |
| [`smoltcp`](https://crates.io/crates/smoltcp) | Стек TCP/IP для `no_std` | Когда нужна сеть без операционной системы |

## C и Rust: сравнение без операционной системы

Типичное мигание светодиодом на встроенном C:

```c
// C: без операционной системы, HAL производителя
#include "stm32f4xx_hal.h"

void SysTick_Handler(void) {
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
}

int main(void) {
    HAL_Init();
    __HAL_RCC_GPIOA_CLK_ENABLE();
    GPIO_InitTypeDef gpio = { .Pin = GPIO_PIN_5, .Mode = GPIO_MODE_OUTPUT_PP };
    HAL_GPIO_Init(GPIOA, &gpio);
    HAL_SYSTICK_Config(HAL_RCC_GetHCLKFreq() / 1000);
    while (1) {}
}
```

Аналог на Rust с `embedded-hal` и крейтом платы:

```rust
#![no_std]
#![no_main]

use cortex_m_rt::entry;
use panic_halt as _; // обработчик паники: бесконечный цикл
use stm32f4xx_hal::{pac, prelude::*};

#[entry]
fn main() -> ! {
    let dp = pac::Peripherals::take().unwrap();
    let gpioa = dp.GPIOA.split();
    let mut led = gpioa.pa5.into_push_pull_output();

    let rcc = dp.RCC.constrain();
    let clocks = rcc.cfgr.freeze();
    let mut delay = dp.TIM2.delay_ms(&clocks);

    loop {
        led.toggle();
        delay.delay_ms(500u32);
    }
}
```

**Главные отличия для разработчика на C:**
- `Peripherals::take()` возвращает `Option` и обеспечивает одноразовый доступ при компиляции, поэтому двойной инициализации не бывает
- `.split()` передаёт владение отдельными выводами, поэтому два модуля не станут управлять одним выводом
- Весь доступ к регистрам проверяется типами, случайно записать в регистр только для чтения нельзя
- Проверка заимствований не даёт гонкам данных между `main` и обработчиками прерываний, если применять RTIC

## Когда `no_std`, а когда `std`

```mermaid
flowchart TD
    A[Есть ли у платформы операционная система?] -->|Да| B[Берите std]
    A -->|Нет| C[Есть ли аллокатор кучи?]
    C -->|Да| D["Берите #![no_std] и extern crate alloc"]
    C -->|Нет| E["Берите #![no_std] только с core"]
    B --> F[Доступны Vec, HashMap, потоки, fs, net]
    D --> G[Доступны Vec, String, Box, BTreeMap, без fs, net и потоков]
    E --> H[Массивы фиксированного размера, коллекции heapless, без выделения памяти]
```

# Упражнение: кольцевой буфер в `no_std`

🔴 **Сложный уровень**: сочетает обобщения, `MaybeUninit` и `#[cfg(test)]` в условиях `no_std`

Во встроенных системах часто нужен кольцевой буфер фиксированного размера, который никогда
не выделяет память. Реализуйте его, применяя только `core`, без `alloc` и `std`.

**Требования:**
- Обобщение по типу элемента `T: Copy`
- Фиксированная ёмкость `N` как константный параметр
- `push(&mut self, item: T)` перезаписывает самый старый элемент при заполнении
- `pop(&mut self) -> Option<T>` возвращает самый старый элемент
- `len(&self) -> usize`
- `is_empty(&self) -> bool`
- Код должен компилироваться с `#![no_std]`

```rust
// Начальный код
#![no_std]

use core::mem::MaybeUninit;

pub struct RingBuffer<T: Copy, const N: usize> {
    buf: [MaybeUninit<T>; N],
    head: usize,  // позиция следующей записи
    tail: usize,  // позиция следующего чтения
    count: usize,
}

impl<T: Copy, const N: usize> RingBuffer<T, N> {
    pub const fn new() -> Self {
        todo!()
    }
    pub fn push(&mut self, item: T) {
        todo!()
    }
    pub fn pop(&mut self) -> Option<T> {
        todo!()
    }
    pub fn len(&self) -> usize {
        todo!()
    }
    pub fn is_empty(&self) -> bool {
        todo!()
    }
}
```

<details>
<summary>Решение</summary>

```rust
#![no_std]

use core::mem::MaybeUninit;

pub struct RingBuffer<T: Copy, const N: usize> {
    buf: [MaybeUninit<T>; N],
    head: usize,
    tail: usize,
    count: usize,
}

impl<T: Copy, const N: usize> RingBuffer<T, N> {
    pub const fn new() -> Self {
        Self {
            // БЕЗОПАСНОСТЬ: MaybeUninit не требует инициализации
            buf: unsafe { MaybeUninit::uninit().assume_init() },
            head: 0,
            tail: 0,
            count: 0,
        }
    }

    pub fn push(&mut self, item: T) {
        self.buf[self.head] = MaybeUninit::new(item);
        self.head = (self.head + 1) % N;
        if self.count == N {
            // Буфер заполнен: перезаписываем самый старый и сдвигаем tail
            self.tail = (self.tail + 1) % N;
        } else {
            self.count += 1;
        }
    }

    pub fn pop(&mut self) -> Option<T> {
        if self.count == 0 {
            return None;
        }
        // БЕЗОПАСНОСТЬ: читаем только те позиции, куда раньше писала push()
        let item = unsafe { self.buf[self.tail].assume_init() };
        self.tail = (self.tail + 1) % N;
        self.count -= 1;
        Some(item)
    }

    pub fn len(&self) -> usize {
        self.count
    }

    pub fn is_empty(&self) -> bool {
        self.count == 0
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn basic_push_pop() {
        let mut rb = RingBuffer::<u32, 4>::new();
        assert!(rb.is_empty());

        rb.push(10);
        rb.push(20);
        rb.push(30);
        assert_eq!(rb.len(), 3);

        assert_eq!(rb.pop(), Some(10));
        assert_eq!(rb.pop(), Some(20));
        assert_eq!(rb.pop(), Some(30));
        assert_eq!(rb.pop(), None);
    }

    #[test]
    fn overwrite_on_full() {
        let mut rb = RingBuffer::<u8, 3>::new();
        rb.push(1);
        rb.push(2);
        rb.push(3);
        // Буфер заполнен: [1, 2, 3]

        rb.push(4); // Перезаписываем 1, получаем [4, 2, 3], tail сдвигается
        assert_eq!(rb.len(), 3);
        assert_eq!(rb.pop(), Some(2)); // самый старый из оставшихся
        assert_eq!(rb.pop(), Some(3));
        assert_eq!(rb.pop(), Some(4));
        assert_eq!(rb.pop(), None);
    }
}
```

**Почему это важно разработчику встроенных систем на C:**
- `MaybeUninit` это аналог неинициализированной памяти в Rust: компилятор не вставляет заполнение нулями, как и при `char buf[N];` в C
- Блоки `unsafe` минимальны, две строки, и у каждого есть комментарий `// SAFETY:`
- `const fn new()` позволяет создавать кольцевые буферы в `static`-переменных без конструктора при запуске
- Тесты идут на хосте через `cargo test`, хотя код в `no_std`

</details>
