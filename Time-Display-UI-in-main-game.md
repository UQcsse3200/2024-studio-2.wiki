# TimeDisplay Component
## Overview
The `TimeDisplay` component is a UI element that shows the current in-game time on the screen in a simple and user-friendly format. It integrates with the game's Day-Night Cycle to display the current hour based on the game's in-game time progression.

The time is shown in a "HH:00" format, where HH represents the hour of the in-game day (from 00:00 to 23:00). The label dynamically updates as the in-game time progresses.

### Key Features
#### Live Time Display: The TimeDisplay continuously updates and shows the current in-game hour, allowing players to see what time it is in the game's day-night cycle.
#### Positioning: The time label is displayed at the top-right corner of the screen, ensuring that it does not obstruct the player's view of the game world.
Scalable Font: The time label uses scalable fonts to make it more visible and easy to read during gameplay.

## Purpose
The main purpose of the `TimeDisplay` is to give players a visual representation of the in-game time, which is crucial for managing activities like scheduling events, day-night specific interactions, or time-sensitive quests. The component adds immersion to the game by aligning with the real-time day-night cycle that evolves as the game progresses.

# Methods
### create()
This method is responsible for initializing the TimeDisplay component by creating the time label and adding it to the stage. The time label is positioned at the top-right of the screen using a Table for layout management.

#### Example:
```java
@Override
public void create() {
    super.create();
    addActors();
}
```
### `addActors()`
This method sets up the layout for the time label using a Table. It positions the time label at the top-right of the screen with padding to ensure it doesn't interfere with other UI elements. The font size of the label is also scaled up for readability.

#### Example:
```java
private void addActors() {
    table = new Table();
    table.top().right();
    table.setFillParent(true);

    // Create the label to display time
    timeLabel = new Label("", skin);

    // Scale the font size of the label to make it bigger
    timeLabel.setFontScale(1.5f);

    // Add the time label to the table and adjust the padding
    table.add(timeLabel).padTop(5f).padRight(100f);

    stage.addActor(table);
}
```
### `draw(SpriteBatch batch)`
The `draw()` method is called continuously to update the displayed time. It retrieves the current time of day from the `DayNightCycle` system, calculates the corresponding hour, and updates the label with the current in-game time.

### Example:
```java
@Override
public void draw(SpriteBatch batch) {
    float timeOfDay = DayNightCycle.getTimeOfDay();
    int hour = (int) (timeOfDay * 24);
    String timeText = String.format("Time: %02d:00", hour);
    timeLabel.setText(timeText);
}
```
### `dispose()`
The `dispose()` method ensures that resources related to the `TimeDisplay` are properly released when they are no longer needed. It clears the UI table and performs necessary cleanup.

#### Example:
```java
@Override
public void dispose() {
    table.clear();
    super.dispose();
}
```
Integration with `DayNightCycle`
The TimeDisplay relies on the DayNightCycle system to retrieve the current in-game time. The method `DayNightCycle.getTimeOfDay()` returns a floating-point value between 0.0 and 1.0, where 0.0 represents midnight (00:00) and 1.0 represents the next midnight. This value is multiplied by 24 to compute the current hour, which is then displayed in the label.

##### DayNightCycle Example:
```java
float timeOfDay = DayNightCycle.getTimeOfDay();  // returns a value between 0.0 and 1.0
int hour = (int) (timeOfDay * 24);               // Calculate the current hour (0-23)
```
Usage
Instantiating and Adding to UI: To use the TimeDisplay component in the game, it needs to be instantiated and added to the stage.

Rendering and Updating: The TimeDisplay will automatically update itself each frame when the game's DayNightCycle changes.

Example Usage:
```java
TimeDisplay timeDisplay = new TimeDisplay();
timeDisplay.create();

// In the game loop:
timeDisplay.draw(spriteBatch);
```

Customization
Position: The time label can be repositioned by adjusting the table's layout. It is currently positioned at the top-right of the screen with a slight padding (padRight).

# Sequence diagram
![image](https://github.com/user-attachments/assets/38c4aa05-c88e-4fd5-8738-686f7bb4a449)
