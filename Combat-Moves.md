# Overview
The code implementations of the [Combat System](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-System) three main moves used in battle: attack, guard and sleep. And an additional fourth move that is used by high-level enemies/bosses and also the player: special moves, which either inflict the opponent with a negative status, or buff the user.

# Implementation
Classes for the combat moves are implemented in the package
```java
package com.csse3200.game.components.combat.move;
```

`CombatMoveComponent` - a component added to player/enemy entity which contains their combat moves: `AttackMove`, `GuardMove`, `SleepMove`, and `SpecialMove` (optional)
```java
public class CombatMoveComponent extends Component {
    private final List<CombatMove> moveSet;

    public CombatMoveComponent(List<CombatMove> moveSet) {
        this.moveSet = moveSet;
    }

    // Execute the move based on given action
    public void executeMove(CombatManager.Action action, CombatStatsComponent target) {
        CombatMove move = getMoveAction(action);
        if (move != null) {
            move.execute(entity.getComponent(CombatStatsComponent.class), target); // entity is the attacker
        }
    }

    private CombatMove getMoveAction(CombatManager.Action action) {
        return switch (action) {
            case ATTACK -> moveSet.get(0);
            case GUARD -> moveSet.get(1);
            case SLEEP -> moveSet.get(2);
            case SPECIAL -> moveSet.get(3);
            default -> null;
        };
    }

    public List<CombatMove> getMoveSet() {
        return moveSet;
    }
}
```

Example of `CombatMoveComponent` usage, adding it to a player entity (same way applies to the enemy entity).
```java
public static Entity createPlayer(GdxGame game) {
        Entity player = new Entity();

        List<CombatMove> moveSet = new ArrayList<>();
        moveSet.add(new AttackMove("Punch", 10));
        moveSet.add(new GuardMove("Guard", 5));
        moveSet.add(new SleepMove("Sleep", 0));
        moveSet.add(new SpecialMove("Kick", 25));

        player.addComponent(new CombatMoveComponent(moveSet));
}
```

# Testing Plan


# UML Diagram
