This plan outlines the tests conducted to ensure the correct functionality of the QuestManager, including adding, retrieving, progressing, completing, and failing quests. 

# Testing Plan #
## Test ##
- `AddQuest():` Verifies that a new quest can be added to the QuestManager and retrieved correctly.
- `GetAllQuests():` Checks that all added quests are returned when retrieving the list of all quests.
- `HandleProgressQuest():` Tests that progressing a specific quest's task results in the quest being marked as completed.
- `HandleQuestCompletion():` Ensures that appropriate events are triggered when a quest is completed.
- `HandleFailQuest():` Verifies that failing a quest updates its state to "failed".
- `HandleNoQuestForProgression():` Confirms that no events are triggered when attempting to progress a non-existent quest.
