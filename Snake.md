# Sally the Snake
<div align="center">
  <img src="https://github.com/user-attachments/assets/7382c37e-ed1b-422c-9d38-d7a9e61f3620" width="200">
</div>
Sally the Snake is a resident of the land kingdom and offers general game hints. There are 5 Sally's scattered throughout the land kingdom. As a standard Friendly NPC, Sally exhibits typical behavior patterns, enriching the player's experience with helpful guidance during quests.

# Base NPC Attributes
```java
- Health: 30
- Base Attack: 0
- baseHint: [["HHIISSSSSSS", "I am the Sally the Snake", "The might snake of the Jungle!"]]
- animalName: "Snake"
- soundPath: "sounds/snake-hiss.wav"
- spritePath: "images/snake.atlas"
- AnimationSpeed: 0.2f
```
## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Snake ###
Details on Snake animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/snake.png)

### Testing Plan ###
[Snake Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Testing)