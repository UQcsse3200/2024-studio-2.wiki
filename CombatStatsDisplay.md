# Overview
The game's combat system involves a one-on-one battle between the player and enemy NPCs it encounters on the map. This one-on-one battle occurs on a new screen, on which the entities, buttons of potential move options, as well as the statistics of the player and enemy are displayed. 

The CombatStatsDisplay extends UIComponent, and is added as a component to a UI entity that is registered into the entity service inside the CombatScreen. The main purpose of this UIComponent is to display the stats bars of the players (health, hunger and experience) and enemy (health bar), as well as handling the functionality to update these stats bars based on CombatActions completed by the enemy and player. These stats bars in the CombatScreen can be seen below:

![Capture](https://github.com/user-attachments/assets/49b6bbfe-123c-450d-aa06-23dcd13afa68)

### Key Changes:
* **Stats Table:** The Stats Table is no longer present in the CombatScreen, being removed as the player and enemy entities (both enemy NPCs and boss NPCs) can now successfully be spawned on the Combat Screen
* **Addition of Statistics Bars:** Statistics bars of the player and enemy are now displayed into the game screen, carefully adjusted to be positioned in spaces that are cohesive with the placements of the entities and buttons on the screen.

## Key Components
### Animation of Statistics Bars
Each of the statistics bars of the players and enemies are initialised and handled within this UI Component. More details on this can be found here: [Animation of Stats Bars](https://github.com/UQcsse3200/2024-studio-2/wiki/Animation-of-Stats-Bars)

### Reflects Current Status of Player
The statistics bars present in the CombatScreen will reflect any changes from the initial starting statistics of the players experienced while roaming the main game screen. 

### Original Pixel-Art Designs
The pixel arts used for the game were hand designed by the former Team 11 - UI Stats, creating each bar pixel-by-pixel to create bars that matches the game's visual style, making them more cohesive with the rest of the pixelated world. 

## Usage
The CombatStatsDisplay is instantiated and called within the createUI() method in CombatScreen.java:
``` Java
public class CombatScreen extends ScreenAdapter {
   ...
  /**
   * Creates the main game's ui including components for rendering ui elements to the screen and
   * capturing and handling ui input.
   */
  private void createUI() {
    ...
    Entity ui = new Entity();
    ui.addComponent(new InputDecorator(stage, 10))
        .addComponent(manager)
        .addComponent(new CombatActions(this.game, manager, oldScreen, oldScreenServices))
        .addComponent(new CombatExitDisplay())
        .addComponent(new CombatStatsDisplay(playerCombatStats, enemyCombatStats))
        .addComponent(new Terminal())
        .addComponent(inputComponent)
        .addComponent(playerCombatStats)
        .addComponent(enemyCombatStats)
        .addComponent(new TerminalDisplay())
        .addComponent(new CombatButtonDisplay(oldScreen, oldScreenServices));
    ServiceLocator.getEntityService().register(ui);
  }
```

## UML Diagram
The diagram below explains the interactions that CombatStatsComponent has with other classes.
![UML Diagram](https://github.com/user-attachments/assets/240b4146-03d5-4595-9429-039508ee0e2f)
