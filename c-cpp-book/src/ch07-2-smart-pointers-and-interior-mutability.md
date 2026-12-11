# Тип `Box<T>` в Rust

> **Что вы изучите:** умные указатели Rust: `Box<T>` для выделения в куче, `Rc<T>` для общего владения, `Cell<T>` и `RefCell<T>` для внутренней изменяемости. Всё это строится на понятиях владения и времён жизни из предыдущих разделов. Также кратко познакомитесь с `Weak<T>` для разрыва циклических ссылок.

**Зачем `Box<T>`?** В C для выделения в куче применяют `malloc` и `free`. В C++ `std::unique_ptr<T>` обёртывает `new` и `delete`. `Box<T>` в Rust это аналог: указатель в куче с единственным владельцем, память освобождается автоматически при выходе из области видимости. В отличие от `malloc`, парного `free` не бывает, поэтому его нельзя забыть. В отличие от `unique_ptr`, применения после перемещения нет: компилятор его не допускает.

**Когда брать `Box`, а когда размещать на стеке:**
- Содержащийся тип большой, и копировать его на стеке не хочется
- Нужен рекурсивный тип, например узел связанного списка, содержащий сам себя
- Нужны объекты трейтов: `Box<dyn Trait>`

- ```Box<T>``` создаёт указатель на значение в куче. Указатель всегда фиксированного размера независимо от типа ```<T>```
```rust
fn main() {
    // Создаём указатель на целое со значением 42, размещённое в куче
    let f = Box::new(42);
    println!("{} {}", *f, f);
    // Клонирование Box создаёт новое выделение в куче
    let mut g = f.clone();
    *g = 43;
    println!("{f} {g}");
    // здесь g и f выходят из области видимости и освобождаются автоматически
}
```
```mermaid
graph LR
    subgraph "Стек"
        F["f: Box&lt;i32&gt;"]
        G["g: Box&lt;i32&gt;"]
    end

    subgraph "Куча"
        HF["42"]
        HG["43"]
    end

    F -->|"владеет"| HF
    G -->|"владеет копией"| HG

    style F fill:#51cf66,color:#000,stroke:#333
    style G fill:#51cf66,color:#000,stroke:#333
    style HF fill:#91e5a3,color:#000,stroke:#333
    style HG fill:#91e5a3,color:#000,stroke:#333
```

## Схема владения и заимствования

### C и C++ против Rust: работа с указателями и владением

```c
// C: ручное управление памятью, возможны проблемы
void c_pointer_problems() {
    int* ptr1 = malloc(sizeof(int));
    *ptr1 = 42;
    
    int* ptr2 = ptr1;  // Оба указывают на одну память
    int* ptr3 = ptr1;  // Три указателя на одну память
    
    free(ptr1);        // Освобождаем память
    
    *ptr2 = 43;        // Использование после освобождения: неопределённое поведение!
    *ptr3 = 44;        // Использование после освобождения: неопределённое поведение!
}
```

> **Разработчику на C++:** умные указатели помогают, но не предотвращают все проблемы:
>
> ```cpp
> // C++: умные указатели помогают, но не предотвращают все проблемы
> void cpp_pointer_issues() {
>     auto ptr1 = std::make_unique<int>(42);
>     
>     // auto ptr2 = ptr1;  // Ошибка компиляции: unique_ptr не копируется
>     auto ptr2 = std::move(ptr1);  // Можно: владение передано
>     
>     // Но C++ всё равно позволяет использовать после перемещения:
>     // std::cout << *ptr1;  // Компилируется! Но поведение неопределено!
>     
>     // Совместное владение через shared_ptr:
>     auto shared1 = std::make_shared<int>(42);
>     auto shared2 = shared1;  // Оба владеют данными
>     // Кто «настоящий» владелец? Никто. Счётчик ссылок везде даёт накладные расходы.
> }
> ```

```rust
// Rust: система владения не даёт этим проблемам появиться
fn rust_ownership_safety() {
    let data = Box::new(42);  // data владеет выделением в куче
    
    let moved_data = data;    // Владение передано moved_data
    // data больше недоступна: при применении будет ошибка компиляции
    
    let borrowed = &moved_data;  // Неизменяемое заимствование
    println!("{}", borrowed);    // Применять безопасно
    
    // moved_data освобождается автоматически при выходе из области видимости
}
```

```mermaid
graph TD
    subgraph "Проблемы управления памятью в C и C++"
        CP1["int* ptr1"] --> CM["Память в куче<br/>значение 42"]
        CP2["int* ptr2"] --> CM
        CP3["int* ptr3"] --> CM
        CF["free(ptr1)"] --> CM_F["[ERROR] Освобождённая память"]
        CP2 -.->|"Использование после освобождения<br/>неопределённое поведение"| CM_F
        CP3 -.->|"Использование после освобождения<br/>неопределённое поведение"| CM_F
    end
    
    subgraph "Система владения Rust"
        RO1["data: Box<i32>"] --> RM["Память в куче<br/>значение 42"]
        RO1 -.->|"Передача владения"| RO2["moved_data: Box<i32>"]
        RO2 --> RM
        RO1_X["data: [WARNING] ПЕРЕМЕЩЕНО<br/>Обращаться нельзя"]
        RB["&moved_data<br/>неизменяемое заимствование"] -.->|"Безопасная ссылка"| RM
        RD["Drop автоматически<br/>при выходе из области"] --> RM
    end
    
    style CM_F fill:#ff6b6b,color:#000
    style CP2 fill:#ff6b6b,color:#000
    style CP3 fill:#ff6b6b,color:#000
    style RO1_X fill:#ffa07a,color:#000
    style RO2 fill:#51cf66,color:#000
    style RB fill:#91e5a3,color:#000
    style RD fill:#91e5a3,color:#000
```

### Схема правил заимствования

```rust
fn borrowing_rules_example() {
    let mut data = vec![1, 2, 3, 4, 5];
    
    // Несколько неизменяемых заимствований: можно
    let ref1 = &data;
    let ref2 = &data;
    println!("{:?} {:?}", ref1, ref2);  // Оба применимы
    
    // Изменяемое заимствование: исключительный доступ
    let ref_mut = &mut data;
    ref_mut.push(6);
    // ref1 и ref2 применять нельзя, пока ref_mut активна
    
    // Когда ref_mut закончилась, неизменяемые заимствования снова работают
    let ref3 = &data;
    println!("{:?}", ref3);
}
```

```mermaid
graph TD
    subgraph "Правила заимствования Rust"
        D["mut data: Vec<i32>"]
        
        subgraph "Фаза 1. Несколько неизменяемых заимствований [OK]"
            IR1["&data (ref1)"]
            IR2["&data (ref2)"]
            D --> IR1
            D --> IR2
            IR1 -.->|"Доступ только на чтение"| MEM1["Память: [1,2,3,4,5]"]
            IR2 -.->|"Доступ только на чтение"| MEM1
        end
        
        subgraph "Фаза 2. Исключительное изменяемое заимствование [OK]"
            MR["&mut data (ref_mut)"]
            D --> MR
            MR -.->|"Исключительное чтение и запись"| MEM2["Память: [1,2,3,4,5,6]"]
            BLOCK["[ERROR] Остальные заимствования запрещены"]
        end
        
        subgraph "Фаза 3. Снова неизменяемые заимствования [OK]"
            IR3["&data (ref3)"]
            D --> IR3
            IR3 -.->|"Доступ только на чтение"| MEM3["Память: [1,2,3,4,5,6]"]
        end
    end
    
    subgraph "Что позволяет C и C++, это опасно"
        CP["int* ptr"]
        CP2["int* ptr2"]
        CP3["int* ptr3"]
        CP --> CMEM["Одна и та же память"]
        CP2 --> CMEM
        CP3 --> CMEM
        RACE["[ERROR] Возможны гонки данных<br/>[ERROR] Возможно использование после освобождения"]
    end
    
    style MEM1 fill:#91e5a3,color:#000
    style MEM2 fill:#91e5a3,color:#000
    style MEM3 fill:#91e5a3,color:#000
    style BLOCK fill:#ffa07a,color:#000
    style RACE fill:#ff6b6b,color:#000
    style CMEM fill:#ff6b6b,color:#000
```

---

## Внутренняя изменяемость: `Cell<T>` и `RefCell<T>`

Напомним: в Rust переменные по умолчанию неизменяемы. Иногда нужно, чтобы большая часть
типа была только для чтения, а запись разрешалась в одно поле.

```rust
struct Employee {
    employee_id : u64,   // Должен быть неизменяемым
    on_vacation: bool,   // А если разрешить запись в это поле, оставив employee_id неизменяемым?
}
```

- Напомним: Rust разрешает *одну изменяемую* ссылку на переменную и любое число *неизменяемых*, и проверяет это при *компиляции*
- А если нужно передать *неизменяемый* вектор сотрудников, *но* разрешить менять поле `on_vacation`, и при этом не дать изменить `employee_id`?

### `Cell<T>`: внутренняя изменяемость для типов Copy

- `Cell<T>` даёт **внутреннюю изменяемость**, то есть доступ на запись к отдельным элементам ссылок, которые в остальном только для чтения
- Работает копированием значений внутрь и наружу; для `.get()` требуется `T: Copy`

### `RefCell<T>`: внутренняя изменяемость с проверкой при работе

- `RefCell<T>` даёт вариант, который работает со ссылками
    - Проверки заимствования выполняются при **работе**, а не при компиляции
    - Допускает одно *изменяемое* заимствование, но **паникует**, если есть другие незакрытые ссылки
    - Применяйте `.borrow()` для доступа на чтение и `.borrow_mut()` для доступа на запись

### Что выбирать: `Cell` или `RefCell`

| Критерий | `Cell<T>` | `RefCell<T>` |
|-----------|-----------|-------------|
| Работает с | типами `Copy`: целые, логические, дробные | любыми типами: `String`, `Vec`, структуры |
| Способ доступа | копирует значения внутрь и наружу, `.get()` и `.set()` | заимствует на месте, `.borrow()` и `.borrow_mut()` |
| Поведение при ошибке | отказать не может: проверок при работе нет | **паникует**, если заимствовать изменяемо при активном другом заимствовании |
| Накладные расходы | нулевые: только копирование байтов | небольшие: состояние заимствования отслеживается при работе |
| Когда брать | нужен изменяемый флаг, счётчик или малое значение внутри неизменяемой структуры | нужно менять `String`, `Vec` или сложный тип внутри неизменяемой структуры |

---

## Общее владение: `Rc<T>`

`Rc<T>` даёт общее владение *неизменяемыми* данными с подсчётом ссылок. А если нужно хранить
одного и того же `Employee` в нескольких местах без копирования?

```rust
#[derive(Debug)]
struct Employee {
    employee_id: u64,
}
fn main() {
    let mut us_employees = vec![];
    let mut all_global_employees = Vec::<Employee>::new();
    let employee = Employee { employee_id: 42 };
    us_employees.push(employee);
    // Не скомпилируется: employee уже перемещён
    //all_global_employees.push(employee);
}
```

`Rc<T>` решает задачу, разрешая общий доступ *только на чтение*:
- Содержащийся тип разыменовывается автоматически
- Тип уничтожается, когда счётчик ссылок доходит до нуля

```rust
use std::rc::Rc;
#[derive(Debug)]
struct Employee {employee_id: u64}
fn main() {
    let mut us_employees = vec![];
    let mut all_global_employees = vec![];
    let employee = Employee { employee_id: 42 };
    let employee_rc = Rc::new(employee);
    us_employees.push(employee_rc.clone());
    all_global_employees.push(employee_rc.clone());
    let employee_one = all_global_employees.get(0); // Общая неизменяемая ссылка
    for e in us_employees {
        println!("{}", e.employee_id);  // Общая неизменяемая ссылка
    }
    println!("{employee_one:?}");
}
```

> **Разработчику на C++: соответствие умных указателей**
>
> | Умный указатель C++ | Аналог в Rust | Главное отличие |
> |---|---|---|
> | `std::unique_ptr<T>` | `Box<T>` | В Rust это поведение по умолчанию: перемещение на уровне языка, а не по выбору |
> | `std::shared_ptr<T>` | `Rc<T>` для одного потока, `Arc<T>` для многих | У `Rc` нет атомарных операций; `Arc` берут только при общем доступе между потоками |
> | `std::weak_ptr<T>` | `Weak<T>` из `Rc::downgrade()` или `Arc::downgrade()` | Назначение то же: разрывать циклические ссылки |
>
> **Важное различие**: в C++ вы *выбираете* применять умные указатели. В Rust владеемые значения `T` и заимствование `&T` покрывают большинство задач. `Box`, `Rc` и `Arc` нужны только для выделения в куче или общего владения.

### Разрыв циклических ссылок через `Weak<T>`

`Rc<T>` работает на подсчёте ссылок. Если два значения `Rc` указывают друг на друга, ни одно
никогда не будет уничтожено: это цикл. `Weak<T>` решает задачу:

```rust
use std::rc::{Rc, Weak};

struct Node {
    value: i32,
    parent: Option<Weak<Node>>,  // Слабая ссылка не мешает уничтожению
}

fn main() {
    let parent = Rc::new(Node { value: 1, parent: None });
    let child = Rc::new(Node {
        value: 2,
        parent: Some(Rc::downgrade(&parent)),  // Слабая ссылка на родителя
    });

    // Чтобы применить Weak, попробуйте усилить её: возвращается Option<Rc<T>>
    if let Some(parent_rc) = child.parent.as_ref().unwrap().upgrade() {
        println!("Parent value: {}", parent_rc.value);
    }
    println!("Parent strong count: {}", Rc::strong_count(&parent)); // 1, а не 2
}
```

> `Weak<T>` подробнее разобран в разделе [Как избегать лишних вызовов clone()](ch17-1-avoiding-excessive-clone.md). Пока главное: **применяйте `Weak` для «обратных ссылок» в структурах дерева и графа, чтобы не было утечек памяти.**

---

## Сочетание `Rc` с внутренней изменяемостью

Настоящая сила появляется при сочетании `Rc<T>`, то есть общего владения, с `Cell<T>` или
`RefCell<T>`, то есть внутренней изменяемостью. Так несколько владельцев могут **читать
и изменять** общие данные:

| Приём | Когда применять |
|---------|----------|
| `Rc<RefCell<T>>` | общие изменяемые данные в одном потоке |
| `Arc<Mutex<T>>` | общие изменяемые данные в нескольких потоках, см. [главу 13](ch13-concurrency.md) |
| `Rc<Cell<T>>` | общие изменяемые типы `Copy`: простые флаги и счётчики |

---

# Упражнение: общее владение и внутренняя изменяемость

🟡 **Средний уровень**

- **Часть 1, Rc**: создайте структуру `Employee` с полями `employee_id: u64` и `name: String`. Поместите её в `Rc<Employee>` и склонируйте в два отдельных `Vec`: `us_employees` и `global_employees`. Напечатайте значения из обоих векторов и покажите, что данные общие.
- **Часть 2, Cell**: добавьте поле `on_vacation: Cell<bool>` в `Employee`. Передайте неизменяемую ссылку `&Employee` в функцию и переключите `on_vacation` внутри неё, не делая ссылку изменяемой.
- **Часть 3, RefCell**: замените `name: String` на `name: RefCell<String>` и напишите функцию. Она добавляет суффикс к имени сотрудника через `&Employee`, то есть через неизменяемую ссылку.

**Начальный код:**
```rust
use std::cell::{Cell, RefCell};
use std::rc::Rc;

#[derive(Debug)]
struct Employee {
    employee_id: u64,
    name: RefCell<String>,
    on_vacation: Cell<bool>,
}

fn toggle_vacation(emp: &Employee) {
    // TODO: переключите on_vacation через Cell::set()
}

fn append_title(emp: &Employee, title: &str) {
    // TODO: заимствуйте name изменяемо через RefCell и допишите title
}

fn main() {
    // TODO: создайте сотрудника, оберните в Rc, склонируйте в два Vec,
    // вызовите toggle_vacation и append_title, напечатайте результаты
}
```

<details><summary>Решение (нажмите, чтобы раскрыть)</summary>

```rust
use std::cell::{Cell, RefCell};
use std::rc::Rc;

#[derive(Debug)]
struct Employee {
    employee_id: u64,
    name: RefCell<String>,
    on_vacation: Cell<bool>,
}

fn toggle_vacation(emp: &Employee) {
    emp.on_vacation.set(!emp.on_vacation.get());
}

fn append_title(emp: &Employee, title: &str) {
    emp.name.borrow_mut().push_str(title);
}

fn main() {
    let emp = Rc::new(Employee {
        employee_id: 42,
        name: RefCell::new("Alice".to_string()),
        on_vacation: Cell::new(false),
    });

    let mut us_employees = vec![];
    let mut global_employees = vec![];
    us_employees.push(Rc::clone(&emp));
    global_employees.push(Rc::clone(&emp));

    // Переключаем отпуск через неизменяемую ссылку
    toggle_vacation(&emp);
    println!("On vacation: {}", emp.on_vacation.get()); // true

    // Дописываем должность через неизменяемую ссылку
    append_title(&emp, ", Sr. Engineer");
    println!("Name: {}", emp.name.borrow()); // "Alice, Sr. Engineer"

    // Оба вектора видят одни данные: Rc делит владение
    println!("US: {:?}", us_employees[0].name.borrow());
    println!("Global: {:?}", global_employees[0].name.borrow());
    println!("Rc strong count: {}", Rc::strong_count(&emp));
}
// Вывод:
// On vacation: true
// Name: Alice, Sr. Engineer
// US: "Alice, Sr. Engineer"
// Global: "Alice, Sr. Engineer"
// Rc strong count: 3
```

</details>
