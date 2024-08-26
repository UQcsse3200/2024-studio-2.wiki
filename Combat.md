The combat functionality of the game will handle fight or combat sequences between players and enemies. 

## Combat Screen

The combat screen is the screen that will be loaded when players are required to engage in a fight or combat sequence against enemies. It will be loaded from the main game screen once the player comes into contact with an enemy character. This is achieved through adding a listener to class 'PlayerActions' and adding a trigger to another Entity's component such as the class 'TouchAttackComponent'. 

#### Class `Combat Screen`
* Loads combat screen and instantiates resource, physics, and rendering services.
* Contains code for button functionality and will link button functionality to combat logic function/class later on
* Utilises CombatGameArea to render individual components to screen e.g. entities, obstacles, and assets
* _see Rough Wireframe Design for Combat Screen below_

#### Class `Combat Game Area`
* Handles spawning of individual entities and obstacles to combat screen

#### Associated Files Added
`source/core/assets/images/combat_base.png // Combat Base for Enemy and Player to Spawn on`

`source/core/assets/images/combatBase.atlas // Texture Atlas file to accompany and control positioning of combat_base.png`

_Rough Wireframe Design for Combat Screen_
![image](https://github.com/user-attachments/assets/9bafbdbd-3c2b-4988-90e1-d4fda5a888d3)

#### Simple UML class diagram between Combat Screen, Entities and the Game class
![image](https://github.com/user-attachments/assets/6305557b-1758-4303-bc98-d51c04765620)
