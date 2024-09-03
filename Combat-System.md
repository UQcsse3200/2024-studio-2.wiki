# Overview

The combat system is turn-based and follows a 1v1, single-turn system where the player faces off against an opposing enemy or boss. Each turn, an animal chooses between performing a battle action or using an item. Items are only usable by player animals; however, battle actions can be used by any animal. 

There are three main battle actions used in battle: attack, guard and parry. These moves work the same for every animal, but their efficacy and probability of success are dependent on the user's stats and the stats of their opponent.

There is a fourth battle action that may be used in combat: special moves. These are moves which are unique to each animal and are considered to be their signature move. In general, these moves may work similar to any of the three generic battle actions or they may have a different effect entirely (e.g., a status effect). Special moves are not common and only high-level enemies, or a player animal when they reach a certain level threshold, are able to learn them. 

Although player animals and enemies are only capable of learning a single special move, bosses may have multiple specials.

# Attack
An attack battle move is the only way for a user to damage it's opponent outside of specials. Attack moves generally always land; however, there power will depend on a combination of the strength of the user, any buffs or debuffs applied to them, and what move is used by the opponent. Once the power of an attack move is determined and lands successfully, the health of the opponent is reduced by a proportionate amount.

The formula for determining the power of an attack is as follows:

$$Power = \max(0,~m - h(f))~\cdot~us$$

where:
- $m$ is a damage multiplier due to active buffs or debuffs (1.0 by default)
- $us$ is the user strength
- $h(f)$ is the damage multiplier reduction owing to user fatigue $f$

If user fatigue is less than 50, then $h(f) = 0$. Otherwise, for user fatigue over 50, $h(f)$ increases exponentially as follows:
$$h(f) = \begin{cases}
0, &0 \leq f \leq 50\\
e^{-f/50}, &50 < f \leq 100\end{cases}$$
