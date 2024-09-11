# Overview
There are multiple UIComponents throughout the game ([PlayerStatsDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/Main-Character-Statistics), [CombatStatsDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatStatsDisplay)) that make use of the Stats Bars. The following describes how these Stats Bars are initialised and animated. These bars reflect only some of the statistics associated with player and enemy entities, mainly the ones believed to directly affect the gameplay.

## Pixel Arts and Frames:
* **Health Bar:** The health bar used to describe the health of the player and/or enemy 
![Image of Health Bar Pixel Art](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/health_bar_x1.png)
![Image of Health Bar Spritesheets](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/spriteSheets/healthBars.png)
* **Hunger Bar:** The hunger bar used to describe the stamina of the player
![Image of Hunger Bar](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/hunger_bar.png)
![Image of Hunger Bar Spritesheet](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/hungerbar.png)
* **Experience Bar:** The experience bar used to describe the amount of experience the player has. 
![Image of Experience Bar Art](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/xp_bar.png)
![Image of Experience Bar Spritesheet](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/spriteSheets/xpBars.png)

## Usage
The following outline the keysteps involved in animating the stats bars. Majority of this code is contained in both the [PlayerStatsDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/Main-Character-Statistics) and the [CombatStatsDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatStatsDisplay), with there being slight differences in the code as the combat screen contains more bars (addition of enemy health bar on the screen) and has had to implement event listening differently due to the overall structure of the entity that its attached to. The code that is displayed below will be from CombatStatsDisplay. 

1. Initialisation of variables to be used across methods in 