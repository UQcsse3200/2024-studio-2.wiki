# **Overview/Description** 
The Loading Display is a critical user interface element during the transition between game screen, particularly when loading game resources or levels. It provides players with a visual indication of the game's progress.

# Features:
Progress Bar: A progress bar visually presents the loading resource status. It gradually fills up as resources of next screen are loaded, giving player a clear indication of how much time remains before the game is ready.
# Implementation:
We firstly initialize the Progress Bar with start value and min value at 0, maximum value at 1 with step size = 0.01f
``` Java
public LoadingDisplay() {
    progress = 0;
    progressBar = new ProgressBar(0, 1, 0.01f, false, skin);
    progressBar.setValue(0);
}
```
Then creating label and positioning the progress bar:
``` Java
private void addActors() {
    table = new Table();
    table.setFillParent(true);

    loadingLabel = new Label("Loading...", skin);

    table.add(loadingLabel).expandX().padTop(50);
    table.row();
    table.add(progressBar).width(300).padTop(20);

    stage.addActor(table);
}
```
# Testing 
### Test Cases


[Test cases for loading display](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing:-Loading-Display)


