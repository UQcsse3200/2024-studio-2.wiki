## Overview

The combat system is turn-based and follows a 1v1, single-turn system where the player faces off against an opposing enemy or boss. Each turn, an animal chooses between performing a battle action or using an item. Items are only usable by player animals; however, battle actions can be used by any animal. 

There are three main battle actions used in battle: attack, guard and counter. These moves work the same for every animal, but their efficacy and probability of success are dependent on the user's stats and the stats of their opponent.

There is a fourth battle action that may be used in combat: special moves. These are moves which are unique to each animal and are considered to be their signature move. In general, these moves may work similar to any of the three generic battle actions or they may have a different effect entirely (e.g., a status effect). Special moves are not common and only high-level enemies, or a player animal when they reach a certain level threshold, are able to learn them. 

Although player animals and enemies are only capable of learning a single special move, bosses may have multiple specials.

## Attack
An attack battle move is the only way for a user to damage it's opponent outside of specials. Attack moves generally always land; however, the damage will depend on a combination of the strength of the user, any buffs or debuffs applied to them, and what move is used by the opponent. If an attack lands successfully, the health of the opponent is reduced by an amount equal to the calculated damage.

The formula for determining the damage of an attack is as follows:

$$\begin{equation}
 damage = \frac{m_1m_2}{m_3} \cdot (A/D)
\end{equation}$$

where:
- $m_1$ is a damage multiplier for user's active buffs or debuffs (1.0 by default)
- $m_2$ is a damage multiplier for user's fatigue $f$
- $m_3$ is a defense multiplier for opponent's move (0.2 for attack, 0.25 for counter, 0.35 for guard)
- $A$ is the user's strength stat
- $D$ is the opponent's defense stat

The damage reduction due to fatigue is modelled by the equation:

$$\begin{equation}
 m_2 =
   \begin{cases}
       1, & 0 \leq f \leq 50 \\
       2 - \exp{\left(\frac{f-50}{90}\right)}, & 50 < f \leq 100 
    \end{cases}
\end{equation}$$

Every time an attack is used, the user's fatigue increases by 20 points.

## Guard
Guarding is a defensive move which considerably reduces the damage taken from an attack.

The user's fatigue decreases by 25 points each time it guards.

## Counter
Counter is an offensive move which slightly reduces the damage taken from an attack. This move may have a secondary effect which can either prove beneficial or detrimental to the user depending on the outcome of the roll. Regardless of the outcome, the user's fatigue increases by 15 points each time it uses counter. 

The secondary effect depends on the type of move made by the opponent but in general there is a probability $p$ associated with a good outcome.

Based on this value, the roll result (either 1 or 0) is then simulated using the Bernoulli distribution:

$$\begin{equation}
roll~\tilde{}~\text{Bernoulli}(p)
\end{equation}$$

### Countering an Attack
If the opponent uses attack, then the two possible outcomes are:
* **Good outcome:** the user receives 30% of the damage and reflects the rest back at it's opponent
* **Bad outcome:** the user receives 120% of the damage

The probability $p$ of a good outcome is calculated as:

$$\begin{equation}
p = \exp{\left(-\frac{d^2(8+0.96f_2)}{S^2(10+0.4f_1)}\right)}
\end{equation}$$

where:
- $d$ is the damage of the opponent's move
- $S$ is the user's speed stat
- $f_1$ is the opponent's fatigue
- $f_2$ is the user's fatigue

### Countering a Guard
If the opponent uses guard, then the two possible outcomes are:
* **Good outcome:** the opponent cannot use guard next turn
* **Bad outcome:** the user cannot use guard next turn

The probability $p$ of a good outcome is calculated as:

$$\begin{equation}
p = \min\left(\frac{S + 10N}{D^{0.5}(1+0.3f)},~1\right)
\end{equation}$$

where:
- $N$ is the number of times the opponent has used guard consecutively
- $D$ is the opponent's defense stat
- $f$ is the user's fatigue stat

### Countering a Counter
If the opponent also uses counter, then the two possible outcomes are:
* **Good outcome:** the user receives a 20% buff to damage next turn 
* **Bad outcome:** the opponent receives a 20% buff to damage next turn

In this case, the user with the highest calculated value for $p$ receives the good outcome:

$$\begin{equation}
p = \frac{0.1S}{1+f}
\end{equation}$$

where:
- $S$ is the user's speed stat
- $f$ is the user's fatigue stat