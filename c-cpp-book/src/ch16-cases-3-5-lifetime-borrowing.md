# Случай 3. Связь с платформой превращается в заимствование по времени жизни

> **Что вы изучите:** как перевести приём связи с платформой через сырые указатели C++ в систему заимствования по временам жизни Rust. Риск висячих указателей исчезает, а абстракции остаются без затрат.

## Приём C++: сырой указатель на платформу
```cpp
// Исходный код C++: каждый диагностический модуль хранит сырой указатель на платформу
class DiagBase {
protected:
    DiagFramework* m_pFramework;  // Сырой указатель: кому он принадлежит?
public:
    DiagBase(DiagFramework* fw) : m_pFramework(fw) {}
    
    void LogEvent(uint32_t code, const std::string& msg) {
        m_pFramework->GetEventLog()->Record(code, msg);  // Надеемся, что объект жив!
    }
};
// Проблема: m_pFramework это сырой указатель без гарантии времени жизни.
// Если платформу уничтожат, пока модули на неё ссылаются, будет неопределённое поведение
```

## Решение в Rust: DiagContext с заимствованием по времени жизни
```rust
// Пример из module.rs: заимствуйте, не храните

/// Контекст, передаваемый диагностическим модулям во время выполнения.
/// Время жизни 'a гарантирует, что платформа переживёт контекст.
pub struct DiagContext<'a> {
    pub der_log: &'a mut EventLogManager,
    pub config: &'a ModuleConfig,
    pub framework_opts: &'a HashMap<String, String>,
}

/// Модули получают контекст параметром: указатели на платформу они не хранят
pub trait DiagModule {
    fn id(&self) -> &str;
    fn execute(&mut self, ctx: &mut DiagContext) -> DiagResult<()>;
    fn pre_execute(&mut self, _ctx: &mut DiagContext) -> DiagResult<()> {
        Ok(())
    }
    fn post_execute(&mut self, _ctx: &mut DiagContext) -> DiagResult<()> {
        Ok(())
    }
}
```

### Главное
- Модули C++ **хранят** указатель на платформу. Опасность: а если платформу уничтожат первой?
- Модули Rust **получают** контекст параметром функции, и проверка заимствований гарантирует, что платформа жива во время вызова
- Ни сырых указателей, ни неоднозначности времён жизни, ни надежды, что объект ещё жив

----

# Случай 4. Объект на всё превращается в составное состояние

## Приём C++: монолитный класс платформы
```cpp
// Исходный код C++: платформа это объект на всё
class DiagFramework {
    // Обработка срабатываний монитора состояния
    std::vector<AlertTriggerInfo> m_alertTriggers;
    std::vector<WarnTriggerInfo> m_warnTriggers;
    bool m_healthMonHasBootTimeError;
    uint32_t m_healthMonActionCounter;
    
    // Диагностика GPU
    std::map<uint32_t, GpuPcieInfo> m_gpuPcieMap;
    bool m_isRecoveryContext;
    bool m_healthcheckDetectedDevices;
    // ... ещё больше 30 полей, связанных с GPU
    
    // Дерево PCIe
    std::shared_ptr<CPcieTreeLinux> m_pPcieTree;
    
    // Журналирование событий
    CEventLogMgr* m_pEventLogMgr;
    
    // ... несколько других методов
    void HandleGpuEvents();
    void HandleNicEvents();
    void RunGpuDiag();
    // Всё зависит от всего
};
```

## Решение в Rust: составные структуры состояния
```rust
// Пример из main.rs: состояние разложено на отдельные структуры

#[derive(Default)]
struct HealthMonitorState {
    alert_triggers: Vec<AlertTriggerInfo>,
    warn_triggers: Vec<WarnTriggerInfo>,
    health_monitor_action_counter: u32,
    health_monitor_has_boot_time_error: bool,
    // Только поля монитора состояния
}

#[derive(Default)]
struct GpuDiagState {
    gpu_pcie_map: HashMap<u32, GpuPcieInfo>,
    is_recovery_context: bool,
    healthcheck_detected_devices: bool,
    // Только поля, связанные с GPU
}

/// Платформа складывает эти состояния, а не владеет всем плоским списком полей
struct DiagFramework {
    ctx: DiagContext,             // Контекст выполнения
    args: Args,                   // Аргументы командной строки
    pcie_tree: Option<DeviceTree>,  // shared_ptr не нужен
    event_log_mgr: EventLogManager,   // Во владении, а не сырой указатель
    fc_manager: FcManager,        // Работа с кодами отказов
    health: HealthMonitorState,   // Состояние монитора, своя структура
    gpu: GpuDiagState,           // Состояние GPU, своя структура
}
```

### Главное
- **Проверяемость**: каждую структуру состояния можно тестировать отдельно
- **Читаемость**: `self.health.alert_triggers` вместо `m_alertTriggers`, владение ясно
- **Смелая перестройка**: изменение `GpuDiagState` не затронет случайно обработку монитора состояния
- **Нет общей мешанины методов**: функции, которым нужно только состояние монитора, принимают `&mut HealthMonitorState`, а не всю платформу

----

# Случай 5. Объекты трейтов: когда они действительно уместны

- Не всё должно быть перечислением! **Система подключаемых диагностических модулей** это настоящий случай для объектов трейтов
- Почему? Потому что диагностические модули **открыты для расширения**: новые модули добавляют, не меняя платформу

```rust
// Пример из framework.rs: Vec<Box<dyn DiagModule>> здесь уместен
pub struct DiagFramework {
    modules: Vec<Box<dyn DiagModule>>,        // Полиморфизм при работе
    pre_diag_modules: Vec<Box<dyn DiagModule>>,
    event_log_mgr: EventLogManager,
    // ...
}

impl DiagFramework {
    /// Регистрирует диагностический модуль: подходит любой тип с трейтом DiagModule
    pub fn register_module(&mut self, module: Box<dyn DiagModule>) {
        info!("Registering module: {}", module.id());
        self.modules.push(module);
    }
}
```

### Что когда применять

| **Случай** | **Приём** | **Почему** |
|-------------|-----------|--------|
| Закрытый набор вариантов, известных при компиляции | `enum` и `match` | Проверка полноты, таблицы методов нет |
| Виды событий оборудования: Degrade, Fatal, Boot и прочие | `enum GpuEventKind` | Все варианты известны, производительность важна |
| Виды устройств PCIe: GPU, NIC, Switch и прочие | `enum PcieDeviceKind` | Набор закрыт, у каждого варианта свои данные |
| Система подключаемых модулей, открытая для расширения | `Box<dyn Trait>` | Новые модули добавляют без правки платформы |
| Подмена в тестах | `Box<dyn Trait>` | Подставляем тестовые двойники |

### Упражнение: подумайте до переноса
Дан код C++:
```cpp
class Shape { public: virtual double area() = 0; };
class Circle : public Shape { double r; double area() override { return 3.14*r*r; } };
class Rect : public Shape { double w, h; double area() override { return w*h; } };
std::vector<std::unique_ptr<Shape>> shapes;
```
**Вопрос**: в переводе на Rust брать `enum Shape` или `Vec<Box<dyn Shape>>`?

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

**Ответ**: `enum Shape`, потому что набор фигур **закрыт**, он известен при компиляции. `Box<dyn Shape>` нужен только если пользователи могут добавлять новые виды фигур при работе.

```rust
// Верный перевод на Rust:
enum Shape {
    Circle { r: f64 },
    Rect { w: f64, h: f64 },
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { r } => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }
}

fn main() {
    let shapes: Vec<Shape> = vec![
        Shape::Circle { r: 5.0 },
        Shape::Rect { w: 3.0, h: 4.0 },
    ];
    for shape in &shapes {
        println!("Area: {:.2}", shape.area());
    }
}
// Вывод:
// Area: 78.54
// Area: 12.00
```

</details>

----

# Итоги переноса и выводы

## Что мы поняли
1. **По умолчанию диспетчеризация перечислением**: в 100 тысячах строк C++ по-настоящему понадобилось лишь около 25 применений `Box<dyn Trait>` в системах модулей и подмене в тестах. Остальные около 900 виртуальных методов стали перечислениями с `match`
2. **Арена убирает циклические ссылки**: `shared_ptr` и `enable_shared_from_this` это признаки неясного владения. Сначала определите, кому данные **принадлежат**
3. **Передавайте контекст, не храните указатели**: `DiagContext<'a>` с ограничением по времени жизни безопаснее и яснее, чем `Framework*` в каждом модуле
4. **Разбирайте объекты на всё**: если в структуре больше 30 полей, скорее всего это три или четыре структуры в одном плаще
5. **Компилятор это ваш напарник**: около 400 вызовов `dynamic_cast` означали около 400 возможных отказов при работе. Ноль аналогов `dynamic_cast` в Rust означает ноль ошибок типов при работе

## Что было труднее всего
- **Аннотации времён жизни**: правильно расставить заимствования не сразу получается, если привык к сырым указателям, но если скомпилировалось, значит верно
- **Борьба с проверкой заимствований**: хочется `&mut self` в двух местах сразу. Решение: разложите состояние на отдельные структуры
- **Сопротивление буквальному переносу**: тянет написать `Vec<Box<dyn Base>>` везде. Спросите себя: «Этот набор вариантов закрыт?» Если да, берите перечисление

## Рекомендации командам C++
1. Начните с небольшого самостоятельного модуля, а не с объекта на всё
2. Сначала переносите структуры данных, затем поведение
3. Пусть компилятор ведёт вас: его сообщения отличные
4. Прежде чем брать `dyn Trait`, посмотрите на `enum`
5. Прототипируйте приёмы в [Rust playground](https://play.rust-lang.org/) до включения в проект

----
