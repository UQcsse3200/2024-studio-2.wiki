# AnimalRouletteScreen

## Overview

The `AnimalRouletteScreen` (previously AnimalSelectionScreen) class is a custom screen in the game that handles the display and actions related to selecting animals. It is built using LibGDX and extends `ScreenAdapter`, providing methods to manage the screen's lifecycle, including rendering, resizing, and disposing of resources.

## Purpose

The `AnimalRouletteScreen` is responsible for:

- Displaying a selection of animals for the player to choose from.
- Handling user input for selecting an animal.
- Managing transitions between the roulette screen and other game screens.
- Utilizing the `AnimalRouletteDisplay` and `AnimalRouletteActions` components to separate UI logic from game logic.

## Structure

### Constructor

The constructor initializes the screen by setting up the `Stage`, loading the UI skin, and creates an instance of `AnimalRouletteActions`.

```java
public AnimalRouletteScreen1(GdxGame game) {
        this.game = game;
        stage = new Stage(new ScreenViewport());
        Gdx.input.setInputProcessor(stage);

        Skin skin = new Skin(Gdx.files.internal("flat-earth/skin/flat-earth-ui.json"));
        PopUpHelper dialogHelper = new PopUpHelper(skin, stage);

        display = createDisplay(stage, skin);
        actions = new AnimalRouletteActions1(display, dialogHelper, game);

        createUI(skin);

        actions.resetSelection();
    }
```

## Methods
### render(float delta): Clears the screen and renders the stage with the current delta time.
```java
public void render(float delta) {
    Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
    stage.act(Gdx.graphics.getDeltaTime());
    stage.draw();
}
```

---

### resize(int width, int height): Updates the stage's viewport size when the screen is resized.

The **`resize`** method is crucial for maintaining the user interface's responsiveness when the window or screen size changes. It updates the viewport of the stage to reflect the new dimensions, ensuring that all UI elements scale appropriately without distortion.

```java
@Override
public void resize(int width, int height) {
    stage.getViewport().update(width, height, true);
    updateButtonPositions();  // Dynamically update button positions based on new dimensions
}
```

**Functionality:**

- **Viewport Update**: The `stage.getViewport().update(width, height, true);` line updates the stage's viewport, allowing it to adapt to the new screen dimensions. The third parameter, set to `true`, ensures that the viewport maintains its aspect ratio.
  
- **Dynamic Button Positioning**: After updating the viewport, the **`updateButtonPositions()`** method is called to adjust the positions of the buttons dynamically. This ensures that buttons are consistently placed relative to the updated screen size.

**Usage:**
When the game window is resized, either by user action or changing the screen resolution, the **`resize`** method will be invoked automatically by the LibGDX framework, allowing for seamless transitions and an optimal user experience.

---
### dispose(): Disposes of the stage to free up resources.
```java
@Override
public void dispose() {
    stage.dispose();
}
```

## Dependencies

This screen relies on the following components:

- `AnimalRouletteDisplay`: Handles the UI elements and layout for the animal selection process.
- `AnimalRouletteActions`: Manages the interactions and game logic related to the animal selection.
- `DialogHelper`: Provides a helper class for managing dialog boxes on the screen.

## Usage

To use `AnimalRouletteScreen`, instantiate it by passing the `GdxGame` instance, and set it as the current screen in your game:

```java
GdxGame game = new GdxGame();
AnimalRouletteScreen selectionScreen = new AnimalRouletteScreen(game);
game.setScreen(selectionScreen);
```
Original Animal Screen: 
![Animal Selection Screen](https://github.com/user-attachments/assets/ca35c13f-2980-4109-a94b-00a06bb7b80e)


## Additions
The initial selection screen had all animals on the same page. This was updated to a roulette system with left and right buttons that would be selected to view each animal in the kingdom one by one.

Additional Animal Roulette Screens have also been made corresponding to each animal kingdom as well as buttons to access each kingdom on the animal roulette screens.

[AnimalRouletteDisplay-for-Land,-Water,-and-Air](https://github.com/UQcsse3200/2024-studio-2/wiki/AnimalRouletteDisplay-for-Land,-Water,-and-Air)

## Responsive Design Images

![Screenshot 2024-10-03 132159](https://github.com/user-attachments/assets/8e8222ad-1224-47a1-9e0c-76afd564bedb)
![Screenshot 2024-10-03 132214](https://github.com/user-attachments/assets/913d6aea-39bc-4d53-954b-3f5e5dbb06e6)
![Screenshot 2024-10-03 132142](https://github.com/user-attachments/assets/98d6cfbc-819d-4af7-be2f-87127dc1137d)



