# Overview
A special move used in combat by Leviathan Boss, which extends from the `SpecialMove` abstract class (covered in [Combat Moves](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Moves))

The special move inflicts the player with debuffs `BLEEDING` (loses health at the end of each turn) and `CONFUSION` (causes the player to use a random move), and also buffs Kanga's strength and defense attributes.

# Implementation
## `SpecialWaterMove` - special move unique to Leviathan
```java
/**
 * The SpecialWaterMove class represents Water boss's special combat move, which inflicts debuffs
 * on the player and buffs Water boss's own stats. This move is unique to Water boss and impacts both
 * the target and the attacker.
 */
public class SpecialWaterMove extends SpecialMove {
    private static final Logger logger = LoggerFactory.getLogger(SpecialWaterMove.class);

    /**
     * Constructs the SpecialWaterMove with the given move name and stamina cost.
     *
     * @param moveName    the name of the special move.
     * @param staminaCost the stamina cost required to perform the special move.
     */
    public SpecialWaterMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    /**
     * Applies debuffs and status effect(s) to the target player after the move is executed.
     *
     * @param targetStats combat stats of the target (player) that will be affected by the debuffs.
     */
    @Override
    protected void applyDebuffs(CombatStatsComponent targetStats) {
        // Applies debuffs to target's stats
        targetStats.addStrength(-15);
        targetStats.addDefense(-15);

        // Inflicting CONFUSION status effect, which causes the target to use a random move for 2 turns
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.CONFUSION);
        // Inflicting POISONED status effect, which causes the target to lose health for 3 turns
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.POISONED);

        logger.info("{} inflicted CONFUSION and POISONED.", targetStats.isPlayer() ? "PLAYER" : "ENEMY");
    }

    /**
     * Buffs attacker's strength and defense stats after the special move.
     *
     * @param attackerStats combat stats of the attacker, who is performing the special move.
     */
    @Override
    protected void applyBuffs(CombatStatsComponent attackerStats) {
        attackerStats.addStrength(20);
        attackerStats.addDefense(15);
        logger.info("{} increased its strength to {} and defense to {}.",
                attackerStats.isPlayer() ? "PLAYER" : "ENEMY",
                attackerStats.getStrength(),
                attackerStats.getDefense());
    }
}
```

## In `CombatManager`, handles the status effects
```java
    .
    .
    .

    public void onPlayerActionSelected(String playerActionStr)
    {
        // Map the string input to the corresponding enum value
        try {
            playerAction = Action.valueOf(playerActionStr.toUpperCase());
        } catch (IllegalArgumentException e) {
            logger.error("Invalid player action: {}", playerActionStr);
            return;
        }

        // The effect of confusion is applied at the start of the round after the player has selected their move.
        checkForConfusion(playerStats);

        enemyAction = selectEnemyMove();

        logger.info("Player action = {}, enemy action = {}", playerAction, enemyAction);

        executeMoveCombination(playerAction, enemyAction);

        // The effect of any status ailments that afflict the player/enemy are applied at the end of each round.
        processStatusEffects(playerStats);
        processStatusEffects(enemyStats);
    }

    .
    .
    .
```

# Testing Plan

## Unit Testing
- The `CombatMoveComponent` class is extensively unit tested for each method.
- The base `CombatMove` class is extensively unit tested for each method.
- The `SpecialMove` and it's concrete subclass `SpecialWaterMove` are tested method-wise.


# UML Diagram

