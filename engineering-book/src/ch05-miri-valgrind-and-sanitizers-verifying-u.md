# Miri, Valgrind и санитайзеры — проверка небезопасного кода 🔴

> **Что вы изучите:**
> - Miri как интерпретатор MIR: что он находит (нарушения алиасинга, неопределённое поведение, утечки) и что не может (FFI, системные вызовы)
> - Valgrind memcheck, Helgrind (гонки данных), Callgrind (профилирование) и Massif (куча)
> - Санитайзеры LLVM: ASan, MSan, TSan, LSan с `-Zbuild-std` в nightly
> - `cargo-fuzz` для поиска аварий и `loom` для проверки моделей одновременности
> - Схему выбора инструмента проверки
>
> **Связанные главы:** [покрытие кода](ch04-code-coverage-seeing-what-tests-miss.md) — покрытие находит непроверенные пути, Miri проверяет проверенные · [`no_std` и возможности](ch09-no-std-and-feature-verification.md) — код `no_std` часто требует `unsafe`, который проверяет Miri · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) — задание Miri в конвейере

Безопасный Rust гарантирует целостность памяти и отсутствие гонок данных на этапе компиляции. Но как только вы пишете `unsafe` — для FFI, собственных структур данных или приёмов быстродействия — эти гарантии становятся *вашей* ответственностью. Глава описывает инструменты, которые проверяют, что ваш код `unsafe` действительно соблюдает заявленные контракты безопасности.

### Miri: интерпретатор небезопасного Rust

[Miri](https://github.com/rust-lang/miri) — **интерпретатор** промежуточного представления Rust (MIR). Вместо компиляции в машинный код Miri *выполняет* программу по шагам и проверяет каждую операцию на неопределённое поведение.

```bash
# Устанавливаем Miri: компонент только для nightly
rustup +nightly component add miri

# Запускаем тесты под Miri
cargo +nightly miri test

# Запускаем отдельный файл под Miri
cargo +nightly miri run

# Запускаем отдельный тест
cargo +nightly miri test -- test_name
```

**Как работает Miri:**

```text
Исходник → rustc → MIR → Miri интерпретирует MIR
                          │
                          ├─ Отслеживает происхождение указателей
                          ├─ Проверяет каждое обращение к памяти
                          ├─ Проверяет выравнивание при разыменовании
                          ├─ Находит использование после освобождения
                          ├─ Находит гонки данных в потоках
                          └─ Проверяет Stacked Borrows и Tree Borrows
```

### Что Miri находит, а что нет

**Miri находит:**

| Категория | Пример | Падение во время работы? |
|----------|---------|------------------------|
| Выход за границы | `ptr.add(100).read()` за пределы выделения | Иногда: зависит от раскладки страниц |
| Использование после освобождения | Чтение уничтоженного `Box` через сырой указатель | Иногда: зависит от аллокатора |
| Двойное освобождение | Два вызова `drop_in_place` | Обычно да |
| Невыровненный доступ | `(ptr as *const u32).read()` по нечётному адресу | На некоторых архитектурах |
| Недопустимые значения | `transmute::<u8, bool>(2)` | Молча неверно |
| Висячие ссылки | `&*ptr`, где `ptr` уже освобождён | Нет: молчаливое повреждение |
| Гонки данных | Два потока, один пишет, синхронизации нет | Периодически, трудно воспроизвести |
| Нарушение Stacked Borrows | Псевдонимные ссылки `&mut` | Нет: молчаливое повреждение |

**Miri не находит:**

| Ограничение | Причина |
|-----------|-----|
| Ошибки логики | Miri проверяет целостность памяти, а не корректность |
| Взаимные блокировки | Miri находит гонки, а не зависания |
| Проблемы быстродействия | Интерпретация в 10–100 раз медленнее |
| Работу с ОС и оборудованием | Miri не эмулирует системные вызовы и ввод-вывод устройств |
| Все вызовы FFI | Код C не интерпретируется: только MIR Rust |
| Полный обход путей | Проверяются только пути, до которых доходят тесты |

**Конкретный пример: находим некорректный код, который «работает» на практике:**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_miri_catches_ub() {
        // Код «работает» в сборке выпуска, но содержит
        // неопределённое поведение.
        let mut v = vec![1, 2, 3];
        let ptr = v.as_ptr();

        // push может перевыделить память и сделать ptr недействительным
        v.push(4);

        // ❌ Неопределённое поведение: ptr может быть висячим
        // после перевыделения. Miri найдёт это, даже если аллокатор
        // случайно не переносит буфер.
        // let _val = unsafe { *ptr };
        // Ошибка Miri: указатель на выделение был разыменован
        // после освобождения этого выделения

        // ✅ Верно: получаем новый указатель после изменения
        let ptr = v.as_ptr();
        let val = unsafe { *ptr };
        assert_eq!(val, 1);
    }
}
```

### Запуск Miri на настоящем крейте

**Рабочий порядок для крейта с `unsafe`:**

```bash
# Шаг 1. Запускаем все тесты под Miri
cargo +nightly miri test 2>&1 | tee miri_output.txt

# Шаг 2. При ошибках Miri изолируем их
cargo +nightly miri test -- failing_test_name

# Шаг 3. Для диагностики применяем трассировку Miri
MIRIFLAGS="-Zmiri-backtrace=full" cargo +nightly miri test

# Шаг 4. Выбираем модель заимствования.
# Stacked Borrows: по умолчанию, строже
cargo +nightly miri test

# Tree Borrows: экспериментальная, мягче
MIRIFLAGS="-Zmiri-tree-borrows" cargo +nightly miri test
```

**Флаги Miri для частых случаев:**

```bash
# Отключаем изоляцию: доступ к файловой системе и переменным окружения
MIRIFLAGS="-Zmiri-disable-isolation" cargo +nightly miri test

# Проверка утечек в Miri включена по умолчанию.
# Чтобы отключить сообщения об утечках, например для намеренных:
# MIRIFLAGS="-Zmiri-ignore-leaks" cargo +nightly miri test

# Фиксируем зерно генератора: случайные тесты воспроизводимы
MIRIFLAGS="-Zmiri-seed=42" cargo +nightly miri test

# Включаем строгую проверку происхождения указателей
MIRIFLAGS="-Zmiri-strict-provenance" cargo +nightly miri test

# Несколько флагов сразу
MIRIFLAGS="-Zmiri-disable-isolation -Zmiri-backtrace=full -Zmiri-strict-provenance" \
    cargo +nightly miri test
```

**Miri в CI:**

```yaml
# .github/workflows/miri.yml
name: Miri
on: [push, pull_request]

jobs:
  miri:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@nightly
        with:
          components: miri

      - name: Запуск Miri
        run: cargo miri test --workspace
        env:
          MIRIFLAGS: "-Zmiri-backtrace=full"
          # Проверка утечек включена по умолчанию. Пропускайте тесты
          # с системными вызовами, которые Miri не поддерживает:
          # файловый ввод-вывод, сеть и другие.
```

> **О быстродействии.** Miri в 10–100 раз медленнее обычного выполнения. Набор тестов, который идёт 5 секунд, под Miri может идти 5 минут. В CI запускайте Miri на узкой выборке: только крейты с кодом `unsafe`.

### Valgrind и его работа с Rust

[Valgrind](https://valgrind.org/) — классический инструмент проверки памяти для C и C++. Он работает и со скомпилированными файлами Rust: проверяет ошибки памяти на уровне машинного кода.

```bash
# Установка Valgrind
sudo apt install valgrind  # Debian и Ubuntu
sudo dnf install valgrind  # Fedora

# Сборка с отладочной информацией: Valgrind нужны символы
cargo build --tests
# или сборка выпуска с отладочной информацией:
# cargo build --release
# [profile.release]
# debug = true

# Запуск отдельного тестового файла под Valgrind
valgrind --tool=memcheck \
    --leak-check=full \
    --show-leak-kinds=all \
    --track-origins=yes \
    ./target/debug/deps/my_crate-abc123 --test-threads=1

# Запуск основного файла
valgrind --tool=memcheck \
    --leak-check=full \
    --error-exitcode=1 \
    ./target/debug/diag_tool --run-diagnostics
```

**Инструменты Valgrind помимо memcheck:**

| Инструмент | Команда | Что находит |
|------|---------|----------------|
| **Memcheck** | `--tool=memcheck` | Утечки памяти, использование после освобождения, переполнение буфера |
| **Helgrind** | `--tool=helgrind` | Гонки данных и нарушения порядка блокировок |
| **DRD** | `--tool=drd` | Гонки данных: другой алгоритм поиска |
| **Callgrind** | `--tool=callgrind` | Профилирование инструкций по путям |
| **Massif** | `--tool=massif` | Профилирование памяти кучи во времени |
| **Cachegrind** | `--tool=cachegrind` | Анализ промахов кэша |

**Профилирование инструкций через Callgrind:**

```bash
# Считаем инструкции: стабильнее времени по часам
valgrind --tool=callgrind \
    --callgrind-out-file=callgrind.out \
    ./target/release/diag_tool --run-diagnostics

# Просмотр в KCachegrind
kcachegrind callgrind.out
# или текстовый вариант:
callgrind_annotate callgrind.out | head -100
```

**Miri и Valgrind: когда какой инструмент:**

| Свойство | Miri | Valgrind |
|--------|------|----------|
| Проверяет неопределённое поведение Rust | ✅ Stacked и Tree Borrows | ❌ Правил Rust не знает |
| Проверяет код C через FFI | ❌ Код C не интерпретирует | ✅ Проверяет весь машинный код |
| Нужен nightly | ✅ Да | ❌ Нет |
| Скорость | В 10–100 раз медленнее | В 10–50 раз медленнее |
| Платформа | Любая: интерпретирует MIR | Linux, macOS: выполняет родной код |
| Поиск гонок данных | ✅ Да | ✅ Да: Helgrind и DRD |
| Поиск утечек | ✅ Да | ✅ Да, подробнее |
| Ложные срабатывания | Очень редко | Возможны, особенно при своих аллокаторах |

**Применяйте оба:**

- **Miri** для кода `unsafe` на чистом Rust: Stacked Borrows, происхождение указателей
- **Valgrind** для кода с интенсивным FFI и анализа утечек всей программы

### AddressSanitizer, MemorySanitizer, ThreadSanitizer

Санитайзеры LLVM — проходы инструментирования при компиляции: они вставляют проверки в код. Они быстрее Valgrind (замедление в 2–5 раз против 10–50) и находят другие классы ошибок.

```bash
# Нужны исходники Rust, чтобы пересобрать std с инструментированием
rustup component add rust-src --toolchain nightly

# ASan: переполнение буфера, использование после освобождения,
# переполнение стека
RUSTFLAGS="-Zsanitizer=address" \
    cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu

# MSan: чтение неинициализированной памяти
RUSTFLAGS="-Zsanitizer=memory" \
    cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu

# TSan: гонки данных
RUSTFLAGS="-Zsanitizer=thread" \
    cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu

# LSan: утечки памяти. Входит в ASan по умолчанию.
RUSTFLAGS="-Zsanitizer=leak" \
    cargo +nightly test --target x86_64-unknown-linux-gnu
```

> **Примечание:** ASan, MSan и TSan требуют `-Zbuild-std`, чтобы пересобрать стандартную библиотеку с инструментированием. LSan не требует.

**Сравнение санитайзеров:**

| Санитайзер | Накладные расходы | Что находит | Nightly? | `-Zbuild-std`? |
|-----------|----------|---------|----------|----------------|
| **ASan** | Память в 2 раза, процессор в 2 раза | Переполнение буфера, использование после освобождения, переполнение стека | Да | Да |
| **MSan** | Память в 3 раза, процессор в 3 раза | Чтение неинициализированной памяти | Да | Да |
| **TSan** | Память в 5–10 раз, процессор в 5 раз | Гонки данных | Да | Да |
| **LSan** | Небольшие | Утечки памяти | Да | Нет |

**Практический пример: находим гонку данных через TSan:**

```rust
use std::sync::Arc;
use std::thread;

fn racy_counter() -> u64 {
    // ❌ Неопределённое поведение: общее изменяемое состояние
    // без синхронизации
    let data = Arc::new(std::cell::UnsafeCell::new(0u64));
    let mut handles = vec![];

    for _ in 0..4 {
        let data = Arc::clone(&data);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                // БЕЗОПАСНОСТЬ: НЕКОРРЕКТНО, гонка данных
                unsafe {
                    *data.get() += 1;
                }
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }

    // Ожидается 4000, но из-за гонки возможно любое значение
    unsafe { *data.get() }
}

// Miri и TSan находят это:
// Miri:  "Data race detected between (1) write and (2) write"
// TSan:  "WARNING: ThreadSanitizer: data race"
//
// Исправление: AtomicU64 или Mutex<u64>
```

### Смежные инструменты: фаззинг и проверка одновременности

**`cargo-fuzz`: фаззинг с учётом покрытия** находит аварии в разборщиках и декодерах:

```bash
# Установка
cargo install cargo-fuzz

# Создаём цель фаззинга
cargo fuzz init
cargo fuzz add parse_gpu_csv
```

```rust
// fuzz/fuzz_targets/parse_gpu_csv.rs
#![no_main]
use libfuzzer_sys::fuzz_target;

fuzz_target!(|data: &[u8]| {
    if let Ok(s) = std::str::from_utf8(data) {
        // Фаззер порождает миллионы входов и ищет паники и аварии.
        let _ = diag_tool::parse_gpu_csv(s);
    }
});
```

```bash
# Запуск фаззера: работает до прерывания или аварии
cargo +nightly fuzz run parse_gpu_csv -- -max_total_time=300  # 5 минут

# Сокращаем аварийный вход
cargo +nightly fuzz tmin parse_gpu_csv artifacts/parse_gpu_csv/crash-...
```

> **Когда применять фаззинг.** Для любой функции, которая разбирает недоверенный или частично доверенный ввод: вывод датчиков, файлы конфигурации, сетевые данные, JSON и CSV. Фаззинг находил настоящие ошибки в каждом крупном крейте разбора Rust: serde, regex, image.

**`loom`: проверка модели одновременности** полностью перебирает варианты порядка атомарных операций:

```toml
[dev-dependencies]
loom = "0.7"
```

```rust
#[cfg(loom)]
mod tests {
    use loom::sync::atomic::{AtomicUsize, Ordering};
    use loom::thread;

    #[test]
    fn test_counter_is_atomic() {
        loom::model(|| {
            let counter = loom::sync::Arc::new(AtomicUsize::new(0));
            let c1 = counter.clone();
            let c2 = counter.clone();

            let t1 = thread::spawn(move || { c1.fetch_add(1, Ordering::SeqCst); });
            let t2 = thread::spawn(move || { c2.fetch_add(1, Ordering::SeqCst); });

            t1.join().unwrap();
            t2.join().unwrap();

            // loom перебирает все возможные чередования потоков
            assert_eq!(counter.load(Ordering::SeqCst), 2);
        });
    }
}
```

> **Когда нужен `loom`.** Когда у вас структуры данных без блокировок или свои примитивы синхронизации. Loom полностью перебирает чередования потоков: это проверка модели, а не нагрузочный тест. Для кода на `Mutex` и `RwLock` он не нужен.

### Какой инструмент выбрать

```text
Выбор инструмента проверки unsafe:

Код на чистом Rust без FFI?
├─ Да → Miri: находит неопределённое поведение Rust
│        и нарушения Stacked Borrows
│        Дополнительно запускайте ASan в CI как второй уровень защиты
└─ Нет, есть вызовы C и C++ через FFI
   ├─ Важна целостность памяти?
   │  └─ Да → Valgrind memcheck и ASan
   ├─ Важна одновременность?
   │  └─ Да → TSan (быстрее) или Helgrind (подробнее)
   └─ Важны утечки памяти?
      └─ Да → Valgrind --leak-check=full
```

**Рекомендуемая матрица CI:**

```yaml
# Запускаем все инструменты параллельно: быстрая обратная связь
jobs:
  miri:
    runs-on: ubuntu-latest
    steps:
      - uses: dtolnay/rust-toolchain@nightly
        with: { components: miri }
      - run: cargo miri test --workspace

  asan:
    runs-on: ubuntu-latest
    steps:
      - uses: dtolnay/rust-toolchain@nightly
      - run: |
          RUSTFLAGS="-Zsanitizer=address" \
          cargo test -Zbuild-std --target x86_64-unknown-linux-gnu

  valgrind:
    runs-on: ubuntu-latest
    steps:
      - run: sudo apt-get install -y valgrind
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo build --tests
      - run: |
          for test_bin in $(find target/debug/deps -maxdepth 1 -executable -type f ! -name '*.d'); do
            valgrind --error-exitcode=1 --leak-check=full "$test_bin" --test-threads=1
          done
```

### Применение: ноль `unsafe` и когда он понадобится

В проекте **нет ни одного блока `unsafe`** на более чем 90 тысячах строк Rust. Для инструмента системной диагностики это заметное достижение. Оно показывает, что безопасного Rust достаточно для:

- Связи по IPMI через `std::process::Command` и `ipmitool`
- Запросов к видеокартам через `std::process::Command` и `accel-query`
- Разбора топологии PCIe: чистый разбор JSON и текста
- Управления записями SEL: чистые структуры данных
- Формирования отчёта DER: сериализация JSON

**Когда проекту понадобится `unsafe`?**

Вероятные причины ввести `unsafe`:

| Сценарий | Зачем `unsafe` | Рекомендуемая проверка |
|----------|-------------|-------------------------|
| Прямой IPMI через ioctl | `libc::ioctl()` обходит подпроцесс `ipmitool` | Miri и Valgrind |
| Прямые запросы к драйверу видеокарты | FFI `accel-mgmt` вместо разбора вывода `accel-query` | Valgrind: библиотека C |
| Отображённая в память конфигурация PCIe | `mmap` для прямого чтения пространства конфигурации | ASan и Valgrind |
| Буфер SEL без блокировок | `AtomicPtr` для сбора событий из потоков | Miri и TSan |
| Встраиваемый вариант `no_std` | Работа с сырыми указателями на голом железе | Miri |

**Подготовка.** До введения `unsafe` добавьте инструменты проверки в CI:

```toml
# Cargo.toml: флаг возможности для небезопасных оптимизаций
[features]
default = []
direct-ipmi = []     # Прямой IPMI через ioctl вместо запуска ipmitool
direct-accel-api = []     # FFI accel-mgmt вместо разбора accel-query
```

```rust
// src/ipmi.rs: включается флагом возможности
#[cfg(feature = "direct-ipmi")]
mod direct {
    //! Прямой доступ к устройству IPMI через ioctl /dev/ipmi0.
    //!
    //! # Безопасность
    //! Модуль применяет `unsafe` для системных вызовов ioctl.
    //! Проверено через Miri, где возможно, Valgrind memcheck и ASan.

    use std::os::unix::io::RawFd;

    // ... реализация ioctl ...
}

#[cfg(not(feature = "direct-ipmi"))]
mod subprocess {
    //! IPMI через ipmitool: режим по умолчанию, полностью безопасный.
    // ... текущая реализация ...
}
```

> **Главное:** держите `unsafe` за [флагами возможностей](ch09-no-std-and-feature-verification.md), чтобы проверять его отдельно. Запускайте `cargo +nightly miri test --features direct-ipmi` в [CI](ch11-putting-it-all-together-a-production-cic.md) и проверяйте небезопасные пути постоянно, не меняя безопасную сборку по умолчанию.

### `cargo-careful`: дополнительные проверки неопределённого поведения

[`cargo-careful`](https://github.com/RalfJung/cargo-careful) запускает код с дополнительными проверками стандартной библиотеки. Он находит часть неопределённого поведения, которую обычная сборка пропускает, и не требует nightly или замедления Miri в 10–100 раз:

```bash
# Установка: нужен nightly, но код работает почти со своей скоростью
cargo install cargo-careful

# Тесты с дополнительными проверками:
# неинициализированная память, недопустимые значения
cargo +nightly careful test

# Запуск файла с дополнительными проверками
cargo +nightly careful run -- --run-diagnostics
```

**Что `cargo-careful` находит, а обычная сборка нет:**

- Чтение неинициализированной памяти в `MaybeUninit` и `zeroed()`
- Создание недопустимых значений `bool`, `char` или перечислений через transmute
- Невыровненные чтения и записи указателей
- `copy_nonoverlapping` с перекрывающимися диапазонами

**Место в лестнице проверок:**

```text
Меньше накладных расходов                    Больше проверок
├─ cargo test ─► cargo careful test ─► Miri ─► ASan ─► Valgrind ─┤
│  (0×)          (около 1,5×)      (10-100×)  (2×)    (10-50×)   │
│  Только         Находит часть    Чистый     FFI и   FFI и      │
│  безопасный     неопр. поведения Rust       Rust    Rust       │
│  Rust                                                          │
```

> **Рекомендация:** добавьте `cargo +nightly careful test` в CI как быструю проверку безопасности. Она работает почти с обычной скоростью, в отличие от Miri, и находит настоящие ошибки, которые скрывают безопасные абстракции Rust.

### Решение проблем Miri и санитайзеров

| Симптом | Причина | Исправление |
|---------|-------|-----|
| `Miri does not support FFI` | Miri интерпретирует Rust и не выполняет код C | Для кода FFI применяйте Valgrind или ASan |
| `error: unsupported operation: can't call foreign function` | Miri дошёл до вызова `extern "C"` | Подмените границу FFI или включите код через `#[cfg(miri)]` |
| `Stacked Borrows violation` | Нарушено правило алиасинга, даже если код «работает» | Miri прав. Перестройте код: не смешивайте `&mut` и `&` на одном месте |
| Санитайзер сообщает `DEADLYSIGNAL` | ASan нашёл переполнение буфера | Проверьте индексацию массивов, срезы и арифметику указателей |
| `LeakSanitizer: detected memory leaks` | `Box::leak()`, `forget()` или пропущенный `drop()` | Для намеренной утечки отключите проверку через `__lsan_disable()`. Для случайной исправьте утечку |
| Miri работает очень долго | Miri интерпретирует код, а не компилирует: в 10–100 раз медленнее | Запускайте только тесты `--lib` или помечайте медленные тесты `#[cfg_attr(miri, ignore)]` |
| `TSan: false positive` с атомарными операциями | TSan не полностью понимает модель упорядочения Rust | Добавьте `TSAN_OPTIONS=suppressions=tsan.supp` с нужными исключениями |

### Попробуйте сами

1. **Вызовите обнаружение неопределённого поведения в Miri.** Напишите функцию `unsafe`, которая создаёт две ссылки `&mut` на один `i32`: нарушение алиасинга. Запустите `cargo +nightly miri test` и посмотрите ошибку Stacked Borrows. Исправьте код через `UnsafeCell` или отдельные выделения.

2. **Запустите ASan на намеренной ошибке.** Создайте тест с выходом за границы массива в `unsafe`. Соберите с `RUSTFLAGS="-Zsanitizer=address"` и изучите отчёт ASan. Обратите внимание, как точно он указывает строку.

3. **Измерьте накладные расходы Miri.** Замерьте время `cargo test --lib` и `cargo +nightly miri test --lib` на одном наборе тестов. Вычислите коэффициент замедления. По результату решите, какие тесты запускать под Miri в CI, а какие пропускать через `#[cfg_attr(miri, ignore)]`.

### Схема выбора инструмента проверки

```mermaid
flowchart TD
    START["Есть код unsafe?"] -->|Нет| SAFE["Безопасный Rust:<br/>проверка не нужна"]
    START -->|Да| KIND{"Какой код?"}

    KIND -->|"Небезопасный Rust"| MIRI["Miri<br/>Интерпретатор MIR:<br/>алиасинг, UB, утечки"]
    KIND -->|"FFI и код C"| VALGRIND["Valgrind memcheck<br/>или ASan"]
    KIND -->|"Небезопасная одновременность"| CONC{"Без блокировок?"}

    CONC -->|"Атомарные операции"| LOOM["loom<br/>Проверка модели атомиков"]
    CONC -->|"Mutex и общее состояние"| TSAN["TSan или Miri<br/>с проверкой значений"]

    MIRI --> CI_MIRI["CI: cargo +nightly miri test"]
    VALGRIND --> CI_VALGRIND["CI: valgrind --leak-check=full"]

    style SAFE fill:#91e5a3,color:#000
    style MIRI fill:#e3f2fd,color:#000
    style VALGRIND fill:#ffd43b,color:#000
    style LOOM fill:#ff6b6b,color:#000
    style TSAN fill:#ffd43b,color:#000
```

### 🏋️ Упражнения

#### 🟡 Упражнение 1: вызовите обнаружение в Miri

Напишите функцию `unsafe`, которая создаёт две ссылки `&mut` на один `i32`: нарушение алиасинга. Запустите `cargo +nightly miri test` и посмотрите ошибку Stacked Borrows. Исправьте код.

<details>
<summary>Решение</summary>

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn aliasing_ub() {
        let mut x: i32 = 42;
        let ptr = &mut x as *mut i32;
        unsafe {
            // ОШИБКА: две ссылки &mut на одно место
            let _a = &mut *ptr;
            let _b = &mut *ptr; // Miri: нарушение Stacked Borrows
        }
    }
}
```

Исправление: отдельные выделения или `UnsafeCell`:

```rust
use std::cell::UnsafeCell;

#[test]
fn no_aliasing_ub() {
    let x = UnsafeCell::new(42);
    unsafe {
        let a = &mut *x.get();
        *a = 100;
    }
}
```
</details>

#### 🔴 Упражнение 2: ASan находит выход за границы

Создайте тест с выходом за границы массива в `unsafe`. Соберите с `RUSTFLAGS="-Zsanitizer=address"` в nightly и изучите отчёт ASan.

<details>
<summary>Решение</summary>

```rust
#[test]
fn oob_access() {
    let arr = [1u8, 2, 3, 4, 5];
    let ptr = arr.as_ptr();
    unsafe {
        let _val = *ptr.add(10); // Выход за границы
    }
}
```

```bash
RUSTFLAGS="-Zsanitizer=address" cargo +nightly test -Zbuild-std \
  --target x86_64-unknown-linux-gnu -- oob_access
# Отчёт ASan: stack-buffer-overflow по точному адресу
```
</details>

### Главное

- **Miri** — инструмент для `unsafe` на чистом Rust. Он находит нарушения алиасинга, использование после освобождения и утечки, которые проходят компиляцию и тесты
- **Valgrind** — инструмент для FFI и кода C: он работает с готовым двоичным файлом без пересборки
- **Санитайзеры** (ASan, TSan, MSan) требуют nightly, но работают почти с обычной скоростью. Это удобно для больших наборов тестов
- **`loom`** создан для проверки структур данных без блокировок
- Запускайте Miri в CI при каждой отправке изменений, а санитайзеры — по расписанию, чтобы не замедлять основной конвейер

---
