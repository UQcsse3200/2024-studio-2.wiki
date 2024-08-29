# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Loading Screen. The Main Menu Screen is the starting screen. When you click "Start", it will navigate you to the Loading Screen prior to the Main Game Screen. The Setting Screen is now a pop-up window instead of a new screen.

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/c2f88416b6713d2c7059dcdafedd404cd2576a60/assets/wiki/Screens.png" width="1000">
</p>

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!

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