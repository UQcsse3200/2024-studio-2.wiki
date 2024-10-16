# Usage
Milk is a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, effect, and item code of this specific item. 

# Expected Behaviour
The item should be able to increase the player's hunger stat by 16 and should be deleted from inventory after 1 uses

# Creating item 
```java
public Milk(int quantity) {
            super("Milk", 16, 1, quantity, 20);
            this.setTexturePath(PATH);
            this.setDescription("This is milk");
    }
```

# Image of Milk
<img src="https://github.com/user-attachments/assets/0a3b35c7-d65d-4758-8131-3117b6272435" width="500">