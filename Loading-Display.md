# LoadingDisplay

## Overview

The `LoadingDisplay` class is a UI component responsible for displaying the loading screen. It shows a progress bar along with dynamic loading messages that change at intervals. The class ensures that the player is informed of the game's loading progress with entertaining messages and visuals.

## Purpose

The `LoadingDisplay` is responsible for:

- Displaying a progress bar that shows the loading progress of the game.
- Displaying dynamic and humorous loading messages at regular intervals.
- Managing the transition once loading is complete by providing a method to check if loading has finished.

## Structure

### Constructor

The constructor initializes the `LoadingDisplay` by setting up the progress bar and loading message. A random message is selected from a predefined list of loading messages, and the progress bar is initialized to 0.

```java
public LoadingDisplay() {
    progressBar = new ProgressBar(0, 1, 0.01f, false, skin);
    progressBar.setValue(0);
    elapsedTime = 0;
    currentMessageIndex = (int) (Math.random() * loadingMessages.length);
    currentMessage = loadingMessages[currentMessageIndex];
}

## Methods 

### create()

This method sets up the UI by adding actors to the stage, including the progress bar and loading message label.

```java
@Override
public void create() {
    super.create();
    addActors();
}
```

### addActors()

This private method creates a table for the layout, adds the loading message label, and the progress bar to the stage.

```java
private void addActors() {
    table = new Table();
    table.setFillParent(true);

    loadingLabel = new Label(currentMessage, skin);

    table.add(loadingLabel).expandX().padTop(50);
    table.row();
    table.add(progressBar).width(300).padTop(20);

    stage.addActor(table);
}
```

### isLoadingFinished()

Checks if the loading process is complete by verifying whether the progress bar has reached its maximum value.

```java
public boolean isLoadingFinished() {
    return progressBar.getValue() >= 1;
}
```

### update()

This method updates the progress bar based on the elapsed time and the loading progress of the resources. It also changes the loading message at regular intervals (MESSAGE_INTERVAL).

```java 
@Override
public void update() {
    super.update();
    float deltaTime = Gdx.graphics.getDeltaTime();
    elapsedTime += deltaTime;
    messageElapsedTime += deltaTime;

    if (messageElapsedTime >= MESSAGE_INTERVAL) {
        int newMessageIndex;
        do {
            newMessageIndex = (int) (Math.random() * loadingMessages.length);
        } while (newMessageIndex == currentMessageIndex);

        currentMessageIndex = newMessageIndex;
        currentMessage = loadingMessages[currentMessageIndex];
        loadingLabel.setText(currentMessage);
        messageElapsedTime = 0;
    }

    float progress = Math.min(elapsedTime / LOADING_DURATION, ServiceLocator.getResourceService().getProgress() / 100f);
    progressBar.setValue(progress);
}
```

### draw(SpriteBatch batch)

The draw() method is overridden but left empty because the drawing is handled by the stage.

```java
@Override
public void draw(SpriteBatch batch) {
    // draw is handled by the stage
}
```

### getZIndex()

Returns the z-index of the loading display, which controls the rendering order.

```java
@Override
public float getZIndex() {
    return Z_INDEX;
}
```

### dispose()

Disposes of the table and other resources when the loading display is no longer needed.

```java
@Override
public void dispose() {
    table.clear();
    super.dispose();
}
```

## Dependencies
The LoadingDisplay class depends on:

- ProgressBar: Displays the progress of the game's loading.
- Label: Displays the dynamic loading messages.
- ServiceLocator: Provides access to services like the resource manager to get the current loading progress.

## Usage 
To use LoadingDisplay, instantiate it and add it to a UI component. The update() method must be called regularly to refresh the progress bar and update the loading messages.

```java
LoadingDisplay loadingDisplay = new LoadingDisplay();
loadingDisplay.create();

// In your game loop:
loadingDisplay.update();
if (loadingDisplay.isLoadingFinished()) {
    // Switch to main game screen
}
```

## UML 
<img width="1021" alt="image" src="https://github.com/user-attachments/assets/7904378c-da06-42bc-a025-30be9e2f3bb7">


[Back](https://github.com/UQcsse3200/2024-studio-2/wiki)


