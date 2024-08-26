# Overview:
The quest system in the game is designed to provide the players with engaging quests and tasks in order to progress through the game. The quests are integrated into the gameplay, offering a dynamic and immersive experience. Here’s an overview of how the quest system is structured:


# Quest Structure:
Each quest consists of:

**Objectives:** Specific tasks that need to be completed to progress.

**Tasks:** Individual tasks that must be accomplished as part of the quest.

**Hints:** Provided by NPCs or through dialogue boxes to aid players in completing objectives.

**Completion Criteria:** Conditions that must be met for the quest to be considered complete


# Extra Documentation
[QuestManager](https://github.com/UQcsse3200/2024-studio-2/wiki/QuestManager)

[QuestDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/QuestDisplay)

# Key Components:



# Example:


# Testing plan:
The testing plan is as follow:

**Creation:** Ensure quests are created with accurate objectives and tasks.

**Progression:** Verify that quests progress correctly through task completions.

**Completion:** Test that quests are marked as complete when all criteria are met.

**Interactions:** Check that NPC interactions and dialogue boxes function as expected.


# UML Diagram:


This UML diagram represents an overview of the Quests and Overlays classes in the game, detailing their structure and interactions within the project. 

## Class Descriptions:
`* com.csse3200.game.components.AbstractQuest`
`* com.csse3200.game.components.DialogueKey`
`* com.csse3200.game.components.QuestBasic `
`* com.csse3200.game.components.QuestManager`
`* com.csse3200.game.components.QuestPopup`
`* com.csse3200.game.components.Task `
`* com.csse3200.game.components.QuestDisplay`
`* com.csse3200.game.components.QuestOverlay `


## Package: com.csse3200.game.components.quests;
This package contains all the classes for quests in the game.

AbstractQuest: (extended by QuestBasic) 
Attributes:

`questName`
`questDescription`
`tasks`
`isAchievement `
`isSecretQuest `
`isActive `
`questDialogue`
`taskCompletionTriggers `

Methods:

`getQuestName()`
`getTasks()`
`isQuestCompleted()`
`getProgression()`
`getCurrentTaskDescription()`
`getCurrentTaskHint()`
`progressQuest()`
`isFailed()`
`failQuest()`
`getQuestDescription()`
`getNumTasksToComplete()`
`getNumQuestTasks()`
`isAchievement()`
`isSecret()`
`isActive()`
`getDialogue(String npcName) `

Task: 

Attributes:

`taskName `
`description `
`hint `
`requiredTriggers `
`triggerCount`
`completed`

Methods:

`getTaskName() `
`getDescription()`
`getHint()`
`isCompleted() `
`getTriggerCount()`
`getRequiredTriggers()`
`isFailed()`
`failTask()`
`handleEvent()`

QuestManager: (extends component) 

Attributes:
`quests`
`eventService`
`logger`
`questComplete `
`relevantQuests`

Methods:

`testQuests()`

`subscribeToQuestEvents(QuestBasic quest)`

`addQuest(QuestBasic quest)`

`getAllQuests()`

`getQuest(String questName)`

`failQuest(String questName)`

`progressQuest(String questName, String taskName)`

`canProgressQuest(QuestBasic quest, String taskName)`

`completeTask(QuestBasic quest)`

`handleQuestCompletion(QuestBasic quest)`

`getDialogue(String npcName)`


QuestPopup: (extended Component)
Attributes:
`showing`

`questCompleted`

`eventService`

`fontScale`

Methods:
`addActors()`

`create()`

`showQuestCompletedPopup()`

`draw(SpriteBatch batch)`

`dispose()`

## Package: com.csse3200.game.Overlays;

* QuestDisplay: Represents quests menu display and logic for managing and displaying quests onto screen. 

 **Attributes:**

 `logger:` Logger for debugging quests.

 `background:` Background table for UI elements.

`rootTable:` Root table for UI elements. 

**Methods:**

`questComparator()`

`QuestDisplay()`

`create()`

`makeSliders()`

`addQuestsCompletedLabel(Table table)`

`addQuestComponents(Table table, AbstractQuest quest)`

`determineQuestColor(AbstractQuest quest)`

`addQuestInfo(Table table, AbstractQuest quest)`

`updateQuestsCompletedLabel(Table table, List<QuestBasic> questList)`

`makeMenuBtns()`

`addActors()`

`draw(SpriteBatch batch)`

`update()`

`dispose()`
 












 