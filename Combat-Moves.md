# Overview
The code implementations of the [Combat System](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-System) four main moves used in battle: Attack, Guard, Sleep, and Special. These moves are used by both players and enemies during battle, with Special being reserved for higher-level enemies and bosses. 

# Key Components
Classes for the combat moves are implemented in the package below, and are called in `CombatManager`
```java
package com.csse3200.game.components.combat.move;
```

## `CombatMoveComponent`
A core component attached to entities like players or enemies, which contains a list of available combat moves, such as `AttackMove`, `GuardMove`, `SleepMove`, and `SpecialMove` (optional). This component manages executing these moves during a combat turn.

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

## `CombatMove` (Abstract Class)
CombatMove is the base class for all combat moves. It defines the general properties of a combat move, like its name and stamina cost, and contains abstract methods that child classes implement to define the specific behavior of each move.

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

# Move Implementations
Each combat move extends `CombatMove` and implements the specific logic.

## `AttackMove`
`AttackMove` is a basic attack move that deals damage based on the attacker’s and target’s stats. It also accounts for whether the target is guarded and how many hits land (multihit).

```java
public class AttackMove extends CombatMove {
    private static final Logger logger = LoggerFactory.getLogger(AttackMove.class);

    public AttackMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats) {
        logger.error("Attack move needs more arguments.");
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats) {
        execute(attackerStats, targetStats, false);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded) {
        execute(attackerStats, targetStats, false, 1);
    }

    /**
     * The attacker damages the target with an attack move. Stamina is used in doing so.
     * Attack damage dependent on target's stats and whether they used a Guard move.
     *
     * @param attackerStats combat stats of the attacker.
     * @param targetStats combat stats of the target.
     */
    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded,
                        int numHitsLanded)
    {
        for (int hitNumber = 0; hitNumber < numHitsLanded; hitNumber++) {
            if (attackerStats != null && targetStats != null) {

                int damage = calculateDamage(attackerStats, targetStats, targetIsGuarded, hitNumber);
                logger.info("Attacker is inflicting {} damage", damage);

                targetStats.setHealth(targetStats.getHealth() - damage);

                attackerStats.addStamina(-(this.getStaminaCost()));

            } else {
                logger.error("Either attacker or target does not have CombatStatsComponent.");
            }
        }
    }

    /**
     * Calculates the damage to be inflicted on the target with respect to the attacker's and target's stats.
     * The formula for determining the damage of an attack is as follows:
     * damage = floor(m1 * m2 * m3 * m4 * ( (((Lvl+2) * (At / Df)) / 2) + 2)
     * See wiki - Combat System for more details.
     *
     * @param attackerStats combat stats of the attacker.
     * @param targetStats combat stats of the target.
     * @return the damage to be inflicted on the target.
     */
    private int calculateDamage(
            CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded, int hitNumber
    )
    {
        int damage;

        double m1 = calculateStatusMultiplier();
        double m2 = calculateStaminaMultiplier(attackerStats.getStamina());
        double m3 = calculateGuardMultiplier(targetIsGuarded);
        double m4 = calculateMultiHitMultiplier(hitNumber);
        int L = 1; // Level of the user.
        int A = attackerStats.getStrength(); // user's strength stat
        int D = targetStats.getDefense(); // opponent's defense stat

        // Have to cast to double to get floating point division.
        double result = m1 * m2 * m3 * m4 * ((((L + 2) * ((double) A / D)) / 2) + 2);
        damage = (int) Math.floor(result);

        return damage;
    }

    /**
     * Calculates the buff/de-buff multiplier used to calculate damage.
     * Dependent on user's current buff/de-buff status effects.
     * THIS FUNCTION IS FOR LATER IMPLEMENTATION AND IS NOT YET FUNCTIONAL.
     *
     * @return status effect multiplier.
     */
    private double calculateStatusMultiplier() {
        double multiplier;
        multiplier = 1;
        return multiplier;
    }

    /**
     * Calculates the stamina multiplier used to calculate damage based off the user's current stamina.
     *
     * @param userStamina current stamina level (0 - 100).
     * @return stamina multiplier.
     */
    private double calculateStaminaMultiplier(int userStamina) {
        double multiplier;

        if (userStamina >= 50) {
            multiplier = 1;
        } else {
            multiplier = Math.exp(((double) userStamina / 50) - 1);
        }

        return multiplier;
    }

    /**
     * Calculates the guard multiplier used to calculate the damage based off the selected move of the opponent.
     *
     * @param targetIsGuarded boolean on whether the target chose 'Guard' as their move.
     * @return guard multiplier.
     */
    private double calculateGuardMultiplier(boolean targetIsGuarded) {
        double multiplier;

        if (!targetIsGuarded) {
            multiplier = 1; // Default for un-guarded.
        } else {
            multiplier = 0.5;
        }

        return multiplier;
    }
    /**
     * Calculates the multi-hit multiplier used to calculate damage.
     * THIS FUNCTION IS FOR LATER IMPLEMENTATION AND IS NOT YET FUNCTIONAL.
     *
     * @param hitNumber hit number 1..4 in a multi-hit attack.
     * The default multiplier is 1 for a regular attack.
     * Multiplier = 1 + 0.25N where N is the number of additional hits.
     * @return status effect multiplier.
     */
    private double calculateMultiHitMultiplier(int hitNumber) {
        double multiplier;
        multiplier = 1 + (0.25 * (hitNumber - 1));
        return multiplier;
    }
}
```

## `GuardMove`
`GuardMove` reduces incoming damage, but also consumes stamina.

```java
package com.csse3200.game.components.combat.move;

import com.csse3200.game.components.CombatStatsComponent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class GuardMove extends CombatMove {
    private static final Logger logger = LoggerFactory.getLogger(AttackMove.class);

    public GuardMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats) {
        if (attackerStats != null) {
            logger.info("Guard Move: {} using {} stamina.", this.getMoveName(), this.getStaminaCost());

            attackerStats.addStamina(-(this.getStaminaCost()));
        } else {
            logger.error("Entity does not have CombatStatsComponent.");
        }
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats) {
        execute(attackerStats);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded) {
        execute(attackerStats);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded,
                        int numHitsLanded) {
        execute(attackerStats);
    }
```

## `SleepMove`
`SleepMove` allows the entity to restore a percentage of their health and stamina during combat, acting as a healing move.

```java
package com.csse3200.game.components.combat.move;

import com.csse3200.game.components.CombatStatsComponent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class SleepMove extends CombatMove {
    private static final Logger logger = LoggerFactory.getLogger(SleepMove.class);

    public SleepMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats) {
        if (attackerStats != null) {
            // Restore 25% of the user's stamina and 10% of their health
            attackerStats.addStamina((int) (0.25 * attackerStats.getMaxStamina()));
            attackerStats.addHealth((int) (0.1 * attackerStats.getMaxHealth()));
            logger.info("Sleep increased stamina to {} and health to {}", attackerStats.getStamina(),
                    attackerStats.getHealth());
        } else {
            logger.error("Entity does not have CombatStatsComponent");
        }
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats) {
        execute(attackerStats);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded) {
        execute(attackerStats);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded,
                        int numHitsLanded) {
        execute(attackerStats);
    }
}
```

## `SpecialMove` (Abstract class)
`SpecialMove` is a unique move, typically used by bosses or the player. Each special move has unique effects, such as applying buffs to the attacker or debuffs to the target.

An example use of `SpecialMove` can be seen [here](https://github.com/UQcsse3200/2024-studio-2/wiki/Kangaroo-Boss-Special-Move) by Kanga Boss.

```java
package com.csse3200.game.components.combat.move;

import com.csse3200.game.components.CombatStatsComponent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public abstract class SpecialMove extends CombatMove {
    private static final Logger logger = LoggerFactory.getLogger(SpecialMove.class);

    public SpecialMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats) {
        logger.error("Special move needs more arguments.");
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats) {
        execute(attackerStats, targetStats, false);
    }

    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuard,
                        int numHitsLanded) {
        execute(attackerStats, targetStats, false);
    }

    /**
     * Executes the special Kanga move. Buffs Kanga's strength and defense, confuses the player,
     * and applies a bleeding status effect to the player.
     *
     * @param attackerStats combat stats of the attacker (Kanga).
     * @param targetStats combat stats of the target (player).
     * @param targetIsGuarded whether the target is guarded.
     */
    @Override
    public void execute(CombatStatsComponent attackerStats, CombatStatsComponent targetStats, boolean targetIsGuarded) {
        if (attackerStats != null && targetStats != null) {
            if (!targetIsGuarded) {
                applyDebuffs(targetStats);
            } else {
                logger.info("Player blocked the special move with guard!");
            }

            applyBuffs(attackerStats);
            attackerStats.addStamina(-getStaminaCost());

            logger.info("Entity used the special move '{}'!", getMoveName());

        } else {
            logger.error("Either attacker or target does not have CombatStatsComponent.");
        }
    }

    // Abstract methods to be implemented by each special move
    protected abstract void applyDebuffs(CombatStatsComponent targetStats);
    protected abstract void applyBuffs(CombatStatsComponent attackerStats);
}
```

# Testing Plan

## Unit Testing and Coverage Summary

- The **move package** is thoroughly tested, with an overall code coverage of **91.0%** across the various move-related classes.
- Here’s the breakdown of the classes and their respective test coverage:
  - **`CombatMoveComponent`**: [Unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/CombatMoveComponentTest.java) with **90.8% coverage**. This ensures that most of its methods and functionality are verified.
  - **`CombatMove`**: [Unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/CombatMoveTest.java) with **100% coverage**, guaranteeing all methods and logic are exercised by the test suite.
  - **`AttackMove`**: [Unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/AttackMoveTest.java) achieving **93.9% coverage**, ensuring most functionality is tested.
  - **`GuardMove`**: [Unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/GuardMoveTest.java), with **95.0% coverage**. However, there is **50.6% duplication**, indicating opportunities for refactoring.
  - **`SleepMove`**: [Unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/SleepMoveTest.java) at **95.5% coverage**, with **49.4% duplication**.
  - **`SpecialMove`** and its subclasses are [unit tested](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/combat/move/SpecialMoveTest.java) with **80.0% coverage**.

### Code Duplication
- Both `GuardMove` and `SleepMove` classes exhibit high duplication rates (50.6% and 49.4%, respectively). Future efforts should focus on reducing these duplications through code consolidation or refactoring.

## Integration Testing

- **Objective**: Integration testing ensures that combat moves function as intended within the broader combat system, including interactions between different entities (players, enemies, bosses) during combat.
- **Focus**: This testing involves checking that moves (`AttackMove`, `GuardMove`, `SleepMove`, `SpecialMove`) correctly update the combat stats of entities in real combat scenarios.
- **Approach**: Integration testing will be carried out by simulating combat scenarios in the `CombatManager`, ensuring that combat moves trigger correctly and lead to expected results (e.g., damage, healing, stamina changes).
- **Event System Integration**: Combat moves are tested to ensure proper interaction with the event system, where events like `combatWin`, `combatLoss`, and `onDamageTaken` are triggered as expected.

## Play Testing

- **Objective**: Play testing focuses on the player's experience with combat moves in the game.
- **Areas of Focus**:
  - Ensuring that moves are executed smoothly during combat and that the feedback (e.g., damage dealt, health recovered) is communicated clearly to the player.
  - Evaluating whether the stamina management for moves like `AttackMove` and `GuardMove` creates engaging combat dynamics.
  - Testing special moves (`SpecialMove`) to ensure they enhance boss fights and provide unique combat interactions.
- **Player Experience**: Ensures that combat moves add to the player's sense of strategy and accomplishment during battles, while verifying that no bugs or unexpected behavior disrupt the flow of combat.


# UML Diagram
![UML - Combat Moves](https://github.com/user-attachments/assets/34c71068-f1ab-4f5c-b8e2-0369d35c301c)
