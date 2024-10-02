# Main Menu Custom Cursor

## Overview
The custom cursor in the main menu enhances user interaction by replacing the default system cursor with a unique, game-specific cursor design. This feature is implemented to improve the game's visual consistency and deliver a more immersive user experience.

## Features
- **Custom Cursor Image**: Replaces the default cursor with a custom image.
- **Cursor Interactivity**: Fully functional and responsive to user input in all menu screens.
- **Dynamic Appearance**: The custom cursor can change appearance dynamically based on user actions or game states (optional future enhancement).


## Implementation
public void initializeMainMenu() {
    // Load the custom cursor
    Image cursorImage = new Image("path/to/cursor.png");
    Cursor customCursor = new ImageCursor(cursorImage);

    // Apply the custom cursor to the scene
    scene.setCursor(customCursor);

    // Add hover effects for UI buttons
    playButton.setOnMouseEntered(event -> scene.setCursor(new ImageCursor(new Image("path/to/hover-cursor.png"))));
    playButton.setOnMouseExited(event -> scene.setCursor(customCursor));

