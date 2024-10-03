The `AnimalRouletteDisplay` class represents the user interface for selecting land animals in the game. This class extends the `AnimalRouletteDisplay` and provides specific information about land/air/water animals, such as the background image and the animals available for selection.

## Class Declaration

```java
public class LandAnimalSelectionDisplay extends AnimalRouletteDisplay
```
## Constructor

```java 
protected AnimalRouletteDisplay createDisplay(Stage stage, Skin skin) {
        return new LandAnimalSelectionDisplay(stage, skin);
}
```

This will initialize the land animal selection screen with the provided stage and skin.

### Parameters:

`stage`: The stage where the screen will be displayed

`skin` : The UI skin for styling the components

## Methods

```protected String getBackgroundImagePath()```

Overrides the getBackgroundImagePath() method from the AnimalRoulettteDisplay class to return the path of the background image specific to the animal kingdom.

### Returns:

```String``` - the file path for the land/water/air animal background image which returns the provided Background Image

```protected String[] getAnimalImagePaths()```

Overrides the getAnimalImagePaths() method from AnimalRoulette to provide the image paths for the animals available for selection in the current kingdom.

### Returns:

String[] - an array of file paths for land animal images.
The current land/air/water animals 

## Inherited Methods from AnimalRouletteDisplay

This class inherits the common functionality for selection screens from AnimalSelectionDisplay. This includes rendering, handling user inputs, and displaying animal options.




