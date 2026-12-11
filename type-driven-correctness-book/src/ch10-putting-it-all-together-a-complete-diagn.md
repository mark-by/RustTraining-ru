# Собираем всё вместе: полная платформа диагностики 🟡

> **Что вы изучите:** как семь основных приёмов (главы 2–9) складываются в один рабочий процесс диагностики: аутентификация, сессии, типизированные команды, токены аудита, результаты с размерностями, проверенные данные и регистры с фантомными типами. Суммарные затраты при работе — ноль.
>
> **Связанные главы:** все главы с основными приёмами (2–9), [глава 14](ch14-testing-type-level-guarantees.md) о тестировании этих гарантий

## Цель

Глава соединяет **семь приёмов** из глав 2–9 в один реалистичный процесс диагностики.
Мы построим проверку состояния сервера, которая:

1. **Выполняет аутентификацию**: токен полномочий, глава 4
2. **Открывает сессию IPMI**: типовое состояние, глава 5
3. **Отправляет типизированные команды**: глава 2
4. **Применяет одноразовые токены** для журнала аудита: глава 3
5. **Возвращает результаты с размерностями**: глава 6
6. **Проверяет данные FRU**: проверенные границы, глава 7
7. **Читает типизированные регистры**: фантомные типы, глава 9

```rust,ignore
use std::marker::PhantomData;
use std::io;
// ──── Приём 1: типы размерностей (глава 6) ────

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Celsius(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Rpm(pub f64);

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
pub struct Volts(pub f64);

// ──── Приём 2: типизированные команды (глава 2) ────

/// Та же форма трейта, что в главе 2: методы, а не связанные константы.
/// Связанные константы (`const NETFN: u8`) столь же верны, когда значение
/// действительно фиксировано для типа.
pub trait IpmiCmd {
    type Response;
    fn net_fn(&self) -> u8;
    fn cmd_byte(&self) -> u8;
    fn payload(&self) -> Vec<u8>;
    fn parse_response(&self, raw: &[u8]) -> io::Result<Self::Response>;
}

pub struct ReadTemp { pub sensor_id: u8 }
impl IpmiCmd for ReadTemp {
    type Response = Celsius;   // ← тип размерности
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.sensor_id] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Celsius> {
        if raw.is_empty() {
            return Err(io::Error::new(io::ErrorKind::InvalidData, "empty"));
        }
        Ok(Celsius(raw[0] as f64))
    }
}

pub struct ReadFanSpeed { pub fan_id: u8 }
impl IpmiCmd for ReadFanSpeed {
    type Response = Rpm;
    fn net_fn(&self) -> u8 { 0x04 }
    fn cmd_byte(&self) -> u8 { 0x2D }
    fn payload(&self) -> Vec<u8> { vec![self.fan_id] }
    fn parse_response(&self, raw: &[u8]) -> io::Result<Rpm> {
        if raw.len() < 2 {
            return Err(io::Error::new(io::ErrorKind::InvalidData, "need 2 bytes"));
        }
        Ok(Rpm(u16::from_le_bytes([raw[0], raw[1]]) as f64))
    }
}

// ──── Приём 3: токен полномочий (глава 4) ────

pub struct AdminToken { _private: () }

pub fn authenticate(user: &str, pass: &str) -> Result<AdminToken, &'static str> {
    if user == "admin" && pass == "secret" {
        Ok(AdminToken { _private: () })
    } else {
        Err("authentication failed")
    }
}

// ──── Приём 4: сессия на типовом состоянии (глава 5) ────

pub struct Idle;
pub struct Active;

pub struct Session<State> {
    host: String,
    _state: PhantomData<State>,
}

impl Session<Idle> {
    pub fn connect(host: &str) -> Self {
        Session { host: host.to_string(), _state: PhantomData }
    }

    pub fn activate(
        self,
        _admin: &AdminToken,  // ← требуется токен полномочий
    ) -> Result<Session<Active>, String> {
        println!("Session activated on {}", self.host);
        Ok(Session { host: self.host, _state: PhantomData })
    }
}

impl Session<Active> {
    /// Выполняет типизированную команду: метод есть только у активной сессии.
    /// Возвращает io::Result и передаёт ошибки транспорта, как в главе 2.
    pub fn execute<C: IpmiCmd>(&mut self, cmd: &C) -> io::Result<C::Response> {
        let raw_response = self.raw_send(cmd.net_fn(), cmd.cmd_byte(), &cmd.payload())?;
        cmd.parse_response(&raw_response)
    }

    fn raw_send(&self, _nf: u8, _cmd: u8, _data: &[u8]) -> io::Result<Vec<u8>> {
        Ok(vec![42, 0x1E]) // заглушка: сырой ответ IPMI
    }

    pub fn close(self) { println!("Session closed"); }
}

// ──── Приём 5: одноразовый токен аудита (глава 3) ────

/// Каждый запуск диагностики получает свой токен аудита.
/// Не Clone и не Copy: каждая запись аудита уникальна.
pub struct AuditToken {
    run_id: u64,
}

impl AuditToken {
    pub fn issue(run_id: u64) -> Self {
        AuditToken { run_id }
    }

    /// Расходует токен и пишет запись в журнал аудита.
    pub fn log(self, message: &str) {
        println!("[AUDIT run_id={}] {}", self.run_id, message);
        // токен израсходован: дважды записать один run_id нельзя
    }
}

// ──── Приём 6: проверенная граница (глава 7) ────
// Упрощено по сравнению с полным ValidFru из главы 7: оставлены только поля,
// нужные для примера. Полную версию TryFrom<RawFruData> см. в главе 7.

pub struct ValidFru {
    pub board_serial: String,
    pub product_name: String,
}

impl ValidFru {
    pub fn parse(raw: &[u8]) -> Result<Self, &'static str> {
        if raw.len() < 8 { return Err("FRU too short"); }
        if raw[0] != 0x01 { return Err("bad FRU version"); }
        Ok(ValidFru {
            board_serial: "SN12345".to_string(),  // заглушка
            product_name: "ServerX".to_string(),
        })
    }
}

// ──── Приём 7: регистры с фантомными типами (глава 9) ────

pub struct Width16;
pub struct Reg<W> { offset: u16, _w: PhantomData<W> }

impl Reg<Width16> {
    pub fn read(&self) -> u16 { 0x8086 } // заглушка
}

pub struct PcieDev {
    pub vendor_id: Reg<Width16>,
    pub device_id: Reg<Width16>,
}

impl PcieDev {
    pub fn new() -> Self {
        PcieDev {
            vendor_id: Reg { offset: 0x00, _w: PhantomData },
            device_id: Reg { offset: 0x02, _w: PhantomData },
        }
    }
}

// ──── Составной процесс ────

fn full_diagnostic() -> Result<(), String> {
    // 1. Аутентификация: получаем токен полномочий
    let admin = authenticate("admin", "secret")
        .map_err(|e| e.to_string())?;

    // 2. Подключение и активация сессии: типовое состояние Idle → Active
    let session = Session::connect("192.168.1.100");
    let mut session = session.activate(&admin)?;  // требуется AdminToken

    // 3. Типизированные команды: тип ответа соответствует команде
    let temp: Celsius = session.execute(&ReadTemp { sensor_id: 0 })
        .map_err(|e| e.to_string())?;
    let fan: Rpm = session.execute(&ReadFanSpeed { fan_id: 1 })
        .map_err(|e| e.to_string())?;

    // Несовпадение типов было бы поймано:
    // let wrong: Volts = session.execute(&ReadTemp { sensor_id: 0 })?;
    //  ❌ ОШИБКА: нужен Celsius, получен Volts

    // 4. Чтение регистров PCIe с фантомными типами
    let pcie = PcieDev::new();
    let vid: u16 = pcie.vendor_id.read();  // гарантированно u16

    // 5. Проверка данных FRU на границе
    let raw_fru = vec![0x01, 0x00, 0x00, 0x01, 0x01, 0x00, 0x00, 0xFD];
    let fru = ValidFru::parse(&raw_fru)
        .map_err(|e| e.to_string())?;

    // 6. Выдача одноразового токена аудита
    let audit = AuditToken::issue(1001);

    // 7. Формирование отчёта: все данные типизированы и проверены
    let report = format!(
        "Server: {} (SN: {}), VID: 0x{:04X}, CPU: {:?}, Fan: {:?}",
        fru.product_name, fru.board_serial, vid, temp, fan,
    );

    // 8. Расходуем токен аудита: дважды записать нельзя
    audit.log(&report);
    // audit.log("oops");  // ❌ значение уже перемещено

    // 9. Закрываем сессию: типовое состояние Active → уничтожение
    session.close();

    Ok(())
}
```

### Что доказывает компилятор

| Класс ошибки | Как предотвращается | Приём |
|-----------|-------------------|---------|
| Доступ без аутентификации | `activate()` требует `&AdminToken` | Токен полномочий |
| Команда в неверном состоянии сессии | `execute()` есть только у `Session<Active>` | Типовое состояние |
| Неверный тип ответа | `ReadTemp::Response = Celsius` задан трейтом | Типизированные команды |
| Путаница единиц, °C и обороты | `Celsius` ≠ `Rpm` ≠ `Volts` | Типы размерностей |
| Несовпадение ширины регистра | `Reg<Width16>` возвращает `u16` | Фантомные типы |
| Работа с непроверенными данными | Сначала нужен `ValidFru::parse()` | Проверенная граница |
| Повторные записи аудита | `AuditToken` расходуется при записи | Одноразовый тип |
| Неверный порядок включения питания | Каждый шаг требует предыдущего токена | Токены полномочий, глава 4 |

**Суммарные затраты при работе от всех этих гарантий: ноль.**

Все проверки выполняются при компиляции. Порождаемый ассемблер совпадает с написанным
вручную кодом C без проверок. Но **в C ошибки возможны, здесь нет**.

## Главное

1. **Семь приёмов складываются без трений**: токены полномочий, типовое состояние, типизированные команды, одноразовые типы, типы размерностей, проверенные границы и фантомные типы работают вместе.
2. **Компилятор доказывает невозможность восьми классов ошибок**: см. таблицу «Что доказывает компилятор».
3. **Суммарные затраты при работе нулевые**: порождаемый ассемблер совпадает с кодом C без проверок.
4. **Каждый приём полезен сам по себе**: все семь не нужны, применяйте постепенно.
5. **Глава об интеграции служит шаблоном проектирования**: берите её за основу своих типизированных процессов диагностики.
6. **От IPMI к Redfish на масштабе**: главы 17 и 18 применяют семь приёмов и примеси возможностей из главы 8. Приёмы действуют на полном клиенте и сервере Redfish. Процесс IPMI здесь служит основой, а разборы Redfish показывают, как это складывается в рабочие системы. В такой системе несколько источников данных и ограничения версий схемы.

---
