This plan outlines the tests conducted to ensure the correct functionality of the QuestManager, including adding, retrieving, progressing, completing, and failing quests. 

# Testing Plan #
## Test ##
- `AddQuest():` Verifies that a new quest can be added to the QuestManager and retrieved correctly.
- `GetAllQuests():` Checks that all added given quests are returned when retrieving the list of all quests.
- `HandleProgressQuest():` Tests that progressing a specific quest's task results in the quest properly being marked as complete.
- `HandleQuestCompletion():` Ensures that specified events are triggered when a quest is completed.
- `HandleFailQuest():` Verifies that failing a quest updates its state to "failed", which is used to halt any further progression.
- `HandleNoQuestForProgression():` Confirms that no events are triggered when attempting to progress a non-existent quest.
