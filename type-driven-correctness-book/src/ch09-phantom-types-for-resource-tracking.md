# Фантомные типы для учёта ресурсов 🟡

> **Что вы изучите:** как маркеры `PhantomData` кодируют ширину регистра, направление DMA и состояние файлового дескриптора на уровне типов. Это предотвращает целый класс ошибок с ресурсами без затрат при работе.
>
> **Связанные главы:** [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о типовом состоянии, [глава 6](ch06-dimensional-analysis-making-the-compiler.md) о типах размерностей, [глава 8](ch08-capability-mixins-compile-time-hardware-.md) о примесях, [глава 10](ch10-putting-it-all-together-a-complete-diagn.md) об интеграции

## Проблема: путаница ресурсов

Ресурсы оборудования выглядят в коде одинаково, но взаимозаменяемыми не являются:

- 32-битный регистр и 16-битный регистр оба «регистры»
- Буфер DMA на чтение и буфер DMA на запись оба выглядят как `*mut u8`
- Открытый файловый дескриптор и закрытый оба имеют тип `i32`

В C:

```c
// C: все регистры выглядят одинаково
uint32_t read_reg32(volatile void *base, uint32_t offset);
uint16_t read_reg16(volatile void *base, uint32_t offset);

// Ошибка: 16-битный регистр читают 32-битной функцией
uint32_t status = read_reg32(pcie_bar, LINK_STATUS_REG);  // нужен reg16!
```

## Параметры фантомных типов

**Фантомный тип** — параметр типа, который есть в объявлении структуры, но не в полях.
Он существует только как носитель сведений уровня типов:

```rust,ignore
use std::marker::PhantomData;

// Маркеры ширины регистра: нулевого размера
pub struct Width8;
pub struct Width16;
pub struct Width32;
pub struct Width64;

/// Дескриптор регистра, параметризованный шириной.
/// PhantomData<W> занимает ноль байт: это маркер только для компиляции.
pub struct Register<W> {
    base: usize,
    offset: usize,
    _width: PhantomData<W>,
}

impl Register<Width8> {
    pub fn read(&self) -> u8 {
        // ... читаем 1 байт из base + offset ...
        0 // заглушка
    }
    pub fn write(&self, _value: u8) {
        // ... пишем 1 байт ...
    }
}

impl Register<Width16> {
    pub fn read(&self) -> u16 {
        // ... читаем 2 байта из base + offset ...
        0 // заглушка
    }
    pub fn write(&self, _value: u16) {
        // ... пишем 2 байта ...
    }
}

impl Register<Width32> {
    pub fn read(&self) -> u32 {
        // ... читаем 4 байта из base + offset ...
        0 // заглушка
    }
    pub fn write(&self, _value: u32) {
        // ... пишем 4 байта ...
    }
}

/// Описания регистров пространства конфигурации PCIe.
pub struct PcieConfig {
    base: usize,
}

impl PcieConfig {
    pub fn vendor_id(&self) -> Register<Width16> {
        Register { base: self.base, offset: 0x00, _width: PhantomData }
    }

    pub fn device_id(&self) -> Register<Width16> {
        Register { base: self.base, offset: 0x02, _width: PhantomData }
    }

    pub fn command(&self) -> Register<Width16> {
        Register { base: self.base, offset: 0x04, _width: PhantomData }
    }

    pub fn status(&self) -> Register<Width16> {
        Register { base: self.base, offset: 0x06, _width: PhantomData }
    }

    pub fn bar0(&self) -> Register<Width32> {
        Register { base: self.base, offset: 0x10, _width: PhantomData }
    }
}

fn pcie_example() {
    let cfg = PcieConfig { base: 0xFE00_0000 };

    let vid: u16 = cfg.vendor_id().read();    // возвращает u16 ✅
    let bar: u32 = cfg.bar0().read();         // возвращает u32 ✅

    // Перепутать нельзя:
    // let bad: u32 = cfg.vendor_id().read(); // ❌ ОШИБКА: нужен u16
    // cfg.bar0().write(0u16);                // ❌ ОШИБКА: нужен u32
}
```

## Управление доступом к буферам DMA

У буферов DMA есть направление: одни для передачи от устройства к хосту, то есть
на чтение, другие от хоста к устройству, то есть на запись. Неверное направление
повреждает данные или даёт ошибки шины:

```rust,ignore
use std::marker::PhantomData;

// Маркеры направления
pub struct ToDevice;     // хост пишет, устройство читает
pub struct FromDevice;   // устройство пишет, хост читает

/// Буфер DMA с проверкой направления.
pub struct DmaBuffer<Dir> {
    ptr: *mut u8,
    len: usize,
    dma_addr: u64,  // физический адрес для устройства
    _dir: PhantomData<Dir>,
}

impl DmaBuffer<ToDevice> {
    /// Заполняет буфер данными для устройства.
    pub fn write_data(&mut self, data: &[u8]) {
        assert!(data.len() <= self.len);
        // БЕЗОПАСНОСТЬ: ptr действителен для self.len байт (выделен при создании),
        // а data.len() <= self.len (проверено выше).
        unsafe { std::ptr::copy_nonoverlapping(data.as_ptr(), self.ptr, data.len()) }
    }

    /// Адрес DMA, по которому устройство читает данные.
    pub fn device_addr(&self) -> u64 {
        self.dma_addr
    }
}

impl DmaBuffer<FromDevice> {
    /// Читает данные, которые устройство записало в буфер.
    pub fn read_data(&self) -> &[u8] {
        // БЕЗОПАСНОСТЬ: ptr действителен для self.len байт, устройство
        // закончило запись (вызывающий гарантирует завершение передачи DMA).
        unsafe { std::slice::from_raw_parts(self.ptr, self.len) }
    }

    /// Адрес DMA, по которому устройство пишет данные.
    pub fn device_addr(&self) -> u64 {
        self.dma_addr
    }
}

// В буфер FromDevice писать нельзя:
// fn oops(buf: &mut DmaBuffer<FromDevice>) {
//     buf.write_data(&[1, 2, 3]);  // ❌ у DmaBuffer<FromDevice> нет метода write_data
// }

// Из буфера ToDevice читать нельзя:
// fn oops2(buf: &DmaBuffer<ToDevice>) {
//     let data = buf.read_data();  // ❌ у DmaBuffer<ToDevice> нет метода read_data
// }
```

## Владение файловым дескриптором

Частая ошибка: применить файловый дескриптор после закрытия. Фантомные типы
отслеживают состояние открыт и закрыт:

```rust,ignore
use std::marker::PhantomData;

pub struct Open;
pub struct Closed;

/// Файловый дескриптор с отслеживанием состояния.
pub struct Fd<State> {
    raw: i32,
    _state: PhantomData<State>,
}

impl Fd<Open> {
    pub fn open(path: &str) -> Result<Self, String> {
        // ... открываем файл ...
        Ok(Fd { raw: 3, _state: PhantomData }) // заглушка
    }

    pub fn read(&self, buf: &mut [u8]) -> Result<usize, String> {
        // ... читаем из fd ...
        Ok(0) // заглушка
    }

    pub fn write(&self, data: &[u8]) -> Result<usize, String> {
        // ... пишем в fd ...
        Ok(data.len()) // заглушка
    }

    /// Закрывает fd и возвращает дескриптор Closed.
    /// Дескриптор Open расходуется: применить его после закрытия нельзя.
    pub fn close(self) -> Fd<Closed> {
        // ... закрываем fd ...
        Fd { raw: self.raw, _state: PhantomData }
    }
}

impl Fd<Closed> {
    // Методов read() и write() нет: у Fd<Closed> они не существуют.
    // Поэтому использование после закрытия даёт ошибку компиляции.

    pub fn raw_fd(&self) -> i32 {
        self.raw
    }
}

fn fd_example() -> Result<(), String> {
    let fd = Fd::open("/dev/ipmi0")?;
    let mut buf = [0u8; 256];
    fd.read(&mut buf)?;

    let closed = fd.close();

    // closed.read(&mut buf)?;  // ❌ у Fd<Closed> нет метода read
    // closed.write(&[1])?;     // ❌ у Fd<Closed> нет метода write

    Ok(())
}
```

## Сочетание с предыдущими приёмами

Фантомные типы складываются со всем, что мы уже разобрали:

```rust,ignore
# use std::marker::PhantomData;
# pub struct Width32;
# pub struct Width16;
# pub struct Register<W> { _w: PhantomData<W> }
# impl Register<Width16> { pub fn read(&self) -> u16 { 0 } }
# impl Register<Width32> { pub fn read(&self) -> u32 { 0 } }
# #[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
# pub struct Celsius(pub f64);

/// Фантомный тип ширины регистра вместе с типом размерности Celsius.
fn read_temp_sensor(reg: &Register<Width16>) -> Celsius {
    let raw = reg.read();  // гарантированно u16 благодаря фантомному типу
    Celsius(raw as f64 * 0.0625)  // гарантированно Celsius по типу возврата
}

// Компилятор проверяет:
// 1. Регистр 16-битный: фантомный тип
// 2. Результат в градусах Цельсия: newtype
// И то, и другое без затрат при работе.
```

### Когда нужны фантомные типы

| Сценарий | Фантомный параметр? |
|----------|:------:|
| Кодирование ширины регистра | ✅ Всегда: не даёт перепутать ширину |
| Направление буфера DMA | ✅ Всегда: не даёт повредить данные |
| Состояние файлового дескриптора | ✅ Всегда: не даёт применить после закрытия |
| Права области памяти: чтение, запись, исполнение | ✅ Всегда: обеспечивает контроль доступа |
| Обобщённый контейнер (Vec, HashMap) | ❌ Нет: применяйте конкретные параметры типа |
| Свойства, меняющиеся при работе | ❌ Нет: фантомные типы существуют только при компиляции |

## Матрица фантомных типов ресурсов

```mermaid
flowchart TD
    subgraph "Маркеры ширины"
        W8["Width8"]
        W16["Width16"]
        W32["Width32"]
    end
    subgraph "Маркеры направления"
        RD["Read"]
        WR["Write"]
    end
    subgraph "Типизированные ресурсы"
        R1["Register<Width16>"]
        R2["DmaBuffer<Read>"]
        R3["DmaBuffer<Write>"]
    end
    W16 --> R1
    RD --> R2
    WR --> R3
    R2 -.->|"попытка записи"| ERR["❌ Ошибка компиляции"]
    style W8 fill:#e1f5fe,color:#000
    style W16 fill:#e1f5fe,color:#000
    style W32 fill:#e1f5fe,color:#000
    style RD fill:#c8e6c9,color:#000
    style WR fill:#fff3e0,color:#000
    style R1 fill:#e8eaf6,color:#000
    style R2 fill:#c8e6c9,color:#000
    style R3 fill:#fff3e0,color:#000
    style ERR fill:#ffcdd2,color:#000
```

## Упражнение: права области памяти

Спроектируйте фантомные типы для областей памяти с правами чтения, записи и исполнения:
- `MemRegion<ReadOnly>` имеет `fn read(&self, offset: usize) -> u8`
- `MemRegion<ReadWrite>` имеет и `read`, и `write`
- `MemRegion<Executable>` имеет `read` и `fn execute(&self)`
- Запись в `ReadOnly` и исполнение `ReadWrite` не должны компилироваться.

<details>
<summary>Решение</summary>

```rust,ignore
use std::marker::PhantomData;

pub struct ReadOnly;
pub struct ReadWrite;
pub struct Executable;

pub struct MemRegion<Perm> {
    base: *mut u8,
    len: usize,
    _perm: PhantomData<Perm>,
}

// Чтение доступно при всех правах
impl<P> MemRegion<P> {
    pub fn read(&self, offset: usize) -> u8 {
        assert!(offset < self.len);
        // БЕЗОПАСНОСТЬ: offset < self.len (проверено выше), base действителен
        // для len байт.
        unsafe { *self.base.add(offset) }
    }
}

impl MemRegion<ReadWrite> {
    pub fn write(&mut self, offset: usize, val: u8) {
        assert!(offset < self.len);
        // БЕЗОПАСНОСТЬ: offset < self.len (проверено выше), base действителен
        // для len байт, а &mut self даёт исключительный доступ.
        unsafe { *self.base.add(offset) = val; }
    }
}

impl MemRegion<Executable> {
    pub fn execute(&self) {
        // Переход по базовому адресу: условно
    }
}

// ❌ region_ro.write(0, 0xFF);  // Ошибка компиляции: нет метода write
// ❌ region_rw.execute();       // Ошибка компиляции: нет метода execute
```

</details>

## Главное

1. **PhantomData передаёт сведения уровня типов, занимая ноль байт**: маркер существует только для компилятора.
2. **Несовпадение ширины регистра становится ошибкой компиляции**: `Register<Width16>` возвращает `u16`, а не `u32`.
3. **Направление DMA проверяется структурно**: у `DmaBuffer<Read>` нет метода `write()`.
4. **Сочетайте с типами размерностей, глава 6**: `Register<Width16>` возвращает `Celsius` после шага разбора.
5. **Фантомные типы работают только при компиляции**: для свойств, меняющихся при работе, применяйте перечисления.

---
