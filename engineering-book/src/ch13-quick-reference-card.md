# Справочная карточка

### Шпаргалка: команды под рукой

```bash
# ─── Сценарии сборки ───
cargo build                          # Сначала компилирует build.rs, затем крейт
cargo build -vv                      # Подробный вывод, включая вывод build.rs

# ─── Кросс-компиляция ───
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
cargo zigbuild --release --target x86_64-unknown-linux-gnu.2.17
cross build --release --target aarch64-unknown-linux-gnu

# ─── Измерение быстродействия ───
cargo bench                          # Все измерения
cargo bench -- parse                 # Измерения, совпадающие с "parse"
cargo flamegraph -- --args           # Пламенный граф по файлу
perf record -g ./target/release/bin  # Запись данных perf
perf report                          # Просмотр данных perf

# ─── Покрытие ───
cargo llvm-cov --html                # Отчёт HTML
cargo llvm-cov --lcov --output-path lcov.info
cargo llvm-cov --workspace --fail-under-lines 80
cargo tarpaulin --out Html           # Альтернативный инструмент

# ─── Проверка безопасности ───
cargo +nightly miri test             # Тесты под Miri
MIRIFLAGS="-Zmiri-disable-isolation" cargo +nightly miri test
valgrind --leak-check=full ./target/debug/binary
RUSTFLAGS="-Zsanitizer=address" cargo +nightly test -Zbuild-std --target x86_64-unknown-linux-gnu

# ─── Аудит и цепочка поставок ───
cargo audit                          # Поиск известных уязвимостей
cargo audit --deny warnings          # Ошибка CI при любом уведомлении
cargo deny check                     # Лицензии, уведомления, запреты, источники
cargo deny list                      # Все лицензии в дереве зависимостей
cargo vet                            # Проверка доверия к цепочке поставок
cargo outdated --workspace           # Устаревшие зависимости
cargo semver-checks                  # Несовместимые изменения API
cargo geiger                         # Считает unsafe в дереве зависимостей

# ─── Оптимизация двоичного файла ───
cargo bloat --release --crates       # Вклад каждого крейта в размер
cargo bloat --release -n 20          # 20 самых больших функций
cargo +nightly udeps --workspace     # Неиспользуемые зависимости
cargo machete                        # Быстрый поиск неиспользуемых зависимостей
cargo expand --lib module::name      # Раскрытие макросов
cargo msrv find                      # Поиск минимальной версии Rust
cargo clippy --fix --workspace --allow-dirty  # Автоисправление предупреждений

# ─── Ускорение компиляции ───
export RUSTC_WRAPPER=sccache         # Общий кэш компиляции
sccache --show-stats                 # Статистика попаданий в кэш
cargo nextest run                    # Более быстрый запуск тестов
cargo nextest run --retries 2        # Повторы нестабильных тестов

# ─── Платформенная инженерия ───
cargo check --target thumbv7em-none-eabihf   # Проверка сборки no_std
cargo build --target x86_64-pc-windows-gnu   # Кросс-компиляция для Windows
cargo xwin build --target x86_64-pc-windows-msvc  # Кросс-компиляция с ABI MSVC
cfg!(target_os = "linux")                    # Условие cfg времени компиляции, даёт bool

# ─── Выпуск ───
cargo release patch --dry-run        # Предпросмотр выпуска
cargo release patch --execute        # Версия, фиксация, тег, публикация
cargo dist plan                      # Предпросмотр файлов выпуска
```

### Таблица решений: какой инструмент когда

| Цель | Инструмент | Когда применять |
|------|------|-------------|
| Встроить хеш git и сведения о сборке | `build.rs` | Нужна прослеживаемость двоичного файла |
| Собрать код C вместе с Rust | Крейт `cc` в `build.rs` | FFI к небольшим библиотекам C |
| Сгенерировать код из схем | `prost-build` и `tonic-build` | Protobuf, gRPC, FlatBuffers |
| Слинковать системную библиотеку | `pkg-config` в `build.rs` | OpenSSL, libpci, systemd |
| Статический файл Linux | `--target x86_64-unknown-linux-musl` | Контейнеры и облако |
| Старая glibc | `cargo-zigbuild` | Совместимость с RHEL 7 и CentOS 7 |
| Файл для сервера ARM | `cross` или `cargo-zigbuild` | Развёртывание на Graviton и Ampere |
| Статистические измерения | Criterion.rs | Поиск регрессий быстродействия |
| Быстрая проверка быстродействия | Divan | Профилирование при разработке |
| Поиск горячих участков | `cargo flamegraph` и `perf` | Когда измерение нашло медленный код |
| Покрытие строк и ветвей | `cargo-llvm-cov` | Пороги в CI, поиск пробелов |
| Быстрая проверка покрытия | `cargo-tarpaulin` | Разработка на локальной машине |
| Поиск неопределённого поведения Rust | Miri | Код `unsafe` на чистом Rust |
| Целостность памяти в FFI | Valgrind memcheck | Смешанный код Rust и C |
| Поиск гонок данных | TSan или Miri | Одновременный код `unsafe` |
| Поиск переполнения буфера | ASan | Арифметика указателей в `unsafe` |
| Поиск утечек | Valgrind или LSan | Сервисы с долгой работой |
| Аналог CI на локальной машине | `cargo-make` | Автоматизация работы разработчика |
| Проверки перед фиксацией | `cargo-husky` или хуки git | Найти проблемы до отправки |
| Автоматический выпуск | `cargo-release` и `cargo-dist` | Версии и распространение |
| Аудит зависимостей | `cargo-audit` и `cargo-deny` | Безопасность цепочки поставок |
| Проверка лицензий | `cargo-deny`, раздел лицензий | Коммерческие проекты |
| Доверие к цепочке поставок | `cargo-vet` | Среды с высокими требованиями |
| Устаревшие зависимости | `cargo-outdated` | Плановое обслуживание |
| Несовместимые изменения | `cargo-semver-checks` | Публикация крейтов-библиотек |
| Анализ дерева зависимостей | `cargo tree --duplicates` | Дедупликация и сокращение |
| Анализ размера файла | `cargo-bloat` | Системы с ограничением размера |
| Неиспользуемые зависимости | `cargo-udeps` и `cargo-machete` | Сокращение времени сборки и размера |
| Настройка LTO | `lto = true` или `"thin"` | Оптимизация файла выпуска |
| Файл минимального размера | `opt-level = "z"` и `strip = true` | Встраиваемые системы, WASM, контейнеры |
| Аудит `unsafe` | `cargo-geiger` | Проверка политики безопасности |
| Отладка макросов | `cargo-expand` | Отладка derive и `macro_rules!` |
| Быстрая линковка | Линковщик `mold` | Внутренний цикл разработки |
| Кэш компиляции | `sccache` | Скорость сборки в CI и локально |
| Быстрые тесты | `cargo-nextest` | Скорость тестов в CI и локально |
| Соблюдение MSRV | `cargo-msrv` | Публикация библиотек |
| Библиотека `no_std` | `#![no_std]` и `default-features = false` | Встраиваемые системы, UEFI, WASM |
| Кросс-компиляция для Windows | `cargo-xwin` или MinGW | Сборки Linux → Windows |
| Абстракция платформы | `#[cfg]` и трейт | Код для нескольких ОС |
| Вызовы API Windows | `windows-sys` или крейт `windows` | Родные функции Windows |
| Общее время работы | `hyperfine` | Сравнение всего файла до и после |
| Тестирование свойств | `proptest` | Поиск крайних случаев, устойчивость разборщика |
| Тестирование снимками | `insta` | Проверка больших структурированных выводов |
| Фаззинг с покрытием | `cargo-fuzz` | Поиск аварий в разборщиках |
| Проверка модели одновременности | `loom` | Структуры без блокировок, порядок атомиков |
| Проверка комбинаций возможностей | `cargo-hack` | Крейты с несколькими `#[cfg]` |
| Быстрые проверки UB | `cargo-careful` | Защита CI, легче Miri |
| Пересборка при сохранении | `cargo-watch` | Плотный цикл обратной связи |
| Документация рабочего пространства | `cargo doc` и rustdoc | Поиск API, ввод новых участников, проверка ссылок |
| Воспроизводимые сборки | `--locked` и `SOURCE_DATE_EPOCH` | Проверка целостности выпуска |
| Настройка кэша CI | `Swatinem/rust-cache@v2` | Сокращение времени сборки |
| Политика проверок рабочего пространства | `[workspace.lints]` в Cargo.toml | Единые проверки Clippy и rustc |
| Автоисправление предупреждений | `cargo clippy --fix` | Автоматическая уборка мелочей |

### Что читать дальше

| Тема | Источник |
|-------|----------|
| Сценарии сборки Cargo | [Cargo Book — Build Scripts](https://doc.rust-lang.org/cargo/reference/build-scripts.html) |
| Кросс-компиляция | [Rust Cross-Compilation](https://rust-lang.github.io/rustup/cross-compilation.html) |
| Инструмент `cross` | [cross-rs/cross](https://github.com/cross-rs/cross) |
| `cargo-zigbuild` | [cargo-zigbuild docs](https://github.com/rust-cross/cargo-zigbuild) |
| Criterion.rs | [Criterion User Guide](https://bheisler.github.io/criterion.rs/book/) |
| Divan | [Divan docs](https://github.com/nvzqz/divan) |
| `cargo-llvm-cov` | [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) |
| `cargo-tarpaulin` | [tarpaulin docs](https://github.com/xd009642/tarpaulin) |
| Miri | [Miri GitHub](https://github.com/rust-lang/miri) |
| Санитайзеры в Rust | [rustc Sanitizer docs](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/sanitizer.html) |
| `cargo-make` | [cargo-make book](https://sagiegurari.github.io/cargo-make/) |
| `cargo-release` | [cargo-release docs](https://github.com/crate-ci/cargo-release) |
| `cargo-dist` | [cargo-dist docs](https://axodotdev.github.io/cargo-dist/book/) |
| Оптимизация по профилю | [Rust PGO guide](https://doc.rust-lang.org/rustc/profile-guided-optimization.html) |
| Пламенные графы | [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph) |
| `cargo-deny` | [cargo-deny docs](https://embarkstudios.github.io/cargo-deny/) |
| `cargo-vet` | [cargo-vet docs](https://mozilla.github.io/cargo-vet/) |
| `cargo-audit` | [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit) |
| `cargo-bloat` | [cargo-bloat](https://github.com/RazrFalcon/cargo-bloat) |
| `cargo-udeps` | [cargo-udeps](https://github.com/est31/cargo-udeps) |
| `cargo-geiger` | [cargo-geiger](https://github.com/geiger-rs/cargo-geiger) |
| `cargo-semver-checks` | [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) |
| `cargo-nextest` | [nextest docs](https://nexte.st/) |
| `sccache` | [sccache](https://github.com/mozilla/sccache) |
| Линковщик `mold` | [mold](https://github.com/rui314/mold) |
| `cargo-msrv` | [cargo-msrv](https://github.com/foresterre/cargo-msrv) |
| LTO | [rustc Codegen Options](https://doc.rust-lang.org/rustc/codegen-options/index.html) |
| Профили Cargo | [Cargo Book — Profiles](https://doc.rust-lang.org/cargo/reference/profiles.html) |
| `no_std` | [Rust Embedded Book](https://docs.rust-embedded.org/book/) |
| Крейт `windows-sys` | [windows-rs](https://github.com/microsoft/windows-rs) |
| `cargo-xwin` | [cargo-xwin docs](https://github.com/rust-cross/cargo-xwin) |
| `cargo-hack` | [cargo-hack](https://github.com/taiki-e/cargo-hack) |
| `cargo-careful` | [cargo-careful](https://github.com/RalfJung/cargo-careful) |
| `cargo-watch` | [cargo-watch](https://github.com/watchexec/cargo-watch) |
| Кэш CI для Rust | [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache) |
| Документация rustdoc | [Rustdoc Book](https://doc.rust-lang.org/rustdoc/) |
| Условная компиляция | [Rust Reference — cfg](https://doc.rust-lang.org/reference/conditional-compilation.html) |
| Rust для встраиваемых систем | [Awesome Embedded Rust](https://github.com/rust-embedded/awesome-embedded-rust) |
| `hyperfine` | [hyperfine](https://github.com/sharkdp/hyperfine) |
| `proptest` | [proptest](https://github.com/proptest-rs/proptest) |
| `insta` | [insta snapshot testing](https://insta.rs/) |
| `cargo-fuzz` | [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) |
| `loom` | [loom concurrency testing](https://github.com/tokio-rs/loom) |

---

*Справочное приложение к книгам «Паттерны Rust» и «Корректность через типы».*

*Версия 1.3. Добавлены `cargo-hack`, `cargo-careful`, `cargo-watch`, `cargo doc`, воспроизводимые сборки, стратегии кэширования CI, итоговое упражнение и карта зависимостей глав.*
