# Tilly the Turtle
<div align="center">
  <img src="https://github.com/user-attachments/assets/83441800-6146-41bd-a226-bd20efe10e03" width="200">
</div>
Tilly the Turtle is a resident of the water kingdom and offers general game hints. There are 5 Tilly's scattered throughout the water kingdom. As a standard Friendly NPC, Tilly exhibits typical behavior patterns, enriching the player's experience with helpful guidance during quests.``

# Base NPC Attributes
```java
 - Health: 20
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
      <td>I am Tilly the Turtle.</td>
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
 - animalName: "Turtle"
 - soundPath: "sounds/turtle-hiss.wav"
 - spritePath: "images/turtle.atlas"
 - AnimationSpeed: 0.2f
```


### Drawing Turtle ###
Details on Turtle animation <br>
![Turtle copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/turtle.png)

### Testing Plan ###
The turtle's testing plan can be found here: [Turtle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Turtle-Testing)