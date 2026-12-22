# BobreK

**Домашнее задание по Unreal Engine 5.8. Проект полностью Blueprint-only (без C++).**

Игрок — стажёр ОЗП (Общества защиты плотин) в оранжевой каске и жилете. Он попадает в лабиринт комнат с ловушками, чтобы найти легендарный камень и не дать затопить плотину. Вид от третьего лица, комнаты и маршрут генерируются заново при каждом запуске забега; на каждом выходе игрок выбирает дверь той же сложности или более сложную (с аптечкой).

---

## 1. Автор

**Фамилия и имя:** *Куренков Всеволод Михайлович*

Файл проекта: `BobreK.uproject`. Игровая карта: `/Game/BobreK/Maps/L_RoomGame`.

---

## 2. Запуск и управление

1. Открыть `BobreK.uproject` в Unreal Engine 5.8.
2. Открыть карту `/Game/BobreK/Maps/L_RoomGame` (она задана как `EditorStartupMap` и `GameDefaultMap` в `Config/DefaultEngine.ini`).
3. Нажать **Play** — откроется главное меню UMG. Нажать **«ИГРАТЬ»**; забег генерируется заново при каждом нажатии «ИГРАТЬ», после рестарта и после возврата в меню.

**Управление**

| Действие | Клавиша |
| --- | --- |
| Меню (главное и пауза): навести / нажать | Мышь + `ЛКМ` |
| Движение | `W A S D` |
| Прыжок | `Space` |
| Бег | `Shift` |
| Медленный шаг | `Ctrl` |
| Пинок (атака, 5 зарядов без перезарядки) | `ЛКМ` |
| Взаимодействие с рычагом / выбор двери | `E` |
| Пауза / продолжить | `Esc` (в PIE редактора также `P`) |
| Рестарт забега (перезагрузка текущей карты) | `R` |

В главном меню (`WBP_MainMenu`): **«ИГРАТЬ»**, **«ВЫХОД»**. В меню паузы (`WBP_PauseMenu`, мир остановлен через `SetGamePaused(true)`): **«ПРОДОЛЖИТЬ»**, **«ВЫЙТИ В МЕНЮ»** (перезагрузка карты и возврат в главное меню), **«ВЫХОД НА РАБОЧИЙ СТОЛ»**.

Цель: пройти 8 комнат, выбирая на развилках дверь «та же сложность» или «сложнее» (с аптечкой), и в финальной комнате коснуться легендарного камня. После смерти или победы показывается экран результата, через 2.4 с карта перезагружается и открывается главное меню.

---

## 3. Соответствие условию задания

| № | Требование | Реализация |
| --- | --- | --- |
| 1 | Движение и прыжок | `BP_BobreKCharacter`: `CharacterMovement` (`MaxWalkSpeed = 960`, разгон 2400, торможение 3200, `JumpZVelocity = 280`), `DT_GameSettings` (`WalkSpeed = 400`, `SprintSpeed = 1440`); Enhanced Input: шаблонные `IA_Move`, `IA_Look`, `IA_MouseLook`, `IA_Jump` + `IMC_BobreK` с `IA_Sprint`, `IA_Walk`, `IA_Interact`, `IA_Attack`, `IA_Pause`, `IA_Restart` |
| 2 | Индикатор здоровья | `BPC_Health`: 6 HP (`DT_GameSettings.MaxHealth`), неуязвимость 1 с после урона; HP-бар 308×24 с подписью «HP» в `BP_HUD` (красный при HP \< 35 %) |
| 3 | Забег из комнат, вход + два выхода, без возврата, финальная комната с камнем | `BP_RoomBuilder`: `RoomsInRun = RandomIntegerInRange(RoomsMin, RoomsMax)`; в `DT_GameSettings` `RoomsMin = RoomsMax = 8` (8 в диапазоне \[6; 10\]); входная дверь заблокирована, на выходах `ExitSame` / `ExitHard` — двери, рычаги и таблички; финальная комната `BP_RoomFinish` с камнем |
| 4 | Ловушки в каждой комнате, возможны бафы/дебафы | `BP_EventBus.NotifyRoomModuleSpawned` → `BPC_TrapSpawner` и `BPC_PickupSpawner`; для комнат и первого коридора цепочки передаётся `Guarantee = true`: при отсутствии сработавших сокетов `FillSockets` принудительно заполняет один `TrapSocket`; пикапы — по сокетам с шансом из `DT_Difficulty` |
| 5 | Движущиеся и статичные ловушки, урон при столкновении | 14 строк `DT_Traps` (`E_TrapMovement`: `Static` / `Moving`), 14 классов-наследников `BP_TrapBase`; урон всех ловушек 1; коллизия-триггер вызывает `ApplyTrapDamage` / `ApplyTrapDamageDirect` |
| 6 | Баф: замедление движущихся объектов; баф: проход статичных ловушек без вреда | Эффекты `MovingSlow` и `StaticPhase` (`DT_Effects`, `BPC_StatusEffects`), пикапы `MovingSlow` / `StaticPhase`; `StaticPhase` блокирует урон всех ловушек, притягивание гарпуна и телепорты-ловушки `BP_TrapWater` |
| 7 | Дебаф: замедление игрока | Эффект `Slow` (`DT_Effects`, `BPC_StatusEffects`), пикап `Slow` |
| 8 | Объект, случайно дающий баф или дебаф | `Mystery`: `BPC_PickupSpawner` ставит `Mystery` на `MysterySocket`, `BP_Pickup` → `ApplyMysteryPickup` → `BPC_StatusEffects.ApplyRandomEffect` (взвешенный выбор по `DT_Effects.Weight`) |
| 9 | Два типа сложности комнат и параметры сложности | `E_Difficulty` (`Easy` / `Hard`) в `DT_Rooms` и `BP_DifficultySign`; внутренняя шкала уровней 1..25 `DT_Difficulty` (`TrapSpawnChance`, `HardTrapChance`, `CorridorMin/Max`, `PickupSpawnChance`, `BuffChance`, `MovingSpeedMultiplier`, `EffectDurationMultiplier`) |
| 10 | В сложной комнате всегда есть аптечка | `BPC_PickupSpawner`: `IsHard = LastModuleLevel > EventBus.ActiveDifficulty`; на сокете `HealSocket` спавнится `Heal`, если `IsHard = true` (в ветке «сложнее»); `DT_Pickups.Heal.amount = 3` — аптечка восстанавливает **+3 HP** (с ограничением `MaxHealth`) |
| 11 | Настройка параметров таблицами данных | 9 `DataTable` в `Content/BobreK/Cards`: `DT_GameSettings`, `DT_Difficulty`, `DT_Rooms`, `DT_Traps`, `DT_Pickups`, `DT_Effects`, `DT_Combat`, `DT_Breakables`, `DT_MovingTraps`; `BP_BobreKGameInstance` загружает и отдаёт строки таблиц; `DT_MovingTraps` и `GetMovingTrapSettings` в текущей логике не используются |
| 12 | Примитивная боевая система | `BPC_CombatSystem`: пинок `ЛКМ`, 5 зарядов без перезарядки, КД 0.55 с, урон 1, `DT_Combat`; анимации `MM_Attack_01..03` на `CharacterMesh0`; заряд списывается только при уничтожении ловушки (событие `OnTrapDestroyed`) |
| 13 | Типы прочности | `E_DurabilityType`: `Metal` не разрушается, `Wood` — прочность 2; `BP_TrapBase.ApplyWeaponHit` / `DamageDurability`, `BP_Breakable`; у каждой ловушки в углу есть небольшой маркер типа прочности (деревянный — разрушаемая, металлический — нет) |

---

## 4. Архитектура проекта

Логика разделена на данные (`Cards`), ядро (`Core`), игрока (`Player`), комнаты/коридоры, ловушки, пикапы, UI и визуал. Глобальные события идут через `BP_EventBus`, урон по интерфейсу — через `BPI_Damageable` (`ApplyWeaponHit`). Ввод — Enhanced Input (`Input`), меню — UMG (`UI/WBP_MainMenu`, `UI/WBP_PauseMenu`). Ссылки на `BP_EventBus`, `BP_BobreKGameMode`, `BP_RoomBuilder`, `BP_RoomStart` и виджеты кэшируются в переменных при инициализации; перед вызовом методов у компонентов, полученных через `GetComponentByClass`, стоят проверки `IsValid`.

| Папка | Ассеты | Назначение |
| --- | --- | --- |
| `Cards` | 9 `DT_*`, 8 `E_*`, 10 `ST_*` | Таблицы параметров, перечисления и структуры данных |
| `Core` | `BP_BobreKGameInstance` | Хранит ссылки на 9 таблиц; `InitializeSettings` читает имена строк `Rooms`, `Traps`, `Effects`, `Pickups`, выставляет общий уровень качества графики `0` (Low) и применяет настройки; геттеры строк `GetGameSettings`, `GetDifficultyRules`, `GetRoomSettings`, `GetTrapSettings`, `GetEffectSettings`, `GetPickupSettings`, `GetCombatSettings`, `GetBreakableSettings`, `GetAllPickupIds` и списки строк |
|  | `BP_BobreKGameMode` | Состояние `InMainMenu` (по умолчанию `True`), `PauseMenuOpen`, `EndState` (0 — игра, 1 — смерть, 2 — победа); `EnterMainMenu`, `EnterGamePlay`, `EnterPauseMenu`, `ClosePauseMenu`, `ShowDeath`, `ShowWin`, `ScheduleReload` (таймер 2.4 с), `ReloadCurrentLevel`; подписка на `EventBus.OnRunFinished` и `OnPlayerDied` |
|  | `BP_BobreKPlayerController` | Меню и ввод: `InitMainMenuState`, `StartGameFromMenu`, `OpenPauseMenu`, `ResumeGame`, `ExitToMainMenu`, `QuitToDesktop`, `ReloadLevel`, `TryInteract`, `TryAttack`, `TryPause`, `TryRestart`; Enhanced Input-события `IA_Interact`, `IA_Attack`, `IA_Pause`, `IA_Restart`; кэш `GameModeRef`, `EventBusRef`, `RoomBuilderRef`, `MainMenuWidget`, `PauseMenuWidget` |
|  | `BP_EventBus` | Шина событий (`OnGatePressed`, `OnRoomModuleSpawned`, `OnRunFinished`, `OnPlayerDied`, `OnInteractPressed`, `OnAttackPressed`, `OnTrapSpawned`, `OnTrapDestroyed`, `OnMovingSlowApplied/Ended`, `OnStaticPhaseStarted/Ended`); хранит `LastChoiceId`, `MovingSpeedMultiplier`, `StaticPhaseActive`, `ActiveDifficulty`, последний модуль/уровень/гарантию и последнюю ловушку |
|  | `BP_RoomBuilder` | Генерация забега: `InitRoomPools`, `StartRun`, `PrepareActiveRoom`, `PrepareBranches`, `AdvanceAfterChoice`, `HandleGateChoice`, `LockActiveGates`, `SpawnCorridorChain`, `SpawnNextRoom`, `SpawnModuleFromExit`, `AlignRoomToExit`, `PickRandomPath`, `SpawnDifficultySign`, `SpawnDoorAt`, `SpawnGateAt`, `SpawnBreakables` |
|  | `BP_Door`, `BP_ForkGate`, `BP_DifficultySign` | Дверь (в т.ч. заблокированная входная), рычаг выбора выхода (`ChoiceId`), табличка сложности (5 черепов `Token0..4`, `TokenTier`, `TokenCount`) |
|  | `BP_Breakable` | Разрушаемый объект интерьера (наследник `BP_TrapBase`); `SetupBreakable` берёт меш, масштаб и прочность из `DT_Breakables` |
|  | `BPI_Damageable` | Blueprint-интерфейс с `ApplyWeaponHit(Damage, Attacker)` |
| `Player` | `BP_BobreKCharacter` | Персонаж: капсула, `CharacterMesh0` (`SKM_Quinn_Simple`, `ABP_Unarmed`), компоненты `BPC_Health`, `BPC_StatusEffects`, `BPC_CombatSystem`; движение/скорости из `DT_GameSettings`; `WeaponMesh` отсутствует |
|  | `BPC_Health` | `MaxHealth`, `CurrentHealth`, `InvulnerabilityTime`, `Dead`, `EventBusRef`; `ApplyDamage`, `ApplyDirectDamage`, `Heal`, `CheckDeath`, `Die`, `GetHealthPercent` |
|  | `BPC_StatusEffects` | Активные эффекты (`ST_ActiveEffect`), стаки, длительности с множителем сложности, тик яда, множители скорости игрока и движущихся ловушек, проверка `HasStaticPhase`, `ApplyRandomEffect` |
|  | `BPC_CombatSystem` | Параметры из `DT_Combat`; `ExecuteAttack`, `UpdateSwing`, `PlayAttackAnimation`, `RestoreLocomotion`, `PerformHit`, `HandleTrapDestroyed`; 5 зарядов, событие `OnTrapDestroyed` |
| `Rooms` | `BP_RoomBase`, `BP_RoomStart`, `BP_RoomHard_03`, `BP_RoomHardLeft_03`, `BP_RoomFinish` | Стартовая комната, основная комната 2×2 с бассейном, её зеркальный вариант, финишная комната с камнем `StoneTrigger` |
| `Corridors` | `BP_CorridorEasy_01`, `BP_CorridorHard_01` | Коридоры-модули 1×1 клетка с сокетом `TrapSocket` и тегом `CorridorTrap` |
| `Traps` | `BP_TrapBase`, `BPC_TrapSpawner`, 14 `BP_Trap*` | Базовый класс ловушки (урон, прочность, маркер, скрытие пола под клеткой), спавнер по `DT_Traps` и 14 классов ловушек |
| `Pickups` | `BP_Pickup`, `BPC_PickupSpawner` | Пикап-зелье (тип, эффект, количество, меш из `DT_Pickups`) и расстановщик пикапов по сокетам |
| `UI` | `BP_HUD`, `WBP_MainMenu`, `WBP_PauseMenu` | Canvas-HUD (`BP_HUD`) и два UMG-меню с кнопками, hover/click, тёмным фоном, кнопками 480×72 с золотой рамкой; `bIsFocusable = True` |
| `Input` | `IMC_BobreK`, 6 `IA_*` | `IA_Sprint` (Shift), `IA_Walk` (Ctrl), `IA_Interact` (E), `IA_Attack` (ЛКМ), `IA_Pause` (Esc, P; `TriggerWhenPaused = True`), `IA_Restart` (R); шаблонные действия движения/камеры — в `/Game/Input/Actions` |
| `Maps` | `L_RoomGame` | `BP_RoomStart`, `BP_EventBus`, `BP_RoomBuilder`, `PlayerStart`; `PostProcessVolume`. `GlobalDefaultGameMode = BP_BobreKGameMode`, `GameInstanceClass = BP_BobreKGameInstance` |

---

## 5. Генерация комнат и их содержимого

### 5.1. Данные генерации

- `DT_GameSettings` (`Default`): `RoomsMin = 8`, `RoomsMax = 8`, `MaxHealth = 6`, `InvulnerabilityTime = 1.0`, `WalkSpeed = 400`, `SprintSpeed = 1440`, `DifficultyMin = 1`, `DifficultyMax = 25`.
- `DT_Rooms` — пул модулей (`Weight = 10` у всех строк):

| Строка | `roomId` | `roomType` | `difficulty` | `isLeftSide` |
| --- | --- | --- | --- | --- |
| `BP_CorridorEasy_01` | `BP_CorridorEasy_01` | `Corridor` | `Easy` | `false` |
| `BP_CorridorHard_01` | `BP_CorridorHard_01` | `Corridor` | `Hard` | `false` |
| `WaterRightEasy` | `BP_RoomHard_03` | `Room` | `Easy` | `false` |
| `WaterLeftEasy` | `BP_RoomHardLeft_03` | `Room` | `Easy` | `true` |
| `WaterRightHard` | `BP_RoomHard_03` | `Room` | `Hard` | `false` |
| `WaterLeftHard` | `BP_RoomHardLeft_03` | `Room` | `Hard` | `true` |

Обе сложности используют одну и ту же пару комнат `BP_RoomHard_03` / `BP_RoomHardLeft_03`; сложность задаётся уровнем (`DT_Difficulty`) и выбором ветки.

### 5.2. Старт забега (`BP_RoomBuilder.StartRun`)

1. `InitRoomPools` читает `DT_Rooms` и заполняет шесть массивов путей классов: `EasyRoomPaths`, `HardRoomPaths`, `EasyLeftRoomPaths`, `HardLeftRoomPaths`, `EasyCorridorPaths`, `HardCorridorPaths` (`/Game/BobreK/Rooms/…`, `/Game/BobreK/Corridors/…`).
2. Из `DT_GameSettings` читаются `RoomsMin`, `RoomsMax`, `DifficultyMin`, `DifficultyMax`; `RoomsInRun = RandomIntegerInRange(RoomsMin, RoomsMax)` (при 8/8 всегда 8), `DifficultyLevel = DifficultyMin = 1`, `CurrentRoomIndex = 0`, `CurrentSide = 0`, `BranchSide = 0`.
3. От стрелки `Exit` стартовой комнаты `BP_RoomStart`: `SpawnDifficultySign` (уровень 1), `SpawnCorridorChain` (уровень 1), `SpawnNextRoom` (следующий индекс 0), затем `PrepareActiveRoom(первая комната, 1, 0)`.

### 5.3. Модульная стыковка

- Комнаты и коридоры — Blueprint-модули со стрелками-сокетами `Entry` (вход), `Exit` / `ExitSame` / `ExitHard` (выходы) и сокетами-компонентами с тегами `TrapSocket`, `BuffSocket`, `DebuffSocket`, `PickupSocket`, `HealSocket`, `MysterySocket`, `BreakableSocket`, `CorridorTrap` (у коридоров).
- `SpawnModuleFromExit(Arrow, Class)` загружает класс по строковому пути, спавнит модуль в трансформе стрелки и вызывает `AlignRoomToExit` (привязка к стрелке).
- `SpawnCorridorChain(StartExitArrow, Level)`: `LoadRules(Level)` читает `DT_Difficulty[Level]`; длина цепочки — случайное целое `CorridorMin..CorridorMax`; каждый коридор выбирается случайно из `EasyCorridorPaths` при `Level <= DifficultyMin`, иначе из `HardCorridorPaths`; следующий коридор ставится к стрелке `Exit` предыдущего.
- `SpawnNextRoom(ExitArrow, Level, NextIndex)`: если `NextIndex == RoomsInRun - 1`, спавнится `BP_RoomFinish`; иначе `PickRandomPath(Level)` выбирает случайный путь из `EasyRoomPaths` / `HardRoomPaths` при `BranchSide = 0` или из `EasyLeftRoomPaths` / `HardLeftRoomPaths` при `BranchSide = 1` (условие Easy/Hard — `Level <= DifficultyMin`), спавнит комнату, вызывает `SpawnBreakables(комната)` и `EventBus.NotifyRoomModuleSpawned(комната, Level, true)`.

### 5.4. Развилка и выбор игрока

- `PrepareActiveRoom(Room, Level, RoomIndex)`:
    - запоминает активную комнату, `DifficultyLevel`, `CurrentRoomIndex`, `ActiveDifficulty = Level`, очищает `ActiveGates`;
    - на `Entry` ставит заблокированную входную дверь (`SpawnDoorAt(Entry, …, CloseBehind = true)` — вернуться назад нельзя);
    - на `ExitSame` ставит дверь, рычаг `ChoiceId = 0` и зелёную табличку уровня `Level`;
    - на `ExitHard` ставит дверь, рычаг `ChoiceId = 1` и красную табличку уровня `min(Level + 1, DifficultyMax)`;
    - вызывает `PrepareBranches(Room, Level, RoomIndex + 1)`.
- `PrepareBranches` заранее строит обе ветки:
    - «та же сложность»: `BranchSide = CurrentSide`, цепочка коридоров уровня `Level` от `ExitSame`, затем `SpawnNextRoom(…, Level, NextIndex)` → `NextRoomSame`;
    - «сложнее»: `BranchSide` переключается на противоположную сторону (`0 ↔ 1`), цепочка коридоров уровня `min(Level + 1, DifficultyMax)` от `ExitHard`, затем `SpawnNextRoom(…, этот уровень, NextIndex)` → `NextRoomHard`.
- Игрок взаимодействует с рычагом (`E`) выбранного выхода: `BP_ForkGate` отправляет `EventBus` выбор (`LastChoiceId`: `0` — та же сложность, `1` — сложнее). `BP_RoomBuilder.HandleGateChoice` вызывает `LockActiveGates`, затем `AdvanceAfterChoice(Choice)`:
    - `CurrentRoomIndex += 1`; при выборе «сложнее» (`Choice == 1`) `CurrentSide` переключается на противоположную;
    - если достигнут последний индекс (`CurrentRoomIndex == RoomsInRun - 1`), новая активная комната не готовится — игрок уже идёт по выбранной ветке в финальную комнату;
    - иначе вызывается `PrepareActiveRoom(NextRoomSame / NextRoomHard, новый уровень, CurrentRoomIndex)`; `DifficultyLevel` повышается на 1 только при `Choice == 1` (до `DifficultyMax`) и остаётся прежним при `Choice == 0`.
- В финальной комнате `BP_RoomFinish` при пересечении `StoneTrigger` вызывается `EventBus.FireRunFinished` → `BP_BobreKGameMode.ShowWin()` → `EndState = 2`, экран `VICTORY!`, через 2.4 с перезагрузка карты в главное меню.

### 5.5. Наполнение комнат (`EventBus` → спавнеры)

`BPC_TrapSpawner` и `BPC_PickupSpawner` подписаны на `EventBus.OnRoomModuleSpawned` и обрабатывают последний модуль (`LastModule`, `LastModuleLevel`, `LastModuleGuarantee`).

- **`BPC_TrapSpawner`**:
    - `InitTrapPools` делит строки `DT_Traps` по колонке `Difficulty` на `EasyTrapIds` и `HardTrapIds`;
    - `FillSockets(Module, Level, Guarantee)` находит все компоненты с тегом `TrapSocket`. Для каждого сокета бросает `RandomFloat <= DT_Difficulty[Level].TrapSpawnChance`. Если `Guarantee = true` и ни один сокет не сработал, случайный сокет заполняется принудительно (в комнатах и первом коридоре цепочки `Guarantee = true`);
    - `SpawnTrapAt(Socket, HardChance, Level)`: с шансом `HardTrapChance` выбирает случайную строку из `HardTrapIds`, иначе из `EasyTrapIds`. Если выпал `WallPressTrap` вне коридора (нет тега `CorridorTrap` у владельца сокета), берётся ловушка из `EasyTrapIds`;
    - `SpawnTrap` по `TrapType` выбирает класс; сдавливатели: `HydraulicPressTrap` → `BP_TrapHydraulicPress` (коридор и комната), `WallPressTrap` → `BP_TrapWallPress` только в коридоре.
- **`BPC_PickupSpawner`**:
    - `InitPickupPools` делит `DT_Pickups` по `Category`: `Buff` (`SpeedBuff`, `MovingSlow`, `StaticPhase`), `Debuff` (`Slow`, `Poison`), `Heal`, `Mystery`;
    - при спавне модуля `IsHard = LastModuleLevel > EventBus.ActiveDifficulty`;
    - `SpawnAllPickups`:
        - `BuffSocket` — на сокет с шансом `PickupSpawnChance` ставится случайный баф;
        - `DebuffSocket` — с шансом `PickupSpawnChance` случайный дебаф;
        - `PickupSocket` — с шансом `PickupSpawnChance` выбирается баф с вероятностью `BuffChance`, иначе дебаф (`BuffChance` из `DT_Difficulty[Level]`);
        - `HealSocket` — фиксированный `Heal`, только если `IsHard = true` (ветка «сложнее»); в ветке «та же сложность» аптечка не спавнится;
        - `MysterySocket` — фиксированный `Mystery`.
    - `SpawnPickupAtSocket` проверяет, что `PickupId != None` и (для `Heal`) `IsHard`, спавнит `BP_Pickup`, проверяет `IsValid` результата и вызывает `SetupPickup(PickupId)` (меш и параметры из `DT_Pickups`).
- **`BP_RoomBuilder.SpawnBreakables`**: для каждой обычной сгенерированной комнаты находит компоненты с тегом `BreakableSocket`; на первый ставит `WoodLog`, на второй — `StoneRelic` (`BP_Breakable.SetupBreakable`): меш, масштаб и прочность из `DT_Breakables` (`WoodLog`: Wood, прочность 2, масштаб 0.55; `StoneRelic`: Stone, прочность 3, масштаб 0.7).

### 5.6. Комната с водой (`BP_RoomHard_03` / `BP_RoomHardLeft_03`)

- Комната 2×2 клетки, три дверных проёма (`Entry`, `ExitSame`, `ExitHard`), центральная заглублённая чаша с водой ниже уровня пола и платформы-островки внутри неё.
- `BP_RoomHardLeft_03` — зеркальное отражение `BP_RoomHard_03` по оси X (те же сокеты, вода, свет и логика).
- Зона воды `WaterZone` (`WaterOverlapR` / `WaterOverlapL`) срабатывает на `BP_BobreKCharacter` и через `TeleportFromWater` возвращает игрока к входу (`Entry` + 180 см, Z = 200) с остановкой движения. Урон сама зона комнаты не наносит; урон от воды наносит ловушка `WaterHazard` (`BP_TrapWater`).

---

## 6. Принцип изменения сложности

- **Видимый тип комнаты** задаётся `E_Difficulty` (`Easy` / `Hard`) в `DT_Rooms` и отображается черепками табличками `BP_DifficultySign`: столько же— та же сложность, больше / более красный цвет — сложнее. Внутренний уровень сложности `DifficultyLevel` — целое 1..25 (`DT_GameSettings.DifficultyMin = 1`, `DifficultyMax = 25`).
- **Табличка сложности** (`SetupDifficulty(NewDifficulty)`):
    - `1..5` → `TokenTier = 0` (белые черепа), `TokenCount = NewDifficulty`;
    - `6..10` → `TokenTier = 1` (розовые), `TokenCount = NewDifficulty - 5`;
    - `11..15` → `TokenTier = 2` (красные), `TokenCount = NewDifficulty - 10`;
    - `16..20` → `TokenTier = 3` (тёмно-красные), `TokenCount = NewDifficulty - 15`;
    - `21..25` → `TokenTier = 4` (золотые), `TokenCount = NewDifficulty - 20`.
    - `RefreshTokenVisibility` показывает `TokenCount` первых компонентов `Token0..Token4` (`>= 1..5`). На старте: у двери «та же сложность» — 1 белый череп (уровень 1), у двери «сложнее» — 2 белых черепа (уровень 2).
- **Рост уровня:** при выборе ветки «сложнее» (`Choice = 1`) `DifficultyLevel` увеличивается на +1 (до 25); при выборе «та же сложность» (`Choice = 0`) не меняется. В новой активной комнате таблички снова показывают её уровень и следующий за ним.
- **`DT_Difficulty`** — 25 строк (уровни 1..25) с параметрами:

| Параметр `DT_Difficulty` | Уровень 1 | Уровень 8 | Уровень 25 | Где применяется |
| --- | --- | --- | --- | --- |
| `TrapSpawnChance` | 0.55 | 1.00 | 1.00 | Шанс спавна ловушки на `TrapSocket` (`BPC_TrapSpawner.FillSockets`) |
| `HardTrapChance` | 0.25 | 1.00 | 1.00 | Вероятность выбора строки из `HardTrapIds` (`SpawnTrapAt`) |
| `CorridorMin` / `CorridorMax` | 2 / 3 | 5 / 6 | 5 / 6 | Длина цепочки коридоров (`SpawnCorridorChain`) |
| `PickupSpawnChance` | 0.45 | 0.63 | 0.90 | Шанс спавна пикапа на сокете (`BPC_PickupSpawner.SpawnPickupSockets`) |
| `BuffChance` | 0.75 | 0.26 | 0.12 | Доля бафов против дебафов на `PickupSocket` (`ResolveSocketKind`) |
| `MovingSpeedMultiplier` | 1.00 | 2.05 | 2.95 | Множитель скорости движущихся ловушек (`BP_TrapBase.GetMovingSlowMultiplier`) |
| `EffectDurationMultiplier` | 1.00 | 1.50 | 2.05 | Множитель длительности эффектов (`BPC_StatusEffects.ScaleEffectDuration`) |

- `BP_TrapBase.GetMovingSlowMultiplier` возвращает `EventBus.GetMovingSpeed() × DT_Difficulty[ActiveDifficulty].MovingSpeedMultiplier`; при `ActiveDifficulty` меняется скорость движущихся ловушек. `EffectDurationMultiplier` применяется при добавлении эффекта: `длительность = Duration × EffectDurationMultiplier`.
- Гарантированная аптечка появляется в ветке «сложнее» (`LastModuleLevel > ActiveDifficulty`); при выборе «та же сложность» новая комната уровня не повышает и аптечку не получает.

---

## 7. Игровые системы

### 7.1. Игрок, здоровье, эффекты и пикапы

- **Движение:** `BP_BobreKCharacter.EventGraph` в `BeginPlay` кэширует `EventBusRef`, вызывает `LoadMoveSettings` (`WalkSpeed = 400`, `SprintSpeed = 1440`, `BaseSpeed = CharacterMovement.MaxWalkSpeed = 960`). `RefreshMoveSpeed` выбирает базовую скорость (`SprintSpeed` при `IsSprinting`, `WalkSpeed` при `IsWalking`, иначе `BaseSpeed`), умножает её на `BPC_StatusEffects.GetSpeedMultiplier()` (диапазон 0.25..2.0) и вызывает `UpdateWorldSlow` для обновления скорости движущихся ловушек через `EventBus`.
- **Здоровье (`BPC_Health`):** `MaxHealth = 6`, `CurrentHealth = MaxHealth` в `BeginPlay`; `ApplyDamage(Amount)` игнорирует урон при `Dead` и в течение `InvulnerabilityTime = 1.0` с последнего урона; `DealDamage` → `ApplyDirectDamage` уменьшает здоровье и вызывает `CheckDeath`; при `CurrentHealth <= 0` → `Die` → `EventBus.FirePlayerDied` → `BP_BobreKGameMode.ShowDeath` (`EndState = 1`, `GAME OVER`, перезагрузка через 2.4 с).
- **Лечение (`BPC_Health.Heal(Amount)`):** `CurrentHealth = min(MaxHealth, CurrentHealth + Amount)`. Аптечка `Heal` при подборе вызывает `ApplyHealPickup` → `Heal(Amount)`, где `Amount = DT_Pickups["Heal"].amount = 3` (**+3 HP**).
- **`BPC_StatusEffects`** **и** **`DT_Effects`:**

| Эффект (`EffectId`) | `duration` | `magnitude` | `tickInterval` | `maxStacks` | Действие |
| --- | --- | --- | --- | --- | --- |
| `SpeedBuff` | 10 с | +0.30 | 0 | 2 | Баф скорости игрока: `1 + Σ(magnitude × stacks)` |
| `Slow` | 6 с | −0.35 | 0 | 2 | Дебаф скорости игрока: тот же множитель (при 1 стаке ×0.65; при 2 — ×0.30, нижний предел 0.25) |
| `Poison` | 6 с | 0.5 | 2 с | 2 | Периодический урон игроку `magnitude × stacks` каждые 2 с (2 стака — 1.0 урона за тик) |
| `MovingSlow` | 8 с | −0.65 | 0 | 2 | Замедляет движущиеся ловушки: `1 + Σ(magnitude × stacks)`, предел 0.25..1.0 |
| `StaticPhase` | 6 с | 0 | 0 | 1 | Иммунитет: блокирует урон ловушек, притягивание гарпуна, телепорты `BP_TrapWater` и урон/притягивание в воде |

- Длительности всех эффектов умножаются на `DT_Difficulty[ActiveDifficulty].EffectDurationMultiplier` при применении. `GetSpeedMultiplier` суммирует вклад `SpeedBuff` и `Slow` и ограничивает результат 0.25..2.0; `GetMovingObjectsSpeedMultiplier` суммирует `MovingSlow` и ограничивает результат 0.25..1.0.
- **Пикапы (`BP_Pickup`):** `SetupPickup(PickupId)` читает строку `DT_Pickups`, ставит меш из `visualMesh` (`Visual`, масштаб 0.28, Z = 10). `HandlePickupOverlap` проверяет `OtherActor` и наличие `BPC_StatusEffects` у актора; `Switch on E_PickupType`: `Effect` → `ApplyEffectPickup(OtherActor, EffectId)`, `Heal` → `ApplyHealPickup(OtherActor, Amount)`, `Mystery` → `ApplyMysteryPickup(OtherActor)`. После применения пикап уничтожается. `DT_Pickups`: `SpeedBuff`, `Slow`, `Poison`, `MovingSlow`, `StaticPhase` (тип `Effect`), `Heal` (`Heal`, `amount = 3`), `Mystery` (`Mystery`).
- **`Mystery`:** `BPC_StatusEffects.ApplyRandomEffect` суммирует `DT_Effects.Weight` всех строк (вес каждой строки 1), выбирает случайное число `RandomFloat() × сумма` и берёт строку, на которую пришёлся накопленный вес; вызывает `ApplyEffect` с её `EffectId` (может выпасть любой из 5 эффектов, баф или дебаф).

### 7.2. Ловушки (`Traps`)

Все ловушки наследуются от `BP_TrapBase`. Параметры задаются строкой `DT_Traps` (`trapId`), а не отдельными классами-копиями с отличающимися только числами:

| Строка `DT_Traps` | Класс | Движение | Прочность | Параметры `DT_Traps` / поведение |
| --- | --- | --- | --- | --- |
| `SpikeTrap` | `BP_TrapFloorSpikes` | Static | Metal | `cycleTime = 2.6`, `moveRange = 140`; периодические шипы из пола |
| `SpikeTrapHidden` | `BP_TrapSpikeHidden` | Static | Metal | `stepZone`-триггер, выброс шипов и КД (`CooldownTime`) |
| `WaterHazard` | `BP_TrapWater` | Static | Metal | При пересечении `WaterTrigger` без `StaticPhase`: `TeleportWaterBack` на безопасную точку (Z = 252) и `ApplyTrapDamageDirect` (урон 1); при `StaticPhase` не срабатывает |
| `SawRailTrap` | `BP_TrapSawRail` (коридор) / `BP_TrapSawRoom` (комната) | Moving | Metal | `moveSpeed = 130`, `moveRange = 260`, `spinSpeed = 220`; пила ездит по рельсу, в комнате используется отдельный вариант `BP_TrapSawRoom` |
| `LogAxisTrap` | `BP_TrapLogAxis` | Moving | Wood (2) | `spinSpeed = 75`; вращающееся бревно на оси |
| `LogChainTrap` | `BP_TrapLogChain` | Moving | Wood (2) | `moveRange = 30`, `spinSpeed = 80`; бревно на цепи |
| `RuneArcTrap` | `BP_TrapRuneArc` | Static | Stone (3) | `cycleTime = 2.6`; рунная дуга |
| `HarpoonTrap` | `BP_TrapHarpoon` | Moving | Metal | `moveSpeed = 700`, `moveRange = 720`, `cycleTime = 2.8`; гарпуны наносят урон 1 и притягивают в воду, `StaticPhase` блокирует притягивание, урон и телепорт; вода гарпуна `TeleportHarpoonBack` возвращает на безопасную точку |
| `HydraulicPressTrap` | `BP_TrapHydraulicPress` | Moving | Metal | `moveRange = 420`, `cycleTime = 3.0`; сдавливатель, спавнится в коридорах и комнатах |
| `WallPressTrap` | `BP_TrapWallPress` | Moving | Metal | `cycleTime = 3.2`; сдавливатель из стен, спавнится только в коридорах; в комнатах при выпадении заменяется ловушкой из `EasyTrapIds` |
| `AxeTrap` | `BP_TrapAxe` | Moving | Metal | `moveRange = 70`, `cycleTime = 2.4`; маятник-топор |
| `PressureMineTrap` | `BP_TrapMineField` | Static | Metal | Минное поле |
| `BearTrap` | `BP_TrapMineField` | Static | Metal | Минное поле |
| `SporeTrap` | `BP_TrapMineField` | Static | Metal | Минное поле |

- `BP_TrapWallPressRoom` есть в `Content/BobreK/Traps`, но генератором не спавнится (`SpawnPressTrap` выбирает `BP_TrapWallPress` только при наличии тега `CorridorTrap`; для `HydraulicPressTrap` используется `BP_TrapHydraulicPress`).
- **Урон и защита:** `ApplyTrapDamage(OtherActor)` проверяет `HasStaticPhase` и вызывает `ApplyTrapDamageRaw`; `ApplyTrapDamageRaw` проверяет `IsValid` у `BPC_Health`, `BPC_CombatSystem`, `OtherActor` и `BPC_CombatSystem.AnimActive` — пока идёт пинок (`AnimActive = true`), урон ловушек не применяется; затем вызывает `ApplyDamage(Damage)` (`Damage = 1`). `ApplyTrapDamageDirect` / `ApplyTrapDamageDirectRaw` используются для прямого урона (например, водой) с теми же проверками `HasStaticPhase` и `IsValid`.
- **Маркеры типа прочности:** в каждой из 14 ловушек-наследников есть `TypeMarkerBase` (основание 90×90×3.2 см) и `TypeMarker` (квадрат 70×70×10 см) в переднем правом углу клетки, без коллизии и тени. Материал `MI_MarkerWood` у разрушаемых (`BP_TrapLogAxis`, `BP_TrapLogChain`, `BP_TrapRuneArc`), `MI_MarkerMetal` у металлических (остальные 11 ловушек).

### 7.3. Бой, прочность и разрушаемые объекты

- `BP_BobreKCharacter` содержит `BPC_CombatSystem`; в `BeginPlay` вызывается `LoadCombatSettings` из `DT_Combat`: `AttackDamage = 1`, `AttackCooldown = 0.55`, `AttackReach = 160`, `AttackRadius = 300`, `SwingDuration = 0.28`, `MaxLogCharges = 5`, `LogRechargeTime = 0`. `LogCharges` стартует с 5, `RechargeTimer = 0`, `AnimIndex = 0`, `AnimActive = false`.
- **Пинок (`ЛКМ`):** `PC.TryAttack` → `EventBus.FireAttackPressed` → `BPC_CombatSystem.ExecuteAttack`, если прошло `AttackCooldown` и `LogCharges > 0`. `PlayAttackAnimation` переводит `CharacterMesh0` в `AnimationSingleNode`, проигрывает по очереди `MM_Attack_01` → `MM_Attack_02` → `MM_Attack_03`, ставит `AnimActive = true`. После истечения КД `UpdateSwing` вызывает `RestoreLocomotion` (`AnimActive = false`, возврат режима `AnimationBlueprint`).
- **Заряды:** `UpdateLogCharges` не вызывается из `UpdateSwing`, перезарядка отключена. При уничтожении ловушки `BP_TrapBase.DamageDurability` вызывает `EventBus.FireTrapDestroyed`; `BPC_CombatSystem.HandleTrapDestroyed` (подписан на `OnTrapDestroyed`) уменьшает `LogCharges` на 1, если `LogCharges > 0`. Пустой удар и удар по несломаемой ловушке заряд не тратят. В HUD `DrawLogIndicator` выводит «ПИНКИ» и 5 квадратов-зарядов (без полосы перезарядки).
- **Хит-тест:** `PerformHit` получает всех акторов с интерфейсом `BPI_Damageable` и вызывает `ApplyWeaponHit(AttackDamage, Owner)`, если расстояние между акторами по XY не превышает `AttackReach + AttackRadius` (460 см).
- **Прочность (`BP_TrapBase.ApplyWeaponHit`):** `Wood` и `Stone` → `DamageDurability(Damage)` вычитает урон из `CurrentDurability`; при `<= 0` ставит `TrapDestroyed = true`, вызывает `EventBus.FireTrapDestroyed`, уничтожает актор; `Metal` возвращает `false` (не разрушается). В `DT_Traps`: Wood (2) — `LogAxisTrap`, `LogChainTrap`; Stone (3) — `RuneArcTrap`; остальные 11 строк — Metal.
- **`BP_Breakable`** наследует `BP_TrapBase`; `SetupBreakable(RowId)` читает `DT_Breakables` (`WoodLog`: `SM_LEGO_Log_Rotten_Medium`, Wood, 2, scale 0.55; `StoneRelic`: `SM_LEGO_Mine_Rune_Stone`, Stone, 3, scale 0.7).

### 7.4. Главное меню, пауза, HUD и рестарт

- **Главное меню:** `BP_BobreKPlayerController.BeginPlay` кэширует `GameModeRef`, `EventBusRef`, `RoomBuilderRef`, через `DelayUntilNextTick` добавляет `IMC_BobreK` и вызывает `InitMainMenuState`: `EnterMainMenu` (сбрасывает `EndState = 0`), `SetGamePaused(true)`, создаёт `WBP_MainMenu` и `WBP_PauseMenu`, добавляет оба в viewport (`10` и `11`), скрывает паузу (`Collapsed`), показывает курсор и включает `SetInputMode_UIOnly` с фокусом на главном меню. Кнопка **«ИГРАТЬ»** → `StartGameFromMenu` (`EnterGamePlay`, `SetGamePaused(false)`, скрытие обоих меню, `bShowMouseCursor = false`, `SetInputMode_GameOnly`, `BP_RoomBuilder.StartRun`); **«ВЫХОД»** → `QuitToDesktop` (`SetGamePaused(false)`, `QuitGame`).
- **Пауза:** `IA_Pause` (`Esc` и `P`, у действия включён `TriggerWhenPaused = True`) → `TryPause`. Вне главного меню и при `EndState == 0`: если `PauseMenuOpen` — `ResumeGame`, иначе `OpenPauseMenu`. `OpenPauseMenu`: `EnterPauseMenu`, `SetGamePaused(true)`, показывает `WBP_PauseMenu` (`Visible`), фокус на виджете, курсор включён, `SetInputMode_GameAndUI` с фокусом на виджете. Кнопки: **«ПРОДОЛЖИТЬ»** → `ResumeGame` (`ClosePauseMenu`, скрытие меню, `SetGamePaused(false)`, курсор выключен, `SetInputMode_GameOnly`); **«ВЫЙТИ В МЕНЮ»** → `ExitToMainMenu` (`SetGamePaused(false)`, `EnterMainMenu`, `OpenLevel` текущей карты); **«ВЫХОД НА РАБОЧИЙ СТОЛ»** → `QuitToDesktop`.
- **Рестарт:** `IA_Restart` (`R`) → `TryRestart`: если не открыто главное меню и не открыта пауза, `ReloadLevel` перезагружает текущую карту. В главном меню и в паузе `R` игнорируется. `IA_Interact` (`E`) и `IA_Attack` (`ЛКМ`) вызывают `EventBus.FireInteractPressed` / `FireAttackPressed`, только когда не открыты главное меню и пауза.
- **HUD (`BP_HUD`):** `EventGraph` кэширует `GameModeRef` и `RoomBuilderRef`, в `EventReceiveDrawHUD` вызывает `DrawHealthBar`, `DrawEffects`, `DrawCrosshair`, `DrawInfo`:
    - `DrawHealthBar`: фон 316×32, полоса 308×24, заливка `healthPercent` (при HP \< 35 % красная), подпись «HP»;
    - `DrawEffects`: для каждого активного эффекта полоса 124 px × прогресс `RemainingTime / MaxDuration` с подписью `Speed up`, `Slow`, `Poison`, `Traps slowed`, `Static phase`;
    - `DrawLogIndicator`: подпись «ПИНКИ» и 5 квадратов-зарядов;
    - `DrawInfo` → `DrawGameHud`: счётчик «Комната `{CurrentRoomIndex}` / `{RoomsInRun}`» (масштаб 1.55), подсказка управления `WASD - move | Space - jump | LMB - kick | E - lever | Shift - sprint | Ctrl - walk | Esc/P - pause | R - restart` (масштаб 1.3), экраны `GAME OVER` / `VICTORY!` через `DrawEndScreen`.
    - HP-бар, эффекты и прицел рисуются только при `InMainMenu = false`, `PauseMenuOpen = false`, `EndState = 0`; счётчик/пинки/подсказка скрыты в главном меню и паузе; на экранах результата рисуется затемнение 72 % и заголовок с подзаголовком.
- **Смерть/победа:** `BPC_Health.Die` → `EventBus.OnPlayerDied` → `BP_BobreKGameMode.ShowDeath` (`EndState = 1`); касание камня в `BP_RoomFinish` → `EventBus.OnRunFinished` → `ShowWin` (`EndState = 2`). Оба вызывают `ScheduleReload`: таймер 2.4 с → `ReloadCurrentLevel` (`OpenLevel` текущей карты) — карта перезагружается, открывается главное меню.
- **Кэширование и проверки:** ссылки на акторы (`GameModeRef`, `EventBusRef`, `RoomBuilderRef`, `StartRoomRef`, `EventBus` в компонентах и т.д.) и виджеты инициализируются один раз в `BeginPlay`/EventGraph; в рабочих функциях и цикле HUD используются переменные (оставшиеся `GetActorOfClass` — только одноразовая инициализация). Перед вызовом методов у компонентов, найденных через `GetComponentByClass`, стоят `IsValid`; `BP_Pickup.HandlePickupOverlap` и `BPC_PickupSpawner.SpawnPickupAtSocket` дополнительно проверяют валидность игрока и заспавненного пикапа.

---

## 8. Дополнения сверх условия

- UMG-меню на виджетах `WBP_MainMenu` и `WBP_PauseMenu` с тёмным фоном, золотой рамкой кнопок 480×72, hover-подсветкой; главное меню — «ИГРАТЬ» / «ВЫХОД», пауза — «ПРОДОЛЖИТЬ» / «ВЫЙТИ В МЕНЮ» / «ВЫХОД НА РАБОЧИЙ СТОЛ».
- Пауза с полной остановкой мира (`SetGamePaused`), переключением `SetInputMode_UIOnly` / `GameAndUI` / `GameOnly`, фокусом на виджете и курсором; быстрый рестарт `R`; экраны смерти/победы с автоперезапуском в главное меню.
- Enhanced Input для всех действий: `IA_Interact` (E), `IA_Attack` (ЛКМ), `IA_Pause` (Esc, P; `TriggerWhenPaused`), `IA_Restart` (R) в `IMC_BobreK`; легаси `InputKey` в контроллере не используются.
- Боевая система «пинок»: 5 зарядов без перезарядки, списание заряда только по событию `OnTrapDestroyed` при уничтожении ловушки/брейкабла, анимации `MM_Attack_01..03`, неуязвимость к урону ловушек во время анимации пинка (`AnimActive`), индикатор «ПИНКИ» в HUD; бревно `WeaponMesh` у персонажа удалено.
- Типы прочности `Wood` (2), `Stone` (3), `Metal` (не разрушается), `BPI_Damageable`, `BP_Breakable` с двумя объектами (`WoodLog`, `StoneRelic`) в каждой обычной комнате, маркеры прочности на всех 14 ловушках (`MI_MarkerWood` / `MI_MarkerMetal`).
- Дополнительные эффекты `SpeedBuff`, `Poison` (периодический урон), пикап `Mystery` со взвешенным случайным эффектом; `DT_Pickups` также задаёт визуальные меши зелий.
- Дополнительные ловушки: сдавливатели `BP_TrapHydraulicPress` и `BP_TrapWallPress`, минные поля `BP_TrapMineField` (строки `PressureMineTrap`, `BearTrap`, `SporeTrap`), бревно на цепи, гарпун с притягиванием в воду, скрытые шипы, пила для комнаты `BP_TrapSawRoom`; комната с водой `BP_RoomHard_03` и её зеркало `BP_RoomHardLeft_03`.
- Внутренняя шкала сложности 1..25 (`DT_Difficulty`) со скейлингом шансов ловушек/пикапов, длины коридоров, скорости движущихся ловушек и длительности эффектов; цветные таблички сложности у дверей (черепа заполняются по `TokenCount`).
- HUD с HP-баром и подписью «HP», полосами эффектов с названиями, счётчиком комнат, индикатором зарядов «ПИНКИ», подсказкой управления; скрытие HUD в меню и паузе.
- Блокаут-визуал в индустриальном стиле: меши `SM_LEGO_*` из `/Game/LevelPrototyping`, собственные материалы `MI_*` (металл, опасная жёлтая разметка, маркеры, пикапы).
- Кэширование ссылок и проверки `IsValid` для компонентов и заспавненных акторов; в рабочих функциях и HUD нет повторных `GetActorOfClass`.

---

## 9. Ссылки и источники

- **Шаблон проекта:** стандартный шаблон Unreal Engine 5 «Third Person» (Blueprint) — https://docs.unrealengine.com/5.0/en-US/third-person-template-in-unreal-engine/ . Из него взяты базовые настройки персонажа/камеры/движения и стартовые ассеты (`/Game/Characters`, `/Game/ThirdPerson`, `/Game/Input`, `/Game/LevelPrototyping`): Enhanced Input-действия `IA_Move`, `IA_Look`, `IA_MouseLook`, `IA_Jump` и контексты `IMC_Default`, `IMC_MouseLook`, скелетный меш `SKM_Quinn_Simple` и анимации `MM_Attack_01..03`. Изменено: создан `BP_BobreKCharacter` вместо `BP_ThirdPersonCharacter`, добавлены `BPC_Health`, `BPC_StatusEffects`, `BPC_CombatSystem`, собственные `IA_Sprint`, `IA_Walk`, `IA_Interact`, `IA_Attack`, `IA_Pause`, `IA_Restart`, `IMC_BobreK`, UMG-меню `WBP_MainMenu` / `WBP_PauseMenu`, игровые Blueprint-классы в `Content/BobreK`.
- **Ассеты блокаута:** контент `/Game/LevelPrototyping`  — меши `SM_LEGO_*` (стены, полы, двери, колонны, бревно, руны, зелья, таблички), из которых собраны комнаты, коридоры, ловушки и пикапы сделаны в блендере;
- **`.gitignore`** **/** **`.gitattributes`:** схема из https://github.com/MOZGIII/ue5-gitignore (whitelist-подход: отслеживаются `*.uproject`, `Config/`, `Content/**/*.uasset|umap`, `README.md`; бинарные ассеты — через Git LFS).
- **Сторонний код:** сторонние репозитории с кодом не использовались;
