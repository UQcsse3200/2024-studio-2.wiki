#Usage
Defense potions are a subclass of the [TimedUsedItems](TimedUsedItems) class. This item provides values for the quantity, limit, texture, name, item code and effects for this specific item. The defense potion's purpose is to increase the stats by 25 and then update the stats once one-time usage is complete. This potion cannot be used on a map and is solely used for combat only. 

# Expected Behaviour
The item should be able to increase the player's defence stat by 25 and then remove the effects it applied when combat is over.
### Creating Defense Potion
```java
public DefensePotion(int quantity) {
        super("Defense Potion", 53, 3, quantity, 25, DURATION, MSG);
        this.setTexturePath(PATH);
        this.setDescription("This is a defense potion");
        this.onlyCombatItem = true;
    }
```
