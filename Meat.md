# Usage
Meat is a subclass of the [Food](Food) class. This item provides values for the quantity, limit, texture, name, and item code of this specific item.
The effects of meat are higher than those smaller foods such as [Carrot](Carrot) and [Apple](Apple) however still less than (Candy)[Candy] effects

# Creating item 
```java
public Meat(Texture foodTexture) {
        super("Carrot", 8, 10, 3, new FeedEffect(7));
        this.meatTexture = new Texture("foodTexture/meat.png");
    }
```

# Image of Meat
![image](https://github.com/user-attachments/assets/f78a20c8-e27d-4e46-afdf-7446f3410963)