# Overview
The game's combat system involves a one-on-one battle between the player and enemy NPCs it encounters on the map. This one-on-one battle occurs on a new screen, on which the entities, buttons of potential move options, as well as the statistics of the player and enemy are displayed. 

The CombatStatsDisplay extends UIComponent, and is added as a component to a UI entity that is registered into the entity service inside the CombatScreen. The main purpose of this UIComponent is to display the stats bars of the players (health, hunger and experience) and enemy (health bar), as well as handling the functionality to update these stats bars based on CombatActions completed by the enemy and player. These stats bars in the CombatScreen can be seen below:

![Capture](https://github.com/user-attachments/assets/49b6bbfe-123c-450d-aa06-23dcd13afa68)

### Key Changes:
* **Stats Table:** The Stats Table is no longer present in the CombatScreen, being removed as the player and enemy entities (both enemy NPCs and boss NPCs) can now successfully be spawned on the Combat Screen
* **Addition of Statistics Bars:** Statistics bars of the player and enemy are now displayed into the game screen, carefully adjusted to be positioned in spaces that are cohesive with the placements of the entities and buttons on the screen.
* **Addition of Dialogue Boxes in Combat:** Using the Dialogue Box Service, combat is now illustrated, enhancing and clarifying the player combat experience. Further explored in [Combat Action Display](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Action-Display-in-Combat-Screen)
* **Addition of Status Effects in Combat:** New UI components have been implemented to reflect the addition of status effects caused by boss NPCs. This is further explored in [Displaying Status Effect UI](https://github.com/UQcsse3200/2024-studio-2/wiki/Displaying-Status-Effect-UI). 

## Key Components
### Animation of Statistics Bars
Each of the statistics bars of the players and enemies are initialised and handled within this UI Component. More details on this can be found here: [Animation of Stats Bars](https://github.com/UQcsse3200/2024-studio-2/wiki/Animation-of-Stats-Bars)

### Reflects Current Status of Player
The statistics bars present in the CombatScreen will reflect any changes from the initial starting statistics of the players experienced while roaming the main game screen. 

### Original Pixel-Art Designs
The pixel arts used for the game were hand designed by the former Team 11 - UI Stats, creating each bar pixel-by-pixel to create bars that matches the game's visual style, making them more cohesive with the rest of the pixelated world. 

### Player Status Effects Displayed
Different status effect images and labels are displayed whenever the player is afflicted with a status effect. The status effect images were hand designed by Team 10, creating each bar pixel-by-pixel to create bars that match the game's visual style, making them more cohesive with the rest of the pixelated world. 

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

## UML Diagram: Combat Stats Bar Display 
The diagram below explains the interactions that CombatStatsComponent has with other classes.
![UML Diagram](https://github.com/user-attachments/assets/240b4146-03d5-4595-9429-039508ee0e2f)
### Class `CombatStatsDisplay`:
- #### Attributes:
    * `playerStats`: The current stats of the player, containing all the stats of the player entity and methods to access/edit them.
    * `playerStats`: The current stats of the enemy the player is in combat with, containing all the stats of the player entity and methods to access/edit them.
    * `playerHealthImage`: The initial image of the health bar to be displayed on screen (full health at this point).
    * `playerHungerImage`: The initial image of the hunger bar to be displayed on screen (full hunger at this point).
    * `enemyHealthImage`: The initial image of the enemy health bar to be displayed on screen (full health).
    * `xpImage`: The initial image of the player experience bar to be displayed on screen (no experience at this point).
    * `playerHealthLabel`: A label displaying the player's current health points.
    * `playerHungerLabel`: A label displaying the player's current hunger points.
    * `enemyHealthLabel`: A label displaying the enemy's current health points.
    * `experienceLabel`: A label displaying the player's current experience points.
    * `textureAtlas`: A list of txt files containing the atlas details of the animation bar sprites
    * `playerHealthBarAnimation`: The animation being used to update the frame of the health bar on the screen for the player
    * `enemyHealthBarAnimation`: The animation being used to update the frame of the health bar on the screen for the enemy
    * `playerHungerBarAnimation`: The animation being used to update the frame of the hunger bar on the screen for the player
    * `playerExperienceBarAnimation`: The animation being used to update the frame of the experience bar on the screen for the player
    * `barImageWidth`: The width of the health bar, used to resize every other bar to match
    * `barImageHeight`: The height of the health bar, used to resize every other bar to match
    * `totalFrames`: The total number of frames each bar has and used
- #### Methods:
    * `create()`: Initialises listeners for function calls made in CombatActions as well as adding actors to the stage.
    * `initialisePlayerStatsBars()`: Initialises all of the labels and images related to the player, adding them to a table that will be added by addActors(). This table is returned.
    * `initialiseEnemyStatsBars()`: Initialises all of the labels and images related to the enemy, adding them to a table that will be added by addActors(). This table is returned.
    * `initBarAnimations()`: Initialises all of the animations for the stats bars of both the player and enemy.
    * `setNewFrame(int frameIndex, Animation<TextureRegion> statBarAnimation, Image statBar)`: Updates the current frame that is being displayed on the combat screen using the provided index to locate the correct frame, and the animation and image to replace the correct bar on the screen.
    * `addActors()`: Adds all the images and labels to the Combat Screen, as well as initialising the animations (calls initialisePlayerStatsBars, initialiseEnemyStatsBars, initBarAnimations).
    * `updateHealthUI(CombatStatsComponent playerStats, CombatStatsComponent enemyStats)`: Updates the frame and label of both the player and enemy health bars being shown on screen, based on the stats components being provided.
    * `updatePlayerExperienceUI(CombatStatsComponent playerStats)`: Updates the frame and label of the player experience bar being shown on screen, based on the stats components being provided.
    * `updateHealthUI(CombatStatsComponent playerStats, CombatStatsComponent enemyStats)`: Updates the frame and label of the player hunger bars being shown on screen, based on the stats components being provided.
    * `draw()`: Inherited method from UIComponent, currently unused.
    * `dispose()`: Used to clear all of the images, animations and labels once the CombatScreen is no longer currently in use.
- #### Relationships:
![image](https://github.com/user-attachments/assets/35349acf-68c0-4a36-8ea3-5b97d1a4b0cd)
- The `CombatsStatsDisplay` class uses `CombatStatsComponent`, `Image`, `Label`, `TextureAtlas`, `Animation`, `Table` as seen in the first UML Diagram.
- The `CombatStatsDisplay` class extends the `UIComponent` class
- `UIComponent` then extends and makes use of various other classes such as `RenderComponent`, `Component`, `Renderable`, `Disposable`, `Comparable` (blue lines is extends, green lines is usage)
- `RenderComponent` provides necessary code to display UI elements on the game screen
- `Component` allows the CombatStatsDisplay class to be displayed on screen

## Sequence Diagrams
### Updating Health Bar on Attack
The following sequence diagram illustrates the interactions between the variables within the CombatStatsDisplay to update the health bar. Further sequence diagrams will be developed once the functionality of experience and hunger are clarified with other teams and the design committee.
![image](https://github.com/user-attachments/assets/8279bf6d-cb68-41bf-acf6-fb3eb44b18a0)
