# Usage
Sushi is a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, effect, and item code of this specific item. 

# Expected Behaviour
The item should be able to increase the player's hunger stat by 17 and should be deleted from inventory after 1 uses

# Creating item 
```java
public Sushi(int quantity) {
            super("Caviar", 17, 1, quantity, 40);
            this.setTexturePath(PATH);
            this.setDescription("This is Sushi");
    }
```

# Image of Sushi
<img src="https://github.com/user-attachments/assets/a68dd63d-0882-4062-ba1d-543862a29b85" width="250">