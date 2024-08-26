## Overview
Attack on Animals is a game that allows players to select from three distinct characters: a dog, an alligator, and a bird. Each character is equipped with unique attributes and abilities, offering a variety of gameplay experiences. Players can explore different environments, complete quests, and engage in battles using their chosen character. The game is designed to provide a rich and immersive experience through these diverse animal avatars.


## Methods for Stats

**package:** `com.csse3200.game.components`

- `int getHealth()`: returns health of Entity.
- `void setHealth(int health)`: sets the health of Entity.
- `void addHealth(int health)`: adds health to Entity.
- `int getDefense()`: returns defense of Entity.
- `void setDefense(int defense)`: sets the defense of Entity.
- `void addDefense(int defense)`: adds Defense to Entity.
- `int getSpeed()`: fets the speed of Entity.
- `void setSpeed(int speed)`: sets the speed of Entity.
- `void addSpeed(int speed)`: adds speed to Entity.
- `int getExperience()`: gets the experience of Entity.
- `void setExperience(int experience)`: sets the experience of entity.
- `void addExperience(int experience)`: adds experience to Entity.
- `int getStrength()`: gets the strength of Entity.
- `void setStrength(int attack)`: sets the strength of Entity.
- `void addStrength(int strength)`: adds strength to Entity.

Note: none of these values can go below 0, or the old value is used.

## Players
- [Dog](Dog)
- [Alligator](Alligator)
- [Bird](Bird)

