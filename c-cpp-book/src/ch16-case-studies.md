# Обзор разборов случаев: перенос C++ на Rust

> **Что вы изучите:** выводы из настоящего переноса примерно 100 тысяч строк C++ в примерно 90 тысяч строк Rust в 20 с лишним крейтах. Пять главных преобразований и архитектурные решения за ними.

- Мы перенесли большую диагностическую систему на C++, около 100 тысяч строк, в реализацию на Rust. Получилось более 20 крейтов и около 90 тысяч строк
- В этом разделе показаны **настоящие приёмы**, не учебные примеры, а рабочий код
- Пять главных преобразований:

| **#** | **Приём C++** | **Приём Rust** | **Результат** |
|-------|----------------|-----------------|-----------|
| 1 | Иерархия классов и `dynamic_cast` | Диспетчеризация перечислением и `match` | было около 400 приведений, стало 0 |
| 2 | Дерево на `shared_ptr` и `enable_shared_from_this` | Арена и связи по индексам | циклических ссылок нет |
| 3 | Сырой указатель `Framework*` в каждом модуле | `DiagContext<'a>` с заимствованием по времени жизни | годность проверяется при компиляции |
| 4 | Объект на всё | Составные структуры состояния | проверяемость и модульность |
| 5 | `vector<unique_ptr<Base>>` везде | Объекты трейтов **только** там, где нужно, около 25 применений | статическая диспетчеризация по умолчанию |

### Показатели до и после

| **Показатель** | **C++, исходный код** | **Rust, переписанный код** |
|------------|---------------------|------------------------|
| `dynamic_cast` и приведение типов вниз | около 400 | 0 |
| Методы `virtual` и `override` | около 900 | около 25, через `Box<dyn Trait>` |
| Выделения через сырой `new` | около 200 | 0, все типы во владении |
| `shared_ptr` и подсчёт ссылок | около 10 в библиотеке топологии | 0, `Arc` только на границе FFI |
| Объявления `enum class` | около 60 | около 190 `pub enum` |
| Выражения сопоставления с образцом | нет | около 750 `match` |
| Объекты на всё, более 5 тысяч строк | 2 | 0 |

----

# Случай 1. Иерархия наследования превращается в диспетчеризацию перечислением

## Приём C++: иерархия классов событий
```cpp
// Исходный код C++: каждый тип события GPU это класс, наследующий GpuEventBase
class GpuEventBase {
public:
    virtual ~GpuEventBase() = default;
    virtual void Process(DiagFramework* fw) = 0;
    uint16_t m_recordId;
    uint8_t  m_sensorType;
    // ... общие поля
};

class GpuPcieDegradeEvent : public GpuEventBase {
public:
    void Process(DiagFramework* fw) override;
    uint8_t m_linkSpeed;
    uint8_t m_linkWidth;
};

class GpuPcieFatalEvent : public GpuEventBase { /* ... */ };
class GpuBootEvent : public GpuEventBase { /* ... */ };
// ... ещё больше 10 классов событий, наследующих GpuEventBase

// Для обработки нужен dynamic_cast:
void ProcessEvents(std::vector<std::unique_ptr<GpuEventBase>>& events,
                   DiagFramework* fw) {
    for (auto& event : events) {
        if (auto* degrade = dynamic_cast<GpuPcieDegradeEvent*>(event.get())) {
            // обрабатываем degrade...
        } else if (auto* fatal = dynamic_cast<GpuPcieFatalEvent*>(event.get())) {
            // обрабатываем fatal...
        }
        // ... ещё 10 ветвей
    }
}
```

## Решение в Rust: диспетчеризация перечислением
```rust
// Пример из types.rs: ни наследования, ни таблицы методов, ни dynamic_cast
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum GpuEventKind {
    PcieDegrade,
    PcieFatal,
    PcieUncorr,
    Boot,
    BaseboardState,
    EccError,
    OverTemp,
    PowerRail,
    ErotStatus,
    Unknown,
}
```

```rust
// Пример из manager.rs: отдельные типизированные Vec, приведение типов не нужно
pub struct GpuEventManager {
    sku: SkuVariant,
    degrade_events: Vec<GpuPcieDegradeEvent>,   // Конкретный тип, не Box<dyn>
    fatal_events: Vec<GpuPcieFatalEvent>,
    uncorr_events: Vec<GpuPcieUncorrEvent>,
    boot_events: Vec<GpuBootEvent>,
    baseboard_events: Vec<GpuBaseboardEvent>,
    ecc_events: Vec<GpuEccEvent>,
    // ... у каждого типа событий свой Vec
}

// Методы доступа возвращают типизированные срезы: неоднозначности нет
impl GpuEventManager {
    pub fn degrade_events(&self) -> &[GpuPcieDegradeEvent] {
        &self.degrade_events
    }
    pub fn fatal_events(&self) -> &[GpuPcieFatalEvent] {
        &self.fatal_events
    }
}
```

### Почему не `Vec<Box<dyn GpuEvent>>`?
- **Неверный подход**, то есть буквальный перенос: сложить все события в одну разнородную коллекцию и приводить типы вниз. Именно так делает C++ с `vector<unique_ptr<Base>>`
- **Верный подход**: отдельные типизированные `Vec` убирают *все* приведения типов вниз. Каждый потребитель просит ровно тот тип события, который ему нужен
- **Производительность**: отдельные `Vec` дают лучшее расположение в кэше, все события degrade лежат в памяти подряд

----

# Случай 2. Дерево на shared_ptr превращается в арену с индексами

## Приём C++: дерево с подсчётом ссылок
```cpp
// Библиотека топологии C++: PcieDevice применяет enable_shared_from_this,
// потому что узлам-родителям и узлам-потомкам нужно ссылаться друг на друга
class PcieDevice : public std::enable_shared_from_this<PcieDevice> {
public:
    std::shared_ptr<PcieDevice> m_upstream;
    std::vector<std::shared_ptr<PcieDevice>> m_downstream;
    // ... данные устройства
    
    void AddChild(std::shared_ptr<PcieDevice> child) {
        child->m_upstream = shared_from_this();  // Цикл между родителем и потомком!
        m_downstream.push_back(child);
    }
};
// Проблема: связи родитель к потомку и потомок к родителю дают циклические ссылки.
// Нужен weak_ptr, но про него легко забыть
```

## Решение в Rust: арена со связями по индексам
```rust
// Пример из components.rs: все устройства принадлежат одному плоскому Vec
pub struct PcieDevice {
    pub base: PcieDeviceBase,
    pub kind: PcieDeviceKind,

    // Связи дерева через индексы: ни подсчёта ссылок, ни циклов
    pub upstream_idx: Option<usize>,      // Индекс в Vec арены
    pub downstream_idxs: Vec<usize>,      // Индексы в Vec арены
}

// «Арена» это просто Vec<PcieDevice>, которым владеет дерево:
pub struct DeviceTree {
    devices: Vec<PcieDevice>,  // Плоское владение: один Vec владеет всем
}

impl DeviceTree {
    pub fn parent(&self, device_idx: usize) -> Option<&PcieDevice> {
        self.devices[device_idx].upstream_idx
            .map(|idx| &self.devices[idx])
    }
    
    pub fn children(&self, device_idx: usize) -> Vec<&PcieDevice> {
        self.devices[device_idx].downstream_idxs
            .iter()
            .map(|&idx| &self.devices[idx])
            .collect()
    }
}
```

### Главное
- **Ни `shared_ptr`, ни `weak_ptr`, ни `enable_shared_from_this`**
- **Циклических ссылок быть не может**: индексы это просто значения `usize`
- **Лучше работа с кэшем**: все устройства лежат в памяти подряд
- **Проще рассуждения**: один владелец, то есть `Vec`, и много читателей через индексы

```mermaid
graph LR
    subgraph "Дерево на shared_ptr в C++"
        A1["shared_ptr&lt;Device&gt;"] -->|"shared_ptr"| B1["shared_ptr&lt;Device&gt;"]
        B1 -->|"shared_ptr на родителя"| A1
        A1 -->|"shared_ptr"| C1["shared_ptr&lt;Device&gt;"]
        C1 -->|"shared_ptr на родителя"| A1
        style A1 fill:#ff6b6b,color:#000
        style B1 fill:#ffa07a,color:#000
        style C1 fill:#ffa07a,color:#000
    end

    subgraph "Арена и индексы в Rust"
        V["Vec&lt;PcieDevice&gt;"]
        V --> D0["[0] корень<br/>upstream: None<br/>down: [1,2]"]
        V --> D1["[1] потомок<br/>upstream: Some(0)<br/>down: []"]
        V --> D2["[2] потомок<br/>upstream: Some(0)<br/>down: []"]
        style V fill:#51cf66,color:#000
        style D0 fill:#91e5a3,color:#000
        style D1 fill:#91e5a3,color:#000
        style D2 fill:#91e5a3,color:#000
    end
```

----
