#CombatStatsComponent

The CombatStatsComponent class is part of the com.csse3200.game.components package and is designed to manage various combat-related attributes for game entities, such as health, strength, and speed. This component is especially useful for entities that engage in combat, including players, bosses, and other characters.

##Class Overview
The CombatStatsComponent class is responsible for:

Managing combat stats such as health, strength, defense, and speed.
Tracking status effects that impact combat, such as CONFUSED, BLEEDING, POISONED, and SHOCKED.
Handling combat interactions, such as reducing health upon being attacked.
Managing player level, experience, and hunger.
##Attributes
###Basic Stats
maxHealth: The maximum health of the entity.
health: The current health of the entity.
hunger: The current hunger level of the entity, up to a maximum of maxHunger.
strength: The strength attribute, influencing attack damage.
defense: The defense attribute, reducing damage taken.
speed: The speed attribute, influencing movement and potentially dodge rate.
Leveling and Experience
experience: Current experience points, which can increase with combat and other actions.
level: Current level of the entity, capped at maxLevel.
maxExperience: Experience points required to level up.
maxLevel: Maximum level achievable, defaulted to 10 for players.
Entity Type Flags
isPlayer: A boolean indicating if the entity is the player.
isBoss: A boolean indicating if the entity is a boss.
