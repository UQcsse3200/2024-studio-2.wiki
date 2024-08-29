# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Loading Screen. The Main Menu Screen is the starting screen. When you click "Start", it will navigate you to the Loading Screen prior to the Main Game Screen. The Setting Screen is now a pop-up window instead of a new screen.

<p align="center">
<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/assets/wiki/Screens.png" width="1000">
</p>

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!

Upon winning or losing the game the user is switched to a game over screen. This is an adaptation of the Main Menu screen which allows the user to exit, giving the game a win condition. The Game Over screen is split into game win or game lose depending on the outcome of combat.

<p display="flex" align="center" justify-content="center">
<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/GameOverWin.png" width="300">
<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/GameOverLose.png" width="300">
</p>

# Usage

## Add a new screen 
Create a new screen class, e.g. NewScreen.

``` Java
  public class NewScreen extends ScreenAdapter {
    ...
  }
```

Then, register the new screen in `GDXGame.java` by adding `NEW_SCREEN` to `ScreenType` and modifying `newScreen`:
``` Java
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen
``` Java
  private void switchScreen(GdxGame game, ScreenType screenType) {
    game.setScreen(screenType);
  }
```