# Содержание

[Введение](ch00-introduction.md)

---

# Часть I. Основы

- [1. Введение и мотивация](ch01-introduction-and-motivation.md)
    - [Зачем разработчику на C и C++ нужен Rust](ch01-1-why-c-cpp-developers-need-rust.md)
- [2. Первые шаги](ch02-getting-started.md)
- [3. Встроенные типы](ch03-built-in-types.md)
- [4. Управляющие конструкции](ch04-control-flow.md)
- [5. Структуры данных](ch05-data-structures.md)
- [6. Перечисления и сопоставление с образцом](ch06-enums-and-pattern-matching.md)
- [7. Владение и заимствование](ch07-ownership-and-borrowing.md)
    - [Времена жизни и заимствование: подробный разбор](ch07-1-lifetimes-and-borrowing-deep-dive.md)
    - [Умные указатели и внутренняя изменяемость](ch07-2-smart-pointers-and-interior-mutability.md)
- [8. Крейты и модули](ch08-crates-and-modules.md)
    - [Приёмы тестирования](ch08-1-testing-patterns.md)
- [9. Обработка ошибок](ch09-error-handling.md)
    - [Лучшие практики обработки ошибок](ch09-1-error-handling-best-practices.md)
- [10. Трейты](ch10-traits.md)
    - [Обобщённые типы](ch10-1-generics.md)
- [11. Трейты From и Into](ch11-from-and-into-traits.md)
- [12. Замыкания](ch12-closures.md)
    - [Мощные средства итераторов](ch12-1-iterator-power-tools.md)
- [13. Параллелизм](ch13-concurrency.md)
- [14. Небезопасный Rust и FFI](ch14-unsafe-rust-and-ffi.md)

---

# Часть II. Подробные разборы

- [15. no_std: Rust без стандартной библиотеки](ch15-no_std-rust-without-the-standard-library.md)
    - [Встроенные системы: подробный разбор](ch15-1-embedded-deep-dive.md)
- [16. Разборы случаев: настоящий C++ в Rust](ch16-case-studies.md)
    - [Разборы случаев 3–5: времена жизни, композиция, объекты трейтов](ch16-cases-3-5-lifetime-borrowing.md)

---

# Часть III. Лучшие практики и справочник

- [17. Лучшие практики](ch17-best-practices.md)
    - [Как избегать лишних вызовов clone()](ch17-1-avoiding-excessive-clone.md)
    - [Как избегать индексации без проверки](ch17-2-avoiding-unchecked-indexing.md)
    - [Как разбирать пирамиды проверок](ch17-3-collapsing-assignment-pyramids.md)
    - [Экосистема журналирования и трассировки](ch17-4-logging-and-tracing-ecosystem.md)
- [18. C++ и Rust: подробный разбор семантики](ch18-cpp-rust-semantic-deep-dives.md)
- [19. Макросы Rust: от препроцессора к метапрограммированию](ch19-macros.md)
