

# `CombatButtonDisplay` Class Documentation

## Overview
The `CombatButtonDisplay` class is responsible for rendering and managing interactive combat buttons (`Attack`, `Guard`, `Sleep`, and `Items`) on the screen during combat in the game as well as storing the hints to the user about combat action when hovering over buttons. It extends the `UIComponent` class and integrates buttons into the game stage, handles events associated with combat actions, and controls visibility based on the game’s dialogue box status. It also provides functionality to handle the end of combat and deactivating the buttons during dialogues.

## Key Features
- **Button Display**: Renders and positions combat buttons on the screen (Attack, Guard, Sleep, Items).
- **Event Listeners**: Triggers events for each button, allowing them to interact with other game systems (e.g., triggering combat actions and providing hint dialogue box when hovering over buttons).
- **Dialogue Integration**: Monitors the visibility of the dialogue box and hides or re-displays buttons accordingly.
- **End Combat Handling**: Displays dialogue at the end of combat and provides logic for transitioning after combat ends.
- **Customizable Button Layout**: Buttons can be resized, positioned, and styled.
- **Combat Hints On Hover**: When hovering over the buttons the user is provided with information in a Label in the same format as [`DialogueBoxes`](https://github.com/UQcsse3200/2024-studio-2/wiki/Implementing-a-Flexible-Popup-Dialog-System-for-Enhanced-User-Interaction) to provide continuity with the rest of the game.

## Classes Used
- **`UIComponent`**: Base class for UI components.
- **`TextButton`**: Represents the buttons (`Attack`, `Guard`, `Sleep`, and `Items`).
- **`Table`**: Manages the layout of buttons on the screen.
- **`ChangeListener`**: Monitors button clicks and dialogue visibility changes.
- **`ServiceLocator`**: Used to access services like the `DialogueBoxService`.
- **`Screen`**: Represents the game screen where the buttons are displayed.
- **`Entity`**: The entity representing the combat player or enemy.

## Example Usage

```java
// Create a new CombatButtonDisplay instance
Screen gameScreen = ...; // Your current game screen
ServiceContainer serviceContainer = ...; // Your game's service container
CombatButtonDisplay combatButtonDisplay = new CombatButtonDisplay(gameScreen, serviceContainer);

// Initialize the combat button display
combatButtonDisplay.create();

// Hide buttons during specific events
combatButtonDisplay.hideButtons();

// Display end-of-combat dialogue
combatButtonDisplay.displayEndCombatDialogue(enemyEntity, winStatus);
```
For changing the text to the combat hints for a button or adding a button to include the combat hints you would add a new input listener and set the combat hint text via `setTextForCombatHint` method.
```java
        GuardButton.addListener(
                new InputListener() {
            // Brings up the combat hint when the user hovers over guard button
            @Override
            public boolean mouseMoved(InputEvent event, float x, float y) {
                setTextForCombatHint("Reduces damage of the next attack but drains stamina!");
                return true;
            }
            // hides the combat hint when the user is no longer hovering over the guard button
            @Override
            public void exit(InputEvent event, float x, float y, int pointer, Actor fromActor) {
                hoverTextTable.setVisible(false);  // Hide the hover text when not hovering
                backgroundImage.setVisible(false);
            }
        });
```

## Implementation Details

### Combat Button Initialization
The class initializes four buttons (`Attack`, `Guard`, `Sleep`, `Items`) in the `addActors()` method. Each button has an associated `ChangeListener`, which triggers corresponding events (e.g., `Attack`, `Guard`) when clicked and provides a combat hints dialogue box to provide the user information how each combat action when mouse hovering over button.

### Combat Dialogue Handling
The class listens for visibility changes in the dialogue box using `dialogueBoxListener`. When the dialogue box appears, the buttons are hidden; when it disappears, the buttons are restored.

### End Combat Logic
At the end of combat, based on whether the player won or lost, specific end combat dialogues are displayed using the `ServiceLocator.getDialogueBoxService()` and handled in `displayEndCombatDialogue()`.

### Z-Index and Draw Order
The `getZIndex()` method controls the layer of the UI component, ensuring that buttons appear at the correct position in the rendering order.

## Sequence Diagram
The sequence diagram illustrates the flow of events when a player clicks the attack button in a game. The player's action triggers an "Attack" event in the CombatButtonDisplay. This event is then passed to the CombatSystem, which initiates a dialogue if necessary. If a dialogue is present, it is made visible, and the combat buttons are hidden. Once the dialogue ends, the CombatSystem displays an end-combat dialogue, and finally, triggers an "End Combat" event.
![image](https://github.com/user-attachments/assets/57fdbdf7-7788-4b74-9e1f-67b20bdac4e8)

## Class Diagram
The CombatButtonDisplay class represents a user interface component that displays and manages combat buttons. It contains a table, screen, ServiceContainer, TextButton instances for attack, guard, sleep, and items, and a ChangeListener for dialogue box events. The class provides methods to create and add actors, hide buttons, display end-combat dialogues, change actor states, and dispose of the component. It inherits from UIComponent, indicating its role as a user interface element. The class also has dependencies on TextButton, Table, Screen, ServiceContainer, and Entity classes, suggesting their involvement in the component's functionality.
![image](https://github.com/user-attachments/assets/8dc161da-6a66-418e-9187-7dcb5379e6cd)

