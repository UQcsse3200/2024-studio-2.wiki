## 1. Introduction
In each kingdom, the player has to engage in combat with enemy NPCs and (mini-)bosses in order to progress in the game. Combat with enemies should provide some kind of reward to players, whether that be gaining experience points (xp), collecting items, and/or progressing to the next animal kingdom.
The victor of a battle will be decided by whoever makes their opponent run out of health points (HP) first.

## 2. Initiating Combat
Enemies always "agro" on the player and try to attack them when they are in line of sight. Some enemies can only attack by getting close to the player (melee) while others can hit the player at distance (ranged attacks). If a player does not wish to engage in combat, they can "de-agro" the enemy by escaping the enemies line of sight. When the player or an enemy lands an attack on one another in the main game, combat begins.

The conditions for initiating combat with a boss are different.

THIS SECTION IS A W.I.P.

## 3. Health in Battle

The HP of an animal at the start of battle is calculated using their health stat as follows:

$$\begin{equation}
HP = 4 \times \text{Health}
\end{equation}$$

where Health is their health stat.

If an animal uses an item or special move to heal their health, then it cannot be healed above the starting amount.

## 4. Combat
* See [Combat Screen](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Screen) for more details on the combat layout.
* See [Combat System](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-System) for more details on how combat is performed between the player and enemy.

## 5. Victory
If a player successfully defeats an enemy or boss, then they receive xp which is commensurate with the strength of their enemy (see Experience System). Enemies may also drop an item that is added to the player's inventory. In the case of defeating a kingdom's boss, the player progresses to the next kingdom.

The defeated enemy is converted to a friendly NPC.

## 6. Defeat
If a player is defeated in battle, then there should be some sort of penalty.

THIS SECTION IS A W.I.P.