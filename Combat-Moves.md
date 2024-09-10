# Overview
The code implementations of the [Combat System](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-System) three main moves used in battle: attack, guard and sleep. And an additional fourth move that is used by high-level enemies/bosses and the player: special move.

# Implementation
Classes for the combat moves are implemented in the package
```java
package com.csse3200.game.components.combat.move;
```

`CombatMoveComponent` - a component added to player/enemy entity which contains a list of their combat moves: `AttackMove`, `GuardMove`, `SleepMove`, and `SpecialMove` (optional), with methods to execute the given move action.
```java
public class CombatMoveComponent extends Component {
    private final List<CombatMove> moveSet;

    public CombatMoveComponent(List<CombatMove> moveSet) {
        this.moveSet = moveSet;
    }

    // Method overloading
    public void executeMove(CombatManager.Action action) {
        CombatMove move = getMoveAction(action);
        if (move != null) {
            move.execute(entity.getComponent(CombatStatsComponent.class));
        }
    }
    public void executeMove(CombatManager.Action action, CombatStatsComponent target) {
        CombatMove move = getMoveAction(action);
        if (move != null) {
            move.execute(entity.getComponent(CombatStatsComponent.class), target);
        }
    }
    public void executeMove(CombatManager.Action action, CombatStatsComponent target, boolean targetIsGuarded) {
        CombatMove move = getMoveAction(action);
        if (move != null) {
            move.execute(entity.getComponent(CombatStatsComponent.class), target, targetIsGuarded);
        }
    }
    public void executeMove(CombatManager.Action action, CombatStatsComponent target, boolean targetIsGuarded, int numHitsLanded) {
        CombatMove move = getMoveAction(action);
        if (move != null) {
            move.execute(entity.getComponent(CombatStatsComponent.class), target, targetIsGuarded, numHitsLanded);
        }
    }

    private CombatMove getMoveAction(CombatManager.Action action) {
        for (CombatMove move : moveSet) {
            switch (action) {
                case ATTACK:
                    if (move instanceof AttackMove) {
                        return move;
                    }
                    break;
                case GUARD:
                    if (move instanceof GuardMove) {
                        return move;
                    }
                    break;
                case SLEEP:
                    if (move instanceof SleepMove) {
                        return move;
                    }
                    break;
                case SPECIAL:
                    if (move instanceof SpecialMove) {
                        return move;
                    }
                    break;
                default:
                    return null;
            }
        }
        return null;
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

        player.addComponent(new CombatMoveComponent(moveSet));
}
```

An abstract class `CombatMove` which `AttackMove`, `GuardMove`, `SleepMove`, `SpecialMove` inherited.
```java
public abstract class CombatMove {
    protected String moveName;
    protected int staminaCost;

    public CombatMove(String moveName, int staminaCost) {
        this.moveName = moveName;
        this.staminaCost = staminaCost;
    }

    // Method overloading
    public abstract void execute(CombatStatsComponent attacker);
    public abstract void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats);
    public abstract void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded);
    public abstract void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded, int numHitsLanded);

    public String getMoveName() {
        return moveName;
    }

    public int getStaminaCost() {
        return staminaCost;
    }
}
```

# Testing Plan


# UML Diagram
