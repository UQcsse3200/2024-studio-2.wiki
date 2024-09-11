A non-playable character (NPC) of an eagle. The eagle comes from the sky kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. The Eagle will free roam and fly around the map, pausing when in close proximity to the player.

# Base NPC Attributes
 - Health: 25
 - Base Attack: 0
 - baseHint: ["Welcome to Animal Kingdom!","I am Ethan the Eagle.","/cWhich tip do you wanna hear about?/s01What do potions do???/s02How to beat the final boss/s03Nothing. Bye"],
      ["Potions heals you by (n) HP!","I hope this helped."],
      ["Final boss?? That Kangaroo??","idk"],
      ["Good luck!"]
 - animalName: "Eagle"
 - soundPath: "sounds/eagle-scream.wav"
 - spritePath: "images/eagle.atlas"
 - AnimationSpeed: 0.1f
        
## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Eagle ###
Details on Eagle animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/eagle.png)

### Testing Plan ###
[Eagle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Eagle-Testing)