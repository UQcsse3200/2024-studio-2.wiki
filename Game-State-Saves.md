# Introduction

The game will make use of saving and loading for various features, including settings, stats, progression and inventory. This data will be stored in data structs in GameState, and saving and loading will be handled by SaveHandler.


## Key Components
* [**GameState**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/GameState.java) - Contains all save file data structs as members.
* [**SaveHandler**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/SaveHandler.java) - Handles saving and loading of GameState as JSON files.

# Usage

Add your data struct as a static field in GameState and instantiate it:
``` Java
public class GameState {
    public static EnvironmentVariables env = new EnvironmentVariables();
}
```

To save all fields in GameState:
``` Java
  SaveHandler.save();
```
Save files are currently saved to "/<user>/CSSE3200/..", consistent with the settings file default.

To load all fields in GameState:
``` Java
  SaveHandler.loadAll();
```

To clear saves:
``` Java
  SaveHandler.clearAll();
```