# Overview

The combat system is turn-based and follows a 1v1, single-turn system where the player faces off against an opposing enemy or boss. Each turn, an animal chooses between performing a battle action or using an item. Items are only usable by player animals; however, battle actions can be used by any animal. 

There are three main battle actions used in battle: attack, guard and counter. These moves work the same for every animal, but their efficacy and probability of success are dependent on the user's stats and the stats of their opponent.

There is a fourth battle action that may be used in combat: special moves. These are moves which are unique to each animal and are considered to be their signature move. In general, these moves may work similar to any of the three generic battle actions or they may have a different effect entirely (e.g., a status effect). Special moves are not common and only high-level enemies, or a player animal when they reach a certain level threshold, are able to learn them. 

Although player animals and enemies are only capable of learning a single special move, bosses may have multiple specials.

# Attack
An attack battle move is the only way for a user to damage it's opponent outside of specials. Attack moves generally always land; however, the damage will depend on a combination of the strength of the user, any buffs or debuffs applied to them, and what move is used by the opponent. If an attack lands successfully, the health of the opponent is reduced by an amount equal to the calculated damage.

The formula for determining the damage of an attack is as follows:

$$\begin{equation}
 Damage = \frac{m_1 - h(f)}{m_2 \cdot D} \cdot A
\end{equation}$$

where:
- $m_1$ is a damage multiplier for user's active buffs or debuffs (1.0 by default)
- $m_2$ is a defense multiplier for opponent's move (0.2 for attack, 0.25 for counter, 0.35 for guard)
- $h(f)$ is a damage multiplier for user's fatigue $f$
- $A$ is the user's strength stat
- $D$ is the opponent's defense stat

The damage reduction due to fatigue is modelled by the equation:

$$\begin{equation}
 h(f) =
   \begin{cases}
       0, & 0 \leq f \leq 50 \\
       \exp{\left(\frac{f-50}{90}\right)}-1, & 50 < f \leq 100 
    \end{cases}
\end{equation}$$

Every time an attack is used, the user's fatigue increases by 20 points.