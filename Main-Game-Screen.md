# Overview

MainGameScreen is the primary game screen for the main game in the project. It extends the ScreenAdapter class from LibGDX and integrates various components, services, and entities to manage the main game environment.
This wiki page provides an in-depth explanation of the MainGameScreen class, its responsibilities, and its interactions with other components in the game.

## Class Definition


```
public class MainGameScreen extends ScreenAdapter {
    // Class content here
}
```

## Key Components
* Logger (logger): Used to log different levels of information, such as debug, info, and trace, for monitoring and debugging purposes.
* Textures (mainGameTextures): Array of file paths for textures used in the main game.
* Camera Position (CAMERA_POSITION): The initial position of the camera in the game world.
* Game Reference (game): A reference to the main game instance (GdxGame).
* Renderer (renderer): Manages the rendering of game elements.
* Physics Engine (physicsEngine): Handles the physics simulation for the game.

## Constructor

```
public MainGameScreen(GdxGame game) {
    // Constructor content here
}
```

The constructor initializes the main game screen, setting up essential services, loading assets, creating the user interface (UI), and setting up the game area.

## Services Initialization

* Game Time: Registered to manage time-based events in the game.
* Physics Service: Handles physics-related computations.
* Input Service: Manages input handling.
* Resource Service: Responsible for loading and unloading game assets.
* Entity Service: Manages game entities.
* Render Service: Handles rendering tasks, including managing the game's stage.


## Entity Setup

* Renderer: Initialized using RenderFactory to handle the game's rendering pipeline. The camera is positioned at CAMERA_POSITION.
* Terrain and Game Area: The ForestGameArea is created using a TerrainFactory, which sets up the game's terrain and environment.

## Methods
render(float delta)
```
@Override
public void render(float delta) {
    // Method content here
}
// Updates the physics engine and entities.
// Renders the game screen.
```
resize(int width, int height)
```
@Override
public void resize(int width, int height) {
    // Method content here
} 
// Adjusts the renderer to the new screen dimensions.
// Logs the new width and height.
```

pause()
```
@Override
public void pause() {
    // Method content here
}
// Pauses the game and logs this action.
```

resume()
```
@Override
public void resume() {
    // Method content here
}
// Resumes the game and logs this action.
```

dispose()
```
@Override
public void dispose() {
    // Method content here
}
// Disposes of the screen and all associated resources.
// Clears all services registered with ServiceLocator.
```

loadAssets()
```
private void loadAssets() {
    // Method content here
}
// Loads textures and other assets required by the main game.
```

unloadAssets()
```
private void unloadAssets() {
    // Method content here
}
// Unloads textures and assets when they are no longer needed.
```

createUI()
```
private void createUI() {
    // Method content here
}
// Creates and sets up the game's UI.
// Registers the UI entity with the EntityService.
```

## Dependencies
The MainGameScreen class depends on various components, services, and libraries:
* LibGDX: For screen management, input handling, and rendering.
* ServiceLocator: For registering and accessing game services.
* Entities: For managing game entities and their components.
* ForestGameArea and TerrainFactory: For creating the game environment.

### UML
<img width="888" alt="Screenshot 2024-08-29 at 9 01 42 AM" src="https://github.com/user-attachments/assets/f129f848-113c-4677-bd43-de00c500b2c9">

### Example of Simple Storyboards

[3200 storyboards.pdf](https://github.com/user-attachments/files/16791791/3200.storyboards.pdf)


