# Introduction
Overlays act as effective entity containers while pausing (disabling) all existing entities. Overlay instances are unique and managed by their respective screens. This works as disabled entities are not updated by the game engine. All components also work this way except for the inputComponents as they are not actually components. Overlays work by holding a list of entities and conditionally enabling them or disabling them based on the status of the overlay. The Screen handles overlay management and will dictate which overlay is to be displayed. 

**main overlay package:** `com.csse3200.game.overlays`

## Overlays-MainGameScreen sequence diagram
Note: overlays are usually triggered through listeners (player Entity's EventService) in PlayerActions where overlays are also added. Overlays are usually removed from within specific overlay screens upon pressing a button.

![Sequence diagram](https://www.planttext.com/api/plantuml/png/hPH1Ri8m44NtFiKimu8BH5L55wYhgfMerFKqcGGBPumyJghSldQSKA2bH2qBa70cxt_RJwp4e_DjOvIIdMPmLaWfO-qUi2p1TkGCzke9DJzYGvl24J7SBU4bB9DxABosB7aSVawpsVXE3kF2Qx-dHGwTrQL2uq5Nq5X74rl0Rv6X2GbGXmYG8UCySda_yN9m93uRaR0SVWeKhNF4Fc5xpVKXG8qlHiQQlVRzXbod2qgajwqrOqgs2BYK3xAdGbUwK6I4OcdBffzJytJbjEqFutzfn2MaEwgi0pG6A48qIIWvzZh1VkNa8EJNZE-6ogp2iBL5nCtQHgt5anEeTHT6njC55C1WGKU0eLRBvNJyO-lmN7EQ699ISKTD0CptAyrFYftfT339ClW0jzNtUvflNje34_hjGBlkumVkwAAF4N5qAZEaZBX_IPdoVYz_Vht7UxXkwQoADxBKk_OMaauINjRqIDBuMOMlyCVu2G00)

# Other overlays
## PauseOverlay
![image](https://github.com/user-attachments/assets/3d3ad4d4-d8fd-49ba-ad50-d77803042b48)
## QuestOverlay
![image](https://github.com/user-attachments/assets/226eeb01-d546-4f4a-b12d-b21c188c3895)
# Usage
Pause overlay and Quest overlay pause the main game and sit on top. Waking and resting uses the following methods

These are the eventService methods that alter all entities regardless of overlays,
```java
/**
   * Pause (disable) all entities so update in the gameplay loop doesn't occur for
   * the event and its components.
   */
  public void restWholeScreen() {
    for (Entity entity : entities) {
      entity.setEnabled(false);
    }
  }
```
```java
  /**
   * Play (enable) all entities so update in the gameplay loop occurs for
   * the event and its components.
   */
  public void wakeWholeScreen() {
    for (Entity entity : entities) {
      entity.setEnabled(true);
    }
  }
```
Overlays contain the following methods and property:
```java
/**
     * Puts the overlay into a resting state by disabling all entities.
     */
    public void rest() {
        for (Entity entity : this.entities) {
            entity.setEnabled(false);
        }
    }
```
```java
    /**
     * Wakes the overlay by enabling all entities.
     */
    public void wake() {
        for (Entity entity : this.entities) {
            entity.setEnabled(true);
        }
    }
private final List<Entity> entities = new ArrayList<>();
```
The game screen manages the overlays with the following methods:
```java
/**
   * Adds an overlay to the screen.
   * @param overlayType The type of overlay to add.
   */
  public void addOverlay(OverlayType overlayType){
    logger.debug("Attempting to Add {} Overlay", overlayType);
    if (activeOverlayTypes.get(overlayType)){
      return;
    }
      if (enabledOverlays.isEmpty()) {
          this.rest();
      }
      else {
        enabledOverlays.getFirst().rest();
      }
    switch (overlayType) {
      case QUEST_OVERLAY:
        enabledOverlays.addFirst(new QuestOverlay());
        break;
      case PAUSE_OVERLAY:
        enabledOverlays.addFirst(new PauseOverlay());
        break;
      default:
        logger.warn("Unknown Overlay type: {}", overlayType);
        break;
    }
    logger.info("Added {} Overlay", overlayType);
    activeOverlayTypes.put(overlayType,true);
  }
```
```java
  /**
   * Removes the topmost overlay from the screen.
   */

  public void removeOverlay(){
    logger.info("Removing top Overlay");

    if (enabledOverlays.isEmpty()){
        this.wake();
        return;
    }
    Overlay currentFirst = enabledOverlays.getFirst();
    activeOverlayTypes.put(currentFirst.overlayType,false);
    currentFirst.remove();
    enabledOverlays.removeFirst();

    if (enabledOverlays.isEmpty()){
        this.wake();

    } else {
      enabledOverlays.getFirst().wake();
    }
  }
```
```java
  /**
   * Puts the screen into a resting state, pausing music and resting all entities.
   */
  public void rest() {
    logger.info("Screen is resting");
    resting = true;
    gameArea.pauseMusic();
    ServiceLocator.getEntityService().restWholeScreen();
  }
```
```java
  /**
   * Wakes the screen from a resting state.
   */
  public void wake() {
    logger.info("Screen is Awake");
    resting = false;
    ServiceLocator.getEventService().getGlobalEventHandler().trigger("resetVelocity");
    gameArea.playMusic();
    ServiceLocator.getEntityService().wakeWholeScreen();
  }
```

# UML Diagram
<img width="541" alt="Screenshot 2024-09-10 at 2 56 11 pm" src="https://github.com/user-attachments/assets/0150158e-0670-435a-85dc-e3dd1ff012d5">

This UML diagram encompasses all the dependencies and connection of the overlays class.

