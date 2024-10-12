This plan outlines the tests conducted to ensure the correct functionality of the QuestManager, including adding, retrieving, progressing, completing, and failing quests. 

# Testing Plan #

## Setup ##

   @BeforeEach
    void setUp() {
        eventHandler = mock(EventHandler.class);
        ResourceService resourceService = mock(ResourceService.class);
        player = mock(Entity.class);

        Sound mockSound = mock(Sound.class);

        when(resourceService.getAsset("sounds/QuestComplete.wav", Sound.class)).thenReturn(mockSound);


        when(player.getEvents()).thenReturn(eventHandler);
        ServiceLocator.registerResourceService(resourceService);

        questManager = new QuestManager(player);
    }






## Tests ##
- `AddQuest():` Verifies that a new quest can be added to the QuestManager and retrieved correctly.
- `GetAllQuests():` Checks that all added given quests are returned when retrieving the list of all quests.
- `HandleProgressQuest():` Tests that progressing a specific quest's task results in the quest properly being marked as complete.
- `HandleQuestCompletion():` Ensures that specified events are triggered when a quest is completed.
- `HandleFailQuest():` Verifies that failing a quest updates its state to "failed", which is used to halt any further progression.
- `HandleNoQuestForProgression():` Confirms that no events are triggered when attempting to progress a non-existent quest.
- `TestFinishingMultipleTasks():` Tests that multiple tasks within a quest can be progressed and completed in the correct order.
- `HandleInvalidQuestProgression():` Ensures there is no invalid quest progression.
- `shouldSaveLoadQuestProgression():` Tests that quest progression can be saved and loaded correctly.