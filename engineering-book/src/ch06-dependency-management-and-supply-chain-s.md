# Управление зависимостями и безопасность цепочки поставок 🟢

> **Что вы изучите:**
> - Поиск известных уязвимостей через `cargo-audit`
> - Проверку лицензий, уведомлений и источников через `cargo-deny`
> - Проверку доверия к цепочке поставок через `cargo-vet` от Mozilla
> - Отслеживание устаревших зависимостей и несовместимых изменений API
> - Просмотр и дедупликацию дерева зависимостей
>
> **Связанные главы:** [профили выпуска](ch07-release-profiles-and-binary-size.md) — `cargo-udeps` находит неиспользуемые зависимости · [конвейер CI/CD](ch11-putting-it-all-together-a-production-cic.md) — задания `audit` и `deny` в конвейере · [сценарии сборки](ch01-build-scripts-buildrs-in-depth.md) — `build-dependencies` тоже часть цепочки поставок

Двоичный файл Rust содержит не только ваш код: в нём все транзитивные зависимости из `Cargo.lock`. Уязвимость, нарушение лицензии или вредоносный крейт в этом дереве становятся *вашей* проблемой. Глава описывает инструменты, которые делают управление зависимостями проверяемым и автоматическим.

### cargo-audit: поиск известных уязвимостей

[`cargo-audit`](https://github.com/rustsec/rustsec/tree/main/cargo-audit) сверяет `Cargo.lock` с [базой RustSec](https://rustsec.org/). База отслеживает известные уязвимости опубликованных крейтов.

```bash
# Установка
cargo install cargo-audit

# Поиск известных уязвимостей
cargo audit

# Вывод:
# Crate:     chrono
# Version:   0.4.19
# Title:     Potential segfault in localtime_r invocations
# Date:      2020-11-10
# ID:        RUSTSEC-2020-0159
# URL:       https://rustsec.org/advisories/RUSTSEC-2020-0159
# Solution:  Upgrade to >= 0.4.20

# Проверка с ошибкой CI при уязвимостях
cargo audit --deny warnings

# Вывод JSON для автоматической обработки
cargo audit --json

# Исправление через обновление Cargo.lock
cargo audit fix
```

**Интеграция в CI:**

```yaml
# .github/workflows/audit.yml
name: Security Audit
on:
  schedule:
    - cron: '0 0 * * *'  # Ежедневная проверка: уведомления появляются постоянно
  push:
    paths: ['Cargo.lock']

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: rustsec/audit-check@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
```

### cargo-deny: проверка политик

[`cargo-deny`](https://github.com/EmbarkStudios/cargo-deny) выходит далеко за рамки уязвимостей. Он проверяет четыре направления:

1. **Уведомления**: известные уязвимости, как в `cargo-audit`
2. **Лицензии**: список разрешённых и запрещённых лицензий
3. **Запреты**: запрещённые крейты и повторяющиеся версии
4. **Источники**: разрешённые реестры и git-источники

```bash
# Установка
cargo install cargo-deny

# Создаём конфигурацию
cargo deny init
# Создаёт deny.toml с настройками по умолчанию и пояснениями

# Все проверки
cargo deny check

# Отдельные проверки
cargo deny check advisories
cargo deny check licenses
cargo deny check bans
cargo deny check sources
```

**Пример `deny.toml`:**

```toml
# deny.toml

[advisories]
vulnerability = "deny"        # Ошибка при известных уязвимостях
unmaintained = "warn"         # Предупреждение о крейтах без поддержки
yanked = "deny"               # Ошибка при отозванных крейтах
notice = "warn"               # Предупреждение об информационных уведомлениях

[licenses]
allow = [
    "MIT",
    "Apache-2.0",
    "BSD-2-Clause",
    "BSD-3-Clause",
    "ISC",
    "Unicode-DFS-2016",
]
copyleft = "deny"             # В проекте нет GPL, LGPL и AGPL
default = "deny"              # Запрещаем всё, что не разрешено явно

[bans]
multiple-versions = "warn"    # Предупреждение, если крейт есть в двух версиях
wildcards = "deny"            # Запрещаем путь "*" в зависимостях
highlight = "all"             # Показываем все повторы, а не только первый

# Запрещаем конкретные проблемные крейты
deny = [
    # openssl-sys тянет OpenSSL на C: предпочитаем rustls
    { name = "openssl-sys", wrappers = ["native-tls"] },
]

# Разрешаем конкретные повторяющиеся версии, если без них нельзя
[[bans.skip]]
name = "syn"
version = "1.0"               # syn 1.x и 2.x часто сосуществуют

[sources]
unknown-registry = "deny"     # Разрешаем только crates.io
unknown-git = "deny"          # Запрещаем произвольные зависимости из git
allow-registry = ["https://github.com/rust-lang/crates.io-index"]
```

**Проверка лицензий** особенно полезна коммерческим проектам:

```bash
# Какие лицензии есть в дереве зависимостей
cargo deny list

# Вывод:
# MIT          — 127 crates
# Apache-2.0   — 89 crates
# BSD-3-Clause — 12 crates
# MPL-2.0      — 3 crates   ← возможна юридическая проверка
# Unicode-DFS  — 1 crate
```

### cargo-vet: проверка доверия

[`cargo-vet`](https://github.com/mozilla/cargo-vet) от Mozilla отвечает на другой вопрос. Не «есть ли в крейте известные ошибки», а «проверил ли этот код доверенный человек».

```bash
# Установка
cargo install cargo-vet

# Инициализация: создаёт каталог supply-chain
cargo vet init

# Какие крейты нужно проверить
cargo vet

# После проверки крейта выдаём подтверждение
cargo vet certify serde 1.0.203
# Записывает, что serde 1.0.203 проверен по вашим критериям

# Импортируем проверки доверенных организаций
cargo vet import mozilla
cargo vet import google
cargo vet import bytecode-alliance
```

**Как это устроено:**

```text
supply-chain/
├── audits.toml       ← подтверждения проверок вашей команды
├── config.toml       ← настройки доверия и критерии
└── imports.lock      ← зафиксированные импорты других организаций
```

`cargo-vet` нужен организациям с жёсткими требованиями к цепочке поставок: государственные структуры, финансы, инфраструктура. Большинству команд хватает `cargo-deny`.

### cargo-outdated и cargo-semver-checks

**`cargo-outdated`** находит зависимости с новыми версиями:

```bash
cargo install cargo-outdated

cargo outdated --workspace
# Вывод:
# Name        Project  Compat  Latest   Kind
# serde       1.0.193  1.0.203 1.0.203  Normal
# regex       1.9.6    1.10.4  1.10.4   Normal
# thiserror   1.0.50   1.0.61  2.0.3    Normal  ← доступна новая мажорная версия
```

**`cargo-semver-checks`** находит несовместимые изменения API до публикации. Это важно для крейтов-библиотек:

```bash
cargo install cargo-semver-checks

# Проверяем совместимость изменений с semver
cargo semver-checks

# Вывод:
# ✗ Function `parse_gpu_csv` is now private (was public)
#   → This is a BREAKING change. Bump MAJOR version.
#
# ✗ Struct `GpuInfo` has a new required field `power_limit_w`
#   → This is a BREAKING change. Bump MAJOR version.
#
# ✓ Function `parse_gpu_csv_v2` was added (non-breaking)
```

### cargo-tree: просмотр и дедупликация зависимостей

`cargo tree` входит в Cargo, установка не нужна. Он помогает понять граф зависимостей:

```bash
# Полное дерево зависимостей
cargo tree

# Почему в дереве есть конкретный крейт
cargo tree --invert --package openssl-sys
# Все пути от вашего крейта к openssl-sys

# Повторяющиеся версии
cargo tree --duplicates
# Вывод:
# syn v1.0.109
# └── serde_derive v1.0.193
#
# syn v2.0.48
# ├── thiserror-impl v1.0.56
# └── tokio-macros v2.2.0

# Только прямые зависимости
cargo tree --depth 1

# Возможности зависимостей
cargo tree --format "{p} {f}"

# Общее число зависимостей
cargo tree | wc -l
```

**Стратегия дедупликации.** Когда `cargo tree --duplicates` показывает один крейт в двух мажорных версиях, проверьте, можно ли обновить цепочку и объединить их. Каждый повтор добавляет время компиляции и размер файла.

### Применение: гигиена зависимостей рабочего пространства

Рабочее пространство применяет `[workspace.dependencies]` для централизованного управления версиями. Это хорошая практика. Вместе с [`cargo tree --duplicates`](ch07-release-profiles-and-binary-size.md) для анализа размера она предотвращает расхождение версий и лишний объём файла:

```toml
# Корневой Cargo.toml: все версии в одном месте
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = { version = "1.0", features = ["preserve_order"] }
regex = "1.10"
thiserror = "1.0"
anyhow = "1.0"
rayon = "1.8"
```

**Рекомендуемые дополнения для проекта:**

```bash
# Добавить в конвейер CI:
cargo deny init              # разовая настройка
cargo deny check             # каждый запрос на слияние: лицензии, уведомления, запреты
cargo audit --deny warnings  # каждая отправка: поиск уязвимостей
cargo outdated --workspace   # раз в неделю: доступные обновления
```

**Рекомендуемый `deny.toml` для проекта:**

```toml
[advisories]
vulnerability = "deny"
yanked = "deny"

[licenses]
allow = ["MIT", "Apache-2.0", "BSD-2-Clause", "BSD-3-Clause", "ISC", "Unicode-DFS-2016"]
copyleft = "deny"     # инструмент диагностики оборудования: без copyleft

[bans]
multiple-versions = "warn"   # отслеживаем повторы, пока не блокируем
wildcards = "deny"

[sources]
unknown-registry = "deny"
unknown-git = "deny"
```

### Конвейер проверки цепочки поставок

```mermaid
flowchart LR
    PR["Запрос на слияние"] --> AUDIT["cargo audit<br/>известные уязвимости"]
    AUDIT --> DENY["cargo deny check<br/>лицензии, запреты, источники"]
    DENY --> OUTDATED["cargo outdated<br/>раз в неделю"]
    OUTDATED --> SEMVER["cargo semver-checks<br/>только крейты-библиотеки"]

    AUDIT -->|"Ошибка"| BLOCK["❌ Блокируем слияние"]
    DENY -->|"Ошибка"| BLOCK
    SEMVER -->|"Несовместимое изменение"| BUMP["Поднимаем мажорную версию"]

    style BLOCK fill:#ff6b6b,color:#000
    style BUMP fill:#ffd43b,color:#000
    style PR fill:#e3f2fd,color:#000
```

### 🏋️ Упражнения

#### 🟢 Упражнение 1: проверьте свои зависимости

Запустите `cargo audit` и `cargo deny init && cargo deny check` на любом проекте Rust. Сколько уведомлений найдено? Сколько категорий лицензий в дереве?

<details>
<summary>Решение</summary>

```bash
cargo audit
# Отметьте уведомления: часто это chrono, time и старые крейты

cargo deny init
cargo deny list
# Показывает распределение лицензий: MIT (N), Apache-2.0 (N) и другие

cargo deny check
# Полная проверка по четырём направлениям
```
</details>

#### 🟡 Упражнение 2: найдите и устраните повтор зависимостей

Запустите `cargo tree --duplicates` в рабочем пространстве. Найдите крейт в двух версиях. Можно ли обновить `Cargo.toml` и объединить их? Измерьте влияние на время компиляции и размер файла.

<details>
<summary>Решение</summary>

```bash
cargo tree --duplicates
# Типичный случай: syn 1.x и syn 2.x

# Кто тянет старую версию:
cargo tree --invert --package syn@1.0.109
# Вывод: serde_derive 1.0.xxx -> syn 1.0.109

# Проверяем, использует ли новый serde_derive syn 2.x:
cargo update -p serde_derive
cargo tree --duplicates
# Если syn 1.x исчез, повтор устранён

# Измеряем влияние: до и после
time cargo build --release
cargo bloat --release --crates | head -20
```
</details>

### Главное

- `cargo audit` находит известные уязвимости. Запускайте его при каждой отправке и раз в день по расписанию
- `cargo deny` проверяет четыре направления: уведомления, лицензии, запреты и источники
- Применяйте `[workspace.dependencies]` для централизованного управления версиями в рабочем пространстве
- `cargo tree --duplicates` показывает лишний объём: каждый повтор добавляет время компиляции и размер файла
- `cargo-vet` нужен средам с высокими требованиями к безопасности. Большинству команд хватает `cargo-deny`

---
