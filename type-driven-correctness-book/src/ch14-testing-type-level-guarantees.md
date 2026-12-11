# Тестирование гарантий уровня типов 🟡

> **Что вы изучите:** как тестировать, что некорректный код *не компилируется* (trybuild); как фаззить проверенные границы (proptest); как проверять инварианты RAII; как доказать отсутствие затрат через `cargo-show-asm`.
>
> **Связанные главы:** [глава 3](ch03-single-use-types-cryptographic-guarantee.md) о compile-fail тестах для nonce, [глава 7](ch07-validated-boundaries-parse-dont-validate.md) о proptest для границ, [глава 5](ch05-protocol-state-machines-type-state-for-r.md) о RAII для сессий

## Тестирование гарантий уровня типов

Приёмы correct-by-construction переносят ошибки из времени работы в компиляцию.
Но как **проверить**, что некорректный код действительно не компилируется? И как убедиться,
что проверенные границы выдерживают фаззинг? Глава описывает инструменты тестирования,
дополняющие корректность уровня типов.

### Тесты compile-fail через trybuild

Крейт [`trybuild`](https://crates.io/crates/trybuild) позволяет утверждать, что
некоторый код **не должен компилироваться**. Это нужно, чтобы сохранять инварианты уровня
типов при перестройке кода: если кто-то случайно выведет `Clone` для одноразового `Nonce`,
тест compile-fail это поймает.

**Настройка:**

```toml
# Cargo.toml
[dev-dependencies]
trybuild = "1"
```

**Файл тестов (`tests/compile_fail.rs`):**

```rust,ignore
#[test]
fn type_safety_tests() {
    let t = trybuild::TestCases::new();
    t.compile_fail("tests/ui/*.rs");
}
```

**Тест: повторное использование nonce не должно компилироваться (`tests/ui/nonce_reuse.rs`):**

```rust,ignore
// tests/ui/nonce_reuse.rs
use my_crate::Nonce;

fn main() {
    let nonce = Nonce::new();
    encrypt(nonce);
    encrypt(nonce); // должно упасть: значение уже перемещено
}

fn encrypt(_n: Nonce) {}
```

**Ожидаемая ошибка (`tests/ui/nonce_reuse.stderr`):**

```text
error[E0382]: use of moved value: `nonce`
 --> tests/ui/nonce_reuse.rs:6:13
  |
4 |     let nonce = Nonce::new();
  |         ----- move occurs because `nonce` has type `Nonce`, which does not implement the `Copy` trait
5 |     encrypt(nonce);
  |             ----- value moved here
6 |     encrypt(nonce); // should fail: use of moved value
  |             ^^^^^ value used here after move
```

**Другие тесты compile-fail по главам:**

| Приём, глава | Что утверждает тест | Файл |
|-------------------|---------------|------|
| Одноразовый nonce, глава 3 | Nonce нельзя применить дважды | `nonce_reuse.rs` |
| Токен полномочий, глава 4 | `admin_op()` без токена не вызывается | `missing_token.rs` |
| Типовое состояние, глава 5 | `send_command()` у `Session<Idle>` нет | `wrong_state.rs` |
| Размерности, глава 6 | `Celsius + Rpm` не складывается | `unit_mismatch.rs` |
| Закрытый трейт, приём 2 | Внешний крейт не может реализовать закрытый трейт | `unseal_attempt.rs` |
| Неполное перечисление, приём 3 | Внешний `match` без ветви по умолчанию не компилируется | `missing_wildcard.rs` |

**Интеграция в CI:**

```yaml
# .github/workflows/ci.yml
- name: Run compile-fail tests
  run: cargo test --test compile_fail
```

### Тестирование свойств для проверенных границ

Проверенные границы из главы 7 разбирают данные один раз и отклоняют некорректный ввод.
Но как узнать, что проверка ловит **весь** некорректный ввод? Тестирование свойств
через [`proptest`](https://crates.io/crates/proptest) порождает тысячи случайных входов
и нагружает границу:

```toml
# Cargo.toml
[dev-dependencies]
proptest = "1"
```

```rust,ignore
use proptest::prelude::*;

/// Из главы 7: ValidFru оборачивает полезную нагрузку FRU по спецификации.
/// Здесь применяется полный ValidFru из главы 7 с методами board_area(),
/// product_area() и format_version().
/// В главе 7 определён TryFrom<RawFruData>, поэтому сначала оборачиваем байты.

proptest! {
    /// Любая последовательность байт, прошедшая проверку, применяется без паники.
    #[test]
    fn valid_fru_never_panics(data in proptest::collection::vec(any::<u8>(), 0..1024)) {
        if let Ok(fru) = ValidFru::try_from(RawFruData(data)) {
            // На проверенной FRU эти вызовы паниковать не должны
            // (методы из реализации ValidFru главы 7):
            let _ = fru.format_version();
            let _ = fru.board_area();
            let _ = fru.product_area();
        }
    }

    /// Круговой тест: format_version сохраняется при повторном разборе.
    #[test]
    fn fru_round_trip(data in valid_fru_strategy()) {
        let raw = RawFruData(data.clone());
        let fru = ValidFru::try_from(raw).unwrap();
        let version = fru.format_version();
        // Заново разбираем те же байты: версия должна совпасть
        let reparsed = ValidFru::try_from(RawFruData(data)).unwrap();
        prop_assert_eq!(version, reparsed.format_version());
    }
}

/// Своя стратегия: порождает байты, удовлетворяющие заголовку спецификации FRU.
/// Формат заголовка совпадает с проверкой в TryFrom<RawFruData> главы 7:
///   - байт 0: версия = 0x01
///   - байты 1–6: смещения областей (×8 даёт байтовое смещение)
///   - байт 7: контрольная сумма, сумма байтов 0–7 по модулю 256 равна 0
/// Тело случайное, но достаточно длинное, чтобы смещения были в границах.
fn valid_fru_strategy() -> impl Strategy<Value = Vec<u8>> {
    let header = vec![0x01, 0x00, 0x01, 0x02, 0x00, 0x00, 0x00];
    proptest::collection::vec(any::<u8>(), 64..256)
        .prop_map(move |body| {
            let mut fru = header.clone();
            let sum: u8 = fru.iter().fold(0u8, |a, &b| a.wrapping_add(b));
            fru.push(0u8.wrapping_sub(sum));
            fru.extend_from_slice(&body);
            fru
        })
}
```

**Пирамида тестирования кода correct-by-construction:**

```text
┌───────────────────────────────────┐
│    Тесты compile-fail (trybuild)  │ ← «некорректный код не компилируется»
├───────────────────────────────────┤
│  Тесты свойств (proptest, quickcheck) │ ← «корректный ввод не даёт паники»
├───────────────────────────────────┤
│    Модульные тесты (#[test])      │ ← «конкретный ввод даёт ожидаемый вывод»
├───────────────────────────────────┤
│    Система типов (приёмы глав 2–13) │ ← «целых классов ошибок не существует»
└───────────────────────────────────┘
```

### Проверка RAII

RAII, приём 12, гарантирует очистку. Чтобы это проверить, убедитесь, что реализация
`Drop` действительно срабатывает:

```rust,ignore
use std::sync::atomic::{AtomicBool, Ordering};

// Примечание: тесты применяют глобальную AtomicBool, поэтому не должны
// идти параллельно. Применяйте #[serial_test::serial] или запускайте
// с `cargo test -- --test-threads=1`. Либо заведите свою AtomicBool на тест
// в Arc и передавайте её в замыкание, чтобы глобальная переменная не нужна была.

static DROPPED: AtomicBool = AtomicBool::new(false);

struct TestSession;
impl Drop for TestSession {
    fn drop(&mut self) {
        DROPPED.store(true, Ordering::SeqCst);
    }
}

#[test]
fn session_drops_on_early_return() {
    DROPPED.store(false, Ordering::SeqCst);
    let result: Result<(), &str> = (|| {
        let _session = TestSession;
        Err("simulated failure")?;
        Ok(())
    })();
    assert!(result.is_err());
    assert!(DROPPED.load(Ordering::SeqCst), "Drop must fire on early return");
}

#[test]
fn session_drops_on_panic() {
    DROPPED.store(false, Ordering::SeqCst);
    let result = std::panic::catch_unwind(|| {
        let _session = TestSession;
        panic!("simulated panic");
    });
    assert!(result.is_err());
    assert!(DROPPED.load(Ordering::SeqCst), "Drop must fire on panic");
}
```

### Применение в своём коде

Порядок добавления тестов уровня типов в рабочее пространство по приоритету:

| Крейт | Вид теста | Что проверять |
|-------|-----------|-------------|
| `protocol_lib` | compile-fail | У `Session<Idle>` нет `send_command()` |
| `protocol_lib` | свойство | Любая последовательность байт: `TryFrom` даёт либо Ok, либо Err, но не панику |
| `thermal_diag` | compile-fail | `FanReading` без примеси `HasSpi` не создаётся |
| `accel_diag` | свойство | Разбор датчиков GPU: случайные байты дают проверенный результат или отказ |
| `config_loader` | свойство | Случайные строки в `FromStr` для `DiagLevel` не дают паники |
| `pci_topology` | compile-fail | `Register<Width16>` не передать туда, где нужен `Width32` |
| `event_handler` | compile-fail | Токен аудита не клонируется |
| `diag_framework` | compile-fail | `DerBuilder<Missing, _>` не вызывает `finish()` |

### Отсутствие затрат: доказательство по ассемблеру

Частое опасение: «добавят ли newtype и фантомные типы затраты при работе?»
Ответ: **нет**, они компилируются в тот же ассемблер, что и сырые примитивы.
Как это проверить:

**Настройка:**

```bash
cargo install cargo-show-asm
```

**Пример: newtype и сырой u32:**

```rust,ignore
// src/lib.rs
#[derive(Clone, Copy)]
pub struct Rpm(pub u32);

#[derive(Clone, Copy)]
pub struct Celsius(pub f64);

// Арифметика newtype
#[inline(never)]
pub fn add_rpm(a: Rpm, b: Rpm) -> Rpm {
    Rpm(a.0 + b.0)
}

// Сырая арифметика для сравнения
#[inline(never)]
pub fn add_raw(a: u32, b: u32) -> u32 {
    a + b
}
```

**Запуск:**

```bash
cargo asm my_crate::add_rpm
cargo asm my_crate::add_raw
```

**Результат: одинаковый ассемблер:**

```asm
; add_rpm (newtype)           ; add_raw (сырой u32)
my_crate::add_rpm:            my_crate::add_raw:
  lea eax, [rdi + rsi]         lea eax, [rdi + rsi]
  ret                          ret
```

Обёртка `Rpm` полностью стирается при компиляции. То же верно для `PhantomData<S>`
с нулевым размером, токенов нулевого размера и всех остальных маркеров уровня типов
из этого руководства.

**Проверка своих типов:**

```bash
# Ассемблер конкретной функции
cargo asm --lib ipmi_lib::session::execute

# Доказательство, что PhantomData не добавляет байт
cargo asm --lib --rust ipmi_lib::session::IpmiSession
```

> **Главное:** у каждого приёма из руководства **нет затрат при работе**.
> Всю работу делает система типов, и при компиляции она стирается полностью.
> Вы получаете безопасность Haskell при быстродействии C.

## Главное

1. **trybuild проверяет, что некорректный код не компилируется**: это нужно для сохранения инвариантов уровня типов при перестройке.
2. **proptest фаззит границы проверки**: тысячи случайных входов нагружают реализации `TryFrom`.
3. **Тесты RAII проверяют, что Drop срабатывает**: счётчики Arc или флаги-подмены доказывают очистку.
4. **cargo-show-asm доказывает отсутствие затрат**: фантомные типы, типы нулевого размера и newtype дают тот же ассемблер, что сырой C.
5. **Добавляйте тест compile-fail для каждого «невозможного» состояния**: если кто-то случайно выведет `Clone` для одноразового типа, тест это поймает.

---

*Конец книги «Корректность через типы в Rust»*
