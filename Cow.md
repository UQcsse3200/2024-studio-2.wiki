A non-playable character (NPC) representing a cow. The cow originates from the land kingdom and may provide useful hints on storyline progression or serve as a quest giver to the player. Cows will roam freely around the map and will pause when the player is in close proximity.

# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: ["Welcome to Animal Kingdom!", "I am Charlie the Cow."]
 - animalName: "Cow"
 - soundPath: "sounds/mooing-cow.wav"
 - spritePath: "images/Cow.atlas"
 - AnimationSpeed: 0.2f

## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Cow ###
Details on Cow animation <br>
![Cow copy](https://github.com/user-attachments/assets/65f0f57c-6f20-496d-91f9-77b2e29d1210)
 
### Testing Plan ###
[Cow Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow-Testing)
