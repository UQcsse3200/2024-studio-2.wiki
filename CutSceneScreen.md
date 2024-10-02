
# CutSceneScreen

## Overview

The **`CutSceneScreen`** class represents a screen in the game that displays a cutscene before transitioning to the next game state. It is built using LibGDX and extends **`ScreenAdapter`**, providing methods for managing the screen's lifecycle, including rendering, resizing, and disposing of resources.

## Purpose

The **`CutSceneScreen`** is responsible for:

- Displaying a visual cutscene to enhance storytelling within the game.
- Handling user input to navigate to the next game state.
- Managing assets and UI components relevant to the cutscene.
- Utilizing services such as **`RenderService`**, **`EntityService`**, and **`ResourceService`** for rendering graphics and managing game entities.

## Structure

### Constructor

The constructor initializes the screen by setting up the required services, loading assets, creating the cutscene, and establishing user input handling.

```java
public CutSceneScreen(GdxGame game) {
    this.game = game;
    this.spriteBatch = new SpriteBatch();
    this.stage = new Stage();
    this.renderService = new RenderService();
    this.entityService = new EntityService();
    this.resourceService = new ResourceService();
    renderService.setStage(stage);

    loadAssets();
    createCutScene();
    createContinueButton();

    Gdx.input.setInputProcessor(stage);
}
```

## Methods

### render(float delta)

The **`render`** method clears the screen and renders the cutscene along with any UI elements. It updates entities and draws the cutscene texture and stage.

```java
@Override
public void render(float delta) {
    entityService.update();
    spriteBatch.begin();
    renderService.render(spriteBatch);
    spriteBatch.draw(cutSceneTexture, 0, 0, Gdx.graphics.getWidth(), Gdx.graphics.getHeight());
    spriteBatch.end();
    stage.act(delta);
    stage.draw();
}
```

### resize(int width, int height)

The **`resize`** method updates the viewport size of the stage when the screen is resized. This is essential for ensuring that the UI elements remain correctly positioned and scaled according to the new screen dimensions.

```java
@Override
public void resize(int width, int height) {
    renderService.getStage().getViewport().update(width, height, true);
}
```

**Functionality:**

- **Viewport Update**: The `renderService.getStage().getViewport().update(width, height, true);` line updates the viewport to adapt to the new screen size, ensuring that the rendering maintains the correct aspect ratio.
  
**Usage**: This method is automatically called by the LibGDX framework when the screen or window is resized, allowing for responsive design.

### dispose()

The **`dispose`** method frees up resources used by the screen, including services and textures.

```java
@Override
public void dispose() {
    renderService.dispose();
    entityService.dispose();
    resourceService.loadAll();
    spriteBatch.dispose();
    stage.dispose();
    cutSceneTexture.dispose();
}
```

## Dependencies

This screen relies on the following components:

- **`RenderService`**: Manages the rendering of graphics and UI elements.
- **`EntityService`**: Handles the game entities and their updates.
- **`ResourceService`**: Responsible for loading and managing game assets.
- **`Skin`**: Defines the appearance and style of UI components.

## Usage

To use the **`CutSceneScreen`**, instantiate it by passing the **`GdxGame`** instance, and set it as the current screen in your game:

```java
GdxGame game = new GdxGame();
CutSceneScreen cutSceneScreen = new CutSceneScreen(game);
game.setScreen(cutSceneScreen);
```

The **`CutSceneScreen`** class supports a **Continue** button, allowing players to navigate to the next screen in the game. The UI can be further enhanced with additional features such as animated transitions or more complex cutscene logic.

