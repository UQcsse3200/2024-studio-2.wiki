# ChatOverlay Class
The ChatOverlay class is used to create a chat overlay in the game, allowing for quest hints and messages to be displayed to the player. This class leverages LibGDX's Scene2D UI framework to create and manage the overlay, including text labels and navigation buttons. This is triggered when the player stops near a paused friendly NPC, the buttons allowing the player to switch back and forth between the contents of the message box at their own pace. 

## Key Components 

- **Stage:** The `stage` object from LibGDX's Scene2D framework where all UI elements are added and rendered.
- **Skin:** A `Skin` object that provides the visual style for UI components like labels and buttons.
- **Background Image:** A customizable image used as the background for the chat overlay. It is centered and scaled according to the specified dimensions.
- **Label:** A `Label` widget used to display the current hint or message. It is positioned dynamically based on the background image.
- **Forward and Backward Buttons:** Navigation buttons that allow the player to cycle through the available hints. These buttons are styled using custom images and are positioned relative to the label and background.

### Methods
- `void createBackgroundImage(String backgroundPath, float desiredHeight)`
- `void createButtons(float labelX, float labelY, float newWidth)`
- `void handleForwardButtonClick()`
- `void handleBackwardButtonClick()`
- `void dispose()`

## Example Usage: Cow
A ChatOverlay is created with two hints in the CowConfig, for the Cow NPC. The player can navigate through these hints using the forward and backward buttons. 
```java
public CowConfig() {
        this.hints = Map.of(
                0, new String[]{"Welcome to Animal Kingdom!", "I am Charlie the Cow."},
                1, new String[]{"This is cow specific hint 2.", "We hope you're having fun"}
        );;
```

The class is then used in the PauseTask, so that the dialogue box will appear when the player has stopped near a paused NPC.
```java
protected void createChatOverlay() {
        if (this.hint == null) {
            BaseEntityConfig config = this.config;
            String[] hintText = config.getStringHintLevel();
            String name = ((BaseEntityConfig) this.config).getAnimalName();
            hint = new ChatOverlay(hintText);
        }
    }
```

## Drawing Dialogue Boxes
### Buttons  
There are two states for a dialogue box button. The default state (left) and state when the player hovers their mouse over the button (right). 
![blue-button](https://github.com/user-attachments/assets/9c0e4598-32f4-4c37-9105-919a0436e461)
![blue-b-hover](https://github.com/user-attachments/assets/451d246c-bf4d-45c1-8fa4-89babb4cc03e)

The following is the default art style for a message box.
![blue-bar copy](https://github.com/user-attachments/assets/e447d146-731f-4a81-9f70-74baa947a46b)

- npc specific boxes (for future)
## Testing
* **Creation:** Ensure the ChatOverlay is created properly with correct label texts, components and positioning.
* **Navigation:** Verify that the forward and backward buttons cycle through the messages as expected.
* **Integration:** Ensure the ChatOverlay integrates correctly with other classes like PauseTask.
* **Memory Cleanup:** Confirm that the dispose method correctly cleans up all resources to prevent memory leaks.