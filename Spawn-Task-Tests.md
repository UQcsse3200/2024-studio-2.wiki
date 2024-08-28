## Test Cases ##
```shouldTriggerSpawnEvent()```: Verifies that the SpawnTask triggers the "spawnChicken" event when started

Expected Result: The "spawnChicken" event is triggered

```java
@Test
  void shouldTriggerSpawnEvent() {
    Vector2 target = new Vector2(10f, 10f);
    TaskRunner taskRunner = mock(TaskRunner.class);
    Entity entity = mock(Entity.class);
    EventHandler events = mock(EventHandler.class);

    when(taskRunner.getEntity()).thenReturn(entity);
    when(entity.getEvents()).thenReturn(events);

    SpawnTask spawn = new SpawnTask(target, 1f);
    spawn.setOwner((TaskRunner) taskRunner);
    spawn.start();
    verify(entity.getEvents()).trigger("spawnChicken");
  }
``` 