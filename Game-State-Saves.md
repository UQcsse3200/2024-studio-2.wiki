# Introduction

The game will make use of saving and loading for various features, including settings, stats, progression and inventory. This data will be stored in data structs in GameState, and saving and loading will be handled by SaveHandler.


## Key Components
* [**GameState**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/GameState.java) - Contains all non run-shared save file data structs as members.
* [**Achievements**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/Achievements.java) - Contains all run-shared save file data structs as members.
* [**SaveHandler**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/SaveHandler.java) - Handles saving and loading of GameState as JSON files.

# Usage

Add your data struct as a static field in GameState/Achievements and instantiate it:
``` Java
public class GameState {
    public static EnvironmentVariables env = new EnvironmentVariables();
}
```

To save all fields in GameState:
``` Java
  SaveHandler.save(GameState.class, "saves");
```
Save files are currently saved to "<projectlocaldir>/assets/", consistent with the libgdx local file default.

To load all fields in GameState:
``` Java
  SaveHandler.load(GameState.class, "saves");
```

To clear saves:
``` Java
  SaveHandler.delete(GameState.class, "saves");
```
![save](https://github.com/user-attachments/assets/1d1c74a1-a662-4e9a-bf53-d682c7c92a76)
