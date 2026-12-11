# Одноразовые типы: криптографические гарантии через владение 🟡

> **Что вы изучите:** как семантика перемещения Rust работает как линейная система типов. Повторное применение nonce, повторный обмен ключами и случайная повторная прошивка пережиганий становятся невозможны при компиляции.
>
> **Связанные главы:** [глава 1](ch01-the-philosophy-why-types-beat-tests.md) о философии, [глава 4](ch04-capability-tokens-zero-cost-proof-of-aut.md) о токенах полномочий, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о типовом состоянии, [глава 14](ch14-testing-type-level-guarantees.md) о тестах compile-fail

## Катастрофа повторного nonce

В аутентифицированном шифровании, например AES-GCM или ChaCha20-Poly1305, повторное
применение nonce с тем же ключом **катастрофично**. Оно раскрывает XOR двух открытых
текстов, а часто и сам ключ аутентификации. Это не теоретическая угроза:

- **2016**: атака Forbidden на AES-GCM в TLS: повтор nonce позволил восстановить открытый текст
- **2020**: в нескольких системах обновления прошивки IoT нашли повтор nonce из-за слабого генератора случайных чисел

В C и C++ nonce — просто `uint8_t[12]`. Ничто не мешает применить его дважды.

```c
// C: ничто не мешает повтору nonce
uint8_t nonce[12];
generate_nonce(nonce);
encrypt(key, nonce, msg1, out1);   // ✅ первое применение
encrypt(key, nonce, msg2, out2);   // 🐛 КАТАСТРОФА: тот же nonce
```

## Семантика перемещения как линейные типы

Система владения Rust по сути **линейная система типов**: значение применяется ровно
один раз, то есть перемещается, если оно не реализует `Copy`. Крейт `ring` использует это:

```rust,ignore
// ring::aead::Nonce:
// - не Clone
// - не Copy
// - расходуется по значению при применении
pub struct Nonce(/* закрытое поле */);

impl Nonce {
    pub fn try_assume_unique_for_key(value: &[u8]) -> Result<Self, Unspecified> {
        // ...
    }
    // Ни Clone, ни Copy: применить можно только один раз
}
```

Когда вы передаёте `Nonce` в `seal_in_place()`, значение **перемещается**:

```rust,ignore
// Псевдокод по форме API крейта ring
fn seal_in_place(
    key: &SealingKey,
    nonce: Nonce,       // ← перемещается, не заимствуется
    data: &mut Vec<u8>,
) -> Result<(), Error> {
    // ... шифруем данные на месте ...
    // nonce израсходован: применить его снова нельзя
    Ok(())
}
```

Попытка применить его ещё раз:

```rust,ignore
fn bad_encrypt(key: &SealingKey, data1: &mut Vec<u8>, data2: &mut Vec<u8>) {
    // .unwrap() безопасен: массив из 12 байт всегда годный nonce.
    let nonce = Nonce::try_assume_unique_for_key(&[0u8; 12]).unwrap();
    seal_in_place(key, nonce, data1).unwrap();  // ✅ nonce перемещён сюда
    // seal_in_place(key, nonce, data2).unwrap();
    //                    ^^^^^ ОШИБКА: применение перемещённого значения ❌
}
```

Компилятор **доказывает**, что каждый nonce применён ровно один раз. Тест не нужен.

## Разбор: тип Nonce в крейте ring

Крейт `ring` идёт дальше через `NonceSequence`: трейт, который **порождает** nonce
и тоже не клонируется:

```rust,ignore
/// Последовательность уникальных nonce.
/// Не Clone: после привязки к ключу её нельзя размножить.
pub trait NonceSequence {
    fn advance(&mut self) -> Result<Nonce, Unspecified>;
}

/// SealingKey оборачивает NonceSequence: каждый seal() сам сдвигает последовательность.
pub struct SealingKey<N: NonceSequence> {
    key: UnboundKey,   // израсходован при создании
    nonce_seq: N,
}

impl<N: NonceSequence> SealingKey<N> {
    pub fn new(key: UnboundKey, nonce_seq: N) -> Self {
        // UnboundKey перемещён: нельзя применить его и для шифрования, и для расшифрования
        SealingKey { key, nonce_seq }
    }

    pub fn seal_in_place_append_tag(
        &mut self,       // &mut: исключительный доступ
        aad: Aad<&[u8]>,
        in_out: &mut Vec<u8>,
    ) -> Result<(), Unspecified> {
        let nonce = self.nonce_seq.advance()?; // сам порождает уникальный nonce
        // ... шифруем с этим nonce ...
        Ok(())
    }
}
# pub struct UnboundKey;
# pub struct Aad<T>(T);
# pub struct Unspecified;
```

Цепочка владения предотвращает:
1. **Повтор nonce**: `Nonce` не `Clone` и расходуется при каждом вызове
2. **Дублирование ключа**: `UnboundKey` перемещается в `SealingKey`, второй `OpeningKey` из него не сделать
3. **Дублирование последовательности**: `NonceSequence` не `Clone`, поэтому счётчик не разделяют два ключа

**Ни одна из гарантий не требует проверок при работе.** Компилятор обеспечивает все три.

## Разбор: одноразовый обмен ключами

Одноразовые ключи Диффи — Хеллмана применяются **ровно один раз**: это и означает
слово «одноразовый». Крейт `ring` обеспечивает это:

```rust,ignore
/// Одноразовый закрытый ключ. Не Clone и не Copy.
/// Расходуется в agree_ephemeral().
pub struct EphemeralPrivateKey { /* ... */ }

/// Вычисляет общий секрет: закрытый ключ расходуется.
pub fn agree_ephemeral(
    my_private_key: EphemeralPrivateKey,  // ← перемещается
    peer_public_key: &UnparsedPublicKey,
    error_value: Unspecified,
    kdf: impl FnOnce(&[u8]) -> Result<SharedSecret, Unspecified>,
) -> Result<SharedSecret, Unspecified> {
    // ... вычисление Диффи — Хеллмана ...
    // my_private_key израсходован: применить повторно нельзя
    # kdf(&[])
}
# pub struct UnparsedPublicKey;
# pub struct SharedSecret;
# pub struct Unspecified;
```

После вызова `agree_ephemeral()` закрытый ключ **больше не существует в памяти**:
он уничтожен. Разработчику на C++ пришлось бы не забыть вызвать `memset(key, 0, len)`
и надеяться, что компилятор не выбросит этот вызов. В Rust ключ просто исчезает.

## Применение в оборудовании: однократная прошивка пережиганий

На серверных платформах есть **однократно программируемые пережигания** (OTP) для ключей
безопасности, серийных номеров платы и битов возможностей. Запись пережигания необратима:
две записи с разными данными выводят плату из строя. Это идеальный случай для семантики
перемещения:

```rust,ignore
use std::io;

/// Полезная нагрузка записи пережигания. Не Clone и не Copy.
/// Расходуется при программировании пережигания.
pub struct FusePayload {
    address: u32,
    data: Vec<u8>,
    // закрытый конструктор: создать можно только через проверенный сборщик
}

/// Контроллер программирования пережиганий.
pub struct FuseController {
    /* дескриптор оборудования */
}

impl FuseController {
    /// Программирует пережигание: полезная нагрузка расходуется,
    /// повторная запись невозможна.
    pub fn program(
        &mut self,
        payload: FusePayload,  // ← перемещается: применить дважды нельзя
    ) -> io::Result<()> {
        // ... пишем в оборудование OTP ...
        // payload израсходован: повторное программирование тем же
        // значением даёт ошибку компиляции
        Ok(())
    }
}

/// Сборщик с проверкой: единственный способ создать FusePayload.
pub struct FusePayloadBuilder {
    address: Option<u32>,
    data: Option<Vec<u8>>,
}

impl FusePayloadBuilder {
    pub fn new() -> Self {
        FusePayloadBuilder { address: None, data: None }
    }

    pub fn address(mut self, addr: u32) -> Self {
        self.address = Some(addr);
        self
    }

    pub fn data(mut self, data: Vec<u8>) -> Self {
        self.data = Some(data);
        self
    }

    pub fn build(self) -> Result<FusePayload, &'static str> {
        let address = self.address.ok_or("address required")?;
        let data = self.data.ok_or("data required")?;
        if data.len() > 32 { return Err("fuse data too long"); }
        Ok(FusePayload { address, data })
    }
}

// Применение:
fn program_board_serial(ctrl: &mut FuseController) -> io::Result<()> {
    let payload = FusePayloadBuilder::new()
        .address(0x100)
        .data(b"SN12345678".to_vec())
        .build()
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidInput, e))?;

    ctrl.program(payload)?;      // ✅ payload израсходован

    // ctrl.program(payload);    // ❌ ОШИБКА: применение перемещённого значения
    //              ^^^^^^^ значение применено после перемещения

    Ok(())
}
```

## Применение в оборудовании: одноразовый токен калибровки

Часть датчиков требует калибровки **ровно один раз** за цикл питания. Токен калибровки
обеспечивает это:

```rust,ignore
/// Выдаётся один раз при включении питания. Не Clone и не Copy.
pub struct CalibrationToken {
    _private: (),
}

pub struct SensorController {
    calibrated: bool,
}

impl SensorController {
    /// Вызывается один раз при включении питания: возвращает токен калибровки.
    pub fn power_on() -> (Self, CalibrationToken) {
        (
            SensorController { calibrated: false },
            CalibrationToken { _private: () },
        )
    }

    /// Калибрует датчик: токен расходуется.
    pub fn calibrate(&mut self, _token: CalibrationToken) -> io::Result<()> {
        // ... запускаем последовательность калибровки ...
        self.calibrated = true;
        Ok(())
    }

    /// Читает датчик: осмысленно только после калибровки.
    ///
    /// **Ограничение:** гарантия семантики перемещения здесь *частичная*.
    /// Вызывающий может уничтожить токен функцией `drop(cal_token)`
    /// без вызова `calibrate()`: токен исчезнет, а калибровка не пройдёт.
    /// Атрибут `#[must_use]` (см. ниже) даёт предупреждение, но не ошибку.
    ///
    /// Проверка `self.calibrated` при работе — **страховка** для этого пробела.
    /// Полностью компиляционное решение — типовое состояние из главы 5,
    /// где метод `send_command()` есть только у `IpmiSession<Active>`.
    pub fn read(&self) -> io::Result<f64> {
        if !self.calibrated {
            return Err(io::Error::new(io::ErrorKind::Other, "not calibrated"));
        }
        Ok(25.0) // заглушка
    }
}

fn sensor_workflow() -> io::Result<()> {
    let (mut ctrl, cal_token) = SensorController::power_on();

    // Токен нужно куда-то применить: он не Copy, поэтому уничтожение
    // без расхода даёт предупреждение (или ошибку с #[must_use])
    ctrl.calibrate(cal_token)?;

    // Теперь чтение работает:
    let temp = ctrl.read()?;
    println!("Temperature: {temp}°C");

    // Повторная калибровка невозможна: токен израсходован
    // ctrl.calibrate(cal_token);  // ❌ применение перемещённого значения

    Ok(())
}
```

### Когда нужны одноразовые типы

| Сценарий | Одноразовая семантика? |
|----------|:------:|
| Криптографические nonce | ✅ Всегда: повтор nonce катастрофичен |
| Одноразовые ключи (DH, ECDH) | ✅ Всегда: повтор ослабляет прямую секретность |
| Запись пережиганий OTP | ✅ Всегда: вторая запись выводит плату из строя |
| Коды активации лицензий | ✅ Обычно: не даёт активировать дважды |
| Токены калибровки | ✅ Обычно: обеспечивают один раз за сессию |
| Дескрипторы записи файла | ⚠️ Иногда: зависит от протокола |
| Дескрипторы транзакций базы данных | ⚠️ Иногда: фиксация и откат одноразовы |
| Обычные буферы данных | ❌ Нужно повторное применение: берите `&mut [u8]` |

## Поток одноразового владения

```mermaid
flowchart LR
    N["Nonce::new()"] -->|"перемещение"| E["encrypt(nonce, msg)"]
    E -->|"израсходован"| X["❌ nonce исчез"]
    N -.->|"попытка повтора"| ERR["ОШИБКА КОМПИЛЯЦИИ:<br/>применение перемещённого значения"]
    style N fill:#e1f5fe,color:#000
    style E fill:#c8e6c9,color:#000
    style X fill:#ffcdd2,color:#000
    style ERR fill:#ffcdd2,color:#000
```

## Упражнение: одноразовый токен подписи прошивки

Спроектируйте `SigningToken`, который применяется ровно один раз для подписи образа прошивки:
- `SigningToken::issue(key_id: &str) -> SigningToken`, не Clone и не Copy
- `sign(token: SigningToken, image: &[u8]) -> SignedImage` расходует токен
- Повторная подпись должна давать ошибку компиляции.

<details>
<summary>Решение</summary>

```rust,ignore
pub struct SigningToken {
    key_id: String,
    // НЕ Clone, НЕ Copy
}

pub struct SignedImage {
    pub signature: Vec<u8>,
    pub key_id: String,
}

impl SigningToken {
    pub fn issue(key_id: &str) -> Self {
        SigningToken { key_id: key_id.to_string() }
    }
}

pub fn sign(token: SigningToken, _image: &[u8]) -> SignedImage {
    // Токен израсходован перемещением: повторно применить нельзя
    SignedImage {
        signature: vec![0xDE, 0xAD],  // заглушка
        key_id: token.key_id,
    }
}

// ✅ Компилируется:
// let tok = SigningToken::issue("release-key");
// let signed = sign(tok, &firmware_bytes);
//
// ❌ Ошибка компиляции:
// let signed2 = sign(tok, &other_bytes);  // ОШИБКА: применение перемещённого значения
```

</details>

## Главное

1. **Перемещение означает линейное применение**: тип без Clone и Copy расходуется ровно один раз, и компилятор это обеспечивает.
2. **Повтор nonce катастрофичен**: система владения Rust не даёт его структурно, без опоры на дисциплину.
3. **Приём шире криптографии**: пережигания OTP, токены калибровки, записи аудита — всё, что должно происходить не больше одного раза.
4. **Одноразовые ключи дают прямую секретность бесплатно**: значение обмена ключами перемещается в производный секрет и исчезает.
5. **Сомневаетесь: уберите `Clone`**: добавить его можно позже, а удалить из опубликованного API — ломающее изменение.

---
