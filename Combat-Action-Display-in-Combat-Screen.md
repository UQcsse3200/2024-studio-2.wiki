# Overview
To further enhance the player's experience in the game, combat will be illustrated through the use of the [Dialogue Box Service](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box-Service). As the player and enemy make combat moves, these actions are displayed on the screen in [Dialogue Boxes](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box), stating the move that was made, the stat changes that it incurred, status effects caused by special moves and their related effects, as well as ending combat dialogue that changes depending on whether you win or lose. 

![image](https://github.com/user-attachments/assets/858c98dd-3c85-41e5-9b9e-dfcd3749c4bf)

## Key Components
### Animation of Statistics Bars
Each of the statistics bars of the players and enemies are initialised and handled within this UI Component. More details on this can be found here: [Animation of Stats Bars](https://github.com/UQcsse3200/2024-studio-2/wiki/Animation-of-Stats-Bars)

### Reflects Current Status of Player
The dialogue boxes illustrate the current player . 

### Cohesive Use of Dialogue Box Service
To reduce duplicated code, the Dialogue Box Service developed by Team 4 was used to display the desired text within the combat screen. The simple use of the service allowed its seamless integration, and development of listener and trigger knowledge to allow for the text to appear in sync with the combat animations and actions. 

### Dialogue for All Situations
The text to be displayed was developed to suit all possible situations in combat, with the text generated directly using the actions made in combat, as well as the CombatStatsComponents and StatusEffects applied to player entities. 

### Disappearance and Reappearance of Combat Buttons
To make the screen less cluttered when Dialogue Boxes appear, the buttons are temporarily removed and re-added once the Dialogue Boxes disappear through the use of event listeners and triggers.  

## Usage
The display of DialogueBox logic for combat is instantiated within the createUI() method in :
``` Java
public class CombatScreen extends ScreenAdapter {
   ...
  // Code in here
  }
```
