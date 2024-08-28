# Overview
Attack on Animals is a game that allows players to select from three distinct characters: a dog, an alligator, and a bird. Each character is equipped with unique attributes and abilities, offering a variety of gameplay experiences. Players can explore different environments, complete quests, and engage in battles using their chosen character. The game is designed to provide a rich and immersive experience through these diverse animal avatars.

## Players
- [Dog](Dog)
- [Alligator](Alligator)
- [Bird](Bird)

## Camera

The [game camera](https://github.com/UQcsse3200/2024-studio-2/wiki/Player-Camera) is designed to follow the movement of the player character, ensuring that they are always in the center of the screen during game play. This helps the player focus on the character promoting greater immersion in the game. 

## Methods for Stats

**package:** `com.csse3200.game.components`

- `int getHealth()`: returns health of Entity.
- `void setHealth(int health)`: sets the health of Entity.
- `void addHealth(int health)`: adds health to Entity.
- `int getDefense()`: returns defense of Entity.
- `void setDefense(int defense)`: sets the defense of Entity.
- `void addDefense(int defense)`: adds Defense to Entity.
- `int getSpeed()`: gets the speed of Entity.
- `void setSpeed(int speed)`: sets the speed of Entity.
- `void addSpeed(int speed)`: adds speed to Entity.
- `int getExperience()`: gets the experience of Entity.
- `void setExperience(int experience)`: sets the experience of entity.
- `void addExperience(int experience)`: adds experience to Entity.
- `int getStrength()`: gets the strength of Entity.
- `void setStrength(int attack)`: sets the strength of Entity.
- `void addStrength(int strength)`: adds strength to Entity.

Note: none of these values can go below 0, or the old value is used.

### Classes
- [AnimalSelectionScreen](https://github.com/UQcsse3200/2024-studio-2/wiki/Animal-Selection-Screen)
- [AnimalSelectionActions](https://github.com/UQcsse3200/2024-studio-2/wiki/AnimalSelectionActions)
- [AnimalSelectionDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/Animal-Selection-Display)


## UML Diagram
<img width="647" alt="image" src="https://github.com/user-attachments/assets/73296d68-132e-48bb-81e9-15dbab47bab5">

This UML diagram provides an overview of the `AnimalSelectionScreen`, `AnimalSelectionActions`, and `AnimalSelectionDisplay` classes, detailing their attributes, methods, and relationships. For more information, click the class' link above. 
