### Toggle Fullscreen Button

**Description:**
The `toggleWindowBtn` is a button located at the top-right corner of the main menu UI. It allows the user to switch between full-screen and windowed modes in the game.

**Functionality:**
When the button is clicked, it checks if the game is currently in full-screen mode.
If the game is in full-screen mode, the button switches the display to a windowed mode with a resolution of 1200x750 pixels.
If the game is in windowed mode, the button switches the display to full-screen mode using the display's default resolution.

**Layout & Use Case:**
The text on the button updates based on the current mode:
**"+"** indicates the game is in windowed mode and can be maximized.
**"-"** indicates the game is in full-screen mode and can be minimized.

**Logging:**
The button also logs the action taken (whether full-screen was toggled on or off) for debugging purposes.
