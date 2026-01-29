# Round Room: Endless Waves (Unity 2022 LTS+)

Production-ready MVP structure for a mobile-friendly endless wave defense arena. The project uses ScriptableObjects for data, object pooling for enemies, and JSON save data.

## Features
- Endless wave loop with manual start between waves
- Auto-attacking player, melee enemies
- NPC Blacksmith (upgrade gear) and Merchant (boosters & stones)
- Equipment tiers every 15 levels
- Chance & protection stones for upgrades
- Save/load via JSON

---

## Folder Structure
```
Assets/
  Scripts/
    Core/
    Data/
    Gameplay/
    Systems/
    UI/
    Utils/
```

---

## Полная установка и запуск (для новичка)
Ниже инструкция «с нуля», без предположений о знании Unity.

### Шаг 1. Установите Unity Hub
1. Скачайте **Unity Hub** с официального сайта Unity.
2. Установите Unity Hub и запустите его.

### Шаг 2. Установите Unity 2022 LTS (или новее)
1. В Unity Hub откройте вкладку **Installs**.
2. Нажмите **Install Editor**.
3. Выберите **Unity 2022 LTS** (или новее).
4. В блоке модулей поставьте галочки:
   - **Android Build Support**
   - **Android SDK & NDK Tools**
   - **OpenJDK**
5. Нажмите **Install** и дождитесь завершения.

### Шаг 3. Откройте проект
1. Перейдите во вкладку **Projects**.
2. Нажмите **Open**.
3. Выберите папку проекта (корень репозитория), где лежит `Assets/` и `README.md`.
4. Дождитесь импорта проекта в Unity.

### Шаг 3.1 (опционально). Как получить файлы через Git
Если у вас ещё нет файлов проекта на компьютере, проще всего скачать их через Git.

1. Установите Git:
   - **Windows:** скачайте Git с https://git-scm.com и установите (настройки по умолчанию).
   - **macOS:** откройте Terminal и выполните `git --version`, затем согласитесь на установку.
   - **Linux (Ubuntu):** `sudo apt install git`.
2. Откройте терминал и перейдите в папку, где хотите хранить проект.
3. Выполните команду клонирования:
   ```
   git clone <URL_вашего_репозитория>
   ```
4. Перейдите в папку проекта:
   ```
   cd <имя_папки_проекта>
   ```
5. Убедитесь, что в папке есть `Assets/` и `README.md`.
6. Далее откройте проект в Unity Hub, как описано в шаге 3.

### Шаг 4. Создайте сцену `RoundRoomScene`
1. В Unity в окне **Project** нажмите **Assets → Create → Scene**.
2. Назовите сцену `RoundRoomScene`.
3. Дважды кликните по сцене, чтобы открыть её.
4. Нажмите **File → Save**.

---

## Автоматическая сборка сцены (Editor Script)
Если вы хотите, чтобы Unity сама собрала базовую сцену, используйте скрипт:
1. Убедитесь, что файл `Assets/Editor/RoundRoomSceneBuilder.cs` присутствует в проекте.
2. В Unity нажмите **Tools → Round Room → Create RoundRoomScene**.
3. Unity создаст сцену `Assets/RoundRoomScene.unity` с базовой разметкой, UI и менеджерами.
4. Откройте сцену и дополнительно настройте ScriptableObjects (монстры/экипировка).

---

## Scene Setup: `RoundRoomScene` (manual)
> Создайте сцену и соберите её с помощью примитивов Unity.

### 1) Arena
1. В окне **Hierarchy** нажмите **Create → 3D Object → Cylinder**.
2. Переименуйте объект в `Arena`.
3. В **Inspector** установите Scale примерно `(20, 1, 20)`.

### 2) Player
1. В **Hierarchy** нажмите **Create → 3D Object → Capsule**.
2. Переименуйте в `Player`.
3. В **Inspector** нажмите **Add Component** и добавьте:
   - `PlayerStats`
   - `PlayerAutoAttack`

### 3) Enemy Prefab
1. В **Hierarchy** нажмите **Create → 3D Object → Capsule** (или Cube).
2. Переименуйте объект в `Enemy`.
3. Добавьте компонент `EnemyController`.
4. Перетащите объект `Enemy` из **Hierarchy** в папку **Assets/**, чтобы создать prefab.
5. Удалите `Enemy` из сцены (в сцене он не нужен, будет спавниться автоматически).

### 4) Attack Effect Prefab (for pooled hit feedback)
1. В **Hierarchy** нажмите **Create → 3D Object → Sphere**.
2. Переименуйте объект в `AttackEffect`.
3. Уменьшите Scale, например `(0.2, 0.2, 0.2)`.
4. Добавьте компонент `AttackEffect`.
5. Перетащите объект `AttackEffect` в **Assets/**, чтобы создать prefab.
6. Удалите `AttackEffect` из сцены.

### 5) Spawn Points
1. В **Hierarchy** нажмите **Create → Empty**.
2. Переименуйте объект в `SpawnPoints`.
3. Внутри `SpawnPoints` создайте 6–8 пустых объектов (**Create → Empty**).
4. Расставьте их по окружности арены (например, по краям цилиндра).

### 6) Doors (UI buttons)
Двери реализованы UI-кнопками (это проще для MVP).

### 7) Managers
Создайте пустые GameObjects и добавьте компоненты:
- `GameInitializer`
  - Add `GameInitializer` component
- `WaveManager`
  - Add `WaveManager`
- `SpawnManager`
  - Add `SpawnManager`
- `LootSystem`
  - Add `LootSystem`
- `UpgradeSystem`
  - Add `UpgradeSystem`
- `EquipmentSystem`
  - Add `EquipmentSystem`
- `BoosterSystem`
  - Add `BoosterSystem`
- `Inventory`
  - Add `Inventory`
- `SaveSystem`
  - Add `SaveSystem`
- `AttackEffectPool`
  - Add `AttackEffectPool`
  - Assign `AttackEffect` prefab

### 8) UI Canvas
1. В **Hierarchy** нажмите **Create → UI → Canvas**.
2. Внутри Canvas создайте:

**HUD Panel**
- Texts: Wave, HP, Level, EXP, Gold, Booster Status
- Attach `UIHud` and assign fields.

**Buttons Panel**
- `Start Wave` button
- `Door A (Blacksmith)` button
- `Door B (Merchant)` button
- Optional `Save` / `Load` buttons

**Важно:** назначьте кнопки в `UIManager`, иначе они не будут работать.

**Blacksmith Panel** (inactive by default)
- Texts: Weapon, Armor, Selected Info, Chance, Cost
- Toggles: Use Protection Stone, Use Chance Stones
- InputField: Chance Stone Count (integer)
- Buttons: `Upgrade`, `Select Weapon`, `Select Armor`
- Add `UIBlacksmithPanel` and wire references.

**Merchant Panel** (inactive by default)
- Buttons: Buy XP Booster, Buy Gold Booster, Buy Protection Stone, Buy Chance Stone
- Text: Feedback
- Add `UIMerchantPanel` and wire references.

**Loot Panel** (inactive by default)
- Text: Loot Summary
- Add `UILootPanel` and wire reference.

**UI Manager**
- Create `UIManager` GameObject
- Add `UIManager` component
- Assign buttons and panels

---

## ScriptableObject Setup
### Monsters
1. В **Project** нажмите **Assets → Create → RoundRoom → Monster Data**.
2. Назовите файл, например `GoblinData`.
3. Заполните:
   - Name: "Goblin"
   - baseHealth: 50
   - baseDamage: 5
   - baseMoveSpeed: 2.5
   - baseGoldReward: 5
   - baseExpReward: 3
   - prefab: Enemy prefab
4. Перетащите `GoblinData` в список `SpawnManager.monsterPool`.

### Equipment
1. В **Project** нажмите **Assets → Create → RoundRoom → Equipment Data**.
2. Создайте как минимум:
   - Weapon: "Training Sword" (Weapon, basePower 5)
   - Armor: "Training Armor" (Armor, basePower 3)
3. Назначьте эти ScriptableObjects в:
   - `GameInitializer.starterWeapon`
   - `GameInitializer.starterArmor`
4. Добавьте оба в `LootSystem.equipmentPool`.

---

## Самый частый порядок ошибок новичков (и решения)
1. **Кнопки не работают** → Проверьте, что `UIManager` создан и все ссылки назначены.
2. **Волна не начинается** → Проверьте `SpawnManager` и список `spawnPoints`.
3. **Враги не спавнятся** → Убедитесь, что `monsterPool` заполнен и prefab врага назначен.
4. **Нет лута** → Проверьте `LootSystem.equipmentPool`.
5. **Не сохраняется прогресс** → Убедитесь, что `SaveSystem` есть в сцене.

---

## Notes on Formulas (in code comments)
- **Wave scaling**: enemy count, HP, damage grow each wave.
- **Rewards**: gold/exp scale with wave and boosters.
- **Loot**: drop chance scales with wave, tier based on player level.
- **Upgrades**: +0..+13 with diminishing chance, stones modify chance.
- **Protection**: consumed only on failure, prevents destruction.

---

## TODO (Suggested Extensions)
- Animations and VFX (hits, deaths, UI feedback)
- Ranged enemies and elite units
- Critical hits, elemental effects
- Skill system and active abilities
- More item rarity tiers and affixes
- Analytics + economy tuning tools
- Offline rewards & daily quests
