# Overview
A special move used in combat by Kanga Boss, which extends from the `SpecialMove` abstract class (covered in [Combat Moves](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Moves))

The special move inflicts the player with debuffs `BLEEDING` (loses health at the end of each turn) and `CONFUSION` (causes the player to use a random move), and also buffs Kanga's strength and defense attributes.

# Implementation
## `SpecialKangaMove` - special move unique to Kanga
```java
public class SpecialKangaMove extends SpecialMove {
    private static final Logger logger = LoggerFactory.getLogger(SpecialKangaMove.class);

    public SpecialKangaMove(String moveName, int staminaCost) {
        super(moveName, staminaCost);
    }

    /**
     * Applies debuffs (confusion and bleeding) to the player.
     *
     * @param targetStats combat stats of the target (player).
     */
    @Override
    protected void applyDebuffs(CombatStatsComponent targetStats) {
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.CONFUSION);
        targetStats.addStatusEffect(CombatStatsComponent.StatusEffect.BLEEDING);
        logger.info("Kanga inflicted confusion and bleeding on the player.");
    }

    /**
     * Buffs Kanga's strength and defense after the special move.
     *
     * @param attackerStats combat stats of the attacker (Kanga).
     */
    @Override
    protected void applyBuffs(CombatStatsComponent attackerStats) {
        attackerStats.addStrength(15);
        attackerStats.addDefense(10);
        logger.info("Kanga increased its strength and defense.");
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

    /**
     * Check if the player has a CONFUSION status effect, which will cause them to use a random move instead
     */
    public void checkForConfusion(CombatStatsComponent playerStats) {
        if (playerStats.hasStatusEffect(CombatStatsComponent.StatusEffect.CONFUSION)) {
            logger.info("Entity is confused and will use a random move.");

            int rand = (int) (Math.random() * 3);
            playerAction = switch (rand) {
                case 0 -> Action.ATTACK;
                case 1 -> Action.GUARD;
                case 2 -> Action.SLEEP;
                default -> null;
            };
        }
    }

    /**
     * Processes active status effects (to be called at the end of each turn).
     */
    public void processStatusEffects(CombatStatsComponent entityStats) {
        if (entityStats.hasStatusEffect(CombatStatsComponent.StatusEffect.BLEEDING)) {
            logger.info("Entity is bleeding and takes damage.");
            entityStats.setHealth(entityStats.getHealth() - 5);
        }
    }

    .
    .
    .
```

# Testing Plan

## Unit Testing
- The `CombatMoveComponent` class is extensively unit tested for each method.
- The base `CombatMove` class is extensively unit tested for each method.
- The `SpecialMove` and it's concrete subclass `SpecialKangaMove` are tested method-wise.


# UML Diagram
![UML - SpecialkangaMove](https://github.com/user-attachments/assets/85d94135-07a2-4892-adc7-6c412bc07986)
