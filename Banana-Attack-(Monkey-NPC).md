# Overview
All [monkeys](https://github.com/UQcsse3200/2024-studio-2/wiki/Monkey-(Enemy-NPC)) have the ability to throw bananas in the MainGame. This happens when the player enters a radius (currently set to 5 ingame units) of the monkey entity. 

The behavior of the banana is controlled by the projectile components and tasks, detailed here: --link to projectile stuff--, and is spawned in via an entity event attached to a monkey entity. This event calls the spawnBanana() method in the ForestGameArea class:
```java
  private void spawnBanana(Entity enemy) {
    Entity banana = ProjectileFactory.createBanana(player);
    
    // Calculate bananaX and bananaY based on target's relative position
    float bananaX = (enemy.getPosition().x - player.getPosition().x) > 0 ? -1 : 1;
    float bananaY = (enemy.getPosition().y - player.getPosition().y) > 0 ? 1 : -1;

    // Calculate the new position using Vector2
    Vector2 pos = new Vector2(enemy.getPosition().x + bananaX, enemy.getPosition().y + bananaY);
    
    //spawns
    spawnEntityAtVector(banana, pos);
  }
```


The banana is currently a still image, with future plans of adding an animation.

![banana](https://github.com/user-attachments/assets/eec5b491-b8ca-472f-9926-880c580aa54d)
