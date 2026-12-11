# Итоговый проект: асинхронный чат-сервер

Проект объединяет приёмы из всей книги в одно приложение рабочего вида. Вы построите **асинхронный чат-сервер с комнатами** на tokio, каналах, потоках данных, корректном завершении и обработке ошибок.

**Расчётное время**: 4–6 часов | **Сложность**: ★★★

> **Что вы отработаете:**
> - `tokio::spawn` и требование `'static` (глава 8)
> - Каналы: `mpsc` для сообщений, `broadcast` для комнат, `watch` для завершения (глава 8)
> - Потоки данных: чтение строк из соединений TCP (глава 11)
> - Типичные ошибки: безопасность отмены, `MutexGuard` через `.await` (глава 12)
> - Промышленные приёмы: корректное завершение, обратное давление (глава 13)
> - Асинхронные трейты для сменных хранилищ (глава 10)

## Задача

Постройте TCP-чат-сервер со свойствами:

1. **Клиенты** подключаются по TCP и входят в именованные комнаты
2. **Сообщения** получают все клиенты той же комнаты
3. **Команды**: `/join <room>`, `/nick <name>`, `/rooms`, `/quit`
4. Сервер корректно завершается по Ctrl+C и успевает обработать текущие сообщения

```mermaid
graph LR
    C1["Клиент 1<br/>(Alice)"] -->|TCP| SERVER["Чат-сервер"]
    C2["Клиент 2<br/>(Bob)"] -->|TCP| SERVER
    C3["Клиент 3<br/>(Carol)"] -->|TCP| SERVER

    SERVER --> R1["#general<br/>канал broadcast"]
    SERVER --> R2["#rust<br/>канал broadcast"]

    R1 -->|сообщение| C1
    R1 -->|сообщение| C2
    R2 -->|сообщение| C3

    CTRL["Ctrl+C"] -->|watch| SERVER

    style SERVER fill:#e8f4f8,stroke:#2980b9,color:#000
    style R1 fill:#d4efdf,stroke:#27ae60,color:#000
    style R2 fill:#d4efdf,stroke:#27ae60,color:#000
    style CTRL fill:#fadbd8,stroke:#e74c3c,color:#000
```

## Шаг 1: базовый цикл приёма TCP

Начните с сервера, который принимает соединения и возвращает строки обратно:

```rust
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("Chat server listening on :8080");

    loop {
        let (socket, addr) = listener.accept().await?;
        println!("[{addr}] Connected");

        tokio::spawn(async move {
            let (reader, mut writer) = socket.into_split();
            let mut reader = BufReader::new(reader);
            let mut line = String::new();

            loop {
                line.clear();
                match reader.read_line(&mut line).await {
                    Ok(0) | Err(_) => break,
                    Ok(_) => {
                        let _ = writer.write_all(line.as_bytes()).await;
                    }
                }
            }
            println!("[{addr}] Disconnected");
        });
    }
}
```

**Ваша задача:** проверьте, что код компилируется и работает с `telnet localhost 8080`.

## Шаг 2: состояние комнат на каналах broadcast

Каждая комната — это `broadcast::Sender`. Все клиенты комнаты подписываются на сообщения.

```rust
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::{broadcast, RwLock};

type RoomMap = Arc<RwLock<HashMap<String, broadcast::Sender<String>>>>;

fn get_or_create_room(rooms: &mut HashMap<String, broadcast::Sender<String>>, name: &str) -> broadcast::Sender<String> {
    rooms.entry(name.to_string())
        .or_insert_with(|| {
            let (tx, _) = broadcast::channel(100); // Буфер на 100 сообщений
            tx
        })
        .clone()
}
```

**Ваша задача:** реализуйте состояние комнат. Условия:

- Клиенты начинают в `#general`
- `/join <room>` переключает комнату: отписка от старой, подписка на новую
- Сообщения получают все клиенты текущей комнаты отправителя

<details>
<summary>💡 Подсказка: устройство задачи клиента</summary>

Каждой задаче клиента нужны два одновременных цикла.

1. **Чтение из TCP** → разбор команд или рассылка в комнату
2. **Чтение из получателя broadcast** → запись в TCP

Примените `tokio::select!` для обоих:

```rust
loop {
    tokio::select! {
        // Клиент прислал строку
        result = reader.read_line(&mut line) => {
            match result {
                Ok(0) | Err(_) => break,
                Ok(_) => {
                    // Разбираем команду или рассылаем сообщение
                }
            }
        }
        // Получена рассылка комнаты
        result = room_rx.recv() => {
            match result {
                Ok(msg) => {
                    let _ = writer.write_all(msg.as_bytes()).await;
                }
                Err(_) => break,
            }
        }
    }
}
```

</details>

## Шаг 3: команды

Реализуйте протокол команд.

| Команда | Действие |
|---------|--------|
| `/join <room>` | Выйти из текущей комнаты, войти в новую, объявить в обеих |
| `/nick <name>` | Сменить отображаемое имя |
| `/rooms` | Показать все активные комнаты и число участников |
| `/quit` | Отключиться корректно |
| Любая другая строка | Разослать как сообщение чата |

**Ваша задача:** разбирайте команды из входной строки. Для `/rooms` нужен доступ к `RoomMap`. Применяйте `RwLock::read()`, чтобы не блокировать других клиентов.

## Шаг 4: корректное завершение

Добавьте обработку Ctrl+C. Сервер должен выполнить четыре шага.

1. Перестать принимать новые соединения
2. Отправить во все комнаты сообщение «Server shutting down...»
3. Дождаться обработки текущих сообщений
4. Завершиться без ошибок

```rust
use tokio::sync::watch;

let (shutdown_tx, shutdown_rx) = watch::channel(false);

// В цикле приёма:
loop {
    tokio::select! {
        result = listener.accept() => {
            let (socket, addr) = result?;
            // запускаем задачу клиента с shutdown_rx.clone()
        }
        _ = tokio::signal::ctrl_c() => {
            println!("Shutdown signal received");
            shutdown_tx.send(true)?;
            break;
        }
    }
}
```

**Ваша задача:** добавьте `shutdown_rx.changed()` в цикл `select!` каждой задачи клиента. Тогда клиенты выйдут по сигналу завершения.

## Шаг 5: обработка ошибок и крайние случаи

Доведите сервер до рабочего состояния.

1. **Отстающие получатели.** `broadcast::recv()` возвращает `RecvError::Lagged(n)`, если медленный клиент пропустил сообщения. Обработайте ошибку: запишите в журнал и продолжите работу. Не допускайте паники.
2. **Проверка псевдонима.** Отклоняйте пустые и слишком длинные псевдонимы.
3. **Обратное давление.** Буфер канала broadcast ограничен (100). Если клиент не успевает, он получает ошибку `Lagged`.
4. **Таймаут.** Отключайте клиентов, которые не проявляют активности дольше 5 минут.

```rust
use tokio::time::{timeout, Duration};

// Ограничиваем чтение таймаутом:
match timeout(Duration::from_secs(300), reader.read_line(&mut line)).await {
    Ok(Ok(0)) | Ok(Err(_)) | Err(_) => break, // Конец файла, ошибка или таймаут
    Ok(Ok(_)) => { /* обрабатываем строку */ }
}
```

## Шаг 6: интеграционный тест

Напишите тест. Он запускает сервер, подключает двух клиентов и проверяет доставку сообщения:

```rust
#[tokio::test]
async fn two_clients_can_chat() {
    // Запускаем сервер в фоне
    let server = tokio::spawn(run_server("127.0.0.1:0")); // Порт 0: номер выбирает ОС

    // Подключаем двух клиентов
    let mut client1 = TcpStream::connect(addr).await.unwrap();
    let mut client2 = TcpStream::connect(addr).await.unwrap();

    // Клиент 1 отправляет сообщение
    client1.write_all(b"Hello from client 1\n").await.unwrap();

    // Клиент 2 должен получить его
    let mut buf = vec![0u8; 1024];
    let n = client2.read(&mut buf).await.unwrap();
    let msg = String::from_utf8_lossy(&buf[..n]);
    assert!(msg.contains("Hello from client 1"));
}
```

## Критерии оценки

| Критерий | Цель |
|-----------|--------|
| Одновременность | Несколько клиентов в нескольких комнатах, без блокировок |
| Корректность | Сообщения получают только клиенты той же комнаты |
| Корректное завершение | По Ctrl+C сообщения обрабатываются, выход без ошибок |
| Обработка ошибок | Отстающие получатели, отключения и таймауты обработаны |
| Организация кода | Чистое разделение: цикл приёма, задача клиента, состояние комнат |
| Тестирование | Не менее 2 интеграционных тестов |

## Идеи развития

Когда базовый чат-сервер заработает, попробуйте улучшения.

1. **История сообщений.** Храните последние N сообщений комнаты и отдавайте их новым участникам.
2. **Поддержка WebSocket.** Принимайте клиентов TCP и WebSocket через `tokio-tungstenite`.
3. **Ограничение частоты.** Применяйте `tokio::time::Interval`, чтобы ограничить число сообщений клиента в секунду.
4. **Метрики.** Отслеживайте число клиентов, сообщений в секунду и комнат через крейт `prometheus`.
5. **TLS.** Добавьте `tokio-rustls` для шифрованных соединений.

***
