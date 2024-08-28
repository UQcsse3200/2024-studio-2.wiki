# Overview
The SettingsMenuDisplay class is a crucial part of the game's UI that allows players to adjust various game settings such as audio levels, screen resolution, fullscreen mode, and FPS cap. It is built using libGDX's Scene2D framework and integrates seamlessly with the overall game architecture through the ServiceLocator.



## Key Components
- `UserSettings`: Contains functionality for loading, storing, and applying settings.
- `SettingsMenuDisplay`: Logic for the Settings screen, which shows how to work with UserSettings.

Key Components
Settings UI Elements

Audio and Sound Sliders: Sliders for adjusting the overall audio and sound effects levels.
FPS Cap TextField: A text field for setting the desired frames-per-second (FPS) cap.
Fullscreen Checkbox: A checkbox to toggle fullscreen mode.
Resolution Dropdown: A SelectBox for selecting from available screen resolutions.
Code Example: Creating UI Components

```
Label audioScaleLabel = new Label("Audio:", skin);
Slider audioScaleSlider = new Slider(0, 100, 1, false, skin);
audioScaleSlider.setValue(settings.audioScale);

Label fpsLabel = new Label("FPS Cap:", skin);
TextField fpsText = new TextField(Integer.toString(settings.fps), skin);

CheckBox fullScreenCheck = new CheckBox("", skin);
fullScreenCheck.setChecked(settings.fullscreen);

Label displayModeLabel = new Label("Resolution:", skin);
SelectBox<StringDecorator<DisplayMode>> displayModeSelect = new SelectBox<>(skin);
displayModeSelect.setItems(getDisplayModes(Gdx.graphics.getMonitor()));
Buttons
```

### UserSettings Integration

The settings menu retrieves and saves settings using the UserSettings class. This ensures that any changes persist across game sessions and are consistently applied throughout the game.
Code Example: Applying Changes to UserSettings
```
public void applyChanges() {
    UserSettings.Settings settings = UserSettings.get();

    Integer fpsVal = parseOrNull(fpsText.getText());
    if (fpsVal != null) {
        settings.fps = fpsVal;
    }
    settings.fullscreen = fullScreenCheck.isChecked();
    settings.audioScale = audioScaleSlider.getValue();
    settings.soundScale = soundScaleSlider.getValue();
    settings.displayMode = new UserSettings.DisplaySettings(displayModeSelect.getSelected().object);

    UserSettings.set(settings, true);
}
```
## Common Questions
**I changed my resolution and now I can't see the game! How do I get back?**

You can manually modify your settings file. This is stored in your **home directory** under `DECO2800Game/settings.json`.
On Windows, this would likely be `C:/Users/[username]/DECO2800Game/settings.json`.
You can manually make changes in the file, or delete it to revert to default settings.

**The game runs too slow on my computer, what should I do?**

The purpose of the settings menu is to let you adjust your graphics to keep the game running smoothly. Try:
- Lowering the FPS cap to 30. This controls how fast the game tries to run.
- Lowering your resolution (if running in fullscreen).
