# Overview #

Enemy NPC is assigned an experience value. This value is constant for each instance of that enemy type. When the user defeats an enemy, that experience value is added to the user total experience value. 
 
## Implementation ## 

Experience is assigned to each enemy in the enemyNPCs.json file under "experience". An excerpt from this file is shown below, with the chicken and frog enemies with experience of 10 and 20 respectively:
```java 
{
  "chicken": {
    "spritePath": "images/enemy-chicken.atlas",
    "health": 5,
    "baseAttack": 1,
    "defense": 2,
    "speed": 200,
    "experience": 10,
    "isEnemy": 1
  },
  "frog": {
    "spritePath": "images/enemy-frog.atlas",
    "health": 4,
    "baseAttack": 25,
    "defense": 1,
    "speed": 50,
    "experience": 20,
    "isEnemy": 1
  }
```

## XP Transfer ##

When the user defeats the enemy, experience will be transferred to the user. In CombatActions.java under onCombatWin, the following code achieves this:

```java
int enemyExp = enemy.getComponent(CombatStatsComponent.class).getExperience();
manager.getPlayer().getComponent(CombatStatsComponent.class).addExperience(enemyExp);
```
