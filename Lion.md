# Lenny the Lion
<div align="center">
  <img src="https://github.com/user-attachments/assets/5e7f3aa3-42cd-48d1-8831-a514d2adffe7" width="200">
</div>
Lenny the Lion is a resident of the land kingdom and offers general game hints. There are 5 Lenny's scattered throughout the land kingdom. As a standard Friendly NPC, Lenny exhibits typical behavior patterns, enriching the player's experience with helpful guidance during quests. W

# Base NPC Attributes
```java
 - Health: 40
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
 - animalName: "Lion"
 - soundPath: "sounds/tiger-roar.wav"
 - spritePath: "images/friendly_npcs/lion.atlas"
 - AnimationSpeed: 0.2f
 - itemProbability: 0.0
```

### Drawing Lion ###
Details on Lion animation <be>
<div align="center">
  <img src="https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/lion.png" width="200">
</div>

### Testing Plan ###
Specific testing for the lion can be found here: [Lion Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Lion-Testing)