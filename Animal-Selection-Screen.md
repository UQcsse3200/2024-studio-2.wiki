# AnimalSelectionScreen

## Overview

The `AnimalSelectionScreen` class is a custom screen in the game that handles the display and actions related to selecting animals. It is built using LibGDX and extends `ScreenAdapter`, providing methods to manage the screen's lifecycle, including rendering, resizing, and disposing of resources.

## Purpose

The `AnimalSelectionScreen` is responsible for:

- Displaying a selection of animals for the player to choose from.
- Handling user input for selecting an animal.
- Managing transitions between the selection screen and other game screens.
- Utilizing the `AnimalSelectionDisplay` and `AnimalSelectionActions` components to separate UI logic from game logic.

## Structure

### Constructor

The constructor initializes the screen by setting up the `Stage`, loading the UI skin, and creating instances of `AnimalSelectionDisplay` and `AnimalSelectionActions`.

```java
public AnimalSelectionScreen(GdxGame game) {
    stage = new Stage();
    Gdx.input.setInputProcessor(stage);

    Skin skin = new Skin(Gdx.files.internal("flat-earth/skin/flat-earth-ui.json"));
    

    display = new AnimalSelectionDisplay(stage, skin);
    actions = new AnimalSelectionActions(display, dialogHelper, game);  // Passed the game instance to actions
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
Certainly! Below is a detailed section for the **`resize(int width, int height)`** method in your **`AnimalSelectionScreen`** class, along with the code snippet. This section can be added to your existing documentation to elaborate on how screen resizing is handled.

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

- `AnimalSelectionDisplay`: Handles the UI elements and layout for the animal selection process.
- `AnimalSelectionActions`: Manages the interactions and game logic related to the animal selection.
- `DialogHelper`: Provides a helper class for managing dialog boxes on the screen.

## Usage

To use `AnimalSelectionScreen`, instantiate it by passing the `GdxGame` instance, and set it as the current screen in your game:

```java
GdxGame game = new GdxGame();
AnimalSelectionScreen selectionScreen = new AnimalSelectionScreen(game);
game.setScreen(selectionScreen);
```

![Animal Selection Screen](https://github.com/user-attachments/assets/ca35c13f-2980-4109-a94b-00a06bb7b80e)


## Additions 
For Sprint 2, new additions Animal Screen Kingdom have been made corresponding to the specific Land and Display :

[AnimalSelectionDisplay-for-Land,-Water,-and-Air](https://github.com/UQcsse3200/2024-studio-2/wiki/AnimalSelectionDisplay-for-Land,-Water,-and-Air)

## Responsive Design Images

### Before
![PHOTO-2024-09-11-09-04-26](https://github.com/user-attachments/assets/bce9aef8-84f5-49cf-88bf-55eddc06b190)

### After

![Screenshot 2024-10-03 at 2 21 22 AM](https://github.com/user-attachments/assets/f8c178b6-0dda-4498-80d8-4010ebbba5ae)



