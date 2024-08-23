# Usage
Chicken Leg is a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, effect, and item code of this specific item. Its effects and quantity are ranked equally as high as [Meat](Meat).

# Expected Behaviour
The item should be able to increase the player's hunger stat by 7 and should be deleted from inventory after 3 uses

# Creating item 
```java
public ChickenLeg(Texture foodTexture) {
        super("Chicken Leg", 9, 10, 3, new FeedEffect(7));
        this.meatTexture = new Texture("foodTexture/chicken_leg.png");
    }
```

# Image of Chicken Leg
![image](https://github.com/user-attachments/assets/e5f90170-536b-4661-bd41-bca9ab231ab7)
inspired by https://www.newgrounds.com/art/view/gamesmashdash/pixel-art-c and drawn by @PHONGNUYEN1
