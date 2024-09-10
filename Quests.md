# Overview:
The quest system in the game is designed to provide the players with engaging quests and tasks in order to progress through the game. The quests are integrated into the gameplay, offering a dynamic and immersive experience. Here’s an overview of how the quest system is structured:
* **Tasks:** the list of actions that must be undertaken to progress in a quest.
* **AbstractQuest:** abstract class with variables and methods to supply information about quests, including a list of tasks that can be undertaken in no particular order that upon completion of all tasks will unlock an achievement and mark the quest as complete.
* **QuestBasic:** a basic quest class that implements AbstractQuest, using all provided methods. 
* **QuestManager:** the controller class that keeps track of quest progression, completion, dialogue and hints, in relation to NPCs, the quest menu and listening for global events (for task names). This will be updated in later sprints to apply rewards upon quest completion.
* **DialogueKeys:** are map NPCs and quest progression (number of tasks completed) to dialogue arrays (designed to assist players in the progression of quest (through introductory/explanatory messages including quest task hints).
* **QuestDisplay:** the UI for the quest menu accessed through the pause menu (pressing 'esc' mid-game) or through the quest screen (pressing 'q' mid-game).
* **QuestPopup:** the UI that prints 'Quest Completed' to the game screen when a quest has been completed.
* **QuestOverlay:** Represents an overlay that displays quest-related information. (Further detailed information can be found here -> [Overlays](https://github.com/UQcsse3200/2024-studio-2/wiki/Overlays)
* **QuestHidden:** a stripped back QuestBasic that keeps track only of quest name, quest description, and completion status
* **AchievementDisplay:** Display that contains all of the UI elements of the achievements page

# Quest list (at the end of sprint 1)
The quests at the end of sprint 1 are mainly designed to test desired functionality, such as events triggering quest progression, completion and summoning the final boss. Throughout the project, these quests will be developed in accordance with the design document found at: [Quest Design Principles](https://docs.google.com/document/d/1wU8tCjtxcwhCAz9ChNnB_ZTt52dNG77u0xnt-aH6nrA/edit#heading=h.kep2koeo5cvc). The 3 quests that are playable in the game at the end of the first sprint are:
1. **First steps:** a quest designed to get the player used to the movement functionality of the game by listening for whether or not the player has started moving (taken 5 steps). 
2. **2 Task quest:** a quest designed to get the player used to the movement and attack functionality of the game by listening for whether or not the player has started moving, entered the attack field of any entity and started attacking the said entity. 
3. **Final Boss:** a quest designed to introduce the player to the final boss, "kangaboss" and to summon him to the map. 


# Quest Structure:
Each quest consists of:

**Objectives:** Specific tasks that need to be completed to progress.

**Tasks:** Individual tasks that must be accomplished as part of the quest.

**Hints:** Provided through the quest display (through the pause menu opened by pressing 'esc' key or pressing 'q').

**Dialogue:** String arrays to be given to players by NPCs through dialogue boxes to aid players in completing objectives.

**Completion Criteria:** Conditions that must be met for the quest to be considered complete i.e. tasks and triggers.

# Sequence diagrams
## Quest progression
![Sequence diagram](https://www.planttext.com/api/plantuml/png/dLLDRzim3BtxLn0zsO3d7-2cGR6q6uQj0uRqDkoWsgmjr94SYSwMVpzAiXEvpb1qXyGMnO-dzqZvrf8mDEow9B4lKe7H5fDxHPAEy64DFmQqz22KQD2KirNQT-BeZC4vI-uFg6YBvY0hN8O6xw91yduspJWoYaWwhNiGTIrL0tiNQfSc865VR19dXXMNUdJcqZzIv_9TxB24BHcEpA56MndPazJgR6obelFAu7wG1kj78njEohbuEmSAouqUdBCtLNhNTqXOb_2aTOT2vV0iP1SPiZb0nXSVj0Jq11Hyi6_I4YhcSWawpLnWRtHZq5gVCFKSpDrU1sPPWgfUCkGD7uMLLHczNyheJNUNAAF0iWEzSbIlSv1sYvL1yYaZHcefEjqCdFP1zAkxSVKLZ_cOxUUlTKYu2NnoeJFtaqiEeY9vm7zJpNeCnZ2T3iyNLUCVBzDIWSzynYq9ubodroAqsVHWFG8VCKFPjUSp4Hs1V9u9oKrJITRIWfWQ1HJd1ce50JUKwFmM8_Fs1QPN0_9kgITGqmQhmRKnLFGWmj2mUUX9Wr2rtm_MIYXumbDPh1Vu7AUbprQq7DkXFxrhp5DKD9OJcaYGGjfFNY-EkRbXaWQ4toqQZ9sMg5jX6HcgywonfinamwsWGiNBN8xzxJqAroc1Inw9pkB458FQJ7dFkDuGPqBYRnYVVzbYImXpISCDo0qr4XLyPDXzFwGWIHpCCpHYktxZ1bfUniNOmUdLVWRdogazxargzxeVUlZ_4k7WpNXhkCvDimjbgjEfJZj-5kDVSil__F7w2m00)
## Player input 
![Sequence diagram](https://www.planttext.com/api/plantuml/png/vPJ1Ri8m38RlUGgBI-707g0Q4n9ZsZHD0_44eJLLH9faZeF4syyDK8bDRDmsYHxQ-ez_n_bgTHfP4wVMAXMtnW7vY4fNx0c2rNiaKCe7Xa0Oet4D5FFLh01GnzNn0xpYVkqrrOkilBYGUERRu1qwBazLiXyZ5Cj27HAVyYxxQokKS6RxKkH-3FETPA-GTgR24XhaBCJXg3nRKZburgwsqfRuhjdyZiaq3T9m8CVWDtHfC88n4BeQAS92fuZlEoH9Lg9zOxQyOM8VIP2TuLfsoa-u5lyFbnGvcJiQ8ZsQs1b1NT05LAzbkdtK0Uu3rR_ztgXXR6VUMgpOUBTALILdtYJR5LnxRr6x0qgpkPWBamam9OI_ceUkCQZwpe1rt4hS1ekCTHwKGBuvViuyFOSXaPkIQofF-Lzz0W00)

# Example usage:

## Tasks
Tasks are initialized like: `Task stepsTask = new Task("steps", "Take your first steps", "Just start moving!", 1);`

First, initialize a Task list with some tasks: `List<Task> tasks = List.of(stepsTask);`

## DialogueKey
To set up dialogue string arrays, e.g.: 
```java
String[] test2StepTextProg1 = new String[]{"Welcome to Animal Kingdom!", 
                              "Here let me help with your quest...","Press Spacebar!"};
```

```java
String[] test2StepTextProg2 = new String[]{"Yippeee!", "You completed your Quest!"};
```

To map up NPC character dialogue for test tasks to the dialogue string arrays:
```java
Map<DialogueKey, String[]> test2TaskQuestDialogue = Map.of(
     new DialogueKey("Cow", 1), test2StepTextProg1,
     new DialogueKey("Cow", 2), test2StepTextProg2
);
```

## QuestBasic (extents AbstractQuest)
To initialise a basic quest with the values of your choice:

```java
QuestBasic finalQuest = new QuestBasic("Final Boss", "Complete quest 1 and 2 to summon the boss", tasks3, false,false,null,null);
```


## QuestManager (extends Component) 

**Initialise quests:**

```java
List<QuestBasic> allQuests = List.of(firstStepsQuest, taskQuest, finalBossQuest);

QuestManager questManager = new QuestManager(allQuests);
```

**How to create a single task quest:**
```java
List<Task> tasks = List.of(stepsTask);

QuestBasic firstStepsQuest = new QuestBasic("First Steps","Take your first steps in this world!", tasks, false,false,null,null);

addQuest(firstStepsQuest);
```

**How to create a 2 step task:**

```java
String[] test2StepTextProg1 = new String[]{"Welcome to Animal Kingdom!", "Here let me help with your quest...","Press Spacebar!"};
```

**Managing dialogue:**

```java
DialogueKey dialogueKey = new DialogueKey("Cow", 1);

String[] npcDialogue = questManager.getDialogue(dialogueKey);

displayDialogue(npcDialogue);
```

**Completing and updating quests:**

```java
if (questManager.isQuestComplete("Final Boss")) {

    questManager.triggerFinalBoss();

}
```

```java
questManager.updateQuestDisplay();
```


## QuestDisplay

**How to create a new instance of QuestDisplay:**

```java
QuestDisplay questDisplay = new QuestDisplay();
```


**How to initialise and create the display:**

```java
questDisplay.create();
```


## QuestPopup

**How to create an instance of QuestPopup:**

```java
QuestPopup questPopup = new QuestPopup();
```

**Initialise the popup UI component:**

```java
questPopup.create();
```

**How to update and draw:**

```java
questPopup.update();

questPopup.draw(new SpriteBatch());
```


## Achievements
**Making an achievement:**
```java
QuestHidden achievement = new QuestHidden("Test Achievement", "Achievement Description);
```

**Adding an achievement to the achievements page:**
In AchievementsDisplay, makeAchievementsTable()

```java
Label achievementName = new Label("Test Achievement", skin);
Label achievementDescription = new Label("Lorem ipsum", skin);
table.add(achievementName);
```
# Testing plan:
The testing plan is as follow:

**Creation:** Ensure quests are created with accurate objectives and tasks.

**Progression:** Verify that quests progress correctly through task completions.

**Completion:** Test that quests are marked as complete when all criteria are met, not report false completions.

**Interactions:** Check that NPC interactions and dialogue boxes function as expected.


## Wiki links:

[QuestBasicTests](https://github.com/UQcsse3200/2024-studio-2/wiki/QuestBasicTests)

[TaskTest](https://github.com/UQcsse3200/2024-studio-2/wiki/TaskTest)

[QuestManagerTest](https://github.com/UQcsse3200/2024-studio-2/wiki/QuestManagerTests)

[QuestHiddenTest](https://github.com/UQcsse3200/2024-studio-2/wiki/QuestHiddenTest)

The display and overlay were visually tested in the form of YouTube videos (p.s. if you are a tutor, please see team 5's sprint 1 achievement form)

# UML Diagram:


This UML diagram represents an overview of the Quests system in the game, detailing their structure and interactions within the project. 
> <img width="699" alt="uml" src="https://github.com/user-attachments/assets/06fb5a33-3add-46e4-8deb-8b97288d0853">

Note: the green unlock symbol means public, the orange key means protected and the red lock means private.
> the little hats on the (f) means final variable and, 
> the star on the (f) means static variable


## Class Descriptions:
`* com.csse3200.game.components.AbstractQuest`

`* com.csse3200.game.components.DialogueKey`

`* com.csse3200.game.components.QuestBasic `

`* com.csse3200.game.components.QuestManager`

`* com.csse3200.game.components.QuestPopup`

`* com.csse3200.game.components.Task `

`* com.csse3200.game.components.QuestDisplay`

`* com.csse3200.game.components.QuestOverlay `

`* com.csse3200.game.components.QuestHidden`

`* com.csse3200.game.components.AchievementDisplay`


## Package: com.csse3200.game.components.quests;
This package contains all the classes for quests in the game.

### AbstractQuest (extended by QuestBasic): An abstract Quest class that contains the design for Quest classes that store quest and subtask progression (# of subtasks completed), descriptions and hints.
**Attributes:**

* `quest Name` The name of the quest.
* `questDescription` A description of the task.
* `tasks` taskArray indexing corresponds to number of tests completed and each entry consists of the task to be completed during this step.
* `isAchievement` True if quest achievement has been unlocked.
* `isSecretQuest` True if the quest is hidden (possible xp and levels).
* `isActive` True if quest is active (not completed or failed).
* `questDialogue`questDialogue is a dict that relatesDialogueKey(String npcName, Integer ProgressionLevel) to a dialogue map relevant to the npc
* `taskCompletionTriggers` Triggers for task completion. 

**Methods:**

* `getQuestName()` Returns quest name. 
* `getTasks()` Returns task array for quest subtasks. 
* `isQuestCompleted()` Returns true if quest is completed. 
* `getProgression()` Returns number of quest subtasks completed.
* `getCurrentTaskDescription()` Returns the description of the current subtask being completed for a test or "QUEST COMPLETED" if the quest is completed.
* `getCurrentTaskHint()` Returns the hint for the current subtask being completed for a test or "QUEST COMPLETED" if the quest is completed.
* `progressQuest()` Progress (increments) number of quest subtasks completed.
* `isFailed()` Returns true if quest is failed.
* `failQuest()` Earmarks quest as having failed.
* `getQuestDescription()` Returns a description of the quest.
* `getNumTasksToComplete()` Returns the number of tasks to be completed for an individual test.
* `getNumQuestTasks()` Returns the number of tasks for a quest.
* `isAchievement()` Returns true if quest achievement has been unlocked.
* `isSecret()` Returns true if the quest is secret (e.g. progression, XP, etc). 
* `isActive()` Returns true if the quest is active.
* `getDialogue(String npcName)`  Returns the current quest dialogue for the given npc.

### Task: Handles the tasks for each quest.

**Attributes:**

* `taskName` The name of the task.
* `description` A description of what the task involves.
* `hint` A hint  related to completing the task.
* `requiredTriggers` The number of triggers required to complete task.
* `triggerCount` Number of times a task has been triggered.
* `completed` True if the task is completed. 
* `failed` True if the task has failed.

**Methods:**

* `getTaskName()` Returns the task name.
* `getDescription()` Returns the description for tasks.
* `getHint()` Returns the hint for tasks.
* `isCompleted()` Checks if quest is completed.
* `getTriggerCount()` Returns how many times task is triggered.
* `getRequiredTriggers()` Returns the number of triggers required to complete this task.
* `isFailed()` Checks if task is failed.
* `failTask()` Marks the task as failed.
* `handleEvent()` Handles an event related to the task.

### QuestManager (extends component): Manages, tracks and updates the quests within the game. Handles the storage and retrieval of quests and integrates with the event system. 

**Attributes:**
* `quests` Map to store quests.
* `eventService` Event service to handle global events.
* `logger` Logger for logging quest related attributes. 
* `questComplete` Sound effect for quest completion.
* `relevantQuests` Map of relevant quests. As of Sprint 1 the String[] should contain only one quest as only one is accessed.

**Methods:**
* `testQuests()` Sets up the tasks for the quests and dialogues.
* `subscribeToQuestEvents(QuestBasic quest)` Subscribes to event notifications for tasks quest.
* `addQuest(QuestBasic quest)` Adds a new quest to the manager.
* `getAllQuests()` Gets a list of all quests in QuestManager.
* `getQuest(String questName)` Returns a quest by name.
* `failQuest(String questName)` Checks if quest is failed.
* `progressQuest(String questName, String taskName)` Progresses the  quest based on completion and updates the quest status.
* `canProgressQuest(QuestBasic quest, String taskName)` Determines if a quest can be progressed based on its current state and the provided task name.
* `completeTask(QuestBasic quest)` Completes the task of the updates the quest progression.
* `handleQuestCompletion(QuestBasic quest)` Handle quest completion.
* `getDialogue(String npcName)` Returns all the dialogue for all quests for the given npc. In sprint 2 will return a struct containing all dialogue for (String questName : npcRelevantQuests). Need to have null checks for npcName being in npcRelevantQuests


### QuestPopup (extended Component) :  popup UI that displays a popup message when a quest is completed.
**Attributes:**

* `showing` Flag to see if popup is displaying
* `questCompleted` Label for quest completion. 
* `eventService`  Event service for UI.
* `fontScale` Scale of font size.

**Methods:**

* `addActors()` Adds the listener for the label to trigger the popup.
* `create()` Initializes the component and adds event listener.
* `showQuestCompletedPopup()` Displays the label popup and draws it.
* `draw(SpriteBatch batch)` Draws the popup message and creates label.


### QuestHidden: a stripped back QuestBasic that keeps track only of quest name, quest description, and completion status

**Attributes:**

* `questName` The name of the quest.
* `questDescription` A description of the quest.
* `completed` True if the quest is completed. 

**Methods:**

* `getQuestName`: Gets the name of the quest
* `getQuestDescription`: Gets the description of the quest
* `isCompleted`: Checks if the quest has been completed
* `complete`: Completes the quest

### AchievementDisplay: Display that contains all of the UI elements of the achievements page

**Attributes:**
* `logger` Logs processes for debugging purposes
* `game` The game
* `rootTable` The libgdx table that contains every UI element on the achievements page

**Methods:**
* `create` Create the page and populate it with UI elements
* `addActors` add UI elements to the page
* `makeAchievementsTable` Create and populate the UI element containing every achievement
* `makeMenuBtns` Create the menu buttons, mainly the exit button
* `exitMenu` Go back to the main menu
* `dispose` dispose of the page
These diagrams help to visualise the design and interactions between the quest management, tasks and UI elements in the game.




## Package: com.csse3200.game.Overlays;

This UML diagram represents an overview of the Overlays classes in the game, detailing their structure and interactions within the project.

> <img width="991" alt="uml2" src="https://github.com/user-attachments/assets/6acfa1c5-60b5-4494-9d0e-8c96c72bed55">

Note: the green unlock symbol means public, the orange key means protected and the red lock means private.
> the little hats on the (f) means final variable and, 
> the star on the (f) means static variable

### QuestDisplay: Represents quests menu display and logic for managing and displaying quests onto screen. 

 **Attributes:**

* `logger:` Logger for debugging quests.
* `background:` Background table for UI elements.
* `rootTable:` Root table for UI elements. 

**Methods:**

* `questComparator()`: Comparator to sort quests.
* `QuestDisplay()`Displays the quests.
* `create()`Creates the display.
* `makeSliders()`Creates and updates a table with slider.
* `addQuestsCompletedLabel(Table table)`Creates and adds a label to the table that shows the number of completed quests.
* `addQuestComponents(Table table, AbstractQuest quest)` Adds quest components to display. 
* `determineQuestColor(AbstractQuest quest)` Returns the color representing the quests' status.
* `addQuestInfo(Table table, AbstractQuest quest)` Adds quest description and hint labels
* `updateQuestsCompletedLabel(Table table, List<QuestBasic> questList)` Updates and displays the number of quests completed.
* `makeMenuBtns()` Creates and returns a table containing menu buttons
* `addActors()` Adds actors to the stage for displaying the quest UI components.
* `update()` Updates the quest UI based on time.
* `dispose()` Disposes of assets used by the quest display.


### QuestOverlay: Represents an overlay that displays quest-related information.

**Attributes:**

* `logger:` Logger for debugging quests.
* `stage:` The Stage object used to display UI components.
* `ui:` Entity holding the quest display components and input decorator.

**Methods:**

* `QuestOverlay()`: Constructor for initializing the QuestOverlay. It sets up the UI and logs the initialization.
* `rest():` Handles the rest state of the overlay. Logs the transition to the rest state and calls the superclass method.
* `wake():` Handles the wake state of the overlay. Logs the transition to the wake state and calls the superclass method.
* `createUI():` Creates and sets up the UI components for the quest overlay. 


The UML diagrams showcase the connections throughout the packages and overlay quests. 
 