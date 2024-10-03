## Overview
The `CombatManager` class controls the turn-based combat system between two entities: the player and the enemy. It handles move selection, move generation (of the enemy), move sequencing, move execution, and the application of effects such as attacks and status conditions. The class is responsible for managing the combat loop, checking for end conditions, and processing actions based on player and enemy decisions.
Based on the specification in the [Combat System], there are 16 UNIQUE move combinations, each with UNIQUE sequencings. The CombatManager class handles all of these.

## Initialisation / Construction
The CombatManager class extends the Component class. It is initialised with:
- Player Entity: The entity representing the player character.
- Enemy Entity: The entity representing the opponent in combat.

The constructor sets up the combat environment by retrieving the necessary components from the player and enemy entities, including their combat stats and move capabilities.
```java
public CombatManager(Entity player, Entity enemy) {
        this.player = player;
        this.enemy = enemy;

        this.playerStats = player.getComponent(CombatStatsComponent.class);
        this.enemyStats = enemy.getComponent(CombatStatsComponent.class);

        this.playerAction = null;
        this.enemyAction = null;

        this.playerMove = player.getComponent(CombatMoveComponent.class);
        this.enemyMove = enemy.getComponent(CombatMoveComponent.class);
    }
```

## Significant Methods
### `onPlayerActionSelected()`
Handles the player's action selection. This method:
1. Parses the player's chosen action.
2. Checks for status effects like confusion.
3. Generates the enemy's move.
4. Executes the actions for both entities.
5. Processes any ongoing status effects.
6. Checks if the combat has ended.

### `selectEnemyMove()`
Generates the enemy's move. At the current implementation, the move is randomly selected. The selection is influenced by the enemy's stamina and the availability of special moves.

### `executeMoveCombination()`
Executes the moves chosen by the player and enemy. This method handles the 16 UNIQUE combinations of moves and applies the appropriate sequencing. In any case when damage is inflicted, the manager checks if either entity's health is at zero, and exits combat appropriately before playing the next move.

### `processStatusEffects()`
Processes status effects like bleeding that affect the entity over time.

### `checkForConfusion()`
Checks if the player is confused. If so, it randomly selects a new action for the player.

### 'Sequence diagram '
The diagram outlines the core mechanics of a combat encounter, including the interaction between the Player, Enemy, and the CombatManager responsible for managing the battle.

![image](https://github.com/user-attachments/assets/36c32855-f9b5-420a-a011-9fd454c281f3)

### 'Class Diagram"
The CombatManager class serves as the central orchestrator, handling interactions between the Player and Enemy entities. It utilizes CombatStatsComponent to track the health, strength, defense, and other attributes of the combatants. The CombatMoveComponent class is responsible for executing combat actions based on the selected moves. Additionally, the CombatManager maintains a specialmoveStore to manage special moves that can be used during combat.
![image](https://github.com/user-attachments/assets/7bad628c-ec79-4c9b-bee1-d25e829f0955)

## Track Enemy Movement

### Overview
The Track Enemy Movement feature enhances the combat system by introducing predictable patterns in enemy behavior. It allows enemies to execute special moves after completing specific action sequences, adding depth to combat strategy.

### Implementation
This feature is integrated into the `CombatManager` class, extending its functionality to track and respond to enemy move patterns.

### Significant Methods

#### `trackEnemyMove()`
```java
private void trackEnemyMove(Action enemyAction) {
    enemyMoveSequence.add(enemyAction);
    if (checkForSpecialMoveCombo()) {
        enableEnemySpecialMove();
    }
}
```
This method adds the current enemy action to a sequence and checks if a special move combo has been completed.

#### `checkForSpecialMoveCombo()`
```java
private boolean checkForSpecialMoveCombo() {
    return enemyMoveSequence.equals(enemy.getSpecialMoveCombo());
}
```
Verifies if the current enemy move sequence matches the predefined special move combo.

#### `enableEnemySpecialMove()`
```java
private void enableEnemySpecialMove() {
    enemy.setSpecialMoveAvailable(true);
    enemyMoveSequence.clear();
}
```
Enables the enemy's special move and resets the move sequence.

#### `executeEnemySpecialMove()`
```java
private void executeEnemySpecialMove() {
    enemy.executeSpecialMove();
    disablePlayerAction();
    enemy.setSpecialMoveAvailable(false);
}
```
Executes the enemy's special move, disables a player action, and resets the special move availability.

### Integration with CombatManager

The `selectEnemyMove()` method in `CombatManager` is updated to incorporate this feature:

```java
private Action selectEnemyMove() {
    if (enemy.isSpecialMoveAvailable()) {
        return Action.SPECIAL;
    }
    
    Action selectedMove = // existing move selection logic
    trackEnemyMove(selectedMove);
    return selectedMove;
}
```

This feature enhances the combat system by introducing predictable patterns in enemy behavior, allowing for more strategic gameplay. It seamlessly integrates with the existing `CombatManager` class, extending its capabilities to track enemy moves and trigger special actions based on predefined sequences.
