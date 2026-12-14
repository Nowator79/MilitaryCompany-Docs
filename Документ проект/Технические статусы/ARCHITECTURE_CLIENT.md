
# Архитектура клиента (Unity) — MilitaryCompany

Краткое описание структуры и потоков данных клиента для последующей опоры при доработках.

---

## 1. Общая схема

```
                    ┌─────────────────────────────────────────────────────────┐
                    │                     Unity (сцена)                        │
                    │  Init (Start) → GameManager.Init() → сервисы, UI, сеть   │
                    └───────────────────────────┬─────────────────────────────┘
                                                │
    ┌───────────────┐    ┌──────────────┐       │       ┌──────────────────────┐
    │  UI (кнопки,  │───▶│  ClientApi   │◀──────┼──────▶│  NetworkService      │
    │  панели)      │    │  Write()     │       │       │  (ping, Connect)     │
    └───────────────┘    └──────┬───────┘       │       └──────────────────────┘
                                │               │
                                │ TCP           │
                                ▼               │
    ┌───────────────┐    ┌──────────────┐       │       ┌──────────────────────┐
    │  Handlers     │◀───│  Routing     │◀──────┼───────│  Listen thread        │
    │  (по Action)  │    │  Start(resp)  │       │       │  clientTcp.Read()     │
    └───────┬───────┘    └──────────────┘       │       └──────────────────────┘
            │                                    │
            │ _frameProcessor.Run(() => …)       │
            ▼                                    ▼
    ┌───────────────┐    ┌──────────────────────────────────────────────────┐
    │ FrameProcessor│    │  GameSession, EntityManagers, MapController,      │
    │ (Update)      │    │  BattleSyncManager, UIController, CanvasBuffer   │
    └───────────────┘    └──────────────────────────────────────────────────┘
```

- **Точка входа:** сцена с объектом `Init` → в `Start()` вызывается `GameManager.Init()`.
- **Сеть:** `NetworkService` инициирует подключение через `ClientApi`; поток `Listen` читает ответы и передаёт их в `Routing`.
- **Ответы сервера:** `Routing` по `response.Action` выбирает `IHandler` и вызывает `Do(response)`. Обработчики часто ставят задачу на главный поток через `FrameProcessor.Run(...)`.
- **Главный поток:** в `GameManager.Update()` вызывается `FrameProcessor.Process()` — выполняются накопленные действия (обновление UI, синхронизация юнитов/зданий и т.д.).

---

## 2. Структура папок (Assets/Main)

| Путь | Назначение |
|------|------------|
| **Api/** | Сетевой слой: TCP-клиент, DTO, отправители запросов, роутинг ответов, обработчики (Handlers). |
| **Api/NetWork/** | `ClientApi`, `Routing`, `Processor`, `Sender`, `Response`, `Handlers`. |
| **Api/Dto/** | DTO для запросов/ответов (NUser, NGame, Vector2Int и т.д.). |
| **Scripts/** | Игровая логика и UI. |
| **Scripts/Services/** | Сервисы: NetworkService, GameLoader, FrameProcessor, UIFlowService, EntityManagerService, BuildPlacementService. |
| **Scripts/Zenject/** | Установщики DI: GameInstaller, MapInstaller. |
| **Scripts/UI/** | Панели и контроллеры UI: UIPanel, UIController, CanvasBuffer, UIMainMenu, UIGameCanvas, BuildingsUI и др. |
| **Scripts/Controllers/** | CameraController (ввод, выбор юнитов, приказы, постройка). |
| **Scripts/Unit/** | Юниты: UnitBase, Soldier, TankT1, UnitsManager, фабрики (UnitFactory, SoldierFactory, TankT1Factory). |
| **Scripts/Constuction/** | Постройки: ConstructionBase, Headquarters, ConstructionManager, фабрики. |
| **Scripts/Missile/** | Снаряды: MissileBase, MissileManager, фабрики. |
| **Scripts/Map/** | Карта: Map, Tile, BattleMap, FogWar. |
| **Scripts/Interfases/** | Интерфейсы: IFactory, IBattleEntity, IGameEntityManager. |
| **Scripts/Dto/** | Локальные DTO (Player, ChatMessage). |
| **FileSystem/** | MapStorage, загрузка/сохранение карт. |

---

## 3. DI (Zenject) — GameInstaller

- **Контракты:** синглтоны сервисов, контроллеров, API, роутинга; хендлеры по `IHandler`; фабрики юнитов (несколько реализаций `UnitFactory`).
- **FromComponentInHierarchy:** GameManager, Init, Config, CameraController, MapController, CanvasBuffer, MapGrid, UnitsManager, ConstructionManager, MissileManager, BuffersManager, FogWar, UIDebuger, ToolPrefabs.
- **Handlers:** все реализации `IHandler` регистрируются и передаются в `Routing` через `Container.ResolveAll<IHandler>()`.

Ключевые зависимости: GameManager получает NetworkService, EntityManagerService, UIFlowService, FrameProcessor, MapController, Config, MatchController; ClientApi — Routing, FrameProcessor, CanvasBuffer, Config; хендлеры — FrameProcessor и другие сервисы по необходимости.

---

## 4. Поток запуска

1. **Init (MonoBehaviour.Start)**  
   Вызывает `GameManager.Init()`.

2. **GameManager.Init()**  
   По очереди: `_network.Init()`, `_entities.Init()`, `_ui.Init()`, `_frames.Init()`, `_config.Init()`, `_chatManager.Init()`, `_matchController.Init()`, `_mapController.Clear()`.  
   - `NetworkService.Init()` — в фоне подключается к серверу (`ClientApi.Connect`), запускается цикл пинга.  
   - По подключению вызывается колбэк `GameLoader.Load()` (логин, загрузка, показ главного меню).  
   - `MatchController.Init()` → `GameSession.Init()` — переход в состояние поиска матча и показ загрузчика.

3. **GameManager.Update()**  
   Каждый кадр вызывается `_frames.Process()` — выполнение действий, поставленных в очередь из сетевого потока (и из UI) через `FrameProcessor.Run(...)`.

---

## 5. Сетевой слой

- **ClientApi:** создаёт `ClientTcp` (наследник `Base`), подключается к серверу, в отдельном потоке крутит `Listen()` — читает строки JSON, десериализует в `MainResponse`, передаёт в `Routing.Start(response)`. Отправка: `Write(MainResponse)` (сериализация через JsonUtility на клиенте).
- **Routing:** словарь `Action → IHandler`. По пришедшему `response.Action` вызывает соответствующий `handler.Do(response)`.
- **Handlers:** реализуют `IHandler` (Do, GetAction). Примеры: SetGameHandler (`/gameBattle/setGame/`), StartGameHandler, EndGameHandler, SetCurUserDataHandler, SetUnitsPathNav, SetPlayerStateHandler, SetAllChatHandler, SetMessageChat, SaveMapHandler. Почти везде тяжёлая работа выполняется в главном потоке через `_frameProcessor.Run(() => { ... })`.
- **Отправка запросов:** классы-отправители в `Api/NetWork/Sender/` (например, NetWorkUnitTargetSend, NetWorkBuildConstructionSend) — формируют `MainResponse` с нужным Action и телом, вызывают `ClientApi.Write(...)`. Используются из CameraController, GameSession, UI и т.д.

---

## 6. Игровая сессия и состояние

- **GameSession:** состояние боя (Passive, Searching, Playing), текущий игрок, карта, инициализация игры по `SetStartGameData`, запрос карты при необходимости, переход в Playing, открытие игрового UI и отрисовка карты. Реагирует на конец игры, потерю соединения и т.д.
- **BattleSyncManager:** синхронизация состояния боя с сервером (по ответам с NGame и др.): обновление юнитов, построек, снарядов через менеджеры сущностей.
- **EntityManagerService:** агрегирует `UnitsManager`, `ConstructionManager`, `MissileManager`, `BuffersManager`; Init/Clear для менеджеров сущностей.

---

## 7. UI

- **CanvasBuffer:** хранит ссылки на основные панели/кнопки (loader, mainMenu, searchingGame, gameCanvas, buildings, addBuilding, closeBuilding, chat и т.д.). Один объект на сцене, инжектируется во многие классы.
- **UIController:** переключение экранов (OpenLoader, OpenMainMenu, OpenGameCanvas, OpenSearchGame, OpenGameBuildings, InitGameBuildings и т.д.).
- **UIPanel:** базовый класс панелей; наследники (UIMainMenu, BuildingsUI, UIGameCanvas и др.) показывают/скрывают себя и связанные элементы через CanvasBuffer при необходимости.
- **BuildPlacementService:** выбор здания для постройки; при ПКМ по карте в CameraController отправляется запрос на постройку и сбрасывается выбор.

---

## 8. Ввод и приказы (CameraController)

- ЛКМ — выбор юнита (добавление в selectUnits).  
- ПКМ:  
  - если выбрано здание для постройки (`BuildPlacementService`) — отправка запроса на постройку в точку по raycast;  
  - иначе если клик по юниту — приказ атаки (NetWorkUnitAttackTargetSend);  
  - иначе — приказ движения (NetWorkUnitTargetSend).  
Координаты пересчитываются в ячейки карты через `GameParams.WidthChunk`.

---

## 9. Карта и сущности

- **MapController:** выбор/загрузка карты по коду, открытие/закрытие карт.  
- **Map, MapGrid, Tile:** представление сетки и тайлов.  
- **FogWar:** туман войны.  
- **UnitsManager / ConstructionManager / MissileManager:** списки сущностей на сцене, фабрики по коду (префабы из BuffersManager/ToolPrefabs). Синхронизация по данным с сервера (NGame → BattleSyncManager → создание/обновление/удаление через фабрики и менеджеры).

---

## 10. Протокол (Action’ы клиента, которые обрабатываются сервером)

| Action | Назначение (клиент → сервер) |
|--------|------------------------------|
| /auth/login/ | Логин (тело NUser). |
| /auth/ping/ | Пинг. |
| /gameBattle/addQueue/ | Вход в очередь (например 1v1). |
| /gameBattle/cancelSearchBattle/ | Выход из очереди. |
| /gameBattle/unitSetTarget/ | Приказ движения юнитов (SetTargetUnits). |
| /gameBattle/unitSetTarget/attack/ | Приказ атаки (SetAttackTargetUnits). |
| /gameBattle/buildConstruction/ | Постройка здания (BuildConstructionRequest: Code, Position). |
| /main/askMapByCode/ | Запрос карты по коду. |
| /chat/… | Чат (open, send). |

Ответы сервера приходят с теми же или другими Action; клиент маршрутизирует их через `Routing` по полю `Action`.

---

*Документ можно дополнять при появлении новых слоёв или изменении потоков.*
