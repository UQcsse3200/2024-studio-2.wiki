# Introduction
Overlays act as effective entity containers while pausing (disabling) all existing entities. Overlay instances are unique and managed by their respective screens. This works as disabled entities are not updated by the game engine. All components also work this way except for the inputComponents as they are not actually components. Overlays work by holding a list of entitiys and conditionally enabling them or disabling them based on the status of the overlay. The Screen handles overlay management and will dictate which overlay is to be displayed.

## Usage
Pause overlay and Quest overlay pause the main game and sit on top.
![image](https://github.com/user-attachments/assets/3d3ad4d4-d8fd-49ba-ad50-d77803042b48)
![image](https://github.com/user-attachments/assets/226eeb01-d546-4f4a-b12d-b21c188c3895)
