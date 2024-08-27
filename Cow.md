A non-playable character (NPC) representing a cow. The cow originates from the land kingdom and may provide useful hints on storyline progression or serve as a quest giver to the player. Cows will roam freely around the map and will pause when the player is in close proximity.

# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Charlie the Cow."}
 - animalName: "Cow"
 - soundPath: "sounds/mooing-cow.mp3"
 - spritePath: "images/Cow.atlas"
 - AnimationSpeed: 0.2f

## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause the FNPC triggers initiateDialogue which creates a dialogue box from the ChatEntityService and initiates that animals sound bite. 

### Quest and Progression Hints ###
* The quest information is collected from the QuestManager which is passed through the event handler in the pause task as it is entity-specific and needs to only occur when paused.
* Each FNPC is able to give out hints which may help guide the player in the quest they are progressing though. They also may give out some general hints for the game.

### Drawing Cow ###
Details on Cow animation <br>
![Cow copy](https://github.com/user-attachments/assets/65f0f57c-6f20-496d-91f9-77b2e29d1210)
 
### Testing Plan ###
[Cow Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow-Testing)
