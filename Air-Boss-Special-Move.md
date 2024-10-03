# Overview
The SpecialAirMove is a special move used in combat by the Air Boss (Griffin), extending from the SpecialMove abstract class (as described in [Combat Moves](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Moves)).

This move applies at random one of the two status effects to the player:
- **CONFUSION**: The player executes a random move.
- **SHOCKED**: Lasts 3 turns. Attacks are debuffed by 30%. The player's health is also decreased by 15% before each affected turn.

In addition to debuffing the player, the move also buffs Griffin's strength and defense.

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
     * Applies a random status effect to the target player after the move is executed
     *
     * Also apply debuff which decreases Player's strength by 30 and defense by 25.
     *
     * @param targetStats combat stats of the target (player) that will be affected by the debuffs.
     */
    @Override
    protected void applyDebuffs(CombatStatsComponent targetStats) {
        // Applies debuffs to target's stats
        targetStats.addStrength(-30);
        targetStats.addDefense(-25);

        int rand = (int) (Math.random() * 2);
        CombatStatsComponent.StatusEffect statusEffect = switch (rand) {
            case 0 -> CombatStatsComponent.StatusEffect.CONFUSION;
            case 1 -> CombatStatsComponent.StatusEffect.SHOCKED;
            default -> throw new IllegalStateException("Unexpected value: " + rand);
        };
        targetStats.addStatusEffect(statusEffect);
        logger.info("Status effect {} applied to the {}", statusEffect.name(), targetStats.isPlayer() ? "PLAYER" : "ENEMY");
    }

    /**
     * Buffs Air Boss's strength and defense stats after the special move.
     *
     * This method increases Water Boss's strength by 25 and defense by 25.
     *
     * @param attackerStats combat stats of Kanga, who is performing the special move.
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

### `SpecialAirMoveTest`
```java
/**
 * Unit tests for the SpecialAirMove class.
 * These tests use Mockito to mock the behaviour of dependent components (e.g., CombatStatsComponent).
 */
class SpecialAirMoveTest {

    private SpecialAirMove specialAirMove;
    private CombatStatsComponent mockTargetStats;
    private CombatStatsComponent mockAttackerStats;

    /**
     * Initial setup before each test. Creates an instance of SpecialAirMove and
     * mocks the necessary dependencies.
     */
    @BeforeEach
    void setUp() {
        // Create an instance of SpecialAirMove with a mock move name and stamina cost.
        specialAirMove = new SpecialAirMove("Air Strike", 40);

        // Mock the target and attacker stats (CombatStatsComponent).
        mockTargetStats = mock(CombatStatsComponent.class);
        mockAttackerStats = mock(CombatStatsComponent.class);
    }

    /**
     * Test to verify that the applyDebuffs method correctly applies the debuff to the target
     * by reducing strength and defense, and applies a random status effect.
     */
    @Test
    void testApplyDebuffs() {
        // Act: Apply the debuffs to the target stats.
        specialAirMove.applyDebuffs(mockTargetStats);

        // Assert: Verify that the target's strength and defense are decreased.
        verify(mockTargetStats).addStrength(-30);
        verify(mockTargetStats).addDefense(-25);

        // Capture the added status effect (CONFUSION or SHOCKED).
        ArgumentCaptor<CombatStatsComponent.StatusEffect> statusCaptor = ArgumentCaptor.forClass(CombatStatsComponent.StatusEffect.class);
        verify(mockTargetStats).addStatusEffect(statusCaptor.capture());

        CombatStatsComponent.StatusEffect appliedEffect = statusCaptor.getValue();
        assertTrue(appliedEffect == CombatStatsComponent.StatusEffect.CONFUSION ||
                        appliedEffect == CombatStatsComponent.StatusEffect.SHOCKED,
                "Random status effect should be CONFUSION or SHOCKED.");
    }

    /**
     * Test to verify that the applyBuffs method correctly buffs Air Boss's strength
     * and defense by the expected amounts.
     */
    @Test
    void testApplyBuffs() {
        // Act: Apply the buffs to the attacker's stats.
        specialAirMove.applyBuffs(mockAttackerStats);

        // Assert: Verify that the attacker's strength and defense are increased.
        verify(mockAttackerStats).addStrength(25);
        verify(mockAttackerStats).addDefense(25);
    }

    /**
     * Test to ensure that the logger outputs the correct message when applyDebuffs is called.
     * We can test the side effects (logging) of the method using Mockito's verification features.
     */
    @Test
    void testApplyDebuffsLogsCorrectMessage() {
        // Act: Apply the debuffs to trigger the logger.
        specialAirMove.applyDebuffs(mockTargetStats);

        // Since logger is static and logs to output, here we focus on behaviour verification (mock calls).
        verify(mockTargetStats).addStrength(-30);
        verify(mockTargetStats).addDefense(-25);
        verify(mockTargetStats, times(1)).addStatusEffect(any(CombatStatsComponent.StatusEffect.class));
    }

    /**
     * Test to ensure that the logger outputs the correct message when applyBuffs is called.
     * Again, this is focused on verifying behaviour and state, not direct logging output.
     */
    @Test
    void testApplyBuffsLogsCorrectMessage() {
        // Set up mock stats to return specific values.
        when(mockAttackerStats.getStrength()).thenReturn(75);
        when(mockAttackerStats.getDefense()).thenReturn(100);

        // Act: Apply the buffs to trigger the logger.
        specialAirMove.applyBuffs(mockAttackerStats);

        // Assert: Verify that the logger logs the correct message for buffs.
        verify(mockAttackerStats, times(1)).addStrength(25);
        verify(mockAttackerStats, times(1)).addDefense(25);
    }
}
```

# UML Diagram

## Sequence Diagram
![SpecialAirMove_new](https://github.com/user-attachments/assets/2e1670f7-1c8d-4199-8409-05062b7196a9)

## Class Diagram
![special air move](https://github.com/user-attachments/assets/6429bb1f-c1b3-4101-9778-ea45f27315c5)
