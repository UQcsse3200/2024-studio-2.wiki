# Overview
A special move used in combat by Griffin Boss, which extends from the `SpecialMove` abstract class (covered in [Combat Moves](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Moves))

The special move inflicts the player with ...

# Implementation

## `SpecialAirMove` - special move unique to Griffin
```java
/**
 * The SpecialAirMove class represents Air boss's special combat move, which inflicts debuffs
 * on the player and buffs Air boss's own stats. This move is unique to Air boss and impacts both
 * the target and the attacker.
 */
public class SpecialAirMove extends SpecialMove {
    private static final Logger logger = LoggerFactory.getLogger(SpecialAirMove.class);

    /**
     * Constructs the SpecialAirMove with the given move name and stamina cost.
     *
     * @param moveName    the name of the special move.
     * @param staminaCost the stamina cost required to perform the special move.
     */
    public SpecialAirMove(String moveName, int staminaCost) {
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
        targetStats.addStrength(-20);
        targetStats.addDefense(-20);

        // Inflicting CONFUSION status effect, which causes the target to use a random move for 2 turns
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.CONFUSION);
        // Inflicting BLEEDING status effect, which causes the target to lose health for 3 turns
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.SHOCKED);

        logger.info("{} inflicted CONFUSION and SHOCKED.", targetStats.isPlayer() ? "PLAYER" : "ENEMY");
    }

    /**
     * Buffs attacker's strength and defense stats after the special move.
     *
     * @param attackerStats combat stats of the attacker, who is performing the special move.
     */
    @Override
    protected void applyBuffs(CombatStatsComponent attackerStats) {
        attackerStats.addStrength(25);
        attackerStats.addDefense(25);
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
- The `SpecialMove` and it's concrete subclass `SpecialAirMove` are tested method-wise.


# UML Diagram
