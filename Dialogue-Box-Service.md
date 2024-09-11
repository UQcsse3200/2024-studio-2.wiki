## `DialogueBoxService` Class

The `DialogueBoxService` class manages the lifecycle and content of dialogue boxes in the game. IT SHOULD BE THE ONLY THING THAT CREATES A DIALOGUE BOX. It handles the creation, updating, and disposal of dialogue overlays, ensuring that they display the correct hint text to the player.

Avoid removing or deleting this service as it causes lag between game screens as it loads its assets in the background. Hence the implementation as a service as multiple things will be using the dialogue box at all points of the game. It requires a valid stage that is not null to initialise properly without lag on the first interaction. 

### Constructors

- **`DialogueBoxService(Stage stage)`**: Initializes a new `DialogueBoxService` with the given `Stage`. Creates a new `DialogueBox` overlay and sets the `hints` array to `null`.

### Methods

- **`public String[][] getHints()`**: Retrieves a copy of the `hints` array used in the current chat overlay. This method ensures that the original hints array cannot be modified from outside the class.

- **`public DialogueBox getCurrentOverlay()`**: Returns the current dialogue box overlay. The overlay may be `null` if no overlay is active.

- **`public void disposeCurrentOverlay()`**: Disposes of the current dialogue box overlay if it exists. This method sets `currentOverlay` to `null` and logs the disposal.

- **`public void hideCurrentOverlay()`**: Hides the current dialogue box overlay if it exists. This method sets the `hints` array to `null`.

- **`public void updateText(String[][] text)`**: Updates the text displayed in the current dialogue box overlay. If no overlay exists, a new `DialogueBox` is created with the provided hints.

- **`public void updateText(String[] text)`**: Same as the one above, except it is method overloaded with the String[] this time

### Usage

This service is used to manage and update dialogue boxes in the game. It ensures that the dialogue boxes display the correct hints to the player and handles the lifecycle of these overlays.

### Example

```java
Stage stage = new Stage();
DialogueBoxService dialogueBoxService = new DialogueBoxService(stage);
dialogueBoxService.updateText(new String[][]{{"Hello, player!", "Welcome to the game!"}});
```

This example creates a new `DialogueBoxService`, updates the dialogue box with new text, and displays it to the player.

### Testing 
[Dialogue Box Service & Dialogue Box Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box-Service-Testing)