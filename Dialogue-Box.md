IMPORTANT NODE: It is ideal to use the Dialogue Box Service in order to interact with the DialogueBox. This ensures less lag and that only 1 Dialogue Box may be present on the screen. 

# Overview
The `DialogueBox` class is used to create a chat overlay in the game, allowing for quest hints and messages to be displayed to the player. This class leverages LibGDX's Scene2D UI framework to create and manage the overlay, including text labels and navigation buttons. This is triggered when the player stops near a paused friendly NPC, the buttons allowing the player to switch back and forth between the contents of the message box at their own pace. The DialogueBox automatically resizes with the screen to ensure visually appealing and functional gameplay.

Keyboard inputs have also been designed to flick through messages, this is the left and right arrow keys. These have been implemented as InputComponents as documented in ([../wiki/Using-the-Input-System](https://github.com/UQcsse3200/2024-studio-2/wiki/Using-the-Input-System)). 

## Key Components 

- **Stage:** The `stage` object from LibGDX's Scene2D framework where all UI elements are added and rendered.
- **Skin:** A `Skin` object that provides the visual style for UI components like labels and buttons.
- **Background Image:** A customizable image used as the background for the chat overlay. It is centered and scaled according to the specified dimensions.
- **Label:** A `Label` widget used to display the current hint or message. It is positioned dynamically based on the background image.
- **Forward and Backward Buttons:** Navigation buttons that allow the player to cycle through the available hints. These buttons are styled using custom images and are positioned relative to the label and background.
- **Option Buttons:** Navigation buttons that allow the player to choose the hint they wish to view. These buttons are styled using custom images and are positioned relative to the label and background.
- **Play Button:** Button that allows player to launch the minigame in certain situations. These buttons are styled using custom images and are positioned relative to the label and background.

**Package:** `com.csse3200.game.ui`
### Methods
- `void dialogueBoxInitialisation(boolean hide)`
- `Image createBackgroundImage()`
- `Label createLabel()`
- `void updateLabelPosition()`
- `TextButton createForwardButton()`
- `TextButton createBackwardButton()`
- `TextButton createPlayButton()`
- `TextButton createOptionButton(int index)`
- `TextButton.TextButtonStyle createButtonStyle()`
- `void addButtonListeners()`
- `String[][] getHints()`
- `int getCurrentHint()`
- `int getCurrentHintLine()`
- `Label getLabel()`
- `void handleForwardButtonClick()`
- `void handleBackwardButtonClick()`
- `void handleOptionButtonClick(int index)`
- `String minigameCheck(String text)`
- `String optionsCheck(String text)`
- `void hideDialogueBox()`
- `void showDialogueBox(String[][] hints)`
- `void dispose()`
- `TextButton getForwardButton()`
- `TextButton getBackwardButton()`
- `public void resizeElements()`

## Example Usage:
The ChatEntityService directly utilises the ChatOverlay class as multiple entities are sharing the class and will need to be required over multiple screens and places. A ChatOverlay is created with the specific hint you want to show broken up into parts stored as a String[][].

In the ChatEntityService a String[][] hint text is parsed through on its creation and to utilise the ChatOverlay all that is required is" 
```java
ChatOverlay currentOverlay = new ChatOverlay(hintText);
```

## Drawing Dialogue Boxes
### Buttons  
There are two states for a dialogue box button. The default state (left) and state when the player hovers their mouse over the button (right). 
![blue-button](https://raw.githubusercontent.com/UQcsse3200/2024-studio-2/dialogue-options-main/source/core/assets/images/blue-button.png)
![blue-b-hover](https://raw.githubusercontent.com/UQcsse3200/2024-studio-2/dialogue-options-main/source/core/assets/images/blue-b-hover.png)

The following is the default art style for a message box.
![blue-bar](https://raw.githubusercontent.com/UQcsse3200/2024-studio-2/dialogue-options-main/source/core/assets/images/blue-bar.png)

### Testing 
[Dialogue Box Service & Dialogue Box Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box-Service-Testing)