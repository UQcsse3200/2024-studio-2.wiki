# Overview
The `CombatStatsChangePopup` class provides a visual representation of changes in stats (health and hunger) for both the player and animal during combat, covering all stats changes caused by combat moves. 

# Design

After players have selected their moves, the change in stats for both the player and enemy are shown on screen by the appearance of text (like HP-10, HGR-5) on top of the player and enemy entities, with each colour of the text matching what stat has decreased. Orange text is a change in the hunger stat, and red (damaged) or green (healed) text is a change in the health sat. Changes in stats caused by Boss special move status effects are also shown with the status effect name and affected stat in each status effect's unique text colour (similar to the colour of their corresponding status effects bar shown below): Maroon for Bleeding, Forest green for Poisoned, and Yellow for Shocked.

<div align="center">

| Animation Change Type | Image                                    |
|-----------------------|------------------------------------------|
| Health | ![image](https://github.com/user-attachments/assets/d5a08c17-6044-4e37-9700-a24a65155ec0) |
| Hunger | ![image](https://github.com/user-attachments/assets/e7ddb6fd-a032-4ee6-a104-6ad494f62787) |
| Poisoning | ![image](https://github.com/user-attachments/assets/6548946e-f36f-4054-99c2-c923dfaa424a) |

</div>

# Usage
The `CombatStatsChangePopup` `UIComponent` is added to the entity in the `CombatManager` class, which handles calling combinations of player and enemy moves:
```java
    entity.addComponent(new CombatStatsChangePopup());
```
This allows the display of `CombatStatsChangePopup`s to be triggered from the `CombatManager` as follows, passing in the stats change:

```java
    entity.getEvents().trigger("enemyHungerStatsChangePopup", statsChange.getHungerChange());
    entity.getEvents().trigger("enemyHealthStatsChangePopup", statsChange.getHealthChange());
    entity.getEvents().trigger("playerHungerStatsChangePopup", statsChange.getHungerChange());
    entity.getEvents().trigger("playerHealthStatsChangePopup", statsChange.getHealthChange());
```

For special moves, the change in health, hunger, and `playerStats` are passed in. The `playerStats` is used to determine the type of status effects (i.e. BLEEDING, POISONED, or SHOCKED) applied, so that they can be displayed along with their corresponding popup text color:
```java
    entity.getEvents().trigger("statusEffectStatsChangePopup", -healthReduction, -hungerReduction, playerStats);
```

# UML Diagrams
## Class Diagram
![image](https://github.com/user-attachments/assets/b68487fb-acb2-40ef-b592-4e8033ada700)

## Sequence Diagram
![image](https://github.com/user-attachments/assets/51bc0383-b77c-4e69-ad48-112aa0b19dfd)

# Visual Testing

[Visual Testing of Combat Stats Change Popups](https://drive.google.com/file/d/1np6zF1KxJ32hjFa7ZHqQDesYXmvArc_I/view?usp=sharing)