# BobreK

**Домашнее задание по Unreal Engine 5.8 (Blueprint-only, без C++).**

Вы — стажёр ОЗП (Общества защиты плотин) в оранжевой каске и жилете. Вы попадаете в запутанный лабиринт комнат с ловушками, чтобы найти легендарный камень и не дать затопить плотину. Вид от третьего лица, случайная генерация маршрута, комнаты с двумя выходами (та же сложность / сложнее с аптечкой), ловушки, бафы/дебафы, ближний бой и типы прочности.

---

## 1. Автор

**Фамилия и имя:** *Куренков Всеволод Михайлович*

Проект: `C:\UnrealEngineProjects\BobreK`, файл проекта `BobreK.uproject`. Игровая карта: `/Game/BobreK/Maps/L_RoomGame`.

---

## 2. Как запустить

1. Открыть `BobreK.uproject` в Unreal Engine 5.8.
2. Открыть карту `/Game/BobreK/Maps/L_RoomGame` (она же стоит по умолчанию для запуска игры).
3. Нажать **Play** — откроется главное меню. Нажать кнопку **«Играть»** (забег генерируется заново при каждом нажатии и после рестарта).

**Управление**

| Действие | Клавиша |
| --- | --- |
| Главное меню: выбрать / нажать | Мышь + `ЛКМ` (`Играть`, `Выход`) |
| Движение | `W A S D` |
| Прыжок | `Space` |
| Бег | `Shift` |
| Медленный шаг | `Ctrl` |
| Атака — пинок (5 зарядов, без перезарядки) | `ЛКМ` |
| Взаимодействие с рычагом / выбор двери | `E` |
| Пауза / продолжить (меню паузы) | `Esc` (в PIE редактора также `P`) |
| Рестарт забега | `R` |

В меню паузы (`Esc`, игра при этом полностью заморожена): **«Продолжить»**, **«Выйти в меню»** (возврат в главное меню), **«Выход из игры»**.

Цель: пройти цепочку комнат, выбирая на каждом развилке дверь «та же сложность» или «сложнее» (с аптечкой), и в финальной комнате коснуться легендарного камня. Смерть или победа показывают экран результата и через 2.4 с автоматически возвращают в главное меню.

---

## 3. Соответствие условию задания

| № | Требование | Реализация |
| --- | --- | --- |
| 1 | Движение и прыжок | `BP_BobreKCharacter` (Enhanced Input: `IMC_BobreK`, `IA_Sprint`, `IA_Walk`; `CharacterMovement`: 960 см/с, разгон 2400, торможение 3200, прыжок 280; шаг 400, бег 1440) |
| 2 | Индикатор здоровья | `BPC_Health` (6 HP: 4 базовых + 2, неуязвимость 1 с после урона) + полоса HP в `BP_HUD` |
| 3 | Забег из 8 комнат, вход + 2 выхода, развилка, нельзя вернуться, финальная комната с камнем | `BP_RoomBuilder` (алгоритм в разделе 5), `BP_Door`, `BP_ForkGate`, `BP_DifficultySign`, `BP_RoomFinish` с камнем; `RoomsMin = RoomsMax = 8` |
| 4 | Ловушки в каждой комнате, возможны бафы/дебафы | `BPC_TrapSpawner`, `BPC_PickupSpawner` слушают `EventBus` и расставляют содержимое по сокетам комнат и коридоров |
| 5 | Движущиеся и статичные ловушки с уроном | `DT_Traps` (колонка `Movement`), `BP_TrapBase` + наследники |
| 6 | Бафы: замедление движущихся объектов; защита от статичных ловушек | Эффекты `MovingSlow` и `StaticPhase` (`BPC_StatusEffects`, `DT_Effects`), пикапы `BP_Pickup`; `StaticPhase` даёт иммунитет ко всем ловушкам (статичным, движущимся, гарпуну и воде) |
| 7 | Дебаф замедления игрока | Эффект `Slow` (пикап `Slow`, `DT_Effects`) |
| 8 | «Загадочный» пикап | `Mystery`: `BPC_StatusEffects.ApplyRandomEffect` — взвешенный случайный выбор эффекта из `DT_Effects` |
| 9 | Два типа сложности комнат | `DT_Rooms` (`Difficulty` = Easy/Hard), `DT_Difficulty` (уровни 1..25), таблички `BP_DifficultySign` |
| 10 | В сложной комнате всегда есть аптечка | `BPC_PickupSpawner`: для Hard-комнаты принудительно спавнит `Heal` на сокете `Heal` (лечит +1 HP) |
| 11 | Параметры в таблицах данных | `DT_GameSettings`, `DT_Difficulty`, `DT_Rooms`, `DT_Traps`, `DT_Pickups`, `DT_Effects`, `DT_Combat`, `DT_Breakables`; загружаются в `BP_BobreKGameInstance` при старте |
| 12 | Примитивная боевая система | `BPC_CombatSystem` на персонаже: пинок (`ЛКМ`), 5 зарядов без перезарядки (заряд списывается только когда ловушка уничтожена — событие `EventBus.OnTrapDestroyed`), КД 0.55 с, урон 1, дальность 160, радиус 300, замах 0.28 с (`DT_Combat`), дефолтная анимация атаки `MM_Attack_01..03` на `CharacterMesh0` (бревна на персонаже нет); во время пинка (`AnimActive`) урон от ловушек не проходит |
| 13 | Типы прочности | `E_DurabilityType` (`Metal` не разрушается, `Wood` — 2 удара, `Stone` — 3 удара), `BP_TrapBase.ApplyWeaponHit` / `DamageDurability`, `BP_Breakable`; у каждой ловушки в углу квадратный маркер типа прочности: деревянный — ломается, металлический — нет |

---

## 4. Архитектура проекта

Только Blueprint. Логика разделена на данные (`Cards`), ядро (`Core`), игрока (`Player`), комнаты/коридоры, ловушки, пикапы, UI и визуал. Глобальные события идут через `BP_EventBus`, точечные взаимодействия — через интерфейс `BPI_Damageable` (без лишних кастов).

| Папка | Ассеты | Назначение |
| --- | --- | --- |
| `Cards` | `DT_*`, `E_*`, `ST_*` | Все таблицы данных, перечисления и структуры параметров |
| `Core` | `BP_BobreKGameInstance` | Загружает все DataTable при старте, отдаёт строки настроек по имени, выставляет Low-качество рендера |
|  | `BP_BobreKGameMode` | Состояние меню: `InMainMenu`, `PauseMenuOpen`; `EndState` (0 — игра, 1 — смерть, 2 — победа), `ShowDeath`, `ShowWin`, `ScheduleReload` (таймер 2.4 с → `ReloadCurrentLevel`), `EnterMainMenu` / `EnterGamePlay` / `EnterPauseMenu` / `ClosePauseMenu` |
|  | `BP_BobreKPlayerController` | Меню и ввод: `InitMainMenuState`, `StartGameFromMenu`, `OpenPauseMenu`, `ResumeGame`, `ExitToMainMenu`, `QuitToDesktop`, `TryPause`, `TryRestart`, `HandleMenuClick`; клавиши `Esc`/`P` → пауза, `R` → рестарт, `ЛКМ` → клик по кнопке меню или `EventBus.FireAttackPressed` |
|  | `BP_EventBus` | Шина событий: спавн модуля комнаты, завершение/выбор ветки, урон/смерть, эффекты, атака, уничтожение ловушки (`OnTrapDestroyed` / `FireTrapDestroyed`) |
|  | `BP_RoomBuilder` | Генератор забега: пулы комнат/коридоров, развилки, двери, таблички, брейкаблы |
|  | `BP_Door`, `BP_ForkGate`, `BP_DifficultySign` | Дверь (в т.ч. заблокированная входная), рычаг-выбор выхода, цветная табличка сложности |
|  | `BP_Breakable` | Разрушаемый объект интерьера (наследник `BP_TrapBase`), параметры из `DT_Breakables` |
|  | `BPI_Damageable` | Интерфейс: `ApplyWeaponHit(Damage, Attacker)` |
| `Player` | `BP_BobreKCharacter` | Персонаж: капсула, скелетный меш `CharacterMesh0` (`ABP_Unarmed`), компоненты `Health`, `StatusEffects`, `CombatSystem`; бег/шаг (`WeaponMesh`/бревно удалены — не используются) |
|  | `BPC_Health` | HP, неуязвимость, `ApplyDamage`, `Heal`, событие смерти |
|  | `BPC_StatusEffects` | Активные эффекты, стаки, длительности (с множителем сложности), тики яда, множители скорости игрока и движущихся ловушек, `StaticPhase` |
|  | `BPC_CombatSystem` | Пинок: 5 зарядов без перезарядки (списание по событию `OnTrapDestroyed`), КД, дефолтная анимация атаки, хит-тест по `BPI_Damageable` в радиусе перед игроком, настройки из `DT_Combat` |
| `Rooms` | `BP_RoomStart`, `BP_RoomHard_03`, `BP_RoomHardLeft_03`, `BP_RoomFinish`, `BP_RoomBase` | Стартовая комната, два зеркальных варианта основной комнаты с водой, финишная комната с камнем |
| `Corridors` | `BP_CorridorEasy_01`, `BP_CorridorHard_01` | Коридоры-модули 1×1 клетка с сокетом ловушки |
| `Traps` | `BP_TrapBase`, `BPC_TrapSpawner`, `BP_Trap*` | Базовый класс ловушки (урон, прочность, скрытие пола под клеткой), спавнер и 14 видов ловушек |
| `Pickups` | `BP_Pickup`, `BPC_PickupSpawner` | Пикап-«зелье» (визуал и логика по `PickupId`) и расстановщик пикапов |
| `UI` | `BP_HUD` | HP-бар с подписью, полосы эффектов с названиями, прицел, счётчик «Комната X / Y», индикатор зарядов «ПИНКИ» (5 делений, без перезарядки), подсказка управления, главное меню (`ИГРАТЬ` / `ВЫХОД`), меню паузы, экраны `GAME OVER` / `VICTORY!`; HUD скрыт в меню/паузе/на экранах результата |
| `Input` | `IMC_BobreK`, `IA_Sprint`, `IA_Walk` | Enhanced Input |
| `Visual/Materials` | `MI_*` | Материалы маркеров прочности (`MI_MarkerBase`, `MI_MarkerWood`, `MI_MarkerMetal`), пикапов (`MI_Pickup*`) и элементов `BP_Door`/`BP_ForkGate` (`MI_DarkMetal`, `MI_HazardYellow`) |
| `Maps` | `L_RoomGame` | Игровая карта: `BP_RoomStart`, `BP_RoomBuilder`, `PlayerStart` |

---

## 5. Алгоритм генерации комнат и их содержимого

### 5.1. Данные генерации

- `DT_GameSettings` (`Default`): `RoomsMin = 8`, `RoomsMax = 8`, `MaxHealth = 6`, `InvulnerabilityTime = 1.0`, `WalkSpeed = 400`, `SprintSpeed = 1440`, `DifficultyMin = 1`, `DifficultyMax = 25`.
- `DT_Rooms`: пул модулей. Строки: `BP_CorridorEasy_01`, `BP_CorridorHard_01` (тип `Corridor`), `WaterRightEasy`, `WaterLeftEasy`, `WaterRightHard`, `WaterLeftHard` (тип `Room`, `IsLeftSide` False/True, ссылаются на `BP_RoomHard_03` и его точное зеркало `BP_RoomHardLeft_03`). В игре используются только две новые комнаты с водой — правая и зеркальная левая; для обеих сложностей берутся они же (сложность задаётся уровнем, см. раздел 6).
- `BP_RoomBuilder.InitRoomPools` читает `DT_Rooms` при старте забега и раскладывает пути классов в четыре пула комнат (`EasyRoomPaths`, `HardRoomPaths`, `EasyLeftRoomPaths`, `HardLeftRoomPaths`) и два пула коридоров (`EasyCorridorPaths`, `HardCorridorPaths`).

### 5.2. Старт забега (`StartRun`)

1. `InitRoomPools`.
2. `RoomsInRun = RandomIntegerInRange(RoomsMin, RoomsMax)` — при `RoomsMin = RoomsMax = 8` забег всегда состоит из **8 комнат** (включая финальную). `BreakSTGameSettings` в `StartRun` читает поля через деструктуризацию; `DifficultyMin = 1`, `DifficultyMax = 25`.
3. `DifficultyLevel = DifficultyMin (1)`, `CurrentRoomIndex = 0`, `CurrentSide = 0`.
4. От стрелки `Exit` стартовой комнаты `BP_RoomStart`: спавн таблички сложности (`SpawnDifficultySign`) и цепочки коридоров (`SpawnCorridorChain`), затем первой игровой комнаты (`SpawnNextRoom`).
5. `PrepareActiveRoom` активирует первую комнату: запирает входную дверь, создаёт на выходах `ExitSame` и `ExitHard` двери, рычаги `BP_ForkGate` и таблички сложности, затем заранее строит обе ветки (`PrepareBranches`).

### 5.3. Модульная стыковка

Каждая комната и коридор — Blueprint-модуль с `ArrowComponent`-сокетами: `Entry` (вход), `Exit` / `ExitSame` / `ExitHard` (выходы), `TrapSocket_01`, `Heal`, `Pickup`, `MysterySocket_01`, `BreakableSocket_01/02`. `SpawnModuleFromExit(Arrow, Class)` спавнит модуль в точке стрелки с её поворотом; `AlignRoomToExit` / `SpawnCorridorChain` последовательно «пришивают» коридоры (длина цепочки `CorridorMin..CorridorMax` из `DT_Difficulty`: 2–3 на старте, до 5–6 к 7-му уровню) и комнату. Коридор выбирается случайно из пула (Easy-коридоры при `Level <= DifficultyMin`, иначе Hard-коридоры).

### 5.4. Развилка и выбор игрока

- `PrepareActiveRoom(Room, Level, RoomIndex)`:
    - на входной сокет `Entry` ставится заблокированная дверь (вернуться назад нельзя);
    - на `ExitSame` — дверь + рычаг + зелёная табличка текущего уровня `Level`;
    - на `ExitHard` — дверь + рычаг + красная табличка уровня `min(Level + 1, DifficultyMax)`;
    - `PrepareBranches` строит **обе** будущие ветки:
        - «та же сложность»: `SpawnCorridorChain(ExitSame, Level)` → `SpawnNextRoom(..., Level, NextIndex)` → `NextRoomSame`;
        - «сложнее»: `SpawnCorridorChain(ExitHard, min(Level+1, DifficultyMax))` → `SpawnNextRoom(..., Level+1, NextIndex)` → `NextRoomHard`; при этом сторона зеркалирования переключается (`BranchSide`), поэтому планировка ветвей чередуется;
    - `NextIndex = RoomIndex + 1`. В `SpawnNextRoom`: если `NextIndex == RoomsInRun - 1`, вместо обычной комнаты спавнится финальная `BP_RoomFinish` (с легендарным камнем); иначе — `PickRandomPath(Level)`: из Easy-пула, если `Level <= DifficultyMin`, иначе из Hard-пула; при `BranchSide == 1` используется зеркальный (Left) пул.
- Игрок выбирает выход рычагом (`BP_ForkGate` → `EventBus.LastChoiceId`: `0` — та же сложность, `1` — сложнее). `BP_RoomBuilder.HandleGateChoice` вызывает `LockActiveGates` (блокирует все активные рычаги/двери текущей комнаты) и `AdvanceAfterChoice(Choice)`:
    - `CurrentRoomIndex += 1`;
    - если выбранная ветка сложнее — `DifficultyLevel = min(DifficultyLevel + 1, DifficultyMax)`;
    - если достигнута финальная комната (`CurrentRoomIndex == RoomsInRun - 1`) — генерация новых комнат не требуется (финальная комната уже построена в ветке);
    - иначе активируется выбранная ветка `PrepareActiveRoom(NextRoomSame / NextRoomHard, новый уровень, новый индекс)`.
- В финальной комнате `BP_RoomFinish` игрок касается легендарного камня → `EventBus` → `BP_BobreKGameMode.ShowWin()` → экран `VICTORY!`.

### 5.5. Наполнение комнат (`EventBus` → спавнеры)

При спавне каждого модуля `BP_RoomBuilder` вызывает `EventBus.NotifyRoomModuleSpawned(Module, Level, bIsFirst)`; на это событие подписаны два компонента-спавнера (развязано, без кастов):

- **`BPC_TrapSpawner`** — при спавне модуля комнаты/коридора расставляет ловушки по сокетам `TrapSocket*`:
    - шанс спавна `TrapSpawnChance`, шанс «сложной» ловушки `HardTrapChance` (из строки `DT_Difficulty` для текущего уровня);
    - пулы `EasyTrapIds` / `HardTrapIds` заполняются из `DT_Traps` (колонка `Difficulty`); выбор — случайная строка пула (вес у всех строк `Weight = 10`);
    - каждый сокет получает ловушку нужного `TrapType` (см. `DT_Traps`); в комнатах и коридорах дополнительно могут стоять сокетные ловушки конкретных типов (сдавливатели: в коридорах `BP_TrapWallPress` и `BP_TrapHydraulicPress`, в комнатах — `BP_TrapHydraulicPress`; минные поля, бревно на цепи, рунная дуга и т.д.).
- **`BPC_PickupSpawner`** — расставляет пикапы по сокетам `Pickup`, `Heal`, `MysterySocket_01`:
    - `PickupSpawnChance` — шанс обычного пикапа; `BuffChance` — вероятность бафа против дебафа (пулы `BuffPickupIds` / `DebuffPickupIds` из `DT_Pickups.Category`);
    - на сокете `Heal` в **сложной** ветке (`LastModuleLevel > EventBus.ActiveDifficulty`, т.е. комната построена на уровень выше текущей активной) аптечка `Heal` спавнится **всегда**; в ветке «та же сложность» (`Level == ActiveDifficulty`) `Heal` не спавнится (нет аптечки и в следующей комнате при выборе «не повышать сложность»);
    - на `MysterySocket_01` — «загадочный» пикап `Mystery`.
- **`BP_RoomBuilder.SpawnBreakables`** — на каждый модуль комнаты ставит два разрушаемых объекта интерьера на сокеты `BreakableSocket_01/02`: первый — `WoodLog` (дерево, прочность 2), второй — `StoneRelic` (камень, прочность 3); меш, масштаб и прочность берутся из `DT_Breakables`.

### 5.6. Комната с водой (`BP_RoomHard_03` / `BP_RoomHardLeft_03`)

- Размер 2×2 клетки, три дверных проёма (`Entry`, `ExitSame`, `ExitHard`) в рамах `SM_LEGO_Dungeon_Door_Frame`.
- В центре — заглублённый бассейн: вода ниже уровня пола (поверхность `z = -734`, пол `z = 0`), чаша обнесена стенами (верхние и нижние ярусы стен, дно `z ≈ -1522`), внутри 3 высокие платформы-островка.
- Вода — зона `WaterZone` с обработчиками `WaterOverlapR` / `WaterOverlapL`: при падении в воду игрок получает урон и возвращается на безопасную точку у входа (`Entry + 180`), а не за дверь.
- Сокеты комнаты: `TrapSocket_01` (входная клетка), `Heal`, `Pickup`, `MysterySocket_01`, `BreakableSocket_01/02`.
- `BP_RoomHardLeft_03` — точное зеркальное отражение `BP_RoomHard_03` по оси X (64 компонента, те же параметры воды, света и сокетов).

---

## 6. Принцип изменения сложности

- **Два видимых типа комнат** — `Easy` и `Hard` (`E_Difficulty`, `DT_Rooms.Difficulty`), игрок различает их по табличкам `BP_DifficultySign`: светлая — та же сложность, красная — сложнее (с аптечкой). Табличка показывает уровень сложности двери: `SetupDifficulty(NewDifficulty)` выставляет `TokenCount` и `TokenTier` (1..5 — белые черепа, 6..10 — розовые 1..5, 11..15 — красные, 16..20 — тёмно-красные, 21..25 — золотые), `RefreshTokenVisibility` показывает первые `TokenCount` компонентов `Token0..4`, которые теперь расположены **слева направо** (Token0 — в левом слоте). На старте: дверь той же сложности — 1 череп, более сложная — 2 черепа. `AdvanceAfterChoice`: выбор `0` («та же сложность») оставляет `DifficultyLevel` без изменений, выбор `1` («сложнее») повышает его ровно на +1 (исправлен баг двойного инкремента: раньше `GetDifficultyLevel` перечитывался после `SetDifficultyLevel`, и уровень прыгал на +2 — например, с двери «4 белых» попадали в комнату с выбором «5 белых / 1 розовый»).
- **Внутренний уровень сложности** `DifficultyLevel` (1..25, `DT_GameSettings.DifficultyMin = 1`, `DifficultyMax = 25`) растёт на +1 при каждом выборе более сложной двери (за 8 комнат максимум 8-й уровень); значения по уровням задаёт `DT_Difficulty` (25 строк, усиленный скейлинг):

| Параметр `DT_Difficulty` | Уровень 1 | Уровень 8 | Уровень 25 | Что делает |
| --- | --- | --- | --- | --- |
| `TrapSpawnChance` | 0.55 | 1.00 | 1.00 | Шанс появления ловушки на сокете |
| `HardTrapChance` | 0.25 | 1.00 | 1.00 | Доля «сложных» ловушек из Hard-пула |
| `CorridorMin` / `CorridorMax` | 2 / 3 | 5 / 6 | 5 / 6 | Длина цепочки коридоров (число модулей) |
| `PickupSpawnChance` | 0.45 | 0.63 | 0.90 | Шанс пикапа на сокете |
| `BuffChance` | 0.75 | 0.26 | 0.12 | Доля бафов (остальное — дебафы) |
| `MovingSpeedMultiplier` | 1.00 | 2.05 | 2.95 | Множитель скорости движущихся ловушек |
| `EffectDurationMultiplier` | 1.00 | 1.50 | 2.05 | Множитель длительности эффектов |

- Дополнительно: при `Level <= DifficultyMin` используются Easy-коридоры и Easy-пул комнат; при переходе на более высокий уровень — Hard-коридоры и Hard-пул; в сложных комнатах гарантированно спавнится аптечка; на старте `BPC_Health.MaxHealth = 6` (+2 HP к базовым 4).
- `DT_Difficulty.MovingSpeedMultiplier` реально влияет на скорость: `BP_TrapBase.GetMovingSlowMultiplier` возвращает `EventBus.MovingSpeed (эффект MovingSlow) × difficulty.MovingSpeedMultiplier`, поэтому все движущиеся ловушки ускоряются с ростом сложности. `EffectDurationMultiplier` применяется в `BPC_StatusEffects.ScaleEffectDuration`. В `StartRun` исправлено чтение `ST_GameSettings` (раньше `DifficultyMin/Max` фактически получали `RoomsMin = 6`, из-за чего уровень застревал на 6 и все таблички показывали «1»).

---

## 7. Игровые системы

### 7.1. Игрок, здоровье, эффекты

- `BPC_Health`: 6 HP (4 базовых + 2), урон 0.5/1.0 (ловушки наносят 1.0), после урона 1 с неуязвимости, `Heal(1.0)` от аптечки, при 0 HP — смерть → `BP_BobreKGameMode.ShowDeath()`.
- `BPC_StatusEffects`: хранит массив `ST_ActiveEffect` (`EffectId`, `EffectType`, `Stacks`, `RemainingTime`, `TickInterval`, `Magnitude`), поддерживает стаки, обновление и тик яда. Эффекты из `DT_Effects`:

| Эффект | Длительность | Magnitude | Тик | Стаки | Назначение |
| --- | --- | --- | --- | --- | --- |
| `SpeedBuff` | 10 с | +0.30 | — | 2 | Ускорение игрока (×1.3 за стак, потолок ×2.0, пол ×0.25) |
| `Slow` | 6 с | −0.35 | — | 2 | Дебаф: замедление игрока (×0.65) |
| `Poison` | 6 с | 0.5 | 2 с | 2 | Периодический урон игроку |
| `MovingSlow` | 8 с | −0.65 | — | 2 | Баф: замедление всех движущихся ловушек (×0.35) |
| `StaticPhase` | 6 с | 0 | — | 1 | Баф: иммунитет ко всем ловушкам — проход сквозь статичные и движущиеся ловушки без урона, блокировка притягивания/урона гарпуна и телепортов воды |

- `BP_Pickup` (`SetupPickup`, `HandlePickupOverlap`): тип берётся из `DT_Pickups` (`Effect`, `Heal`, `Mystery`), визуал — меш из строки таблицы. `Mystery` вызывает `ApplyRandomEffect`: суммарный вес строк `DT_Effects`, случайное число в `[0, сумма весов)`, выбор строки накоплением весов и `ApplyEffect`.

### 7.2. Ловушки (`Traps`)

Все ловушки наследуются от `BP_TrapBase` (урон, `ApplyTrapDamage` / `ApplyMovingTrapDamage` / `ApplyTrapDamageDirect` — все с проверкой `HasStaticPhase`, `DurabilityType`/`CurrentDurability`, `ApplyWeaponHit`, `DamageDurability`, скрытие пола под клеткой `HideFloorUnderCell`). Параметры — в `DT_Traps` (14 строк: Easy — `SpikeTrap`, `SpikeTrapHidden`, `WaterHazard`, `SawRailTrap`, `LogAxisTrap`, `BearTrap`; Hard — `RuneArcTrap`, `HarpoonTrap`, `HydraulicPressTrap`, `AxeTrap`, `PressureMineTrap`, `LogChainTrap`, `SporeTrap`, `WallPressTrap`; сдавливатели: `HydraulicPressTrap` → `BP_TrapHydraulicPress` (коридор и комната), `WallPressTrap` → `BP_TrapWallPress` (только коридор) — см. примечание под таблицей):

| Строка `DT_Traps` | Класс | Движение | Урон | Прочность | Особенности |
| --- | --- | --- | --- | --- | --- |
| `SpikeTrap` | `BP_TrapFloorSpikes` | Static (периодические выбросы) | 1 | Metal | Шипы из пола по циклу `CycleTime` |
| `SpikeTrapHidden` | `BP_TrapSpikeHidden` | Static (триггер) | 1 | Metal | Активируется при наступании, КД 5 с (`CooldownTime`) |
| `WaterHazard` | `BP_TrapWater` | Static | 1 | Metal | Вода ниже пола, чаша со стенами, 3 платформы; падение в воду → урон и телепорт на безопасную точку у входа; `StaticPhase` блокирует и урон, и телепорт |
| `SawRailTrap` | `BP_TrapSawRail` (коридор) / `BP_TrapSawRoom` (комната) | Moving | 1 | Metal | Пила ездит по рельсу (скорость `MoveSpeed`, размах `MoveRange`); в комнате `BP_TrapSawRoom` повёрнута на 90° и ходит поперёк клетки (по X) |
| `LogAxisTrap` | `BP_TrapLogAxis` | Moving | 1 | **Wood (2)** | Вращающееся бревно на оси; ломается за 2 удара |
| `LogChainTrap` | `BP_TrapLogChain` | Moving | 1 | **Wood (2)** | Бревно на цепи качается вправо-влево (Pitch), перекрывая коридор; ломается за 2 удара |
| `RuneArcTrap` | `BP_TrapRuneArc` | Static | 1 | **Stone (3)** | Каменная рунная дуга; ломается за 3 удара |
| `HarpoonTrap` | `BP_TrapHarpoon` | Moving | 1 | Metal | 3 гарпунные полосы (Y = −170 / 15 / 198): гарпун вылетает, при реальном попадании наносит 1 урон (`DoPullIntoWater → ApplyTrapDamage`) и плавно (0.35 с) притягивает игрока в воду; вода только телепортирует на безопасную полосу пола (`TeleportHarpoonBack`, без урона); триггеры полос синхронизированы с мешами гарпунов; `StaticPhase` блокирует притягивание, урон и телепорт |
| `HydraulicPressTrap` | `BP_TrapHydraulicPress` | Moving | 1 | Metal | Вертикальный пресс; спавнится и в коридорах, и в комнатах |
| `WallPressTrap` | `BP_TrapWallPress` (только коридоры) | Moving | 1 | Metal | Сдавливатель из стен; в комнатах не спавнится (при выпадении в комнате берётся ловушка из Easy-пула). `BP_TrapWallPressRoom` из генерации исключён и остаётся в проекте для ручной постановки/доработки |
| `AxeTrap` | `BP_TrapAxe` | Moving | 1 | Metal | Маятник-топор на раме |
| `PressureMineTrap`, `BearTrap`, `SporeTrap` | `BP_TrapMineField` | Static | 1 | Metal | Минное поле из 3 мин (нажимная, медвежий капкан, споровая) |

> Сдавливатели: `BPC_TrapSpawner.SpawnPressTrap` выбирает класс по `TrapId` — `HydraulicPressTrap` → `BP_TrapHydraulicPress` (и в коридоре, и в комнате), `WallPressTrap` → `BP_TrapWallPress` только на коридорных сокетах (тег `CorridorTrap` у `TrapSocket_01` в `BP_CorridorEasy_01` / `BP_CorridorHard_01`). В комнатах `SpawnTrapAt` не выбирает `WallPressTrap` (при выпадении сложного ролла берётся ловушка из Easy-пула), поэтому `BP_TrapWallPress` и `BP_TrapWallPressRoom` в комнатах не появляются, а `BP_TrapHydraulicPress` спавнится и в коридорах, и в комнатах. `BP_TrapWallPressRoom` остаётся в проекте (с маркером) для ручной постановки/доработки.

**Маркер типа прочности.** В переднем правом углу клетки каждой из 14 BP-ловушек закреплены два плоских компонента без коллизии (`NoCollision`, `cast_shadow = false`) по размеру как у `BP_TrapAxe`: тёмное основание `TypeMarkerBase` 90×90×3.2 см (`scale 0.9, 0.9, 0.032`, `z = 1.6`) и квадрат `TypeMarker` 70×70×10 см (`scale 0.7, 0.7, 0.1`, `z = 8.2`; у `BP_TrapAxe` оставлен его `z = 14.2`, у `BP_TrapWallPress` — правки пользователя), меш `/Engine/BasicShapes/Cube`, позиция `(330, −330)` (у `BP_TrapAxe`/`BP_TrapWallPress` — свои). Материал квадрата показывает, можно ли сломать ловушку: **деревянный** (`MI_MarkerWood`) — ломается (`BP_TrapLogAxis`, `BP_TrapLogChain`, `BP_TrapRuneArc` — дерево и камень), **металлический** (`MI_MarkerMetal`) — не ломается (остальные 11 ловушек).

### 7.3. Бой и прочность

- `BPC_CombatSystem` (компонент `BP_BobreKCharacter`): параметры из `DT_Combat` (`AttackDamage = 1`, `AttackCooldown = 0.55`, `AttackReach = 160`, `AttackRadius = 300`, `SwingDuration = 0.28`, `MaxLogCharges = 5`, `LogRechargeTime = 0`). Бревно `WeaponMesh` удалено с персонажа — атака это пинок.
    - **Заряды-пинки (5, без перезарядки):** `ExecuteAttack` срабатывает только если прошёл КД и `LogCharges > 0`, но сам заряд не тратит — пустой удар или удар по несломаемой ловушке заряд не расходует. Событие `EventBus.OnTrapDestroyed` (`FireTrapDestroyed`) вызывается из `BP_TrapBase.DamageDurability` в момент уничтожения ловушки/брейкабла; `BPC_CombatSystem` подписан на него в `EventGraph` (`OnBusTrapDestroyed → HandleTrapDestroyed`) и списывает 1 заряд (`LogCharges > 0 → -1`). Перезарядка отключена (`UpdateSwing` не вызывает `UpdateLogCharges`, `LogRechargeTime = 0`); в HUD `DrawLogIndicator` показывает «ПИНКИ» — 5 делений без полосы перезарядки.
    - **Анимация и удар:** `PlayAttackAnimation` переключает `CharacterMesh0` в `AnimationSingleNode` и проигрывает по очереди `MM_Attack_01` → `MM_Attack_02` → `MM_Attack_03`; после окончания КД `RestoreLocomotion` возвращает `AnimationBlueprint` (`ABP_Unarmed`). `PoseSwing`/`EndSwing` только ведут таймер замаха и флаг `IsSwinging` (меш никуда не летит). В момент пинка `PerformHit` ищет цели с `BPI_Damageable` в радиусе `AttackReach + AttackRadius` и вызывает `ApplyWeaponHit`.
    - **Защита во время пинка:** пока `BPC_CombatSystem.AnimActive` (от начала пинка до конца КД) `BP_TrapBase.ApplyTrapDamageRaw` и `ApplyTrapDamageDirectRaw` не применяют урон к игроку — пинок по ловушке безопасен; после окончания анимации урон снова проходит.
- `BP_TrapBase.ApplyWeaponHit`: `Metal` → `false` (не разрушается), `Wood`/`Stone` → `DamageDurability(Damage)` (вычитает прочность; при `<= 0` ставит `TrapDestroyed = true` и уничтожает актор). В `DT_Traps` деревянные — `LogAxisTrap`, `LogChainTrap` (2), каменная — `RuneArc` (3), остальные металлические. `BP_Breakable` наследует ту же логику, параметры из `DT_Breakables` (`WoodLog` 2, `StoneRelic` 3).

### 7.4. Главное меню, пауза, HUD, рестарт

- **Главное меню** (`BP_BobreKGameMode.InMainMenu`, по умолчанию `True`): при запуске карты мир заморожен (`SetGlobalTimeDilation(0.0)`), забег ещё не сгенерирован (`BP_RoomBuilder.StartRun` вызывается только кнопкой). `BP_HUD.DrawMainMenu` рисует заголовок «BobreK», подзаголовок «ОБЩЕСТВО ЗАЩИТЫ ПЛОТИН» и две кнопки: **«ИГРАТЬ»** (`StartGameFromMenu`: снимает заморозку, скрывает курсор, включает ввод и вызывает `BP_RoomBuilder.StartRun`) и **«ВЫХОД»** (`QuitToDesktop` → `Quit Game`). Наведение/клик: `BP_HUD` получает позицию курсора через `GetMousePositionOnViewport × GetViewportScale`, `MainHover` определяет наведённую кнопку, `BP_BobreKPlayerController.StoreHover` сохраняет индекс; `ЛКМ` при открытом меню идёт в `TryAttack → HandleMenuClick → HandleMainClick` (в игре — в `EventBus.FireAttackPressed`).
- **Меню паузы**: `Esc` (и `P` — дублирующая клавиша для PIE, где редактор по умолчанию перехватывает `Esc` как «Stop Play») → `TryPause`. В игре пауза замораживает мир (`SetGlobalTimeDilation(0.0)`), показывает курсор и оверлей `DrawPauseMenu` с кнопками **«ПРОДОЛЖИТЬ»** (`ResumeGame`), **«ВЫЙТИ В МЕНЮ»** (`ExitToMainMenu` → `OpenLevel` текущей карты → возврат в главное меню) и **«ВЫХОД ИЗ ИГРЫ»** (`QuitToDesktop`). В главном меню и на экранах смерти/победы (`EndState != 0`) `Esc`/`P` игнорируются; `R` (`TryRestart`) перезагружает карту только в активной игре.
- `BP_HUD`: `DrawHealthBar` (HP-бар 308×24 с подписью «HP» и красной заливкой при HP \< 35 %), `DrawEffects` (полосы 124 px с подписями `Speed up` / `Slow` / `Poison` / `Traps slowed` / `Static phase`), `DrawCrosshair`, `DrawLogIndicator` (подпись «ПИНКИ», 5 квадратов-зарядов, без полосы перезарядки), `DrawInfo` (в меню — `DrawMainMenu`, в игре — `DrawGameHud`: счётчик комнат с нуля «Комната 0 / 8» (масштаб 1.55), крупная подсказка управления внизу (масштаб 1.3: `WASD - move | Space - jump | LMB - kick | E - lever | Shift - sprint | Ctrl - walk | Esc/P - pause | R - restart`), оверлеи `GAME OVER` / `VICTORY!`, `DrawPauseMenu`: 3 кнопки + две строки управления масштабом 1.22·S под кнопками), `DrawEndScreen`, `DrawButton`, `DrawCenteredText`. Кнопки увеличены до 480×72 (подпись 1.95·S, шаг 86·S); `MainHover`/`PauseHover` синхронизированы с новыми размерами. Все элементы меню масштабируются относительно высоты канваса (`S = ViewH / 720`). В главном меню, на паузе и на экранах результата HP-бар, эффекты и прицел скрываются; на паузе `DrawGameHud` не рисует игровой HUD под оверлеем паузы.
- После смерти/победы `BP_BobreKGameMode.ScheduleReload` через 2.4 с перезагружает карту (`ReloadCurrentLevel`) — игра возвращается в главное меню.

---

## 8. Дополнения сверх условия

- Главное меню с кнопками «Играть» и «Выход» (с заморозкой мира до старта забега, hover-подсветкой и кликами мышью).
- Меню паузы (`Esc`, в PIE также `P`) с заморозкой игры и кнопками «Продолжить», «Выйти в меню», «Выход из игры»; быстрый рестарт (`R`), экраны смерти и победы с автоперезапуском в главное меню.
- Счётчик комнат с нуля «Комната 0 / 8» … «Комната 7 / 8», крупная подсказка управления в HUD (масштаб 1.3) и текст управления в меню паузы (`Esc`/`P`).
- Цветные таблички сложности у дверей (черепа заполняются слева направо: 1 — та же сложность, 2 — сложнее; цвет по тиру 1..25) и рычаги `BP_ForkGate` для осознанного выбора ветки.
- Дополнительные эффекты `SpeedBuff`, `Poison` и «загадочный» пикап `Mystery`; яд с периодическим уроном.
- Дополнительные ловушки: сдавливатели (`BP_TrapWallPress` только в коридорах, `BP_TrapHydraulicPress` в коридорах и комнатах), минные поля, бревно на цепи, гарпун с притягиванием в воду, мини-бассейны с водой и платформами, скрытые шипы с КД; пила комнаты ходит поперёк клетки.
- Разрушаемые объекты интерьера (`BP_Breakable`: бревно и каменная реликвия) с типами прочности Wood/Stone/Metal.
- Маркеры типа прочности у каждой ловушки (деревянный/металлический квадрат 70×70 см на основании 90×90 см, как у `BP_TrapAxe`) — визуальный ориентир, можно ли её сломать.
- Пинок с 5 зарядами без перезарядки (заряд тратится только когда ловушка реально уничтожена — по событию `EventBus.OnTrapDestroyed`), дефолтная анимация `MM_Attack_01..03`, индикатор «ПИНКИ» в HUD и защита от урона ловушек во время пинка (бревно с персонажа убрано); +2 HP игроку (6 HP).
- Событие `EventBus.OnTrapDestroyed` / `FireTrapDestroyed`: ловушка/брейкабл сообщает о своём уничтожении в `BP_TrapBase.DamageDurability`, на него подписан `BPC_CombatSystem`.
- Расширенный HUD: подписи эффектов, HP-подпись, скрытие HUD в меню/паузе/экранах результата, увеличенные шрифты и кнопки 480×72, блок управления в паузе.
- Внутренняя шкала сложности 1..25 (`DT_Difficulty`) с усиленным скейлингом (скорость движущихся ловушек ×1.0 → ×2.05 к 8-му уровню и ×2.95 к 25-му, шансы, коридоры, длительность эффектов); забег из 8 комнат.
- Блокаут-визуал в индустриальном стиле (бетон, металл, жёлто-чёрные полосы, трубы, таблички) на материалах `MI_*`.

---

## 9. Проверка

В редакторе / PIE (карта `L_RoomGame`) проверено:

- все 40 Blueprint-ассетов компилируются (`BS_UP_TO_DATE`); после чистки в `Content/BobreK` осталось 80 ассетов;
- генерация забега: `RoomsInRun = 8` (`RoomsMin = RoomsMax = 8`), `DifficultyMin = 1`, `DifficultyMax = 25`, на старте `DifficultyLevel = 1`, `CorridorMin/Max = 2/3`; используются `BP_RoomHard_03` / `BP_RoomHardLeft_03`, коридоры и финальная комната; у комнат есть ловушки, брейкаблы, пикапы, в сложной комнате — `Heal`; в тестовом забеге спавнились `BP_TrapMineField`, `BP_TrapLogChain`, `BP_TrapLogAxis`, `BP_TrapSpikeHidden`, `BP_TrapHarpoon`, `BP_TrapWater`, `BP_TrapSawRail`, `BP_TrapSawRoom`, `BP_TrapHydraulicPress` и др.;
- знаки сложности: на старте таблички у стартовой двери и `ExitSame` — 1 белый череп, у `ExitHard` — 2 белых черепа (`TokenCount = 1 / 1 / 2`, `TokenTier = 0`); `Token0..4` стоят слева направо (`Token0.y = −66.24`), визуально черепа слева; `SetupDifficulty(Level)` / `SetupDifficulty(min(Level+1, DifficultyMax))` вызываются при каждой активной комнате, поэтому при росте уровня меняются количество и цвет (тиры 0..4);
- скейлинг сложности и развилки: выбор «сложнее» (`Choice = 1`) с уровня 1 переводит в комнату уровня 2 (`idx 0 → 1`, `DifficultyLevel 1 → 2`, таблички 2 и 3 белых черепа), выбор «та же сложность» (`Choice = 0`) с уровня 2 оставляет `DifficultyLevel = 2` (`idx 1 → 2`, таблички 2 и 3) — уровни больше не прыгают на +2 (раньше из-за повторного чтения `DifficultyLevel` после записи получалось 1 → 3 и выбор «5 белых / 1 розовый» после двери «4 белых»);
- аптечка в ветках: старт — `Heal` есть только в сложной ветке (у комнаты (-4800, 4800)), в ветке «та же сложность» нет; после выбора «сложнее» активная комната уровня 2 имеет `Heal`, `Heal` есть в её сложной ветке (уровень 3) и отсутствует в ветке «та же сложность» (уровень 2); после выбора «та же сложность» новая активная комната уровня 2 и её same-ветка без `Heal`, `Heal` только в hard-ветке уровня 3 — при выборе «не повышать сложность» в следующей комнате аптечки нет;
- скейлинг сложности: `ScaleEffectDuration(6)` = 6.0 на уровне 1 и 9.0 на уровне 8 (×1.5); `GetMovingSlowMultiplier` = 1.0 на уровне 1 и 2.05 на уровне 8 (`DT_Difficulty.MovingSpeedMultiplier`) — движущиеся ловушки реально ускоряются;
- сдавливатели: `SpawnPressTrap(коридор, WallPressTrap)` → `BP_TrapWallPress`; `SpawnPressTrap(коридор, HydraulicPressTrap)` → `BP_TrapHydraulicPress`; `SpawnPressTrap(комната, HydraulicPressTrap)` → `BP_TrapHydraulicPress`; `SpawnPressTrap(комната, WallPressTrap)` → ничего; 20 вызовов `SpawnTrapAt` в комнате не дали ни `BP_TrapWallPress`, ни `BP_TrapWallPressRoom` (при этом `BP_TrapHydraulicPress` выпал), в коридоре выпали и `BP_TrapWallPress`, и `BP_TrapHydraulicPress`;
- маркеры прочности: на заспавненных ловушках `TypeMarker` scale `(0.7, 0.7, 0.1)`, `TypeMarkerBase` `(0.9, 0.9, 0.032)` — как у `BP_TrapAxe`; у деревянных/каменной ловушек `MI_MarkerWood`, у металлических — `MI_MarkerMetal`; `BP_TrapAxe` и незавершённые правки `BP_TrapWallPress` не перезаписывались;
- пила комнаты: `Rail`/`Carriage` повёрнуты на yaw 90°, `UpdateSaw` двигает `Carriage` по X (0 → 259.0, Y = 0) — пила ходит поперёк комнаты;
- бой-пинок: `WeaponMesh` удалён из компонентов `BP_BobreKCharacter`; `DT_GameSettings.MaxHealth = 6` — в PIE `HP 6.0 / 6.0`; на старте 5 зарядов (`LogCharges = 5`, `MaxLogCharges = 5`, `LogRechargeTime = 0`); пустой удар по воздуху заряд не тратит (5→5); первый удар по деревянной ловушке `BP_TrapLogAxis` (прочность 2→1) заряд не тратит (5→5); второй удар уничтожает ловушку → `FireTrapDestroyed` → `HandleTrapDestroyed` → заряд 5→4 (ровно один); перезарядки нет (`RechargeTimer = 0`); `ExecuteAttack` включает `IsSwinging`/`AnimActive` и `AnimationSingleNode` (`MM_Attack_01..03`); во время пинка (`AnimActive = True`) `ApplyTrapDamage` / `ApplyMovingTrapDamage` / `ApplyTrapDamageDirect` не снимают HP; после КД `AnimActive = False`, режим возвращается в `AnimationBlueprint`, урон снова проходит;
- прочность: `Wood` (2) — `BP_TrapLogChain` ломается за 2 удара, `Stone` (3) — `BP_TrapRuneArc` за 3 удара, `Metal` (`BP_TrapSpikeHidden`, `BP_TrapWater`, `BP_TrapHarpoon` и др.) не разрушается;
- `StaticPhase`: при активном эффекте `ApplyTrapDamage`, `ApplyMovingTrapDamage`, `ApplyTrapDamageDirect` не снимают HP; `PullIntoWater`/`HandleHarpoon1Overlap` не запускают притягивание и не наносят урон; телепорты воды (`BP_TrapHarpoon.HandleWaterOverlap`, `BP_TrapWater.HandleTriggerOverlap`) не срабатывают; после истечения эффекта урон снова проходит (HP −1);
- `BP_TrapHarpoon`: `Trigger1..3` после тиков находятся на Y = −170 / 15 / 198 (совпадают с `Harpoon1..3`); `HandleHarpoon1Overlap` без `StaticPhase` наносит 1 урон самим гарпуном (HP −1), тянет игрока в воду по полосе Y = −170 (`EndY = trap.Y − 170`), `HandleWaterOverlap` только телепортирует на безопасную полосу (`+270` вперёд, `−330` вправо, Z = 200) без урона;
- `BP_TrapWater`: `HandleTriggerOverlap` без `StaticPhase` наносит 1 урон и телепортирует на безопасную точку у входа (Z = 252); с `StaticPhase` не срабатывает;
- пикапы и эффекты: `Slow` (×0.65 к скорости), `Heal` (+1 HP), `Mystery` выдаёт случайный эффект из `DT_Effects`, `MovingSlow` замедляет движущиеся ловушки;
- HUD и меню (скриншоты + вызовы в PIE): главное меню с увеличенными кнопками 480×72 (`ИГРАТЬ`/`ВЫХОД`, игровой HUD скрыт), пауза («ПАУЗА», 3 кнопки 480×72, под ними две строки управления масштабом 1.22·S, игровой HUD скрыт, `GlobalTimeDilation → 0.0001`), игровой HUD (HP-бар с подписью «HP», счётчик «Комната 0 / 8», «ПИНКИ» 5 делений без перезарядки, крупная подсказка управления внизу); ранее проверены hover/клики, `R`-рестарт, возврат в меню, `GAME OVER` / `VICTORY!`.

> Примечание: в PIE редактора Unreal клавиша `Esc` по умолчанию перехватывается самим редактором как команда «Stop Play» (останавливает сессию PIE, не доходя до игры). В собранной/standalone игре `Esc` открывает паузу; для проверки паузы прямо в PIE добавлена дублирующая клавиша `P`.

---

## 10. Ссылки и источники

- **Шаблон проекта:** стандартный шаблон Unreal Engine 5 «Third Person» (Blueprint) — из него взяты базовые настройки персонажа/камеры/ввода и стартовые ассеты (`/Game/Characters`, `/Game/ThirdPerson`, `/Game/Input`), переработанные под игру: `BP_BobreKCharacter` заменяет `BP_ThirdPersonCharacter`, добавлены компоненты `BPC_Health`, `BPC_StatusEffects`, `BPC_CombatSystem` и Enhanced Input-действия `IA_Sprint`, `IA_Walk`, `IMC_BobreK`. Ссылка: https://docs.unrealengine.com/5.0/en-US/third-person-template-in-unreal-engine/
- **Ассеты блокаута:** контент `/Game/LevelPrototyping` (Epic Games, входит в шаблоны/примеры UE) — меши `SM_LEGO_*` (стены, полы, двери, колонны, бревно, руны, зелья), из которых собраны комнаты, коридоры, ловушки и пикапы; материалы заменены/перекрашены собственными `MI_*` (`/Game/BobreK/Visual/Materials`).
- **Документация UE:** Gameplay Framework (GameMode/GameInstance/PlayerController/HUD) — https://docs.unrealengine.com/5.0/en-US/gameplay-framework-in-unreal-engine/ ; DataTable — https://docs.unrealengine.com/5.0/en-US/data-driven-gameplay-elements-in-unreal-engine/ ; Blueprint-интерфейсы и Event Dispatcher — https://docs.unrealengine.com/5.0/en-US/blueprint-interface-in-unreal-engine/
- **`.gitignore`** **/** **`.gitattributes`:** схема из https://github.com/MOZGIII/ue5-gitignore (whitelist-подход: игнорируется всё, кроме `*.uproject`, `Config`, `Content/**/*.uasset|umap`, `README.md`; бинарные ассеты — через Git LFS).
- **Референсы (только идеи, код не заимствовался):** Hades — структура «комната → выбор из двух выходов»; Lego Indiana Jones — аркадные ловушки-«игрушки» и блокаут-стиль.
- **Сторонний код:** сторонние репозитории с кодом не использовались; вся логика реализована в Blueprint-графах проекта. Автоматизация правок ассетов выполнялась служебными скриптами вне поставляемого проекта; в самом проекте нет `Content/Python` и нестандартных плагинов.

---

## 11. Подготовка к git и сборке

- **Что коммитить:** `BobreK.uproject`, `Config/`, `Content/` (ассеты `*.uasset`/`*.umap` через Git LFS), `README.md`, `.gitignore`, `.gitattributes`. Папки `Saved/`, `Intermediate/`, `DerivedDataCache/`, `Binaries/` исключены правилами `.gitignore`, для открытия проекта на другом ПК не нужны (UE пересоздаст их сам) и в репозиторий не входят. Локальный репозиторий инициализирован (`git init -b main`, `git lfs install --local`), все 480 файлов уже добавлены в индекс (`git add -A`, ассеты — LFS-указателями), коммитов нет — осталось выполнить `git commit -m "BobreK"`, затем `git remote add origin <url>` и `git push -u origin main` (или закоммитить в GitHub Desktop).
- **Чистота проекта:** удалены устаревшие/экспериментальные ассеты и материалы (старые комнаты, `L_RoomLab.umap`, неиспользуемые `MI_*`, `ST_BranchState`, случайный `BP_Sem2.uasset`), а также служебные MCP-плагины из `BobreK.uproject` и `Content/Python`. В `BobreK.uproject` остались только штатные плагины UE 5.8 (`ModelingToolsEditorMode`, `GameplayStateTree`); в `Content/BobreK` — 80 игровых ассетов, плюс стандартный контент шаблона (`Characters`, `LevelPrototyping`, `ThirdPerson`, `Input`). Исходников C++ (`Source/`) нет — проект полностью Blueprint-only.
- **Открытие на другом ПК:** нужен **Unreal Engine 5.8** (в `BobreK.uproject` `EngineAssociation: 5.8`); C++ компилировать не нужно, все ассеты и плагины — внутри проекта или в стандартной поставке UE. При первом открытии редактор пересоберёт Blueprint-классы и кэш шейдеров.
- **Сборка (упаковка) Windows:** в `Config/DefaultGame.ini` прописан раздел `[/Script/UnrealEd.ProjectPackagingSettings]`: `BuildConfiguration=PPBC_Shipping`, `UsePakFile=True`, `bUseIoStore=True`, `+MapsToCook=(FilePath="/Game/BobreK/Maps/L_RoomGame")`, `+DirectoriesToAlwaysCook=(Path="/Game/BobreK")` — последнее важно, потому что ловушки, пикапы и комнаты частично подгружаются по строковым путям классов. Запуск сборки: в редакторе `Platforms → Windows → Package Project` (или `RunUAT.bat BuildCookRun -project="...\BobreK.uproject" -platform=Win64 -clientconfig=Shipping -cook -build -stage -pak -archive -archivedirectory="...\Build"`). Перед сборкой редактор лучше закрыть (или использовать UAT из отдельного процесса).
