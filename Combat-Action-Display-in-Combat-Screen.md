# Overview
To further enhance the player's experience in the game, combat will be illustrated through the use of the [Dialogue Box Service](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box-Service). As the player and enemy make combat moves, these actions are displayed on the screen in [Dialogue Boxes](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box), stating the move that was made, the stat changes that it incurred, status effects caused by special moves and their related effects, as well as ending combat dialogue that changes depending on whether you win or lose. 

![image](https://github.com/user-attachments/assets/858c98dd-3c85-41e5-9b9e-dfcd3749c4bf)

## Key Components
### Animation of Statistics Bars
Each of the statistics bars of the players and enemies are initialised and handled within this UI Component. More details on this can be found here: [Animation of Stats Bars](https://github.com/UQcsse3200/2024-studio-2/wiki/Animation-of-Stats-Bars)

### Reflects Current Status of Player and Enemy
The dialogue boxes illustrates the current changes in both the player and enemy stats. After stating the moves made by each entity, the dialogue boxes state the value changes in stats.
![image](https://github.com/user-attachments/assets/8d87551d-8820-42f2-b1fe-0bc0f46ac616)
![image](https://github.com/user-attachments/assets/9191e4bf-7902-4b2f-9aa5-4b53c73e6f3e)
![image](https://github.com/user-attachments/assets/a1b1f53d-ac71-4d31-82dc-4d57e991c25e)
![image](https://github.com/user-attachments/assets/6349fa45-88dd-4a25-ac41-f40156c5715f) 

### Cohesive Use of Dialogue Box Service
To reduce duplicated code, the Dialogue Box Service developed by Team 4 was used to display the desired text within the combat screen. The simple use of the service allowed its seamless integration, and development of listener and trigger knowledge to allow for the text to appear in sync with the combat animations and actions. 

### Dialogue for All Situations
The text to be displayed was developed to suit all possible situations in combat, with the text generated directly using the actions made in combat, as well as the CombatStatsComponents and StatusEffects applied to player entities. 

### Disappearance and Reappearance of Combat Buttons
To make the screen less cluttered when Dialogue Boxes appear, the buttons are temporarily removed and re-added once the Dialogue Boxes disappear through the use of event listeners and triggers.  

## Usage
The display of Dialogue Box logic and removal buttons is contained within multiple different files. The first occurs within CombatButtonDisplay.java:
``` Java
public class CombatButtonDisplay extends UIComponent {
   ...
    @Override
    public void create() {
        super.create();
        logger.debug("CombatButtonDisplay::Create() , before calling addActors");
        addActors();
        entity.getEvents().addListener("displayCombatResults", this::hideButtons);
        entity.getEvents().addListener("itemClicked", this::onItemClicked);
        entity.getEvents().addListener("hideCurrentOverlay", this::addActors);
        entity.getEvents().addListener("disposeCurrentOverlay", this::addActors);
        entity.getEvents().addListener("endOfCombatDialogue", this::displayEndCombatDialogue);
        // Add a listener to the stage to monitor the DialogueBox visibility
        dialogueBoxListener = new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                if (!ServiceLocator.getDialogueBoxService().getIsVisible()) {
                    logger.debug("DialogueBox is no longer visible, adding actors back.");
                    addActors();
                }
            }
        };
        stage.addListener(dialogueBoxListener);
        createBackgroundForHints();
        createTextForHints();
    }
    ...
    /**
     * Hides the buttons on the combat screen
     */
    public void hideButtons() {
        logger.debug(String.format("The dialogue box is present in CombatButDisplay: %b", ServiceLocator.getDialogueBoxService().getIsVisible()));
        table.remove();
    }
    ...
    /**
     * Function used to display the specific text for the DialogueBox at the end of combat
     * @param enemyEntity Entity of the enemy that was encountered in combat
     * @param winStatus Boolean that states if the player has won in combat or not (false)
     */
    public void displayEndCombatDialogue(Entity enemyEntity, boolean winStatus) {
        String[][] endText;
        stage.removeListener(dialogueBoxListener);

        ChangeListener endDialogueListener = new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                // Check if the DialogueBox is not visible
                if (!ServiceLocator.getDialogueBoxService().getIsVisible()) {
                    logger.debug("DialogueBox is no longer visible, combat screen can be exited.");
                    entity.getEvents().trigger("finishedEndCombatDialogue", enemyEntity);
                }
            }
        };

        // New listener for end of game
        stage.addListener(endDialogueListener);
        if (winStatus) {
            endText = new String[][]{{"You tamed the wild animal. Say hi to your new friend!"}};
        } else {
            endText = new String[][]{{"You lost to the beast. Try leveling up, and powering up " +
                    "before battling again."}};
        }
        ServiceLocator.getDialogueBoxService().updateText(endText);
    }
    ...
    /**
     * Function used to display the specific text for the DialogueBox at the end of combat
     * @param enemyEntity Entity of the enemy that was encountered in combat
     * @param winStatus Boolean that states if the player has won in combat or not (false)
     */
    public void displayEndCombatDialogue(Entity enemyEntity, boolean winStatus) {
        String[][] endText;
        stage.removeListener(dialogueBoxListener);

        ChangeListener endDialogueListener = new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                // Check if the DialogueBox is not visible
                if (!ServiceLocator.getDialogueBoxService().getIsVisible()) {
                    logger.debug("DialogueBox is no longer visible, combat screen can be exited.");
                    entity.getEvents().trigger("finishedEndCombatDialogue", enemyEntity);
                }
            }
        };

        // New listener for end of game
        stage.addListener(endDialogueListener);
        if (winStatus) {
            endText = new String[][]{{"You tamed the wild animal. Say hi to your new friend!"}};
        } else {
            endText = new String[][]{{"You lost to the beast. Try leveling up, and powering up " +
                    "before battling again."}};
        }
        ServiceLocator.getDialogueBoxService().updateText(endText);
    }
}
```
Within here, three listeners are set:
* displayCombatResults listener: triggered from CombatManager.java, triggering the combat buttons added to the stage to be removed
* endOfCombatDialogue: triggered from CombatActions.java, it triggers the end of combat dialogue logic (different from the regular logic), creating a new listener specifically for end of combat so that the game returns to the main game screen after the disappearance of the end game dialogue box from the screen.
* dialogueBoxListener: listens for changes in the stage (which will only be the appearance and disappearance of the dialogue box), and checks that if the dialogue box has disappeared, the buttons should be re-added to the stage using addActors()

Within CombatManager.java, whenever a move is executed using executeMoveCombination(Action playerAction, Action enemyAction), the         displayCombatResults() and initStatsCopies() are called. Copies are made of both the player and enemy components so that changes in the player and enemy stats can be tracked. displayCombatResults() creates the neccessary array of strings used by the DialogueBoxService using both the calculateStatChanges() and playerStatusEffects() methods. Within the methods below, they also trigger displayCombatResults and finishedEndCombatDialogue so that the listeners in CombatButtonDisplay can handle the logic accordingly:

``` Java
public class CombatManager extends Component {
   ...
    /**
     * Displays the results of the combat moves in that turn on the game screen in a DialogueBox
     */
    private void displayCombatResults() {
        List<String> moveTextList = new ArrayList<>();
        String playerMoveDetails = playerAction.name();
        String enemyMoveDetails = enemyAction.name();
        boolean playerStatChange = false;
        boolean enemyStatChange = false;

        String[] entityStatChanges = calculateStatChanges();

        if (!entityStatChanges[0].isEmpty()) {
            playerStatChange = true;
        }
        if (!entityStatChanges[1].isEmpty()) {
            enemyStatChange = true;
        }
        logger.info(entityStatChanges[1]);
        logger.info(String.format("The enemyStat change value is %b", enemyStatChange));


        if (moveChangedByConfusion) {
            moveTextList.add(String.format("The enemy confused you into %sing!", playerMoveDetails));
        } else if (playerMoveDetails.equals("ITEM")) {
            moveTextList.add(String.format("You decided to use an %s.", playerMoveDetails));
        } else {
            moveTextList.add(String.format("You decided to %s.", playerMoveDetails));
        }
        if (enemyMoveDetails.equals("SLEEP") || enemyMoveDetails.equals("GUARD")) {
            moveTextList.add(String.format("The enemy decided to %s!", enemyMoveDetails));
        } else {
            moveTextList.add(String.format("The enemy used their %s!", enemyMoveDetails));
        }

        if (playerStatChange) {
            moveTextList.add(entityStatChanges[0]);
        }
        if (enemyStatChange) {
            moveTextList.add(entityStatChanges[1]);
        }

        String statusEffects = playerStatusEffects();

        if (!statusEffects.isEmpty()) {
            moveTextList.add(statusEffects);
        }

        // Convert the ArrayList to a 2D array for updateText
        String[][] moveText = new String[1][moveTextList.size()];
        moveText[0] = moveTextList.toArray(new String[0]);

        ServiceLocator.getDialogueBoxService().updateText(moveText);

        // Add the listener to initiate enemy animations when enemy move indicated on dialogue box:
        addDialogueBoxListener();

        entity.getEvents().trigger("displayCombatResults");
    }

    ...
    /**
     * Function used to display the specific text for the DialogueBox at the end of combat
     * @param enemyEntity Entity of the enemy that was encountered in combat
     * @param winStatus Boolean that states if the player has won in combat or not (false)
     */
    public void displayEndCombatDialogue(Entity enemyEntity, boolean winStatus) {
        String[][] endText;
        stage.removeListener(dialogueBoxListener);

        ChangeListener endDialogueListener = new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                // Check if the DialogueBox is not visible
                if (!ServiceLocator.getDialogueBoxService().getIsVisible()) {
                    logger.debug("DialogueBox is no longer visible, combat screen can be exited.");
                    entity.getEvents().trigger("finishedEndCombatDialogue", enemyEntity);
                }
            }
        };

        // New listener for end of game
        stage.addListener(endDialogueListener);
        if (winStatus) {
            endText = new String[][]{{"You tamed the wild animal. Say hi to your new friend!"}};
        } else {
            endText = new String[][]{{"You lost to the beast. Try leveling up, and powering up " +
                    "before battling again."}};
        }
        ServiceLocator.getDialogueBoxService().updateText(endText);
    }
}
```
The final class containing relevant logic is CombatActions.java, as this is where the logic regarding different combat scenarios are handled. The existing functionality in this class that was needed is the onCombatWin and onCombatLoss, as this was previously where exiting the combat screen was handled. This has been replaced instead to trigger the endOfCombatDialogue() method contained in CombatManager.java, where game exits are handled after the Dialogue Box is no longer in screen (this method used to enfore no exit from the combat screen until the Dialogue Boxes are gone).
``` Java
public class CombatActions extends Component {
  /**
   * Swaps from combat screen to Main Game screen in the event of a won combat sequence.
   * 'Kills' enemy entity on return to combat screen.
   */
  private void onCombatWin(Entity enemy) {
    logger.debug("Returning to main game screen after combat win.");
    // Reset player's stamina.
    manager.getPlayer().getComponent(CombatStatsComponent.class).setStamina(100);
    this.manager.getPlayer().getEvents().trigger("defeatedEnemy",this.manager.getEnemy());
    this.manager.getPlayer().getComponent(PlayerInventoryDisplay.class).regenerateDisplay();
    // For CombatStatsDisplay to update
    entity.getEvents().trigger("onCombatWin", manager.getPlayerStats());

    // For CombatButtonDisplay DialogueBox
    entity.getEvents().trigger("endOfCombatDialogue", enemy, true);
    int enemyExp = enemy.getComponent(CombatStatsComponent.class).getExperience();
    manager.getPlayer().getComponent(CombatStatsComponent.class).addExperience(enemyExp);
    ... (commented code from other teams)
  }

  /**
   * Swaps from combat screen to Game Over screen upon the event that the player is defeated in battle.
   */
  private void onCombatLoss(Entity enemy) {
    logger.debug("Returning to main game screen after combat loss.");
    manager.getPlayer().getComponent(CombatStatsComponent.class).setStamina(100);
    // For CombatStatsDisplay to update
    entity.getEvents().trigger("onCombatLoss", manager.getPlayerStats());

    // For CombatButtonDisplay DialogueBox
    entity.getEvents().trigger("endOfCombatDialogue", enemy, false);
  }
}
```
## Sequence Diagrams
### Addition of Dialogue Boxes to the Screen
This sequence diagram begins after the player has selected a move, and the executeMoveCombination() has been called in the CombatManager.java:
![image](https://github.com/user-attachments/assets/71ae51e5-a683-4fa5-a7d5-b60a33e17562)

### Removal of Dialogue Boxes from Screen
This sequence diagram begins after the player has clicked the continue button on the dialogue box:
![image](https://github.com/user-attachments/assets/fd3ab702-593c-462c-a546-157d0a4a0fd3)

### Removal of Buttons from Combat Screen:
This sequence diagram begins after the player has clicked a button on the screen, and the assoicated action has been determined for it:
![image](https://github.com/user-attachments/assets/65ab9c9c-6705-4608-9e57-91797f8300fd)


### Re-Addition of Buttons on Combat Screen after Completion of Dialogue Box:
This sequence diagram begins after the player has clicked the continue button on the dialogue box:
![image](https://github.com/user-attachments/assets/639af9be-5005-4acf-9284-c59003bc077c)

## Testing Plan
Testing plans were developed and completed for the three key functionalities involved with displaying the combat actions. These are:
* **Removal and Re-Appearance of Combat Buttons in Combat Screen**
* **Post-Combat Dialogue Before Screen Exit**
* **Display of Dialogue Boxes Reflecting the Actions made by Player and Enemy**
The testing can be found in the [Combat Testing for Visual Assets](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plan:-Combat-Visual-Assets)
