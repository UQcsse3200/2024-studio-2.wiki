# Ethan the Eagle
<div align="center">
  <img src="https://github.com/user-attachments/assets/9ce2f41d-8f48-4e6d-a2e7-a76998d2a09d" width="200">
</div>
Ethan the Eagle is a resident of the air kingdom and offers general game hints. There are 5 Ethan's scattered throughout the air kingdom. As a standard Friendly NPC, Ethan exhibits typical behavior patterns, enriching the player's experience with helpful guidance.


A non-playable character (NPC) of an eagle. The eagle comes from the sky kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. The Eagle will free roam and fly around the map, pausing when in close proximity to the player.

# Base NPC Attributes
 - Health: 25
 - Base Attack: 0
 - baseHint: ["Welcome to Animal Kingdom!", "I am Ethan the Eagle."]
 - animalName: "Eagle"
 - soundPath: "sounds/eagle-scream.wav"
 - spritePath: "images/eagle.atlas"
 - AnimationSpeed: 0.2f
        
## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Eagle ###
Details on Eagle animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/eagle.png)

### Testing Plan ###
[Eagle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Eagle-Testing)