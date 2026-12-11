<div style="background-color: #d9d9d9; padding: 16px; border-radius: 6px; color: #000000;">

**License** This project is dual-licensed under the [MIT License](LICENSE) and [Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE-DOCS).

</div>

<div style="background-color: #d9d9d9; padding: 16px; border-radius: 6px; color: #000000;">

**Trademarks** This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos is subject to those third-party's policies.

</div>

# Учебные книги по Rust

Семь учебных курсов по Rust для разработчиков с разным опытом. Курс также содержит углублённые материалы по асинхронности, продвинутым приёмам и инженерным практикам.

Материал объединяет собственный текст с идеями и примерами из лучших источников по Rust. Цель курса — дать полное и технически точное изложение. Курс собирает знания из книг, блогов, докладов и видеосерий в единую последовательность.

> **Отказ от ответственности:** книги — учебный материал, а не нормативный справочник. Авторы стремятся к точности, но материал может содержать ошибки. Проверяйте важные детали по [официальной документации Rust](https://doc.rust-lang.org/) и [Rust Reference](https://doc.rust-lang.org/reference/).

### Источники и благодарности

- [**The Rust Programming Language**](https://doc.rust-lang.org/book/) — основа всего курса
- [**Jon Gjengset**](https://www.youtube.com/c/JonGjengset) — разборы внутреннего устройства Rust, серия `Crust of Rust`
- [**withoutboats**](https://without.boats/blog/) — устройство асинхронности, `Pin`, модель фьючеров
- [**fasterthanlime (Amos)**](https://fasterthanli.me/) — системное программирование с основ, подробные разборы
- [**Mara Bos**](https://marabos.nl/) — книга *Rust Atomics and Locks*, примитивы синхронизации
- [**Aleksey Kladov (matklad)**](https://matklad.github.io/) — устройство rust-analyzer, проектирование API, приёмы обработки ошибок
- [**Niko Matsakis**](https://smallcultfollowing.com/babysteps/) — проектирование языка, внутреннее устройство borrow checker, Polonius
- [**Rust by Example**](https://doc.rust-lang.org/rust-by-example/) и [**Rustonomicon**](https://doc.rust-lang.org/nomicon/) — практические примеры и разбор `unsafe`
- [**This Week in Rust**](https://this-week-in-rust.org/) — находки сообщества, которые легли в основу многих примеров
- [**Binary Musings - Tag(Rust)**](https://binarymusings.org/posts/category/rust/) — подробный разбор внутреннего устройства Rust
- …и многие другие участники **сообщества Rust**. Их статьи, доклады, RFC и обсуждения на форумах повлияли на материал. Список слишком велик для полного перечисления.

## 📖 Как начать читать

Выберите книгу по своему опыту. Книги сгруппированы по сложности, чтобы вы построили путь обучения:

| Уровень | Описание |
|-------|-------------|
| 🟢 **Переход** | Изучение Rust после другого языка. Начните с этих книг |
| 🔵 **Углублённое изучение** | Разбор одной крупной подсистемы Rust |
| 🟡 **Продвинутый уровень** | Приёмы и техники для опытных разработчиков на Rust |
| 🟣 **Экспертный уровень** | Типы и доказательства корректности на уровне компилятора |
| 🟤 **Практики** | Инженерия, инструменты и промышленная эксплуатация |

| Книга | Уровень | Для кого |
|------|-------|-------------|
| [**Rust для программистов на C/C++**](https://microsoft.github.io/RustTraining/c-cpp-book/) | 🟢 Переход | Семантика перемещения, RAII, FFI, встраиваемые системы, no_std |
| [**Rust для программистов на C#**](https://microsoft.github.io/RustTraining/csharp-book/) | 🟢 Переход | Swift / C# / Java → владение и система типов |
| [**Rust для программистов на Python**](https://microsoft.github.io/RustTraining/python-book/) | 🟢 Переход | Динамическая типизация → статическая, параллелизм без GIL |
| [**Асинхронный Rust**](https://microsoft.github.io/RustTraining/async-book/) | 🔵 Углублённое изучение | Tokio, потоки данных, безопасная отмена |
| [**Паттерны Rust**](https://microsoft.github.io/RustTraining/rust-patterns-book/) | 🟡 Продвинутый уровень | Pin, аллокаторы, структуры без блокировок, unsafe |
| [**Корректность через типы**](https://microsoft.github.io/RustTraining/type-driven-correctness-book/) | 🟣 Экспертный уровень | Типовые состояния, фантомные типы, токены полномочий |
| [**Инженерные практики Rust**](https://microsoft.github.io/RustTraining/engineering-book/) | 🟤 Практики | Сценарии сборки, кросс-компиляция, CI/CD, Miri |

В каждой книге 15–16 глав. Главы содержат диаграммы Mermaid, редактируемые примеры Rust, упражнения и полнотекстовый поиск.

> **Совет:** откройте готовые книги с навигацией и поиском на [сайте GitHub Pages](https://microsoft.github.io/RustTraining/).
>
> **Локальный просмотр:** для чтения без сети или работы над материалом. Сначала [установите Rust](https://rustup.rs/).
> ```
> git clone https://github.com/microsoft/RustTraining.git
> cd RustTraining
> cargo install mdbook mdbook-mermaid
> cargo xtask serve    # http://localhost:3000
> ```

---

## 🔧 Для сопровождающих

<details>
<summary>Сборка, запуск и правка книг на локальной машине</summary>

### Требования

Установите [Rust через **rustup**](https://rustup.rs/), если он ещё не установлен. Затем выполните команды.

```bash
cargo install mdbook@0.4.52 mdbook-mermaid@0.14.0
```

### Клонируйте репозиторий

```bash
git clone https://github.com/microsoft/RustTraining.git
cd RustTraining
```

### Сборка и запуск

```bash
cargo xtask build               # Собрать все книги в site/ для локального просмотра
cargo xtask serve               # Собрать и запустить сервер на http://localhost:3000
cargo xtask deploy              # Собрать все книги в docs/ для GitHub Pages
cargo xtask clean               # Удалить site/ и docs/
```

Чтобы собрать или запустить одну книгу, выполните команды в её каталоге:

```bash
cd c-cpp-book && mdbook serve --open    # http://localhost:3000
```

### Развёртывание

Сайт разворачивается на GitHub Pages автоматически при отправке изменений в ветку `main`. Процесс задаёт файл `.github/workflows/pages.yml`. Ручные действия не нужны.

</details>
