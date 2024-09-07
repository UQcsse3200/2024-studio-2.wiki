## Terminology
* **User** refers to the animal that is using the move (may refer to the player, enemy or boss)
* **Opponent** refers to the animal that the move is being used against (may refer to the player, enemy or boss)
* $At$ refers to the strength stat
* $Df$ refers to the defense stat
* $Sp$ refers to the speed stat
* $St$ refers to the stamina stat

## 1. Overview
The combat system is turn-based and follows a 1v1, single-turn system where the player faces off against an opposing enemy or boss. Each turn, an animal chooses between performing a move or using an item. Items are only usable by player animals; however, moves can be used by any animal. 

There are three main moves used in battle: attack, guard and sleep. These moves work the same for every animal, but their efficacy and probability of success are dependent on the user's stats and the stats of their opponent.

There is a fourth move that is used in combat by high-level enemies and bosses: special moves. These are moves which either inflict the opponent with a negative status, or buff the user.

Bosses can have multiple special moves.

## 2. Statistics
Animals have five statistics that perform different roles in battle:

* **Health**: the vitality of the animal, indicating how close they are to defeat
* **Strength**: the martial prowess of the animal, indicating their attack power
* **Defense**: the hardiness of the animal, indicating their resistance to attacks
* **Speed**: the swiftness of the animal, indicating how quickly they perform attacks
* **Stamina**: the endurance of the animal, indicating their fatigue in battle

## 3. Stamina
Stamina in battle is represented using a bar from 0 to 100. 

This is not to be confused with the _stamina stat_, which instead is used to determine how much certain moves drain this bar (see Section 3.1).

At the beginning of battle, both animal's stamina bars are full (start at 100).

### 3.1 Moves that Drain Stamina
Attack and guard drain a user's stamina in battle each turn that they are used.

If an animal drains too much stamina, then attack moves become weaker.

* **Attack**: for each attack turn the amount of stamina used is $10 - \lfloor0.05 \cdot St\rfloor$. 

   * Performing a multi-hit attack does not drain additional stamina.

* **Guard**: for each guard turn the amount of stamina used is $5 - \lfloor0.05 \cdot St\rfloor$.

### 3.2 Moves that Don't Use Stamina
Using an item or a special move in battle does not use stamina.

### 3.3 Moves that Replenish Stamina
Sleeping regains 25% of the user's stamina.

## 4. Attack
Attack is used to deal damage and lower the HP of the opponent. 

Attacks will generally only hit the opponent once per turn. 

If the opponent chooses to sleep and the user chooses to attack in the same turn, then the user can hit the opponent multiple times in one turn. The conditions for achieving multiple hits are different depending on if the user is the player or an enemy/boss.

The formula for determining the damage of an attack is as follows:

$$\begin{equation}
 damage = \lfloor m_1m_2m_3m_4 \cdot (A/D)\rfloor
\end{equation}$$

where:
- $m_1$ is a damage multiplier for user's active buffs or debuffs
- $m_2$ is a damage multiplier for user's stamina
- $m_3$ is a damage multiplier for opponent's guarding
- $m_4$ is a damage multiplier for multi-hit attacks
- $A$ is the user's strength stat
- $D$ is the opponent's defense stat

### 4.1 Damage Multiplier for Buffs/Debuffs

This is the multiplier which represents temporary or permanent buffs or debuffs to a user's damage in battle. 

These are caused by using an item or being affected by a special move.

$$\begin{align}
       &m_1 = 1, \text{by default}\\
       &m_1 > 1, \text{if a buff is applied}\\
       &m_1 < 1, \text{if a debuff is applied}
   \end{align}$$

### 4.2 Damage Multiplier for Stamina

The damage multiplier associated with user stamina is always less than or equal to 1. 

The value for $m_2$ is less than 1 only when the user's stamina drops below 50.

$$m_2 =
   \begin{cases}
       1, & 50 \leq St \leq 100 \\
       \exp{\left(\frac{St}{50}-1\right)}, & 0 \leq St < 50 
    \end{cases}$$

### 4.3 Damage Multiplier for Opponent's Guarding
If the opponent chooses to guard, then the damage they receive is reduced by 50%.

$$m_3 = 
   \begin{cases}
       0.5, &\text{if the opponent guards}\\
       1, &\text{otherwise}
   \end{cases}$$

### 4.4 Damage Multiplier for Multi-Hit Attacks
If the player perfectly lands all hits in a multi-hit attack, they receive a damage bonus proportional to the number of hits $N$ in the attack.

$$m_4 = 
   \begin{cases}
       1 + 0.25N, &\text{all hits land perfectly}\\
       1, &\text{otherwise}
   \end{cases}$$

This multiplier is applied to all hits performed in the attack.

Enemies and bosses do not receive a damage bonus if they land all hits.

## 5. Guard
Guard is a defensive move that reduces the amount of damage received from an attacking opponent by 50%.

## 6. Sleep

## 7. Items
An item can be used by the player instead of performing a battle action on a given turn. The item is permanently consumed and the effect immediately applied before the opponent's move is processed.

Only players are capable of using items.

## 8. Specials
A special move has rules which work differently to standard battle actions.

THIS SECTION IS A W.I.P.

## 9. Priority of Moves
During battle, an item is always applied first before processing a battle action. Following an item, special moves have the next highest priority.

The remaining battle actions (attack, guard, counter) are generally considered to have equal priority.

An exception is when both parties choose to attack. Then, the user with the highest $sf$ value attacks first (see [Section 6.3](#63-opponent-uses-counter)).