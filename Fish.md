A non-playable character (NPC) representing a fish. The fish originates from the water kingdom and may provide useful hints on storyline progression or serve as a quest giver to the player. Fish will roam freely swim the map and will pause when the player is nearby.

# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Finny the Fish."}
 - animalName: "Fish"
 - soundPath: "sounds/FishBubble.wav"
 - spritePath: "images/Fish.atlas"
 - AnimationSpeed: 0.2f

## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause, the FNPC triggers initiateDialogue which shows a dialogue box from the DialogueChatService and initiates that animals sound bite. 

### Drawing Fish ###
Details on Fish animation <br> 
![Fish](https://github.com/user-attachments/assets/badde011-89a6-4d35-a05d-8d93adbb73e3)
The atlas divides the above png into 4 sections and plays it on repeat. 


### Testing Plan ###
[Fish Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Fish-Testing)
