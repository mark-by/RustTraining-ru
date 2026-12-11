# Хватит слов: покажите код

> **Что вы изучите:** первую программу на Rust: `fn main()`, `println!()` и то, чем макросы Rust принципиально отличаются от макросов препроцессора C и C++. К концу главы вы сможете писать, собирать и запускать простые программы на Rust.

```rust
fn main() {
    println!("Hello world from Rust");
}
```
- Этот синтаксис покажется знакомым всем, кто работал с языками в стиле C
    - Все функции в Rust начинаются с ключевого слова ```fn```
    - Точка входа исполняемых файлов по умолчанию это ```main()```
    - ```println!``` выглядит как функция, но на самом деле это **макрос**. Макросы Rust сильно отличаются от макросов препроцессора C и C++: они гигиеничны, типобезопасны и работают с деревом синтаксиса, а не с текстовой подстановкой
- Два удобных способа быстро попробовать фрагменты кода на Rust:
    - **Онлайн**: [Rust Playground](https://play.rust-lang.org/). Вставьте код, нажмите Run, поделитесь результатом. Установка не нужна
    - **Локальная оболочка**: установите [`evcxr_repl`](https://github.com/evcxr/evcxr) для интерактивной оболочки Rust, как оболочка Python, но для Rust:
```bash
cargo install --locked evcxr_repl
evcxr   # Запуск оболочки: вводите выражения Rust интерактивно
```

### Локальная установка Rust
- Rust можно установить локально одним из способов
    - Windows: https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe
    - Linux и WSL: ```curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh```
- Экосистема Rust состоит из следующих частей
    - ```rustc``` это отдельный компилятор, но напрямую его применяют редко
    - Основной инструмент ```cargo``` это универсальное средство: управление зависимостями, сборка, тестирование, форматирование, статический анализ и прочее
    - Набор инструментов Rust выпускается в каналах ```stable```, ```beta``` и ```nightly```, экспериментальном; мы будем работать со ```stable```. Команда ```rustup update``` обновляет установку ```stable```, которая выходит каждые шесть недель
- Также установим расширение ```rust-analyzer``` для VSCode

# Пакеты Rust, то есть крейты
- Исполняемые файлы Rust создаются из пакетов, далее крейтов
    - Крейт может быть самостоятельным или зависеть от других крейтов. Крейты зависимостей бывают локальными и удалёнными. Сторонние крейты обычно скачивают из центрального хранилища ```crates.io```.
    - Инструмент ```cargo``` сам скачивает крейты и их зависимости. По смыслу это соответствует компоновке с библиотеками C
    - Зависимости крейта описываются в файле ```Cargo.toml```. Он же задаёт вид цели крейта: самостоятельный исполняемый файл, статическая библиотека, динамическая библиотека, что бывает редко
    - Справка: https://doc.rust-lang.org/cargo/reference/cargo-targets.html

## Cargo и традиционные системы сборки C

### Сравнение управления зависимостями

```mermaid
graph TD
    subgraph "Традиционная сборка на C"
        CC["Исходные файлы C<br/>(.c, .h)"]
        CM["Makefile или CMake<br/>вручную"]
        CL["Компоновщик"]
        CB["Готовый файл"]
        
        CC --> CM
        CM --> CL
        CL --> CB
        
        CDep["Ручное управление<br/>зависимостями"]
        CLib1["libcurl-dev<br/>(apt install)"]
        CLib2["libjson-dev<br/>(apt install)"]
        CInc["Пути включения вручную<br/>-I/usr/include/curl"]
        CLink["Компоновка вручную<br/>-lcurl -ljson"]
        
        CDep --> CLib1
        CDep --> CLib2
        CLib1 --> CInc
        CLib2 --> CInc
        CInc --> CM
        CLink --> CL
        
        C_ISSUES["[ERROR] Конфликты версий<br/>[ERROR] Различия платформ<br/>[ERROR] Нет зависимостей<br/>[ERROR] Важен порядок компоновки<br/>[ERROR] Автоматических обновлений нет"]
    end
    
    subgraph "Сборка на Rust через cargo"
        RS["Исходные файлы Rust<br/>(.rs)"]
        CT["Cargo.toml<br/>[dependencies]<br/>reqwest = '0.11'<br/>serde_json = '1.0'"]
        CRG["Система сборки cargo"]
        RB["Готовый файл"]
        
        RS --> CRG
        CT --> CRG
        CRG --> RB
        
        CRATES["crates.io<br/>(хранилище пакетов)"]
        DEPS["Автоматическое разрешение<br/>зависимостей"]
        LOCK["Cargo.lock<br/>(фиксация версий)"]
        
        CRATES --> DEPS
        DEPS --> CRG
        CRG --> LOCK
        
        R_BENEFITS["[OK] Семантическое версионирование<br/>[OK] Автоматическая загрузка<br/>[OK] Кроссплатформенность<br/>[OK] Транзитивные зависимости<br/>[OK] Воспроизводимые сборки"]
    end
    
    style C_ISSUES fill:#ff6b6b,color:#000
    style R_BENEFITS fill:#91e5a3,color:#000
    style CM fill:#ffa07a,color:#000
    style CDep fill:#ffa07a,color:#000
    style CT fill:#91e5a3,color:#000
    style CRG fill:#91e5a3,color:#000
    style DEPS fill:#91e5a3,color:#000
    style CRATES fill:#91e5a3,color:#000
```

### Структура проекта cargo

```text
my_project/
|-- Cargo.toml          # настройка проекта, как package.json
|-- Cargo.lock          # точные версии зависимостей, создаётся сам
|-- src/
|   |-- main.rs         # точка входа исполняемого файла
|   |-- lib.rs          # корень библиотеки, если создаётся библиотека
|   `-- bin/            # дополнительные исполняемые цели
|-- tests/              # интеграционные тесты
|-- examples/           # примеры кода
|-- benches/            # замеры производительности
`-- target/             # результаты сборки, как build/ или obj/ в C
    |-- debug/          # отладочная сборка: быстрая сборка, медленная работа
    `-- release/        # выпускная сборка: медленная сборка, быстрая работа
```

### Частые команды cargo

```mermaid
graph LR
    subgraph "Жизненный цикл проекта"
        NEW["cargo new my_project<br/>[ПАПКА] создание проекта"]
        CHECK["cargo check<br/>[ПОИСК] быстрая проверка синтаксиса"]
        BUILD["cargo build<br/>[СБОРКА] компиляция проекта"]
        RUN["cargo run<br/>[ЗАПУСК] сборка и выполнение"]
        TEST["cargo test<br/>[ТЕСТ] запуск всех тестов"]
        
        NEW --> CHECK
        CHECK --> BUILD
        BUILD --> RUN
        BUILD --> TEST
    end
    
    subgraph "Дополнительные команды"
        UPDATE["cargo update<br/>[ОБНОВЛЕНИЕ] обновление зависимостей"]
        FORMAT["cargo fmt<br/>[ФОРМАТ] форматирование кода"]
        LINT["cargo clippy<br/>[АНАЛИЗ] замечания и советы"]
        DOC["cargo doc<br/>[КНИГИ] создание документации"]
        PUBLISH["cargo publish<br/>[ПАКЕТ] публикация на crates.io"]
    end
    
    subgraph "Профили сборки"
        DEBUG["cargo build<br/>(профиль debug)<br/>Быстрая сборка<br/>Медленная работа<br/>Отладочные символы"]
        RELEASE["cargo build --release<br/>(профиль release)<br/>Медленная сборка<br/>Быстрая работа<br/>С оптимизацией"]
    end
    
    style NEW fill:#a3d5ff,color:#000
    style CHECK fill:#91e5a3,color:#000
    style BUILD fill:#ffa07a,color:#000
    style RUN fill:#ffcc5c,color:#000
    style TEST fill:#c084fc,color:#000
    style DEBUG fill:#94a3b8,color:#000
    style RELEASE fill:#ef4444,color:#000
```

# Пример: cargo и крейты
- В этом примере у нас самостоятельный крейт-исполняемый файл без других зависимостей
- Создайте крейт ```helloworld``` такими командами
```bash
cargo new helloworld
cd helloworld
cat Cargo.toml
```
- По умолчанию ```cargo run``` собирает и запускает версию ```debug```, то есть без оптимизации. Чтобы запустить версию ```release```, применяйте ```cargo run --release```
- Сам исполняемый файл лежит в папке ```target```, внутри ```debug``` или ```release```
- Вы могли заметить файл ```Cargo.lock``` рядом с исходным кодом. Он создаётся автоматически, и править его вручную не нужно
    - К назначению ```Cargo.lock``` мы вернёмся позже
