# Player

## Overview
This game has a main playable character, which changes depending on which animal the player chooses. The player feature involves many aspects related to the player, including their starting stats, animations and camera positioning. Currently the player can choose between 3 starting animals with differing stats.

## Methods for Stats

**package:** `com.csse3200.game.components`

- `int getHealth()`: returns health of Entity.
- `void setHealth(int health)`: sets the health of Entity.
- `void addHealth(int health)`: adds health to Entity.
- `int getDefense()`: returns defense of Entity.
- `void setDefense(int defense)`: sets the defense of Entity.
- `int getSpeed()`: fets the speed of Entity.
- `void setSpeed(int speed)`: sets the speed of Entity.
- `int getExperience()`: gets the experience of Entity.
- `void setExperience(int experience)`: sets the experience of entity.
- `int getStrength()`: gets the strength of Entity.
- `void setStrength(int attack)`: sets the strength of Entity.
Note: none of these values can go below 0, or the old value is used.
