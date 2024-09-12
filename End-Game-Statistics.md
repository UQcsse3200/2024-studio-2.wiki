# Introduction
The game has a Statistics Tracking System, which works off of the [events](https://github.com/UQcsse3200/2024-studio-2/wiki/Event-System) system.

The system is made up of the `StatManager`, `StatSaveManager`, `StatDisplay` and `Stat` classes. The `StatManager` is a Component which is currently added to the Player entity. The `StatManager` allows the addition of multiple stats through json configs. These are loaded and saved using the `StatSaveManager`. 

Each stat has a statName that is used as the string for events listeners and a description that is used to display the stat information to the player. A stat currently holds one value, a type and an optional max value and provides a handler to update the value on an event being triggered.


# Usage
`Stat` has the following constructor
```java
    public Stat(String statName, String description, int current,  Integer max, Boolean hasMax, StatType type) {
        this.statName = statName;
        this.statDescription = description;
        this.current = current;
        this.max = max;
        this.hasMax = hasMax;
        this.type = type;
    }

```
Stats can be instantiated by adding them to `assets/endgameStats.config` file :
```java
[
  {
    "statName": "AppleCollected",
    "statDescription": "Apples collected by player",
    "statCurrent": 0,
    "statHasMax": false,
    "statMax": null,
    "type": "ITEM"
  },
]
```
Stats are added using the `StatManager` component in the player factory
```java
    player.addComponent((new StatManager(player)));
```

# Saving and Loading
Stats are Initialised through the StatSaveManager
```java
    private static final String CONFIG_PATH = "configs/endgameStats.json";
    private static final String SAVE_PATH = "saves/endgameStats.json";

    // Initialise from config
    FileHandle configFile = Gdx.files.local(CONFIG_PATH);
    Array<Stat> configStats = json.fromJson(Array.class, Stat.class, configFile);

```
And loaded into or from saves
```java
    // Check if save file exists and is not empty
    FileHandle saveFile = Gdx.files.local(SAVE_PATH);
    if (!saveFile.exists() || saveFile.length() == 0) {
        // Copy config stats to save file
        saveFile.writeString(json.prettyPrint(configStats), false);
    } else {
        // Load stats from save
        stats = json.fromJson(Array.class, Stat.class, saveFile);

        // Ensure all config stats are in save stats
        for (Stat configStat : configStats) {
            if (!containsStat(stats, configStat.getStatName())) {
                stats.add(configStat);
            }
        }

        // Save the updated stats back to the save file
        saveFile.writeString(json.prettyPrint(stats), false);
    }
They are saved to `assets/saves/endgameStats.json`. These stats are used for tracking until the file is manually reset.
```java
[
{
	class: com.csse3200.game.components.stats.Stat
	statName: AppleCollected
	statDescription: Apples collected by player
	statCurrent: 5
	statMax: null
	statHasMax: false
	type: ITEM
}
]
```

# Event Handling
## Event Service Integration
The `StatManager` integrates with the EventService by registering event listeners for each stat using its statName. When an event with the matching name is triggered, `incrementStat` is invoked, modifying the corresponding stat based on the provided operation.

Stats are managed within the StatManager. Firstly they are setup and a listener is registered for now only tracking item collection
```java
    void setupStats() {
        // Event for defeating an enemy
        player.getEvents().addListener("addItem", this::handleCollection);
        for (Stat stat : stats) {
            subscribeToStatEvents(stat);
        }
    }
```
Then a listener is added for the stat name which is made up of 'item.getName()' + "Collected"
```java
    private void subscribeToStatEvents(Stat  stat) {
        player.getEvents().addListener(stat.getStatName(), () -> this.incrementStat(stat.getStatName(), "add", 1));
    }

```
If an "addItem" event is triggered handle the collection of an item by triggering the subscribeToStatEvents listener
```java
    void handleCollection(AbstractItem item){
        player.getEvents().trigger(item.getName() + "Collected");
    }
```

# Stat Display 
Stats are displayed at the end of the game, following the defeat of the final Kangaroo Boss. This is achieved within the `StatDisplay` class using the GDXLib table ui system.

<img width="1392" alt="Screen Shot 2024-09-12 at 9 11 10 am" src="https://github.com/user-attachments/assets/a555a484-132d-4246-96ab-000e5b5df825">

## Logging
`StatManager` uses logging to provide information when updating stats. This is for debugging and tracking operations during gameplay:
```java
logger.info("Updating {} with {} to {}", stat.getStatName(), operation, value);
```
If a stat does not exist, a log entry is generated:
```java
logger.info("stat not found in stats");
```

# Complete Methods for Accessing Stats

**package:** `com.csse3200.game.components`

- `Seeing getStatName()`: returns name of the Stat.
- `void getStatDescription()`: returns the description of the stat.
- `int getCurrent()`: returns the current stat value.
- `Integer getMax()`: if it exists, returns the max stat value.
- `boolean hasMax()`: returns true if the stat has a max value.
- `void setCurrent(int value)`: sets the current value of the stat by a value.
- `void addValue(int experience)`: adds a value to the current stat.
- `void subtractValue(int value)`: subtract a value from the current stat.
- `void update(String operation, int value)`: update the Stat based on the specified operation and value.
- `Stat.StatType getType()`: get the type of stat.

# Stat JSON read and write methods

- `public void write(JSON json)`: write values into json
- `public void read(JSON json)`: read values from json

Note: No stat can go below a value of 0.

# Testing Plan
## Unit Testing
Unit Tests are complete for all `Stat` functionality with good coverage. Currently unit testing is not completed for the `StatManager` as additional research on the use of Mock and jUnit is required.
## Integration Testing
Integration testing will ensure that all stats are accurately tracked and can be displayed appropriately. This will involve entities passing stat updates through the event handler and confirming that accurate results are obtained.
## Play Testing
Play testing will focus on the player experience and ensuring that the statistics tracking positively adds to the users sense of accomplishment and progression through the game.

# Improvements
More complex stats will be calculated for such as win percentages / item usages / steps taken / damage dealt / taken

Stat saves will need to be flushed and removed on game exit and new game start, only being saved when the game is loaded.

# UML
<img width="872" alt="Screenshot 2024-08-28 at 8 56 20 PM" src="https://github.com/user-attachments/assets/ada208e6-18bb-4259-abef-ca3b4475a53c">
