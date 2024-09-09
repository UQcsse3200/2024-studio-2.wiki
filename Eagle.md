A non-playable character (NPC) of an eagle. The eagle comes from the sky kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. The Eagle will free roam and fly around the map, pausing when in close proximity to the player.

# Base NPC Attributes
 - Health: 25
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Ethan the Eagle."}
 - animalName: "Eagle"
 - soundPath: {"sounds/eagle-scream.mp3"}
 - spritePath: "images/eagle.atlas"
 - AnimationSpeed: 0.1f
        
## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause the FNPC triggers initiateDialogue which creates a dialogue box from the DialogueBoxService and initiates that animals sound bite. 

### Drawing Eagle ###
Details on Eagle animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/eagle.png)

### Testing Plan ###
[Eagle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Eagle-Testing)