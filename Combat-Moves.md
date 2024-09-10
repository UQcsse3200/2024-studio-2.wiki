# Overview
The code implementations of the [Combat System](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-System) three main moves used in battle: attack, guard and sleep. And an additional fourth move that is used by high-level enemies/bosses and the player: special move.

# Implementation
## `CombatMoveComponent`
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

## `CombatMove`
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

## `AttackMove`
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

## `SpecialMove`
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


# UML Diagram
