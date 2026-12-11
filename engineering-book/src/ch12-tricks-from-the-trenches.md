# Приёмы из практики 🟡

> **Что вы изучите:**
> - Проверенные приёмы, которые не помещаются в одну главу
> - Частые ловушки и исправления: от нестабильного CI до лишнего объёма файла
> - Быстрые улучшения для любого проекта Rust
>
> **Связанные главы:** все главы книги: приёмы затрагивают все темы

Глава собирает инженерные приёмы, которые постоянно встречаются в рабочем коде на Rust. Каждый приём самостоятелен: читайте в любом порядке.

---

### 1. Ловушка `deny(warnings)`

**Проблема:** атрибут `#![deny(warnings)]` в исходном коде ломает сборку, когда Clippy добавляет новые проверки. Код, который компилировался вчера, падает сегодня.

**Исправление:** применяйте `CARGO_ENCODED_RUSTFLAGS` в CI вместо атрибута в коде:

```yaml
# CI: предупреждения как ошибки без правки кода
env:
  CARGO_ENCODED_RUSTFLAGS: "-Dwarnings"
```

Или задайте точную настройку через `[workspace.lints]`:

```toml
# Cargo.toml
[workspace.lints.rust]
unsafe_code = "deny"

[workspace.lints.clippy]
all = { level = "deny", priority = -1 }
pedantic = { level = "warn", priority = -1 }
```

> Полный приём см. в [инструментах времени компиляции](ch08-compile-time-and-developer-tools.md).

---

### 2. Соберите один раз, проверяйте везде

**Проблема:** `cargo test` пересобирает код при переключении между `--lib`, `--doc` и `--test`: профили разные.

**Исправление:** применяйте `cargo nextest` для модульных и интеграционных тестов, а тесты документации запускайте отдельно:

```bash
cargo nextest run --workspace        # Быстро: параллельно, с кэшем
cargo test --workspace --doc         # Тесты документации: nextest их не запускает
```

> Настройку `cargo-nextest` см. в [инструментах времени компиляции](ch08-compile-time-and-developer-tools.md).

---

### 3. Гигиена возможностей

**Проблема:** у библиотеки есть `default = ["std"]`, но никто не проверяет `--no-default-features`. Однажды пользователь встраиваемой системы сообщает, что сборка не работает.

**Исправление:** добавьте `cargo-hack` в CI:

```yaml
- name: Матрица возможностей
  run: |
    cargo hack check --each-feature --no-dev-deps
    cargo check --no-default-features
    cargo check --all-features
```

> Полный приём см. в главе [`no_std` и проверка возможностей](ch09-no-std-and-feature-verification.md).

---

### 4. Спор о файле блокировки

**Правило:**

| Тип крейта | Фиксировать `Cargo.lock`? | Почему |
|------------|---------------------|-----|
| Двоичный файл или приложение | **Да** | Воспроизводимые сборки |
| Библиотека | **Нет**, файл в `.gitignore` | Пусть версии выбирает потребитель |
| Рабочее пространство с обоими | **Да** | Приоритет у двоичного файла |

Добавьте в CI проверку актуальности файла блокировки:

```yaml
- name: Check lock file
  run: cargo update --locked  # Ошибка, если Cargo.lock устарел
```

---

### 5. Сборка разработки с оптимизированными зависимостями

**Проблема:** сборка разработки идёт очень медленно, потому что зависимости, особенно `serde` и `regex`, не оптимизированы.

**Исправление:** оптимизируйте зависимости в профиле разработки, а свой код оставьте неоптимизированным для быстрой пересборки:

```toml
# Cargo.toml
[profile.dev.package."*"]
opt-level = 2  # Оптимизируем все зависимости в режиме разработки
```

Первая сборка станет чуть дольше, но код во время разработки будет работать заметно быстрее. Особенно это важно сервисам с базой данных и разборщикам.

> Переопределения профиля см. в [профилях выпуска](ch07-release-profiles-and-binary-size.md).

---

### 6. Вытеснение кэша CI

**Проблема:** `Swatinem/rust-cache@v2` сохраняет новый кэш при каждом запросе на слияние. Хранилище растёт, восстановление замедляется.

**Исправление:** сохраняйте кэш только из `main`, читайте из любой ветки:

```yaml
- uses: Swatinem/rust-cache@v2
  with:
    save-if: ${{ github.ref == 'refs/heads/main' }}
```

Для рабочих пространств с несколькими двоичными файлами добавьте `shared-key`:

```yaml
- uses: Swatinem/rust-cache@v2
  with:
    shared-key: "ci-${{ matrix.target }}"
    save-if: ${{ github.ref == 'refs/heads/main' }}
```

> Полный конвейер см. в главе [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md).

---

### 7. `RUSTFLAGS` и `CARGO_ENCODED_RUSTFLAGS`

**Проблема:** `RUSTFLAGS="-Dwarnings"` действует на *всё*, включая сценарии сборки и процедурные макросы. Предупреждение в `build.rs` крейта `serde_derive` ломает ваш CI.

**Исправление:** применяйте `CARGO_ENCODED_RUSTFLAGS`: переменная действует только на основной крейт:

```bash
# ПЛОХО: ломается на предупреждениях сторонних сценариев сборки
RUSTFLAGS="-Dwarnings" cargo build

# ХОРОШО: влияет только на ваш крейт
CARGO_ENCODED_RUSTFLAGS="-Dwarnings" cargo build

# ТОЖЕ ХОРОШО: проверки рабочего пространства в Cargo.toml
[workspace.lints.rust]
warnings = "deny"
```

---

### 8. Воспроизводимые сборки с `SOURCE_DATE_EPOCH`

**Проблема:** `chrono::Utc::now()` в `build.rs` делает сборку невоспроизводимой: каждая сборка даёт другой хеш файла.

**Исправление:** учитывайте `SOURCE_DATE_EPOCH`:

```rust
// build.rs
let timestamp = std::env::var("SOURCE_DATE_EPOCH")
    .ok()
    .and_then(|s| s.parse::<i64>().ok())
    .unwrap_or_else(|| chrono::Utc::now().timestamp());
println!("cargo:rustc-env=BUILD_TIMESTAMP={timestamp}");
```

> Полные приёмы `build.rs` см. в главе [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md).

---

### 9. Порядок дедупликации через cargo tree

**Проблема:** `cargo tree --duplicates` показывает 5 версий `syn` и 3 версии `tokio-util`. Сборка идёт долго.

**Исправление:** систематическая дедупликация:

```bash
# Шаг 1. Ищем повторы
cargo tree --duplicates

# Шаг 2. Кто тянет старую версию
cargo tree --invert --package syn@1.0.109

# Шаг 3. Обновляем виновника: может подтянуть syn 2.x
cargo update -p serde_derive

# Шаг 4. Если обновления нет, фиксируем версию в [patch]
# [patch.crates-io]
# old-crate = { git = "...", branch = "syn2-migration" }

# Шаг 5. Проверяем: список должен стать короче
cargo tree --duplicates
```

> См. [управление зависимостями](ch06-dependency-management-and-supply-chain-s.md) о `cargo-deny` и безопасности цепочки поставок.

---

### 10. Быстрая проверка перед отправкой

**Проблема:** вы отправляете изменения, CI идёт 10 минут и падает из-за форматирования.

**Исправление:** запускайте быстрые проверки локально до отправки:

```toml
# Makefile.toml (cargo-make)
[tasks.pre-push]
description = "Быстрая локальная проверка перед отправкой"
script = '''
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --lib
'''
```

```bash
cargo make pre-push  # меньше 30 секунд
git push
```

Или примените хук git перед отправкой:

```bash
#!/bin/sh
# .git/hooks/pre-push
cargo fmt --all -- --check && cargo clippy --workspace -- -D warnings
```

> Приёмы `Makefile.toml` см. в главе [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md).

---

### 🏋️ Упражнения

#### 🟢 Упражнение 1: примените три приёма

Возьмите три приёма из главы и примените их к существующему проекту Rust. Какой дал наибольший эффект?

<details>
<summary>Решение</summary>

Обычно наибольший эффект даёт такое сочетание.

1. **`[profile.dev.package."*"] opt-level = 2`** сразу ускоряет работу в режиме разработки: в 2–10 раз для кода с интенсивным разбором.

2. **`CARGO_ENCODED_RUSTFLAGS`** убирает ложные падения CI из-за предупреждений сторонних крейтов.

3. **`cargo-hack --each-feature`** обычно находит хотя бы одну сломанную комбинацию возможностей в проекте с тремя и более возможностями.

```bash
# Приём 5:
echo '[profile.dev.package."*"]' >> Cargo.toml
echo 'opt-level = 2' >> Cargo.toml

# Приём 7 в CI:
# Замените RUSTFLAGS на CARGO_ENCODED_RUSTFLAGS

# Приём 3:
cargo install cargo-hack
cargo hack check --each-feature --no-dev-deps
```
</details>

#### 🟡 Упражнение 2: дедупликация дерева зависимостей

Запустите `cargo tree --duplicates` на настоящем проекте. Устраните хотя бы один повтор. Измерьте время сборки до и после.

<details>
<summary>Решение</summary>

```bash
# До
time cargo build --release 2>&1 | tail -1
cargo tree --duplicates | wc -l  # Считаем строки повторов

# Находим и исправляем один повтор
cargo tree --duplicates
cargo tree --invert --package <duplicate-crate>@<old-version>
cargo update -p <parent-crate>

# После
time cargo build --release 2>&1 | tail -1
cargo tree --duplicates | wc -l  # Должно стать меньше

# Обычный результат: время сборки меньше на 5–15 %
# на каждый устранённый повтор, особенно для тяжёлых
# крейтов вроде syn и tokio
```
</details>

### Главное

- Применяйте `CARGO_ENCODED_RUSTFLAGS` вместо `RUSTFLAGS`: так сторонние сценарии сборки не ломают CI
- `[profile.dev.package."*"] opt-level = 2` — самый заметный приём для удобства разработки
- Настройка кэша, то есть `save-if` только для `main`, не даёт кэшу CI разрастаться в активных репозиториях
- `cargo tree --duplicates` и `cargo update` бесплатно ускоряют сборку. Проводите дедупликацию раз в месяц
- Запускайте `cargo make pre-push` локально: это экономит неудачные круги CI

---
