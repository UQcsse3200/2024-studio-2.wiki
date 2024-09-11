## Overview ##

The transition to the combat scene involves a cutscene that plays before the player enters the combat phase with an enemy NPC. This cutscene serves to introduce the enemy, display relevant stats, and set the stage for the upcoming battle. The following class, `EnemyCutsceneScreen`, manages the cutscene and handles the transition to the combat screen.

![image](https://github.com/user-attachments/assets/72450852-e097-4d31-832b-d9f426fee1cd)

## Details ##
* Initialization: Sets up the necessary services and initializes the cutscene screen.
* Rendering: Updates the cutscene and transitions to the combat screen after a specified duration.
* UI Creation: Creates and animates UI elements, including enemy images and stats labels.
* Transition Management: Handles the transition from the cutscene to the combat screen.

## Usage ## 
To use this cutscene screen, instantiate it with the game instance, previous screen, service container, player entity, and enemy entity. It will automatically handle the transition to the combat screen after displaying the cutscene for a set duration.

```java
game.setScreen(new EnemyCutsceneScreen(game, previousScreen, previousScreenServices, playerEntity, enemyEntity));
```
