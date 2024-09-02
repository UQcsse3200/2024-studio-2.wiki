# Introduction
In each kingdom, the player has to engage in combat with enemy NPCs and (mini-)bosses in order to progress in the game. Combat with enemies should provide some kind of reward to players, whether that be gaining experience points (xp), collecting items, and/or progressing to the next animal kingdom.
The victor of a battle will be decided by whoever makes their opponent run out of health points (HP) first.

# Statistics
All animals (whether player, enemy or boss) have statistics which are indicative of their overall strength and their affinity to certain strategies. For enemy's statistics, there will be a slight randomness for each statistic of 10%.

* **Health**: an animal endures more hits.
* **Strength**: an animal deals more damage with each attack.
* **Defense**: an animal has a higher success rate when blocking an attack.
* **Speed**: an animal attacks faster and is more likely to parry attacks.

# Initiating Combat
Enemies always "agro" on the player and try to attack them when they are in line of sight. Some enemies can only attack by getting close to the player (melee) while others can hit the player at distance (ranged attacks). If a player does not wish to engage in combat, they can "de-agro" the enemy by escaping the enemies line of sight. When the player or an enemy lands an attack on one another in the main game, combat begins.

The conditions for initiating combat with a boss are different (expand on this).

# Combat
On initiating combat, a new screen appears showing sprites for the player and their foe on the bottom and top of the screen, respectively (see [Combat Screen](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Screen)). There are buttons on the left-hand side of the screen corresponding to one of two actions a player can make:

1. **Fight**: attack or defend against the enemy
3. **Item**: use an item to either buff the player's stats or heal their health

The player and its opponent can only choose one turn (or action) at a time (turn-based combat). If a fight action is chosen, then the individual with the higher speed stat moves first. Enemies and bosses can only choose fight actions.

In the event that an item is used, the player moves first. 

## Fight 
The player and it's opponents can perform one of four battle actions:
1. **Attack**: an action to reduce the opponent's health. Attacks may be immediate (current turn) or delayed (future turn). The damage dealt depends on the user's _strength stat_.
2. **Block**: an action to reduce the damage taken by an opponent's attack. The percentage of damage mitigated depends on the user's _defense stat_.
3. **Dodge**: an action to reduce the damage taken by an opponent's attack and increase the strength of the user's attack the next turn. The probability of success depends on both the user's _speed stat_ and the strength of the attack. If the move fails then the user takes more damage.
4. **Special**: an action that is unique to each animal or boss and considered their "best" move. Uses of a special move in battle may be limited and/or require certain conditions to be met. Examples include: status effects, temporary increase to user's stats, a combo move, etc.

See the Combat System for more details.

### Restrictions on Battle Actions
Every animal (whether player, enemy or boss) has between 2-4 moves. At least one of these moves is an attack move. It is possible for an animal to have multiple of a move type, such as attack.

Special moves should be seen as "rare" and something that only high-level enemies have. The player character does not start with a special move, but instead unlocks it by leveling up to a high-enough level. Only bosses are capable of having more than one special move.

## Item
A single item can be used during each turn of battle. This can be an item which heals the player's health (like a potion) or it may be an item which temporarily raises one or more of the player's stats (such as their strength).

Items which are used in battle are permanently consumed.

# Victory
If a player successfully defeats an enemy or boss, then they receive xp which is commensurate with the strength of their enemy (see Experience System). Enemies may also drop an item that is added to the player's inventory. In the case of defeating a kingdom's boss, the player progresses to the next kingdom.

The defeated enemy is converted to a friendly NPC.

# Defeat
If a player is defeated in battle, then there should be some sort of penalty (expand on this).