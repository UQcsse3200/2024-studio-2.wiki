## Overview
Attack on Animals is a game that allows players to select from three distinct characters: a dog, an alligator, and a bird. Each character is equipped with unique attributes and abilities, offering a variety of gameplay experiences. Players can explore different environments, complete quests, and engage in battles using their chosen character. The game is designed to provide a rich and immersive experience through these diverse animal avatars.


## Methods for Stats

**package:** `com.csse3200.game.components`

- `int getHealth()`: returns health of Entity.
- `void setHealth(int health)`: sets the health of Entity.
- `void addHealth(int health)`: adds health to Entity.
- `int getDefense()`: returns defense of Entity.
- `void setDefense(int defense)`: sets the defense of Entity.
- `void addDefense(int defense)`: adds Defense to Entity.
- `int getSpeed()`: fets the speed of Entity.
- `void setSpeed(int speed)`: sets the speed of Entity.
- `void addSpeed(int speed)`: adds speed to Entity.
- `int getExperience()`: gets the experience of Entity.
- `void setExperience(int experience)`: sets the experience of entity.
- `void addExperience(int experience)`: adds experience to Entity.
- `int getStrength()`: gets the strength of Entity.
- `void setStrength(int attack)`: sets the strength of Entity.
- `void addStrength(int strength)`: adds strength to Entity.

Note: none of these values can go below 0, or the old value is used.

## Players
- [Dog](Dog)
- [Alligator](Alligator)
- [Bird](Bird)


# UML #

The **Animal Selection Screen** is a key component of the game, allowing players to choose their preferred animal character. This screen is composed of several classes that manage the display, interactions, and overall functionality of the animal selection process.

## Extra Documentation ##
Further details on the specific components and their roles can be found below:
* [Animal Selection Screen (AnimalSelectionScreen)](#AnimalSelectionScreen-Class)
* [Animal Selection Actions (AnimalSelectionActions)](#AnimalSelectionActions-Class)
* [Animal Selection Display (AnimalSelectionDisplay)](#AnimalSelectionDisplay-Class)

## Key Components ##

### AnimalSelectionScreen Class ###
This class is responsible for displaying the animal selection screen.

#### Attributes:
- **private Stage stage**: Represents the UI stage where all UI elements are added and rendered.
- **private AnimalSelectionDisplay display**: A reference to the AnimalSelectionDisplay object that manages the UI elements specific to animal selection.
- **private AnimalSelectionActions actions**: A reference to the AnimalSelectionActions object that handles user interactions on the screen.

#### Methods:
- **public AnimalSelectionScreen(GdxGame game)**: Constructor to initialize the screen.
- **public void render(float delta)**: Renders the screen and updates the stage.
- **public void resize(int width, int height)**: Adjusts the screen size and updates the viewport.
- **public void dispose()**: Cleans up resources when the screen is no longer needed.

### AnimalSelectionActions Class ###
This class handles the user interactions, such as clicking on animal images or buttons.

#### Attributes:
- **private static final Logger logger**: Logger for debugging and tracking events.
- **private final AnimalSelectionDisplay display**: Reference to the AnimalSelectionDisplay object for accessing UI elements.
- **private final PopUpHelper dialogHelper**: Helps to manage and display dialog boxes on the screen.
- **private final GdxGame game**: Reference to the main game instance.
- **private static Image selectedAnimalImage**: Tracks the currently selected animal's image.
- **private static String selectedAnimalImagePath**: Tracks the file path of the selected animal's image.

#### Methods:
- **public AnimalSelectionActions(AnimalSelectionDisplay display, PopUpHelper dialogHelper, GdxGame game)**: Constructor to initialize the actions.
- **public static String getSelectedAnimalImagePath()**: Returns the file path of the selected animal image.
- **private void addListeners()**: Sets up listeners for the animal images and buttons, as well as the select and back buttons.
- **void selectAnimal(Image animalImage, String animalImagePath)**: Handles the logic for selecting an animal.
- **private void showSelectionAlert()**: Displays an alert if no animal is selected when the "Ready?" button is clicked.
- **private void showAnimalDialog(int animalIndex, String animalImagePath)**: Displays a dialog with information about the selected animal.

### AnimalSelectionDisplay Class ###
This class is responsible for managing the UI components of the animal selection screen.

#### Attributes:
- **private final Stage stage**: Reference to the UI stage where the elements are drawn.
- **private final Skin skin**: Holds the UI skin (styling information) used for the components.
- **private final Image[] animalImages**: Array holding the images of the animals.
- **private final TextButton[] animalButtons**: Array holding the buttons associated with each animal.
- **private final TextButton selectButton**: Button to confirm the selection of an animal.
- **private final TextButton backButton**: Button to go back to the main menu.

#### Methods:
- **public AnimalSelectionDisplay(Stage stage, Skin skin)**: Constructor to initialize the display.
- **private void initializeDisplay()**: Sets up the UI layout and adds elements to the stage.
- **public Image[] getAnimalImages()**: Returns the array of animal images.
- **public TextButton[] getAnimalButtons()**: Returns the array of animal buttons.
- **public TextButton getSelectButton()**: Returns the "Ready?" button.
- **public TextButton getBackButton()**: Returns the "Go Back" button.
- **public Skin getSkin()**: Returns the skin used for styling the UI.
- **public Stage getStage()**: Returns the stage where the UI elements are added.

### Relationships Between Classes ###
- **Composition**: `AnimalSelectionScreen` has a composition relationship with `AnimalSelectionDisplay` and `AnimalSelectionActions` because these objects are created and managed entirely within the screen class.
- **Association**: 
  - `AnimalSelectionActions` and `AnimalSelectionDisplay` are associated because the `AnimalSelectionActions` class relies on the `AnimalSelectionDisplay` class to access and manipulate the UI components.
  - `AnimalSelectionActions` is associated with `PopUpHelper` to manage the display of pop-up dialogs.

## Testing Plan ##
- **Display**: Ensure all UI elements are correctly displayed and positioned.
- **Interaction**: Verify that all buttons and images respond correctly to user input.
- **Selection Logic**: Test the animal selection functionality, including edge cases where no animal is selected.

Refer to the following for specific testing methods:
- [Animal Selection Display Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Animal-Selection-Display-Testing)
- [Animal Selection Actions Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Animal-Selection-Actions-Testing)

## UML Diagram ##
<img width="647" alt="image" src="https://github.com/user-attachments/assets/73296d68-132e-48bb-81e9-15dbab47bab5">

This UML diagram provides an overview of the `AnimalSelectionScreen`, `AnimalSelectionActions`, and `AnimalSelectionDisplay` classes, detailing their attributes, methods, and relationships.

