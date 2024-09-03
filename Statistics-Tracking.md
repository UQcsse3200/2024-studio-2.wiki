# Introduction
The game has a Statistics Tracking System, which works off of the [events](https://github.com/UQcsse3200/2024-studio-2/wiki/Event-System) system.

The system is made up of the `StatManager` and `Stat` classes. The `StatManager` is a Component which is currently added to the Player entity. The `StatManager` allows adding of multiple Stat. 

Each stat has a statName that is used as the string for events listeners and a description that is used to display the stat information to the player. A stat currently holds one value, with a second optional max value and provides a handler to update the value on an event being triggered.


# Usage
`Stat` currently has two constructors, usage depends on if there is a max value for the stat
```java
    
    //This will display as ("{}: {}", description, current) in the stat display screen
    public Stat(String statName, String description) {
        this.statName = statName;
        this.description = description;
        this.hasMax = false;
        this.current = 0;
    }

    //This will display as ("{}: {} / {}", description, current, max) in the stat display screen
    public Stat(String statName, String description, int max) {
        this.statName = statName;
        this.description = description;
        this.max = max;
        this.hasMax = true;
        this.current = 0;
    }
```
Stats can be instantiated by:
```java
    stat = new Stat("Tracking", "Stats are being tracked");
    //or
    stat = new Stat("Tracking", "Stats are being tracked", 10);
    
    // This can be done in the PlayerConfig class if needed
```

And added to the `statManager` component in the player factory
```java
  
    player.getComponent(StatManager.class).addStat(stat);

```
`statManager` will place stat in a hashmap and register its listener with the global event service
```java
    public void addStat(Stat stat) {
        stats.put(stat.getStatName(), stat);
        eventService.globalEventHandler.addListener(stat.getStatName(), this::updateStat);
    }
```

To update the `stat` call
```java
    // Arguments are (String statName, String operation, int value)
    // currently "set", "add" amd "subtract" are valid operator strings
    entity.getEvents().trigger("Tracking", "set",  1);
    entity.getEvents().trigger("Tracking", "subtract",  1);
    entity.getEvents().trigger("Tracking", "add",  1);
```

# Event Handling
## Event Service Integration
The `StatManager` integrates with the EventService by registering event listeners for each stat using its statName. When an event with the matching name is triggered, updateStat is invoked, modifying the corresponding stat based on the provided operation.

```java
eventService.globalEventHandler.addListener(stat.getStatName(), this::updateStat);
```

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

- `int getHealth()`: returns health of Entity.
- `void setHealth(int health)`: sets the health of Entity.
- `void addHealth(int health)`: adds health to Entity.
- `int getDefense()`: returns defense of Entity.
- `void setDefense(int defense)`: sets the defense of Entity.
- `void addDefense(int defense)`: adds Defense to Entity.
- `int getSpeed()`: gets the speed of Entity.
- `void setSpeed(int speed)`: sets the speed of Entity.
- `void addSpeed(int speed)`: adds speed to Entity.
- `int getExperience()`: gets the experience of Entity.
- `void setExperience(int experience)`: sets the experience of entity.
- `void addExperience(int experience)`: adds experience to Entity.
- `int getStrength()`: gets the strength of Entity.
- `void setStrength(int attack)`: sets the strength of Entity.
- `void addStrength(int strength)`: adds strength to Entity.

Note: none of these values can go below 0, and health, hunger and experience all have an upper bounds


# Testing Plan
## Unit Testing
Unit Tests are complete for all `Stat` functionality with good coverage. Currently unit testing is not completed for the `StatManager` as additional research on the use of Mock and jUnit is required.
## Integration Testing
Integration testing will ensure that all stats are accurately tracked and can be displayed appropriately. This will involve entities passing stat updates through the event handler and confirming that accurate results are obtained.
## Play Testing
Play testing will focus on the player experience and ensuring that the statistics tracking positively adds to the users sense of accomplishment and progression through the game.

# Expanding the System
The player will be able to pull up an overlay to see their stats. On completion of a boss battle, final stats will be shown.

As a component this system can be added to any entity, once Player stat tracking is fully implemented we can look to track other entities as required.

# UML
<img width="872" alt="Screenshot 2024-08-28 at 8 56 20 PM" src="https://github.com/user-attachments/assets/ada208e6-18bb-4259-abef-ca3b4475a53c">
