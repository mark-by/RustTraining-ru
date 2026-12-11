# `no_std` и проверка возможностей 🔴

> **Что вы изучите:**
> - Систематическую проверку комбинаций возможностей через `cargo-hack`
> - Три слоя Rust: `core`, `alloc` и `std`, когда какой применять
> - Сборку крейтов `no_std` со своими обработчиками паники и аллокаторами
> - Тестирование кода `no_std` на хост-машине и через QEMU
>
> **Связанные главы:** [Windows и условная компиляция](ch10-windows-and-conditional-compilation.md) — платформенная часть темы · [кросс-компиляция](ch02-cross-compilation-one-source-many-target.md) — сборка для ARM и встраиваемых целей · [Miri и санитайзеры](ch05-miri-valgrind-and-sanitizers-verifying-u.md) — проверка кода `unsafe` в средах `no_std` · [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md) — флаги `cfg` из `build.rs`

Rust работает везде: от восьмибитных микроконтроллеров до облачных серверов. Глава описывает основу: отказ от стандартной библиотеки через `#![no_std]` и проверку того, что комбинации возможностей действительно компилируются.

### Проверка комбинаций возможностей через `cargo-hack`

[`cargo-hack`](https://github.com/taiki-e/cargo-hack) систематически проверяет все комбинации возможностей. Это важно для крейтов с кодом `#[cfg(...)]`:

```bash
# Установка
cargo install cargo-hack

# Проверяем, что каждая возможность компилируется отдельно
cargo hack check --each-feature --workspace

# Крайний вариант: все комбинации возможностей.
# Число комбинаций растёт экспоненциально, практично при менее чем 8 возможностях.
cargo hack check --feature-powerset --workspace

# Практичный компромисс: каждая возможность отдельно,
# затем все возможности и ни одной
cargo hack check --each-feature --workspace --no-dev-deps
cargo check --workspace --all-features
cargo check --workspace --no-default-features
```

**Почему это важно для проекта.**

Если добавить платформенные возможности (`linux`, `windows`, `direct-ipmi`, `direct-accel-api`), `cargo-hack` найдёт комбинации, которые ломают сборку:

```toml
# Пример: возможности, которые включают платформенный код
[features]
default = ["linux"]
linux = []                          # Доступ к оборудованию Linux
windows = ["dep:windows-sys"]       # API Windows
direct-ipmi = []                    # Небезопасный ioctl IPMI, глава 5
direct-accel-api = []                    # Небезопасный FFI accel-mgmt, глава 5
```

```bash
# Проверяем, что все возможности компилируются отдельно и вместе
cargo hack check --each-feature -p diag_tool
# Находит: «возможность windows не компилируется без direct-ipmi»
# Находит: «в #[cfg(feature = "linux")] опечатка: написано lnux»
```

**Интеграция в CI:**

```yaml
# Добавить в конвейер CI: быстро, только проверка компиляции
- name: Feature matrix check
  run: cargo hack check --each-feature --workspace --no-dev-deps
```

> **Правило:** запускайте `cargo hack check --each-feature` в CI для любого крейта с двумя и более возможностями. `--feature-powerset` применяйте только для основных крейтов-библиотек с менее чем 8 возможностями: число комбинаций равно $2^n$.

### `no_std`: когда и зачем

Атрибут `#![no_std]` говорит компилятору: «не подключай стандартную библиотеку». Крейт может применять только `core` и, при желании, `alloc`. Зачем это нужно?

| Сценарий | Зачем `no_std` |
|----------|-------------|
| Встроенное программное обеспечение (ARM Cortex-M, RISC-V) | Нет ОС, кучи и файловой системы |
| Инструмент диагностики UEFI | Среда до загрузки ОС, API ОС нет |
| Модули ядра | Пространство ядра не может применять `std` пространства пользователя |
| WebAssembly (WASM) | Меньше размер файла, нет зависимостей от ОС |
| Загрузчики | Работают до появления ОС |
| Библиотека с интерфейсом C | В вызывающем коде нет среды Rust |

**Для диагностики оборудования** `no_std` нужен при сборке:

- Инструментов диагностики UEFI до загрузки ОС
- Диагностики встроенного программного обеспечения BMC на ARM с малыми ресурсами
- Диагностики PCIe на уровне ядра: модуль ядра или проба eBPF

### `core`, `alloc` и `std`: три слоя

```text
┌─────────────────────────────────────────────────────────────┐
│ std                                                         │
│  Всё из core и alloc, ПЛЮС:                                 │
│  • Файловый ввод-вывод (std::fs, std::io)                   │
│  • Сеть (std::net)                                          │
│  • Потоки (std::thread)                                     │
│  • Время (std::time)                                        │
│  • Окружение (std::env)                                     │
│  • Процессы (std::process)                                  │
│  • Особенности ОС (std::os::unix, std::os::windows)         │
├─────────────────────────────────────────────────────────────┤
│ alloc          (доступен при #![no_std] и extern crate      │
│                 alloc, если есть глобальный аллокатор)      │
│  • String, Vec, Box, Rc, Arc                                │
│  • BTreeMap, BTreeSet                                       │
│  • Макрос format!()                                         │
│  • Коллекции и умные указатели, которым нужна куча          │
├─────────────────────────────────────────────────────────────┤
│ core           (доступен всегда, в том числе при #![no_std]) │
│  • Примитивные типы (u8, bool, char и другие)               │
│  • Option, Result                                           │
│  • Iterator, срез, массив, str (срезы, не String)           │
│  • Трейты: Clone, Copy, Debug, Display, From, Into          │
│  • Атомарные типы (core::sync::atomic)                      │
│  • Cell, RefCell (core::cell), Pin (core::pin)              │
│  • core::fmt: форматирование без выделения памяти           │
│  • core::mem, core::ptr: низкоуровневая работа с памятью    │
│  • Математика: core::num, базовая арифметика                │
└─────────────────────────────────────────────────────────────┘
```

**Что теряется без `std`:**

- Нет `HashMap`: нужен хешер. Применяйте `BTreeMap` из `alloc` или `hashbrown`
- Нет `println!()`: нужен стандартный вывод. Применяйте `core::fmt::Write` в буфер
- Нет `std::error::Error`: трейт стабилизирован в `core` с Rust 1.81, но многие экосистемы ещё не перешли
- Нет файлового ввода-вывода, сети и потоков, если их не даёт платформенный HAL
- Нет `Mutex`: применяйте `spin::Mutex` или блокировки платформы

### Сборка крейта `no_std`

```rust
// src/lib.rs: крейт-библиотека no_std
#![no_std]

// При необходимости применяем выделение памяти в куче
extern crate alloc;
use alloc::string::String;
use alloc::vec::Vec;
use core::fmt;

/// Показание температуры теплового датчика.
/// Структура работает в любой среде: от голого железа до Linux.
#[derive(Clone, Copy, Debug)]
pub struct Temperature {
    /// Сырое значение датчика: обычно 0,0625 °C на младший разряд
    raw: u16,
}

impl Temperature {
    pub const fn from_raw(raw: u16) -> Self {
        Self { raw }
    }

    /// Переводит значение в тысячные доли градуса Цельсия.
    /// Арифметика с фиксированной точкой: FPU не нужен.
    pub const fn millidegrees_c(&self) -> i32 {
        (self.raw as i32) * 625 / 10 // Разрешение 0,0625 °C
    }

    pub fn degrees_c(&self) -> f32 {
        self.raw as f32 * 0.0625
    }
}

impl fmt::Display for Temperature {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let md = self.millidegrees_c();
        // Правильно обрабатываем знак для значений от -0,999 °C до -0,001 °C:
        // здесь md / 1000 равно 0, но значение отрицательное.
        if md < 0 && md > -1000 {
            write!(f, "-0.{:03}°C", (-md) % 1000)
        } else {
            write!(f, "{}.{:03}°C", md / 1000, (md % 1000).abs())
        }
    }
}

/// Разбирает значения температуры, разделённые пробелами.
/// Применяет alloc: нужен глобальный аллокатор.
pub fn parse_temperatures(input: &str) -> Vec<Temperature> {
    input
        .split_whitespace()
        .filter_map(|s| s.parse::<u16>().ok())
        .map(Temperature::from_raw)
        .collect()
}

/// Форматирует без выделения памяти: пишет прямо в буфер.
/// Работает в средах только с core: без alloc и кучи.
pub fn format_temp_into(temp: &Temperature, buf: &mut [u8]) -> usize {
    use core::fmt::Write;
    struct SliceWriter<'a> {
        buf: &'a mut [u8],
        pos: usize,
    }
    impl<'a> Write for SliceWriter<'a> {
        fn write_str(&mut self, s: &str) -> fmt::Result {
            let bytes = s.as_bytes();
            let remaining = self.buf.len() - self.pos;
            if bytes.len() > remaining {
                // Буфер полон. Сообщаем об ошибке, а не обрезаем молча.
                // Вызывающий код может проверить pos и увидеть частичную запись.
                return Err(fmt::Error);
            }
            self.buf[self.pos..self.pos + bytes.len()].copy_from_slice(bytes);
            self.pos += bytes.len();
            Ok(())
        }
    }
    let mut w = SliceWriter { buf, pos: 0 };
    let _ = write!(w, "{}", temp);
    w.pos
}
```

```toml
# Cargo.toml крейта no_std
[package]
name = "thermal-sensor"
version = "0.1.0"
edition = "2021"

[features]
default = ["alloc"]
alloc = []    # Включает Vec, String и другие
std = []      # Включает полный std, подразумевает alloc

[dependencies]
# Применяем крейты, совместимые с no_std
serde = { version = "1.0", default-features = false, features = ["derive"] }
# ↑ default-features = false убирает зависимость от std
```

> **Важный приём с крейтами:** многие популярные крейты (serde, log, rand, embedded-hal) поддерживают `no_std` через `default-features = false`. Всегда проверяйте, требует ли зависимость `std`, прежде чем применять её в контексте `no_std`. Некоторые крейты, например `regex`, требуют хотя бы `alloc` и не работают в средах только с `core`.

### Свои обработчики паники и аллокаторы

В двоичных файлах `#![no_std]`, а не в библиотеках, нужен обработчик паники, а при выделении памяти ещё и глобальный аллокатор:

```rust
// src/main.rs: двоичный файл no_std, например диагностика UEFI
#![no_std]
#![no_main]

extern crate alloc;

use core::panic::PanicInfo;

// Обязательно: что делать при панике. Разматывания стека нет.
#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    // Во встраиваемой системе: мигаем светодиодом, пишем в UART, зависаем.
    // В UEFI: пишем в консоль, останавливаемся.
    // Минимальный вариант: бесконечный цикл.
    loop {
        core::hint::spin_loop();
    }
}

// Обязательно при применении alloc: нужен глобальный аллокатор
use alloc::alloc::{GlobalAlloc, Layout};

struct BumpAllocator {
    // Простой аллокатор для встраиваемых систем и UEFI.
    // На практике применяйте крейт linked_list_allocator или embedded-alloc.
}

// ВНИМАНИЕ: это нерабочая заготовка. Вызов alloc() вернёт null,
// что сразу даёт неопределённое поведение: контракт глобального
// аллокатора требует ненулевой указатель для выделений ненулевого
// размера. В рабочем коде применяйте готовый аллокатор:
//   - embedded-alloc для встраиваемых целей
//   - linked_list_allocator для UEFI и ядер ОС
//   - talc для общих задач no_std
unsafe impl GlobalAlloc for BumpAllocator {
    /// # Безопасность
    /// Размер в Layout должен быть ненулевым.
    /// Возвращает null: заготовка, программа упадёт.
    unsafe fn alloc(&self, _layout: Layout) -> *mut u8 {
        // ЗАГОТОВКА: программа упадёт. Замените настоящим выделением.
        core::ptr::null_mut()
    }
    /// # Безопасность
    /// `_ptr` должен быть получен из `alloc` с совместимым Layout.
    unsafe fn dealloc(&self, _ptr: *mut u8, _layout: Layout) {
        // Для bump-аллокатора ничего не делаем
    }
}

#[global_allocator]
static ALLOCATOR: BumpAllocator = BumpAllocator {};

// Точка входа зависит от платформы, это не fn main.
// Для UEFI: #[entry] или efi_main.
// Для встраиваемых систем: #[cortex_m_rt::entry].
```

### Тестирование кода `no_std`

Тесты идут на хост-машине, где есть `std`. Приём простой: библиотека написана как `no_std`, а средства запуска тестов применяют `std`:

```rust
// В src/lib.rs крейта указано #![no_std].
// Тесты при этом идут под std автоматически.

#[cfg(test)]
mod tests {
    use super::*;
    // Здесь доступен std: println!, assert! и Vec работают

    #[test]
    fn test_temperature_conversion() {
        let temp = Temperature::from_raw(800); // 50,0 °C
        assert_eq!(temp.millidegrees_c(), 50000);
        assert!((temp.degrees_c() - 50.0).abs() < 0.01);
    }

    #[test]
    fn test_format_into_buffer() {
        let temp = Temperature::from_raw(800);
        let mut buf = [0u8; 32];
        let len = format_temp_into(&temp, &mut buf);
        let s = core::str::from_utf8(&buf[..len]).unwrap();
        assert_eq!(s, "50.000°C");
    }
}
```

**Тестирование на целевой платформе**, когда `std` недоступен совсем:

```bash
# Для тестов на устройстве применяйте defmt-test: встраиваемые системы ARM.
# Для целей UEFI применяйте uefi-test-runner.
# Для тестов других архитектур без оборудования применяйте QEMU.

# Тесты библиотеки no_std на хост-машине: работают всегда
cargo test --lib

# Проверяем компиляцию no_std для цели без ОС
cargo check --target thumbv7em-none-eabihf  # ARM Cortex-M
cargo check --target riscv32imac-unknown-none-elf  # RISC-V
```

### Схема выбора `no_std`

```mermaid
flowchart TD
    START["Нужна ли коду<br/>стандартная библиотека?"] --> NEED_FS{"Нужны файлы,<br/>сеть, потоки?"}
    NEED_FS -->|"Да"| USE_STD["Применяйте std:<br/>обычное приложение"]
    NEED_FS -->|"Нет"| NEED_HEAP{"Нужна память в куче?<br/>Vec, String, Box"}
    NEED_HEAP -->|"Да"| USE_ALLOC["#![no_std]<br/>extern crate alloc"]
    NEED_HEAP -->|"Нет"| USE_CORE["#![no_std]<br/>только core"]

    USE_ALLOC --> VERIFY["cargo-hack<br/>--each-feature"]
    USE_CORE --> VERIFY
    USE_STD --> VERIFY
    VERIFY --> TARGET{"У цели есть ОС?"}
    TARGET -->|"Да"| HOST_TEST["cargo test --lib<br/>обычное тестирование"]
    TARGET -->|"Нет"| CROSS_TEST["QEMU или defmt-test<br/>тесты на устройстве"]

    style USE_STD fill:#91e5a3,color:#000
    style USE_ALLOC fill:#ffd43b,color:#000
    style USE_CORE fill:#ff6b6b,color:#000
```

### 🏋️ Упражнения

#### 🟡 Упражнение 1: проверка комбинаций возможностей

Установите `cargo-hack` и запустите `cargo hack check --each-feature --workspace` на проекте с несколькими возможностями. Найдёт ли он сломанные комбинации?

<details>
<summary>Решение</summary>

```bash
cargo install cargo-hack

# Проверяем каждую возможность отдельно
cargo hack check --each-feature --workspace --no-dev-deps

# Если комбинация не проходит:
# error[E0433]: failed to resolve: use of undeclared crate or module `std`
# Значит, у включения возможности нет защиты #[cfg]

# Проверяем все возможности, ни одной и каждую отдельно
cargo hack check --each-feature --workspace
cargo check --workspace --all-features
cargo check --workspace --no-default-features
```
</details>

#### 🔴 Упражнение 2: постройте библиотеку `no_std`

Создайте крейт-библиотеку, которая компилируется с `#![no_std]`. Реализуйте простой кольцевой буфер в стеке. Проверьте компиляцию для цели `thumbv7em-none-eabihf` (ARM Cortex-M).

<details>
<summary>Решение</summary>

```rust
// lib.rs
#![no_std]

pub struct RingBuffer<const N: usize> {
    data: [u8; N],
    head: usize,
    len: usize,
}

impl<const N: usize> RingBuffer<N> {
    pub const fn new() -> Self {
        Self { data: [0; N], head: 0, len: 0 }
    }

    pub fn push(&mut self, byte: u8) -> bool {
        if self.len == N { return false; }
        let idx = (self.head + self.len) % N;
        self.data[idx] = byte;
        self.len += 1;
        true
    }

    pub fn pop(&mut self) -> Option<u8> {
        if self.len == 0 { return None; }
        let byte = self.data[self.head];
        self.head = (self.head + 1) % N;
        self.len -= 1;
        Some(byte)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn push_pop() {
        let mut rb = RingBuffer::<4>::new();
        assert!(rb.push(1));
        assert!(rb.push(2));
        assert_eq!(rb.pop(), Some(1));
        assert_eq!(rb.pop(), Some(2));
        assert_eq!(rb.pop(), None);
    }
}
```

```bash
rustup target add thumbv7em-none-eabihf
cargo check --target thumbv7em-none-eabihf
# ✅ Компилируется для ARM без ОС
```
</details>

### Главное

- `cargo-hack --each-feature` нужен любому крейту с условной компиляцией. Запускайте его в CI
- Слои `core`, `alloc` и `std` добавляют возможности ценой требований к среде
- Двоичным файлам `no_std` нужны свои обработчик паники и аллокатор
- Тестируйте библиотеки `no_std` на хост-машине через `cargo test --lib`: оборудование не нужно
- `--feature-powerset` применяйте только для основных библиотек с менее чем 8 возможностями: число комбинаций равно $2^n$

---
