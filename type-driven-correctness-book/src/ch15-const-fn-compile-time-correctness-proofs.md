# Const fn: доказательства корректности при компиляции 🟠

> **Что вы изучите:** как `const fn` и `assert!` превращают компилятор в средство доказательства. Он проверяет карты памяти SRAM, расположение регистров, кадры протоколов, маски битовых полей, деревья тактирования и таблицы поиска при компиляции, без затрат при работе.
>
> **Связанные главы:** [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах полномочий, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) об анализе размерностей, [глава 9](ch09-phantom-types-for-resource-tracking.md) о фантомных типах

## Проблема: карты памяти, которые лгут

В программировании встроенных систем карты памяти лежат в основе всего: они задают, где
живут загрузчик, прошивка, разделы данных и стек. Ошибка в границе приводит к тому, что
две подсистемы молча портят друг друга. В C такие карты обычно задают константами
`#define`, между которыми нет структурной связи:

```c
/* Карта SRAM STM32F4: 256 КБ по адресу 0x20000000 */
#define SRAM_BASE       0x20000000
#define SRAM_SIZE       (256 * 1024)

#define BOOT_BASE       0x20000000
#define BOOT_SIZE       (16 * 1024)

#define FW_BASE         0x20004000
#define FW_SIZE         (128 * 1024)

#define DATA_BASE       0x20024000
#define DATA_SIZE       (80 * 1024)     /* Кто-то поднял с 64 КБ до 80 КБ */

#define STACK_BASE      0x20038000
#define STACK_SIZE      (48 * 1024)     /* 0x20038000 + 48 КБ = 0x20044000, за концом SRAM! */
```

Ошибка: `16 + 128 + 80 + 48 = 272` КБ, а в SRAM только 256 КБ. Стек выходит за конец
физической памяти на 16 КБ. Ни предупреждения компилятора, ни ошибки компоновки,
ни проверки при работе: только молчаливая порча, когда стек дорастает до
неотображённого пространства.

**Все такие отказы обнаруживаются после выпуска**. Часто это загадочное падение
под большой нагрузкой на стек через недели после изменения размера раздела данных.

## Const fn: компилятор как средство доказательства

Функции `const fn` в Rust могут выполняться при компиляции. Если такая функция
паникует при вычислении константы, паника становится **ошибкой компиляции**.
Вместе с `assert!` это превращает компилятор в средство доказательства ваших инвариантов:

```rust
pub const fn checked_add(a: u32, b: u32) -> u32 {
    let sum = a as u64 + b as u64;
    assert!(sum <= u32::MAX as u64, "overflow");
    sum as u32
}

// ✅ Компилируется: 100 + 200 помещается в u32
const X: u32 = checked_add(100, 200);

// ❌ Ошибка компиляции: "overflow"
// const Y: u32 = checked_add(u32::MAX, 1);

fn main() {
    println!("{X}");
}
```

> **Главная мысль:** `const fn` и `assert!` дают обязательство доказательства.
> Каждое утверждение — теорема, которую компилятор обязан проверить. Если
> доказательство не проходит, программа не компилируется. Набор тестов не нужен,
> рецензент не нужен: проверяет сам компилятор.

## Проверенная карта памяти SRAM

### Тип области

`Region` описывает непрерывный блок памяти. Его конструктор — `const fn`,
проверяющий базовую корректность:

```rust
#[derive(Debug, Clone, Copy)]
pub struct Region {
    pub base: u32,
    pub size: u32,
}

impl Region {
    /// Создаёт область. Паникует при компиляции, если инварианты нарушены.
    pub const fn new(base: u32, size: u32) -> Self {
        assert!(size > 0, "region size must be non-zero");
        assert!(
            base as u64 + size as u64 <= u32::MAX as u64,
            "region overflows 32-bit address space"
        );
        Self { base, size }
    }

    pub const fn end(&self) -> u32 {
        self.base + self.size
    }

    /// Истина, если `inner` целиком помещается в `self`.
    pub const fn contains(&self, inner: &Region) -> bool {
        inner.base >= self.base && inner.end() <= self.end()
    }

    /// Истина, если области имеют общие адреса.
    pub const fn overlaps(&self, other: &Region) -> bool {
        self.base < other.end() && other.base < self.end()
    }

    /// Истина, если `addr` попадает в эту область.
    pub const fn contains_addr(&self, addr: u32) -> bool {
        addr >= self.base && addr < self.end()
    }
}

// Любая Region создаётся корректной: некорректную построить нельзя
const R: Region = Region::new(0x2000_0000, 1024);

fn main() {
    println!("Region: {:#010X}..{:#010X}", R.base, R.end());
}
```

### Проверенная карта памяти

Теперь соберём области в полную карту SRAM. Конструктор доказывает шесть инвариантов
непересечения и четыре инварианта вложенности, всё при компиляции:

```rust
# #[derive(Debug, Clone, Copy)]
# pub struct Region { pub base: u32, pub size: u32 }
# impl Region {
#     pub const fn new(base: u32, size: u32) -> Self {
#         assert!(size > 0, "region size must be non-zero");
#         assert!(base as u64 + size as u64 <= u32::MAX as u64, "overflow");
#         Self { base, size }
#     }
#     pub const fn end(&self) -> u32 { self.base + self.size }
#     pub const fn contains(&self, inner: &Region) -> bool {
#         inner.base >= self.base && inner.end() <= self.end()
#     }
#     pub const fn overlaps(&self, other: &Region) -> bool {
#         self.base < other.end() && other.base < self.end()
#     }
# }
pub struct SramMap {
    pub total:      Region,
    pub bootloader: Region,
    pub firmware:   Region,
    pub data:       Region,
    pub stack:      Region,
}

impl SramMap {
    pub const fn verified(
        total: Region,
        bootloader: Region,
        firmware: Region,
        data: Region,
        stack: Region,
    ) -> Self {
        // ── Вложенность: каждая подобласть помещается в общую SRAM ──
        assert!(total.contains(&bootloader), "bootloader exceeds SRAM");
        assert!(total.contains(&firmware),   "firmware exceeds SRAM");
        assert!(total.contains(&data),       "data section exceeds SRAM");
        assert!(total.contains(&stack),      "stack exceeds SRAM");

        // ── Непересечение: никакая пара подобластей не делит адрес ──
        assert!(!bootloader.overlaps(&firmware), "bootloader/firmware overlap");
        assert!(!bootloader.overlaps(&data),     "bootloader/data overlap");
        assert!(!bootloader.overlaps(&stack),    "bootloader/stack overlap");
        assert!(!firmware.overlaps(&data),       "firmware/data overlap");
        assert!(!firmware.overlaps(&stack),      "firmware/stack overlap");
        assert!(!data.overlaps(&stack),          "data/stack overlap");

        Self { total, bootloader, firmware, data, stack }
    }
}

// ✅ Все 10 инвариантов проверены при компиляции, без затрат при работе
const SRAM: SramMap = SramMap::verified(
    Region::new(0x2000_0000, 256 * 1024),   // всего SRAM 256 КБ
    Region::new(0x2000_0000,  16 * 1024),   // загрузчик: 16 КБ
    Region::new(0x2000_4000, 128 * 1024),   // прошивка: 128 КБ
    Region::new(0x2002_4000,  64 * 1024),   // данные:    64 КБ
    Region::new(0x2003_4000,  48 * 1024),   // стек:      48 КБ
);

fn main() {
    println!("SRAM:  {:#010X} — {} KB", SRAM.total.base, SRAM.total.size / 1024);
    println!("Boot:  {:#010X} — {} KB", SRAM.bootloader.base, SRAM.bootloader.size / 1024);
    println!("FW:    {:#010X} — {} KB", SRAM.firmware.base, SRAM.firmware.size / 1024);
    println!("Data:  {:#010X} — {} KB", SRAM.data.base, SRAM.data.size / 1024);
    println!("Stack: {:#010X} — {} KB", SRAM.stack.base, SRAM.stack.size / 1024);
}
```

Десять проверок при компиляции, ноль инструкций при работе. В файле остаются только
проверенные константы.

### Как сломать карту

Предположим, кто-то увеличил раздел данных с 64 КБ до 80 КБ и не поправил остальное:

```rust,ignore
// ❌ Не компилируется
const BAD_SRAM: SramMap = SramMap::verified(
    Region::new(0x2000_0000, 256 * 1024),
    Region::new(0x2000_0000,  16 * 1024),
    Region::new(0x2000_4000, 128 * 1024),
    Region::new(0x2002_4000,  80 * 1024),   // 80 КБ: на 16 КБ больше
    Region::new(0x2003_8000,  48 * 1024),   // стек сдвинут за конец SRAM
);
```

Компилятор сообщит:

```text
error[E0080]: evaluation of constant value failed
  --> src/main.rs:38:9
   |
38 |         assert!(total.contains(&stack), "stack exceeds SRAM");
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |         the evaluated program panicked at 'stack exceeds SRAM'
```

> **Ошибка, которая стала бы загадочным отказом в эксплуатации, теперь ошибка
> компиляции.** Модульный тест не нужен, рецензент не нужен: компилятор доказывает
> невозможность. Сравните с C: та же ошибка уходит в выпуск молча и всплывает
> порчей стека через месяцы.

## Управление доступом фантомными типами

Соедините проверку `const fn` с правами доступа на фантомных типах
([глава 9](ch09-phantom-types-for-resource-tracking.md)), чтобы ограничить чтение
и запись на уровне типов:

```rust
use std::marker::PhantomData;

pub struct ReadOnly;
pub struct ReadWrite;

pub struct TypedRegion<Access> {
    base: u32,
    size: u32,
    _access: PhantomData<Access>,
}

impl<A> TypedRegion<A> {
    pub const fn new(base: u32, size: u32) -> Self {
        assert!(size > 0, "region size must be non-zero");
        Self { base, size, _access: PhantomData }
    }
}

// Чтение доступно при любом уровне доступа
fn read_word<A>(region: &TypedRegion<A>, offset: u32) -> u32 {
    assert!(offset + 4 <= region.size, "read out of bounds");
    // В настоящей прошивке:
    // unsafe { core::ptr::read_volatile((region.base + offset) as *const u32) }
    0 // заглушка
}

// Запись требует ReadWrite: сигнатура функции это и обеспечивает
fn write_word(region: &TypedRegion<ReadWrite>, offset: u32, value: u32) {
    assert!(offset + 4 <= region.size, "write out of bounds");
    // В настоящей прошивке: unsafe { core::ptr::write_volatile(...) }
    let _ = value; // заглушка
}

const BOOTLOADER: TypedRegion<ReadOnly>  = TypedRegion::new(0x2000_0000, 16 * 1024);
const DATA:       TypedRegion<ReadWrite> = TypedRegion::new(0x2002_4000, 64 * 1024);

fn main() {
    read_word(&BOOTLOADER, 0);      // ✅ чтение области только для чтения
    read_word(&DATA, 0);            // ✅ чтение области чтения и записи
    write_word(&DATA, 0, 42);       // ✅ запись в область чтения и записи
    // write_word(&BOOTLOADER, 0, 42); // ❌ Ошибка: нужен ReadWrite, получен ReadOnly
}
```

Область загрузчика физически доступна для записи, это обычная SRAM, но система типов
не даёт записать в неё случайно. Различие между **возможностью оборудования** и
**разрешением программы** и есть correct-by-construction.

## Провенанс указателя: доказательство принадлежности области

Дальше можно создавать проверенные адреса: значения, статически доказанные как
принадлежащие конкретной области:

```rust
# #[derive(Debug, Clone, Copy)]
# pub struct Region { pub base: u32, pub size: u32 }
# impl Region {
#     pub const fn new(base: u32, size: u32) -> Self {
#         assert!(size > 0);
#         assert!(base as u64 + size as u64 <= u32::MAX as u64);
#         Self { base, size }
#     }
#     pub const fn end(&self) -> u32 { self.base + self.size }
#     pub const fn contains_addr(&self, addr: u32) -> bool {
#         addr >= self.base && addr < self.end()
#     }
# }
/// Адрес, доказанный при компиляции как лежащий внутри области.
pub struct VerifiedAddr {
    addr: u32, // закрытое поле: создать можно только проверенным конструктором
}

impl VerifiedAddr {
    /// Паникует при компиляции, если `addr` вне `region`.
    pub const fn new(region: &Region, addr: u32) -> Self {
        assert!(region.contains_addr(addr), "address outside region");
        Self { addr }
    }

    pub const fn raw(&self) -> u32 {
        self.addr
    }
}

const DATA: Region = Region::new(0x2002_4000, 64 * 1024);

// ✅ При компиляции доказано, что адрес внутри области данных
const STATUS_WORD: VerifiedAddr = VerifiedAddr::new(&DATA, 0x2002_4000);
const CONFIG_WORD: VerifiedAddr = VerifiedAddr::new(&DATA, 0x2002_5000);

// ❌ Не скомпилируется: адрес в области загрузчика, а не данных
// const BAD_ADDR: VerifiedAddr = VerifiedAddr::new(&DATA, 0x2000_0000);

fn main() {
    println!("Status register at {:#010X}", STATUS_WORD.raw());
    println!("Config register at {:#010X}", CONFIG_WORD.raw());
}
```

**Провенанс устанавливается при компиляции**: проверка границ при работе не нужна.
Конструктор закрыт, поэтому `VerifiedAddr` существует только если компилятор доказал
его корректность.

## За пределами карт памяти

Приём доказательства через `const fn` работает везде, где есть **значения, известные
при компиляции, со структурными инвариантами**. Карта SRAM выше доказывала свойства
*между областями*: вложенность и непересечение. Тот же приём масштабируется на всё более
мелкие домены:

```mermaid
flowchart TD
    subgraph coarse["Крупный уровень"]
        MEM["Карты памяти<br/>области не пересекаются"]
        REG["Карты регистров<br/>смещения выровнены и не пересекаются"]
    end

    subgraph fine["Мелкий уровень"]
        BIT["Битовые поля<br/>маски не пересекаются внутри регистра"]
        FRAME["Кадры протоколов<br/>поля идут подряд, сумма не больше предела"]
    end

    subgraph derived["Цепочки производных значений"]
        PLL["Деревья тактирования и ФАПЧ<br/>каждая промежуточная частота в допуске"]
        LUT["Таблицы поиска<br/>вычислены и проверены при компиляции"]
    end

    MEM --> REG --> BIT
    MEM --> FRAME
    REG --> PLL
    PLL --> LUT

    style MEM fill:#c8e6c9,color:#000
    style REG fill:#c8e6c9,color:#000
    style BIT fill:#e1f5fe,color:#000
    style FRAME fill:#e1f5fe,color:#000
    style PLL fill:#fff3e0,color:#000
    style LUT fill:#fff3e0,color:#000
```

Каждый раздел ниже следует одному образцу: тип с конструктором `const fn`, кодирующим
инварианты, и проверка через `const _: () = { ... }` или привязку `const`.

### Карты регистров

Блоки регистров оборудования имеют фиксированные смещения и ширину. Неверное
выравнивание или пересечение регистров всегда ошибка:

```rust
#[derive(Debug, Clone, Copy)]
pub struct Register {
    pub offset: u32,
    pub width: u32,
}

impl Register {
    pub const fn new(offset: u32, width: u32) -> Self {
        assert!(
            width == 1 || width == 2 || width == 4,
            "register width must be 1, 2, or 4 bytes"
        );
        assert!(offset % width == 0, "register must be naturally aligned");
        Self { offset, width }
    }

    pub const fn end(&self) -> u32 {
        self.offset + self.width
    }
}

const fn disjoint(a: &Register, b: &Register) -> bool {
    a.end() <= b.offset || b.end() <= a.offset
}

// Регистры периферии UART
const DATA:   Register = Register::new(0x00, 4);
const STATUS: Register = Register::new(0x04, 4);
const CTRL:   Register = Register::new(0x08, 4);
const BAUD:   Register = Register::new(0x0C, 4);

// Доказательство при компиляции: регистры не пересекаются
const _: () = {
    assert!(disjoint(&DATA,   &STATUS));
    assert!(disjoint(&DATA,   &CTRL));
    assert!(disjoint(&DATA,   &BAUD));
    assert!(disjoint(&STATUS, &CTRL));
    assert!(disjoint(&STATUS, &BAUD));
    assert!(disjoint(&CTRL,   &BAUD));
};

fn main() {
    println!("UART DATA:   offset={:#04X}, width={}", DATA.offset, DATA.width);
    println!("UART STATUS: offset={:#04X}, width={}", STATUS.offset, STATUS.width);
}
```

Обратите внимание на идиому `const _: () = { ... };`: безымянная константа, единственная
цель которой — выполнить проверки при компиляции. Если хоть одно утверждение не пройдёт,
константу не вычислить и компиляция остановится.

#### Малое упражнение: блок регистров SPI

Даны регистры контроллера SPI. Добавьте утверждения `const fn`, доказывающие:
1. Каждый регистр выровнен естественно: `offset % width == 0`
2. Никакие два регистра не пересекаются
3. Все регистры помещаются в блок из 64 байт

<details>
<summary>Подсказка</summary>

Повторите функции `Register` и `disjoint` из примера UART выше. Задайте три или четыре
значения `const Register`. Например, `CTRL` по смещению 0x00 шириной 4 и `STATUS` по 0x04
шириной 4. Добавьте `TX_DATA` по 0x08 шириной 1 и `RX_DATA` по 0x0C шириной 1. Докажите три
свойства.

</details>

### Раскладка кадров протокола

У кадров сетевых и шинных протоколов поля стоят по заданным смещениям. Метод `then()`
делает непрерывность структурной: пропуски и наложения невозможны по построению:

```rust
#[derive(Debug, Clone, Copy)]
pub struct Field {
    pub offset: usize,
    pub size: usize,
}

impl Field {
    pub const fn new(offset: usize, size: usize) -> Self {
        assert!(size > 0, "field size must be non-zero");
        Self { offset, size }
    }

    pub const fn end(&self) -> usize {
        self.offset + self.size
    }

    /// Создаёт следующее поле сразу за этим.
    pub const fn then(&self, size: usize) -> Field {
        Field::new(self.end(), size)
    }
}

const MAX_FRAME: usize = 256;

const HEADER:  Field = Field::new(0, 4);
const SEQ_NUM: Field = HEADER.then(2);
const PAYLOAD: Field = SEQ_NUM.then(246);
const CRC:     Field = PAYLOAD.then(4);

// Доказательство при компиляции: кадр помещается в максимальный размер
const _: () = assert!(CRC.end() <= MAX_FRAME, "frame exceeds maximum size");

fn main() {
    println!("Header:  [{}..{})", HEADER.offset, HEADER.end());
    println!("SeqNum:  [{}..{})", SEQ_NUM.offset, SEQ_NUM.end());
    println!("Payload: [{}..{})", PAYLOAD.offset, PAYLOAD.end());
    println!("CRC:     [{}..{})", CRC.offset, CRC.end());
    println!("Total:   {}/{} bytes", CRC.end(), MAX_FRAME);
}
```

Поля идут подряд по построению: каждое начинается там, где закончилось предыдущее.
Последнее утверждение доказывает, что кадр помещается в максимальный размер протокола.

### Встроенные блоки const для проверки обобщённых параметров

Начиная с Rust 1.79 блоки `const { ... }` проверяют константные обобщённые параметры
в месте применения. Это удобно для ограничений на размер буфера DMA и требований
выравнивания:

```rust,ignore
fn dma_transfer<const N: usize>(buf: &[u8; N]) {
    const { assert!(N % 4 == 0, "DMA buffer must be 4-byte aligned in size") };
    const { assert!(N <= 65536, "DMA transfer exceeds maximum size") };
    // ... запускаем передачу ...
}

dma_transfer(&[0u8; 1024]);   // ✅ 1024 делится на 4 и не больше 65536
// dma_transfer(&[0u8; 1023]); // ❌ Ошибка компиляции: размер не кратен 4
```

Утверждения вычисляются при мономорфизации функции: каждое место вызова со своим `N`
получает собственную проверку при компиляции.

### Битовые поля внутри регистра

Карты регистров доказывают, что регистры не пересекаются **друг с другом**. А что с битами
**внутри одного регистра**? В управляющих регистрах несколько полей упакованы в одно слово.
Если два поля занимают одну позицию, чтение и запись молча портят друг друга. В C это
обычно ловит или не ловит ручная проверка констант масок.

`const fn` может доказать, что пара маски и сдвига каждого поля не пересекается с остальными
полями того же регистра:

```rust
#[derive(Debug, Clone, Copy)]
pub struct BitField {
    pub mask: u32,
    pub shift: u8,
}

impl BitField {
    pub const fn new(shift: u8, width: u8) -> Self {
        assert!(width > 0, "bit field width must be non-zero");
        assert!(shift as u32 + width as u32 <= 32, "bit field exceeds 32-bit register");
        // Строим маску: `width` единиц начиная с бита `shift`
        let mask = ((1u64 << width as u64) - 1) as u32;
        Self { mask: mask << shift as u32, shift }
    }

    pub const fn positioned_mask(&self) -> u32 {
        self.mask
    }

    pub const fn encode(&self, value: u32) -> u32 {
        assert!(value & !( self.mask >> self.shift as u32 ) == 0, "value exceeds field width");
        value << self.shift as u32
    }
}

const fn fields_disjoint(a: &BitField, b: &BitField) -> bool {
    a.positioned_mask() & b.positioned_mask() == 0
}

// Поля управляющего регистра SPI: enable[0], mode[1:2], clock_div[4:7], irq_en[8]
const SPI_EN:     BitField = BitField::new(0, 1);   // бит 0
const SPI_MODE:   BitField = BitField::new(1, 2);   // биты 1–2
const SPI_CLKDIV: BitField = BitField::new(4, 4);   // биты 4–7
const SPI_IRQ:    BitField = BitField::new(8, 1);   // бит 8

// Доказательство при компиляции: поля не делят позиции битов
const _: () = {
    assert!(fields_disjoint(&SPI_EN,   &SPI_MODE));
    assert!(fields_disjoint(&SPI_EN,   &SPI_CLKDIV));
    assert!(fields_disjoint(&SPI_EN,   &SPI_IRQ));
    assert!(fields_disjoint(&SPI_MODE, &SPI_CLKDIV));
    assert!(fields_disjoint(&SPI_MODE, &SPI_IRQ));
    assert!(fields_disjoint(&SPI_CLKDIV, &SPI_IRQ));
};

fn main() {
    let ctrl = SPI_EN.encode(1)
             | SPI_MODE.encode(0b10)
             | SPI_CLKDIV.encode(0b0110)
             | SPI_IRQ.encode(1);
    println!("SPI_CTRL = {:#010b} ({:#06X})", ctrl, ctrl);
}
```

Это дополняет приём карт регистров: карты доказывают непересечение *между регистрами*,
а битовые поля — *внутри регистра*. Вместе они покрывают всё от блока регистров
до отдельных битов.

### Дерево тактирования и настройка ФАПЧ

Микроконтроллеры получают частоты периферии через цепочки умножителей и делителей.
ФАПЧ даёт `f_vco = f_in × N / M`, и частота генератора, управляемого напряжением (ГУН),
обязана оставаться в диапазоне, заданном оборудованием. Ошибка в любом параметре
для конкретной платы даёт мусорные тактовые сигналы или отказ захвата. Эти ограничения
идеальны для `const fn`:

```rust
#[derive(Debug, Clone, Copy)]
pub struct PllConfig {
    pub input_khz: u32,     // внешний генератор
    pub m: u32,             // делитель входа
    pub n: u32,             // умножитель ГУН
    pub p: u32,             // делитель системной частоты
}

impl PllConfig {
    pub const fn verified(input_khz: u32, m: u32, n: u32, p: u32) -> Self {
        // Делитель входа даёт частоту на входе ФАПЧ
        let pll_input = input_khz / m;
        assert!(pll_input >= 1_000 && pll_input <= 2_000,
            "PLL input must be 1–2 MHz");

        // Частота ГУН должна быть в пределах оборудования
        let vco = pll_input as u64 * n as u64;
        assert!(vco >= 192_000 && vco <= 432_000,
            "VCO must be 192–432 MHz");

        // Делитель системной частоты должен быть чётным (ограничение оборудования)
        assert!(p == 2 || p == 4 || p == 6 || p == 8,
            "P must be 2, 4, 6, or 8");

        // Итоговая системная частота
        let sysclk = vco / p as u64;
        assert!(sysclk <= 168_000,
            "system clock exceeds 168 MHz maximum");

        Self { input_khz, m, n, p }
    }

    pub const fn vco_khz(&self) -> u32 {
        (self.input_khz / self.m) * self.n
    }

    pub const fn sysclk_khz(&self) -> u32 {
        self.vco_khz() / self.p
    }
}

// STM32F4 с кварцем HSE 8 МГц даёт системную частоту 168 МГц
const PLL: PllConfig = PllConfig::verified(8_000, 8, 336, 2);

// ❌ Не скомпилируется: ГУН на 480 МГц выходит за предел 432 МГц
// const BAD: PllConfig = PllConfig::verified(8_000, 8, 480, 2);

fn main() {
    println!("VCO:    {} MHz", PLL.vco_khz() / 1_000);
    println!("SYSCLK: {} MHz", PLL.sysclk_khz() / 1_000);
}
```

Если раскомментировать константу `BAD`, ошибка компиляции покажет нарушенное ограничение:

```text
error[E0080]: evaluation of constant value failed
  --> src/main.rs:18:9
   |
18 |         assert!(vco >= 192_000 && vco <= 432_000,
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |         the evaluated program panicked at 'VCO must be 192–432 MHz'
```

Компилятор ловит нарушение в **середине** цепочки вычислений, а не в конце. Если бы
нарушился предел системной частоты, `sysclk > 168 МГц`, сообщение указало бы на то
утверждение.

> **Цепочка ограничений на производные значения превращает один `const fn`
> в многошаговое доказательство.** Каждое промежуточное значение имеет свой диапазон,
> заданный оборудованием. Изменение одного параметра, например замена кварца на 25 МГц,
> сразу выявляет любое нарушение дальше по цепочке.

**Цепочки ограничений на производные значения**: частота ГУН зависит от `input / m × n`,
а системная частота от `vco / p`. У каждого промежуточного значения свой диапазон из
документации оборудования. Один `const fn` проверяет всю цепочку, поэтому смена одного
параметра сразу показывает нарушение.

### Таблицы поиска при компиляции

`const fn` может вычислить целые таблицы поиска при компиляции и разместить их
в `.rodata` без затрат на запуск. Это особенно полезно для таблиц CRC, тригонометрии,
таблиц кодирования и кодов исправления ошибок, то есть везде, где обычно нужен
скрипт сборки или генерация кода:

```rust
const fn crc32_table() -> [u32; 256] {
    let mut table = [0u32; 256];
    let mut i: usize = 0;
    while i < 256 {
        let mut crc = i as u32;
        let mut j = 0;
        while j < 8 {
            if crc & 1 != 0 {
                crc = (crc >> 1) ^ 0xEDB8_8320; // стандартный полином CRC-32
            } else {
                crc >>= 1;
            }
            j += 1;
        }
        table[i] = crc;
        i += 1;
    }
    table
}

/// Полная таблица CRC-32: вычислена при компиляции, лежит в .rodata
const CRC32_TABLE: [u32; 256] = crc32_table();

/// Считает CRC-32 по срезу байтов при работе, используя готовую таблицу.
fn crc32(data: &[u8]) -> u32 {
    let mut crc: u32 = !0;
    for &byte in data {
        let index = ((crc ^ byte as u32) & 0xFF) as usize;
        crc = (crc >> 8) ^ CRC32_TABLE[index];
    }
    !crc
}

// Быстрая проверка: известное значение CRC-32 для строки "123456789"
const _: () = {
    // Проверяем одну запись таблицы при компиляции
    assert!(CRC32_TABLE[0] == 0x0000_0000);
    assert!(CRC32_TABLE[1] == 0x7707_3096);
};

fn main() {
    let check = crc32(b"123456789");
    // Известное значение CRC-32 для "123456789" равно 0xCBF43926
    assert_eq!(check, 0xCBF4_3926);
    println!("CRC-32 of '123456789' = {:#010X} ✓", check);
    println!("Table size: {} entries × 4 bytes = {} bytes in .rodata",
        CRC32_TABLE.len(), CRC32_TABLE.len() * 4);
}
```

Функция `crc32_table()` целиком выполняется при компиляции. Полученная таблица на 1 КБ
попадает в раздел только для чтения, без выделения памяти, без кода инициализации,
без затрат на запуск. Сравните с подходом на C через генератор кода или вычисление
таблицы при запуске. Версия на Rust доказанно корректна, потому что утверждения `const _`
проверяют известные значения, и доказанно полна: если функция не сможет построить
годную таблицу, компилятор отклонит программу.

## Когда нужны доказательства через const fn

| Сценарий | Рекомендация |
|----------|:---:|
| Карты памяти, смещения регистров, таблицы разделов | ✅ Всегда |
| Раскладка кадров протокола с фиксированными полями | ✅ Всегда |
| Маски битовых полей внутри регистра | ✅ Всегда |
| Дерево тактирования и цепочки параметров ФАПЧ | ✅ Всегда |
| Таблицы поиска: CRC, тригонометрия, кодирование | ✅ Всегда, без затрат на запуск |
| Константы со связями между значениями: непересечение, сумма не больше предела | ✅ Всегда |
| Значения конфигурации с ограничениями предметной области | ✅ Когда значения известны при компиляции |
| Значения из ввода пользователя или файлов | ❌ Нужна проверка при работе |
| Сильно динамические структуры: деревья, графы | ❌ Нужно тестирование свойств |
| Проверка диапазона одного значения | ⚠️ Лучше newtype и `From`, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) |

### Затраты

| Что | Затраты при работе |
|------|:------:|
| Утверждения в `const fn`: `assert!`, `panic!` | Только при компиляции, 0 инструкций |
| Блоки проверки `const _: () = { ... }` | Только при компиляции, в файл не попадают |
| Структуры `Region`, `Register`, `Field` | Обычные данные, та же раскладка, что у целых |
| Встроенная проверка `const { }` обобщённых параметров | Мономорфизация при компиляции, 0 затрат |
| Таблицы поиска, `crc32_table()` | Вычислены при компиляции, лежат в `.rodata` |
| Маркеры доступа на фантомных типах, `TypedRegion<RW>` | Нулевого размера, удаляются оптимизатором |

В каждой строке **затрат при работе нет**: доказательства существуют только при компиляции.
В готовом файле остаются проверенные константы и таблицы поиска без кода проверок.

## Упражнение: карта разделов флеш-памяти

Спроектируйте проверенную карту разделов для NOR-флеш на 1 МБ с началом по адресу
`0x0800_0000`. Требования:

1. Четыре раздела: загрузчик 64 КБ, приложение 640 КБ, конфигурация 64 КБ, область подготовки обновления 256 КБ
2. Каждый раздел выровнен по 4 КБ, это гранулярность стирания флеш: и начало, и размер кратны 4096
3. Разделы не пересекаются
4. Все разделы помещаются во флеш
5. Добавьте `const fn total_used()`, возвращающую сумму размеров разделов, и докажите, что она равна 1 МБ

<details>
<summary>Решение</summary>

```rust
#[derive(Debug, Clone, Copy)]
pub struct FlashRegion {
    pub base: u32,
    pub size: u32,
}

impl FlashRegion {
    pub const fn new(base: u32, size: u32) -> Self {
        assert!(size > 0, "partition size must be non-zero");
        assert!(base % 4096 == 0, "partition base must be 4 KB aligned");
        assert!(size % 4096 == 0, "partition size must be 4 KB aligned");
        assert!(
            base as u64 + size as u64 <= u32::MAX as u64,
            "partition overflows address space"
        );
        Self { base, size }
    }

    pub const fn end(&self) -> u32 { self.base + self.size }

    pub const fn contains(&self, inner: &FlashRegion) -> bool {
        inner.base >= self.base && inner.end() <= self.end()
    }

    pub const fn overlaps(&self, other: &FlashRegion) -> bool {
        self.base < other.end() && other.base < self.end()
    }
}

pub struct FlashMap {
    pub total:  FlashRegion,
    pub boot:   FlashRegion,
    pub app:    FlashRegion,
    pub config: FlashRegion,
    pub ota:    FlashRegion,
}

impl FlashMap {
    pub const fn verified(
        total: FlashRegion,
        boot: FlashRegion,
        app: FlashRegion,
        config: FlashRegion,
        ota: FlashRegion,
    ) -> Self {
        assert!(total.contains(&boot),   "bootloader exceeds flash");
        assert!(total.contains(&app),    "application exceeds flash");
        assert!(total.contains(&config), "config exceeds flash");
        assert!(total.contains(&ota),    "OTA staging exceeds flash");

        assert!(!boot.overlaps(&app),    "boot/app overlap");
        assert!(!boot.overlaps(&config), "boot/config overlap");
        assert!(!boot.overlaps(&ota),    "boot/ota overlap");
        assert!(!app.overlaps(&config),  "app/config overlap");
        assert!(!app.overlaps(&ota),     "app/ota overlap");
        assert!(!config.overlaps(&ota),  "config/ota overlap");

        Self { total, boot, app, config, ota }
    }

    pub const fn total_used(&self) -> u32 {
        self.boot.size + self.app.size + self.config.size + self.ota.size
    }
}

const FLASH: FlashMap = FlashMap::verified(
    FlashRegion::new(0x0800_0000, 1024 * 1024),  // всего 1 МБ
    FlashRegion::new(0x0800_0000,   64 * 1024),   // загрузчик: 64 КБ
    FlashRegion::new(0x0801_0000,  640 * 1024),   // приложение: 640 КБ
    FlashRegion::new(0x080B_0000,   64 * 1024),   // конфигурация: 64 КБ
    FlashRegion::new(0x080C_0000,  256 * 1024),   // подготовка обновления: 256 КБ
);

// Каждый байт флеш учтён
const _: () = assert!(
    FLASH.total_used() == 1024 * 1024,
    "partitions must exactly fill flash"
);

fn main() {
    println!("Flash map: {} KB used / {} KB total",
        FLASH.total_used() / 1024,
        FLASH.total.size / 1024);
}
```

</details>

```mermaid
flowchart LR
    subgraph compile["Компиляция: без затрат при работе"]
        direction TB
        RGN["Region::new()<br/>✅ size &gt; 0<br/>✅ нет переполнения"]
        MAP["SramMap::verified()<br/>✅ вложенность<br/>✅ непересечение"]
        ACC["TypedRegion&lt;RW&gt;<br/>✅ контроль доступа"]
        PROV["VerifiedAddr::new()<br/>✅ провенанс"]
    end

    subgraph runtime["Работа"]
        HW["Доступ к оборудованию<br/>Без проверок границ<br/>Без проверок прав"]
    end

    RGN --> MAP --> ACC --> PROV --> HW

    style RGN fill:#c8e6c9,color:#000
    style MAP fill:#c8e6c9,color:#000
    style ACC fill:#e1f5fe,color:#000
    style PROV fill:#e1f5fe,color:#000
    style HW fill:#fff3e0,color:#000
```

## Главное

1. **`const fn` и `assert!` дают обязательство доказательства при компиляции**: если утверждение не проходит при вычислении константы, программа не компилируется. Тест не нужен, рецензент не нужен: доказывает компилятор.
2. **Карты памяти подходят лучше всего**: вложенность подобластей, отсутствие пересечений, пределы общего размера и требования выравнивания выражаются утверждениями `const fn`. Подход с `#define` в C не даёт ничего из этого.
3. **Фантомные типы добавляются сверху**: соедините `const fn` с маркерами доступа на фантомных типах и получите защиту в глубину без затрат при работе.
4. **Провенанс устанавливается при компиляции**: `VerifiedAddr` доказывает при компиляции, что адрес принадлежит конкретной области, и снимает проверку границ при каждом обращении.
5. **Приём шире памяти**: карты регистров, маски битовых полей, кадры протоколов, деревья тактирования, параметры DMA — везде, где значения известны при компиляции и имеют структурные инварианты.
6. **Битовые поля и деревья тактирования особенно хороши**: непересечение битов внутри регистра и цепочки ограничений на производные значения, диапазон ГУН и пределы делителей, это ровно те инварианты, которые `const fn` доказывает легко.
7. **`const fn` заменяет генераторы кода для таблиц поиска**. Таблицы CRC, тригонометрия и таблицы кодирования вычисляются при компиляции и лежат в `.rodata`. При запуске они не стоят ничего и не требуют внешних инструментов.
8. **Встроенные блоки `const { }` проверяют обобщённые параметры**: начиная с Rust 1.79 ограничения на константные обобщённые параметры проверяются в месте вызова, поэтому ошибка видна до выполнения любого кода.
