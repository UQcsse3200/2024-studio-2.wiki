# Usage
Apples are a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, and item code of this specific item. Apples has the least effect of improving hunger stats compared to the rest of the food items. 

# Expected Behaviour
The item should be able to increase the player's hunger stat by 2 and should be deleted from inventory after 5 uses

# Creating item 
```java
public Apple(Texture foodTexture) {
        super("Apple", 5, 10, 5, new FeedEffect(2));
        this.appleTexture = new Texture("foodTexture/apple.png");
    }
```

# Image of Apple
![image](https://github.com/user-attachments/assets/bfd5268b-2194-487d-8f27-0d39893e291d)

from https://www.deviantart.com/luna4s/art/Pixelart-Apple-706000118