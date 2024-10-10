# Ethan the Eagle
<div align="center">
  <img src="https://github.com/user-attachments/assets/01d907e7-69bd-441d-8a1c-7b754a9eefca" width="200"> 
</div>
Ethan the Eagle is a resident of the air kingdom and offers general game hints. There are 5 Ethan's scattered throughout the air kingdom. As a standard Friendly NPC, Ethan exhibits typical behavior patterns, enriching the player's experience with helpful guidance.


A non-playable character (NPC) of an eagle. The eagle comes from the sky kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. The Eagle will free roam and fly around the map, pausing when in close proximity to the player.
        
# Base NPC Attributes
```java
 - Health: 25
 - baseHint: 
```
<div align="center">
  <table>
    <tr>
      <th>Dialogue Sequence</th>
      <th>Response / Next Option</th>
    </tr>
    <tr>
      <td><strong>Welcome to Animal Kingdom!</strong></td>
      <td></td>
    </tr>
    <tr>
      <td>I am Lenny the Lion.</td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Which tip do you wanna hear about?</strong></td>
      <td></td>
    </tr>
    <tr>
      <td></td>
      <td>1. <strong>What do potions do???</strong></td>
    </tr>
    <tr>
      <td></td>
      <td>2. <strong>How to beat the final boss</strong></td>
    </tr>
    <tr>
      <td></td>
      <td>3. <strong>Nothing. Bye</strong></td>
    </tr>
    <tr>
      <td><strong>Option 1:</strong> What do potions do???</td>
      <td>"Potions heal you by (n) HP!"</td>
    </tr>
    <tr>
      <td></td>
      <td>"I hope this helped."</td>
    </tr>
    <tr>
      <td><strong>Option 2:</strong> How to beat the final boss</td>
      <td>"Final boss?? That Kangaroo??"</td>
    </tr>
    <tr>
      <td></td>
      <td>"idk"</td>
    </tr>
    <tr>
      <td><strong>Option 3:</strong> Nothing. Bye</td>
      <td>"Good luck!"</td>
    </tr>
  </table>
</div>

```java
 - animalName: "Eagle"
 - soundPath: "sounds/eagle-scream.wav"
 - spritePath: "images/eagle.atlas"
 - itemProbability: 0.0
```


### Drawing Eagle ###
Details on Eagle animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/eagle.png)

### Testing Plan ###
The eagle's specific testing plan may be found here: [Eagle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Eagle-Testing)