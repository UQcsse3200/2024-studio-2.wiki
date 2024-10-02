## Overview
The `CombatActions` class manages practically all events, triggers, and signals associated with the combat screen. It listens for combat-related events (e.g., attack, guard, win, loss) and triggers appropriate responses, such as updating the [CombatStatsDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatStatsDisplay) or triggering the execution of the corresponding [CombatMove](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Moves) in the [CombatManager](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatManager) class. It also handles transitions from the combat screen back to the [MainGameScreen](https://github.com/UQcsse3200/2024-studio-2/wiki/Main-Game-Screen) upon successfully defeating the enemy in combat.

## Initialisation / Construction
The CombatActions class extends the [Component](https://github.com/UQcsse3200/2024-studio-2/wiki/Components) class. It is added as a component to the `ui` entity of the relevant [CombatScreen](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Screen). This is necessary as it requires access to an entity to trigger events.
The `CombatActions` class is initialised with instances of:
- `GdxGame`: the current game instance, necessary for accessing the functionality for screen switching.
- `CombatManager`: the combat manager initialised for this specific combat screen.
- `previousScreen`: instance of `Screen` used to return to the `MainGameScreen`.
- `previousServices`: instance of ServiceContainer used to return to the `MainGameScreen`.

## Significant Methods
### `onCombatWin()`
- Handles the event when the player wins a combat sequence.
- Resets the player's stamina, triggers a win event, and returns to the previous screen with the previous services.

### `onCombatLoss()`
- Handles the event when the player loses (is defeated) in a combat sequence.
- Transitions to the game over (loss) screen.

### `onAttack()`
- Handler function for the listener which is triggered on the click of the 'Attack' combat button.
- Triggers the attack logic in the CombatManager, and emits an "onAttack" trigger containing the player and enemy's stats. This is used for updating the stats UI.

### `onGuard()`
- Handler function for the listener which is triggered on the click of the 'Guard' combat button.
- Triggers the guard logic in the CombatManager, emits an "onGuard" trigger containing the player and enemy's stats. This is used for updating the stats UI.

### `onSleep()`
- Handler function for the listener which is triggered on the click of the 'Sleep' combat button.
- Executes the sleep action in the CombatManager, and emits an "onSleep" trigger containing the player and enemy's stats. This is used for updating the stats UI.

### `onItem()`
- Handler function for the listener which is triggered on the click of the 'Item' combat button to also trigger the inventory toggle. 
- To use the item combat action the player must use an item to trigger the combat action in ComnatManager, which emits an "onItems" trigger containing the player and enemy's stats. This is used for updating the stats UI.