A non-playable character (NPC) of a turtle. The turtle comes from the water kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. Turtles will free roam around the map and pause when in close proximity to the player.

# Base NPC Attributes
 - Health: 20
 - Base Attack: 0
 - baseHint: ["Welcome to Animal Kingdom!","I am Tilly the Turtle.","/cWhich tip do you wanna hear about?/s01What do potions do???/s02How to beat the final boss/s03Nothing. Bye"],
      ["Potions heals you by (n) HP!","I hope this helped."],
      ["Final boss?? That Kangaroo??","idk"],
      ["Good luck!"]
 - animalName: "Turtle"
 - soundPath: "sounds/turtle-hiss.wav"
 - spritePath: "images/turtle.atlas"
 - AnimationSpeed: 0.5f

## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.


### Drawing Turtle ###
Details on Turtle animation <br>
![Turtle copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/turtle.png)

### Testing Plan ###
[Turtle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Turtle-Testing)