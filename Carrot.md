# Usage
Carrot is a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, and item code of this specific item.

# **Expected Behaviour**
The item should be able to increase the player's hunger stat by 3 and should be deleted from inventory after 5 uses

# Creating item 
```java
public Carrot(Texture foodTexture) {
        super("Carrot", 6, 10, 5, new FeedEffect(3));
        this.carrotTexture = new Texture("foodTexture/carrot.png");
    }
```

# Image of Carrot
![image](https://github.com/user-attachments/assets/6b269f97-221a-46e0-9687-372a4519d5b8)

from https://www.vecteezy.com/png/19527057-an-8-bit-retro-styled-pixel-art-illustration-of-a-carrot
