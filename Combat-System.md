## 1. Introduction
### 1.1 Overview
The combat system is turn-based and follows a 1v1, single-turn system where the player faces off against an opposing enemy. There are three main moves used in battle: attack, guard and sleep. These moves work the same for every animal, but their efficacy depend on the user's stats and the stats of their opponent. The player can also choose to use an item instead of performing a move for their turn.

There is a fourth move that is used in combat by high-level enemies and bosses: special moves. These are moves which either inflict the player with a negative effect, or buff an enemy/boss. Bosses can have multiple special moves.

### 1.2 Terminology
* **Enemy**: used interchangeably to refer to both standard enemies and bosses
* **User** refers to the animal that is using the move (may refer to the player or enemy)
* **Opponent** refers to the animal that the move is being used against (may refer to the player or enemy)
* $At$ refers to the strength stat
* $Df$ refers to the defense stat
* $Sp$ refers to the speed stat
* $St$ refers to the stamina stat
* $Sb$ refers to the stamina bar

## 2. Statistics
Animals have five statistics that perform different roles in battle:

* **Health**: the vitality of the animal, indicating how close they are to defeat
* **Strength**: the martial prowess of the animal, indicating their attack power
* **Defense**: the hardiness of the animal, indicating their resistance to attacks
* **Speed**: the swiftness of the animal, indicating how quickly they perform attacks
* **Stamina**: the endurance of the animal, indicating their fatigue in battle

## 3. Stamina
### 3.1 Overview
Stamina in battle $Sb$ is represented using a bar, where $0 \leq Sb \leq 100$ (not to be confused with the _stamina stat_ $St$).

At the beginning of battle, both animal's stamina bars are full ($Sb$ starts at 100).

### 3.2 Moves that Use Stamina
Attack and guard drain a user's stamina in battle. If an animal drains too much stamina, then attack moves become weaker.

* **Attack**: for each attack turn the amount of stamina used is $10 - \lfloor0.05St\rfloor$. 

   * Performing a multi-hit attack does not drain additional stamina.

* **Guard**: for each guard turn the amount of stamina used is $5 - \lfloor0.05St\rfloor$.

### 3.3 Moves that Don't Use Stamina
Using an item or a special move in battle does not drain stamina.

### 3.4 Moves that Replenish Stamina
Sleep regains 25% of the user's stamina.

## 4. Attack
### 4.1 Overview
Attack is used to deal damage and lower the HP of the opponent. Attacks will generally only hit the opponent once per turn. If the opponent is asleep and the user chooses to attack on the same turn, then the user can hit the opponent multiple times. The conditions for achieving multiple hits are different depending on if the user is the player or an enemy (see [Section 6.1](#61-overview)).

The formula for determining the damage of an attack is as follows:

$$\begin{equation}
 damage = \left\lfloor m_1m_2m_3m_4 \cdot \left(\frac{(Lvl + 2) \cdot At/Df}{2} + 2\right)\right\rfloor
\end{equation}$$

- $m_1$ is a damage multiplier for user's active buffs or debuffs
- $m_2$ is a damage multiplier for user's stamina
- $m_3$ is a damage multiplier for opponent's guard
- $m_4$ is a damage multiplier for multi-hit attacks
- $Lvl$ is the user's level
- $At$ is the user's strength stat
- $Df$ is the opponent's defense stat

Based on the Pokémon Gen 1 damage calculation ([source](https://m.bulbapedia.bulbagarden.net/wiki/Damage)).

### 4.2 Damage Multiplier for Buffs/Debuffs

This is the multiplier which represents buffs or debuffs to a user's damage in battle. 

These are caused by using an item or being afflicted by a special move.

$$\begin{align}
       &m_1 = 1, \text{by default}\\
       &m_1 > 1, \text{if a buff is applied}\\
       &m_1 < 1, \text{if a debuff is applied}
   \end{align}$$

### 4.3 Damage Multiplier for Stamina

The damage multiplier associated with user stamina is always less than or equal to 1. 

The value for $m_2$ is less than 1 only when the user's stamina bar $Sb$ drops below 50.

$$m_2 =
   \begin{cases}
       \exp{\left(\frac{Sb}{50}-1\right)}, & Sb < 50\\
       1, & Sb \geq 50
    \end{cases}$$

### 4.4 Damage Multiplier for Opponent's Guard
If the opponent chooses to guard, then the damage they receive is reduced by 50%.

$$m_3 = 
   \begin{cases}
       0.5, &\text{if the opponent guards}\\
       1, &\text{otherwise}
   \end{cases}$$

### 4.5 Damage Multiplier for Multi-Hit Attacks
If the player lands all hits in a multi-hit attack, they receive a damage bonus proportional to the number of hits $N$ in the attack.

$$m_4 = 
   \begin{cases}
       1 + 0.25N, &\text{all hits land perfectly}\\
       1, &\text{otherwise}
   \end{cases}$$

This multiplier is applied to all hits performed in the attack. Enemies do not receive a damage bonus if they land all hits.

## 5. Guard
Guard is a defensive move that reduces the amount of damage received from an attacking opponent by 50%.

If the player uses guard on the same turn that an enemy uses a negative special move, it is blocked (see [Section 7](#7-special)).

## 6. Sleep
### 6.1 Overview
Sleep is a single-turn move which restores 25% of a user's stamina and 10% of their health. It is the only way for an animal to restore stamina during battle. 

The downside to sleeping is that it makes the user more vulnerable to attacks. If an opponent attacks the sleeping user, they can hit them multiple times. The number of times depends on the opponent's level and ranges from 1-4 hits. Each hit is equivalent to performing 1 attack move and follows the same damage formula outlined in [Section 4](#41-overview) above.

Even if an opponent can hit the sleeping user multiple times, not all the hits will necessarily land. The number of successful hits will depend on the following conditions.

* **Enemy**: the number of hits is determined by how many successful rolls they perform
* **Player**: the number of hits is determined by how many quick-time events they pass

### 6.2 Enemy Attacks Sleeping Player
For enemies, the number of hits is determined by how many successful RNG rolls they perform.

The probability of success $s$ for each roll is calculated as:

$$s = \exp{\left(\frac{Sp}{250}\right)} - 0.5$$

Each roll is simulated using the Bernoulli distribution:

$$roll \sim \text{Bernoulli}(s)$$

For example, if an enemy can perform 4 hits but rolls {0,1,1,0} then they hit the player two times.

### 6.3 Player Attacks Sleeping Enemy
For the player, the number of hits is determined by how many quick-time events they react to correctly. A quick-time event is characterised as an event in which the player needs to press the correct key within a given window of time. If the player presses the wrong key, or presses the right key too fast or too slow, then the player fails that event.

Quick-time events in "Animal Attack" will look and act similar to Additions in "The Legend of Dragoon".

![Legend-of-Dragoon-Addition.gif](https://github.com/user-attachments/assets/a1fb31eb-bf9c-410b-a8c9-e19604d28c81)

_An example quick-time event from "The Legend of Dragoon"_

Each event appears successively one after the other, indicating to the player graphically what key needs to be pressed along with the corresponding time frame for success. After all quick-time events are finished, damage is dealt to the enemy based on the number of events which are passed. If the player lands all of their hits, then they deal additional damage to the enemy (see [Section 4.5](#45-damage-multiplier-for-multi-hit-attacks)).

The type of quick-time event is different for each kingdom.

* **Forest Kingdom**: single key, single time frame
* **Ocean Kingdom**: single key, multiple time frames
* **Sky Kingdom**: multiple keys, multiple time frames

## 7. Special
A special move may be used by a Boss in place of the other three combat moves. Special moves apply a negative status effect to the player.

**Status effects**: 
  - Bleeding (Kanga Boss): _Lasts 3 turns._ Guard will block only 30% of incoming damage instead of 50%. The player's health and stamina are also decreased by 9% (Turn 1 of Bleeding), 6% (Turn 2), then 3% (Turn 3) before each affected turn.
  - Poisoned (Water Boss): _Lasts 2 turns._ Sleep will restore stamina but not health. The Player's stamina is also decreased by 30% before each affected turn.
  - Shocked (Air Boss): _Lasts 3 turns._ Attacks are debuffed by 30%. The player's health is also decreased by 15% before each affected turn.
  - Confused: _Lasts 1 turn._ the enemy confuses the player causing them to use a random move. 

Specifically, every Boss will randomly apply either Confused or their associated status effect. (E.g. The Kanga Boss will randomly apply one of Confused or Bleeding.)


A Boss can only use a special move if they have completed a move combo on the previous turn. A move combo is a series of three moves which an enemy must perform consecutively before they can activate their special. The move combo will be different for each enemy, but it will always be the same for an enemy type. 

If an enemy completes their move combo, then the counter resets after the fourth move (regardless of if they use their counter or some other move). Similarly, if an enemy performs another move part way through their move combo then the counter resets. A player can only have one status effect applied at a time, so a Special Move will not be made while there is an active status effect.

The player can block negative special moves by using guard on the same turn. As such, by learning the unique move combos for each enemy, a player can predict when an enemy might be gearing up to use a special move and hence plan accordingly.

## 8. Items
Items may be used by the player during combat in place of a combat move. Only one item can be used each turn. The types of items that can be used in combat are:

* **HP Potions**: restores a fraction of the player’s total health
* **Status Potions**: buff one or more of the player’s stats for the rest of the battle
* **Remedies**: cures the player of a status ailment or confusion

Items that are used in battle are immediately consumed and removed from the player’s inventory.

## 9. Priority
### 9.1 Overview
The priorities for player and enemy moves is indicated in the table below.

| **Enemy** **Player** | **Attack** |  **Guard** | **Sleep** | **Special** |
|:------------------------|:----------|:-----------|:----------|:------------|
| **Attack** | Animal with the highest speed stat attacks first. Stamina decreases for both. | Enemy guards first, and player's attack damage is reduced by 50%. Stamina decreases for both. | Enemy falls asleep, raising its stamina & health. Player performs multi-hit attack. Player stamina decreases. | Enemy's special is activated. Player performs attack. Player stamina decreases. |
| **Guard** | Player guards first, and enemy’s attack damage is reduced by 50%. Stamina decreases for both. | Both animals guard but nothing happens. Stamina decreases for both. | Enemy falls asleep, raising its stamina & health. Player stamina decreases. | Enemy’s special is activated. Negative specials are blocked by guard. Player stamina decreases. |
| **Sleep** | Player falls asleep, raising its stamina & health. Enemy performs multi-hit attack. Enemy stamina decreases. | Player falls asleep, raising its stamina & health. Enemy stamina decreases. | Both animals fall asleep, raising their stamina & health. | Enemy’s special is activated. Player falls asleep, raising stamina & health. |
| **Item**  | Player uses an item and its effects are applied. Enemy attacks player. Enemy stamina decreases. | Player uses an item and its effects are applied. Enemy stamina decreases. | Player uses an item and its effects are applied. Enemy falls asleep, raising its stamina & health. | Player uses an item and its effects are applied. Enemy’s special is activated. |

_The priority of moves for enemy (top row) and player (left column)_

### 9.2 Additional Priority Rules
* The effect of any status ailments that afflict the player are applied at the end of each round. 
    * When first applied, status ailments begin to affect the player from the end of the same round.

* The effect of confusion is applied at the start of the round after the player has selected their move. 
    * When first applied, confusion begins to affect the player from the start of the next round.
