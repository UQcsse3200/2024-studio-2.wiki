A non-playable character (NPC) representing a magpie. The magpie originates from the land kingdom and may provide useful hints on storyline progression or serve as a quest giver to the player. Magpie will roam freely and walk around the map, pausing when the player is nearby.

# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: ["Welcome to Animal Kingdom!", "I am Maggie the Magpie."]
 - animalName: "Magpie"
 - soundPath: "sounds/aus-magpie.wav"
 - spritePath: "images/magpie.atlas"
 - AnimationSpeed: 0.2f

## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Magpie ###
Details on Magpie animation <br> 
![magpie](https://github.com/user-attachments/assets/c7bf371b-d3e2-4660-b305-5f16ad5e75a5)

The atlas divides the above png into 27 sections and plays it on repeat. 

### Testing Plan ###
[Magpie Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Magpie-Testing)