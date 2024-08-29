# Introduction

The game will make use of saving and loading for various features, including settings, stats, progression and inventory. This data will be stored in data structs in GameState, and saving and loading will be handled by SaveHandler.


## Key Components
* [**GameState**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/GameState.java) - Contains all non run-shared save file data structs as members.
* [**Achievements**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/Achievements.java) - Contains all run-shared save file data structs as members.
* [**SaveHandler**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/SaveHandler.java) - Handles saving and loading of GameState as JSON files.
* [**SaveHandler**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/data/Quests.java) - Serializes quest data to and from JSON.
# Usage

Add your data struct as a static field in GameState/Achie
vements and instantiate it:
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

If data that you add is non-primitive (eg. ArrayList), you may need to manually serialize the class by implementing JSON.Serialize. Please see [here](https://libgdx.com/wiki/utils/reading-and-writing-json) for more information.

> <img width="699" alt="uml" src="https://github.com/user-attachments/assets/b538fc1c-beb9-445f-8f2c-f8c8f2b89ea3">
