# Code Review: MilitaryCompany

**Дата ревью:** 24 февраля 2025  
**Проект:** Многопользовательская RTS — клиент (Unity) + сервер (C# .NET).

---

## 1. Обзор проекта

| Компонент | Технологии | Назначение |
|-----------|-------------|------------|
| **Server (RtsServer)** | .NET 10, TCP, ASP.NET Core (логирование), EF Core (InMemory/MySQL) | Игровой сервер: авторизация, матчмейкинг, бой, чат, навигация юнитов |
| **Client** | Unity, Zenject (DI), Newtonsoft.Json, URP, Cinemachine, Input System | Клиент: сцена, юниты, постройки, карта, чат, сетевое API |

**Структура:**
- `Server/RtsServer/App/` — ядро сервера: `GameServer`, `Router`, процессоры запросов, Battle, NetWork, DTO, FileSystem, DebugDashboard.
- `Client/Assets/Main/` — скрипты игры: Zenject, UI, юниты, постройки, карта, сервисы, API (TCP, роутинг ответов).

---

## 2. Сильные стороны

- **Чёткое разделение:** сервер (процессоры по action, Router, BattleManager) и клиент (сервисы, хендлеры ответов, фабрики юнитов/построек).
- **Единый контракт:** DTO и action’ы (`/auth/login/`, `/gameBattle/...`, `/chat/...`) задают протокол между клиентом и сервером.
- **DI на клиенте:** Zenject используется для сервисов, контроллеров и фабрик.
- **Отладка:** Debug Dashboard (веб) и флаги в `ConfigGameServer` для логов сети/навигации/чанков.
- **Гибкость БД:** переключение InMemory/MySQL через `ConfigGameServer.UseMockDatabase`.

---

## 3. Критические замечания

### 3.1. NetworkService: пинг не запускается

**Файл:** `Client/Assets/Main/Scripts/Services/NetworkService.cs`

В `Init()` вызывается только `_clientApi.Connect(...)`. Метод `LoopUpdate()` с отправкой ping’ов нигде не вызывается (в `GameManager.Init()` его нет), поэтому цикл пинга на клиенте не работает.

**Рекомендация:** либо вызывать запуск пинг-цикла из `Init()` (например, через `Task.Run(LoopUpdate)` или отдельный сервис/корутину), либо явно удалить неиспользуемый код.

---

## 4. Важные замечания

### 4.1. Опечатки в именах

| Где | Текущее | Предпочтительно |
|-----|---------|------------------|
| Namespace (клиент) | `PinTeseter.Classes.NetWork` | Имя проекта, например `MilitaryCompany.Network` |
| Класс | `SolderFactory` | `SoldierFactory` |
| FrameProcessor | `_poolActons` | `_poolActions` |
| IButtleEntity | `IButtleEntity` | `IBattleEntity` |

Исправление улучшит читаемость и поиск по коду.

---

### 4.2. ProcessorClient: опечатка в методе

**Файл:** `Client/Assets/Main/Api/NetWork/Processor/ProccessorClient.cs`  
Метод `SetCliet` — лучше переименовать в `SetClient`. Имя класса `ProccessorClient` — в `ProcessorClient`.

---

### 4.3. FrameProcessor: затенение типа Action

**Файл:** `Client/Assets/Main/Scripts/Services/FrameProcessor.cs`

Объявлен `public delegate void Action();`, из-за чего затеняется `System.Action`. Использование `Action` в коде может путать. Лучше использовать `System.Action` и удалить локальный делегат.

---

### 4.4. Config как глобальный синглтон

**Файл:** `Client/Assets/Main/Scripts/Config.cs`

Используется `Config.instance` при том, что в проекте уже есть Zenject. Имеет смысл зарегистрировать конфиг в контейнере и инжектить его, чтобы не смешивать глобальное состояние с DI.

---

### 4.5. Program.cs: CancellationToken

**Файл:** `Server/RtsServer/Program.cs`

```csharp
CancellationToken cancellationToken = new CancellationToken();
```

Для «бесконечного» ожидания обычно используют `CancellationToken.None`. Создание `new CancellationToken()` допустимо, но идиоматичнее явно указать `CancellationToken.None` или использовать `CancellationTokenSource` при необходимости отмены.

---

### 4.6. Server README: опечатки

**Файл:** `Server/README.md`

- «многопользоватльский» → «многопользовательский»
- «информаиця» → «информация»
- «по ссылку» → «по ссылке»

---

## 5. Рекомендации по архитектуре и качеству

- **Версионирование протокола:** при добавлении полей в DTO или новых action’ов полезно зафиксировать версию протокола (например, в заголовке или в одном общем DTO), чтобы клиент и сервер могли проверять совместимость.
- **Тесты:** в репозитории есть только тесты Zenject. Имеет смысл добавить модульные/интеграционные тесты для Router, процессоров, матчмейкинга и правил боя на сервере.
- **Корневой README:** в корне проекта нет `README.md` с описанием решения, как запускать сервер и клиент, и ссылкой на `Server/README.md`. Это упростит онбординг.
- **Логирование на сервере:** в части мест используется `Console.WriteLine` (например, в `Router`). Лучше везде использовать `ILogger`, чтобы единообразно управлять уровнем и выводом.
- **Сервер .NET 10:** в проекте указан `net10.0`. Стоит убедиться, что все окружения (CI, развертывание) используют совместимую версию .NET.

---

## 6. Краткий чек-лист исправлений

| # | Задача | Приоритет |
|---|--------|-----------|
| 1 | Запустить пинг в `NetworkService` или убрать неиспользуемый код | Критично |
| 2 | Переименовать `SolderFactory` → `SoldierFactory`, исправить namespace и опечатки в именах | Высокий |
| 3 | Убрать затенение `Action` в `FrameProcessor`, исправить `_poolActons` | Высокий |
| 4 | Ввести единое логирование через ILogger на сервере, исправить опечатки в README | Средний |
| 5 | Добавить корневой README и при необходимости тесты игровой логики | Средний |

---

*Ревью подготовлено по состоянию кода на дату, указанную выше.*
