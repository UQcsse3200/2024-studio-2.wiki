# Overview
The combat has improved its difficulty of boss matches. Status effects can now be afflicted onto the player whenever a boss NPC uses their special move. To ensure that the player is aware of this, the relevant status bar for each status effect (poisoned, confused, shocked, bleeding) is displayed on the screen whilst the status effect has not worn off. An appropriate label is also displayed on screen with the status effect bar to further ensure the player is aware of the status effect. 

Each of the pixel arts below are handmade by Christian Almario of Team 10, drawing each pixel-by-pixel.
 
## Pixel Arts:
* **Confusion Bar:** The status effect bar used to describe the status effect of confusion on the player.
![confusion_stat](https://github.com/user-attachments/assets/7068eb44-2582-418d-8036-2fcfde3ad434)

* **Shocked Bar:** The status effect bar used to describe the status effect of being shocked on the player.
![shock_stat](https://github.com/user-attachments/assets/27958cf3-a09e-4db7-ac8c-fd25f9c0cae9)

* **Poisoned Bar:** The status effect bar used to describe the status effect of being poisoned on the player.
![poison_stat](https://github.com/user-attachments/assets/a9e30663-9b48-4060-b832-4e3604b4d400)

* **Bleeding Bar:** The status effect bar used to describe the status effect of bleeding on the player.
![bleeding_stat](https://github.com/user-attachments/assets/09a5f3f5-0eab-4a06-a0ae-676012de8fd0)

## Usage
The code below shows the additional methods and lines of code added to the [CombatStatsDisplay.java](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatStatsDisplay) and CombatStatsComponent.java. Underneath is a step-by-step explanation of how the display and removal of the bars functions.

### CombatStatsDisplay.java
```Java
...
/**
 * Displays the stats bars of both the player and the enemy on the CombatScreen.
 */
public class CombatStatsDisplay extends UIComponent {
    ...
    private Label statusEffectLabel;
    ...
    private static Table statusTable;
    ...

    @Override
    public void create() {
        ...
        entity.getEvents().addListener("statusEffectAdded", (CombatStatsComponent.StatusEffect statusEffect) -> {
            updateStatusEffectUI(statusEffect);
        });
        entity.getEvents().addListener("statusEffectRemoved", this::removeStatusUI);

        createBackgroundForHints();
        createTextForHints();
    }

    /**
     * Method used to display the relevant status effect that the player is afflicted with
     * @param statusEffect An ENUM that stores the type of status effect the player has been afflicted with
     */
    public void updateStatusEffectUI(CombatStatsComponent.StatusEffect statusEffect) {
        logger.trace("Adding status effect label and bar in CombatStatsDisplay");
        float tableTopPadding = 40f;
        float tableLeftPadding = 750f;
        String statusFilePath = String.format("images/statuses/%s_stat.png", statusEffect.name().toLowerCase());
        statusEffectImage = new Image (ServiceLocator.getResourceService().getAsset(statusFilePath, Texture.class));
        statusTable = new Table();
        statusTable.add(statusEffectImage);
        statusTable.top().left();
        statusTable.row();

        String statusMessage = String.format("You are currently %s", statusEffect.name().toLowerCase());
        statusEffectLabel = new Label(statusMessage, skin, "large");
        statusTable.add(statusEffectLabel);
        statusTable.setFillParent(true);
        statusTable.padTop(tableTopPadding).padLeft(tableLeftPadding);
        statusTable.addListener(new InputListener() {
            // Brings up the status effect description when the user hovers over the statusTable
            @Override
            public boolean mouseMoved(InputEvent event, float x, float y) {
                setTextForStatusEffectHint();
                return true;
            }
            // hides the combat hint when the user is no longer hovering over the attack button
            @Override
            public void exit(InputEvent event, float x, float y, int pointer, Actor fromActor) {
                hoverTextTable.setVisible(false);  // Hide the hover text when not hovering
                backgroundImage.setVisible(false);
            }
        });

        stage.addActor(statusTable);
    }

    /**
     * Method to remove the status effect bar and text from the combat screen
     */
    private void removeStatusUI() {
        logger.trace("Removing status bar assest in CombatStatsDisplay");
        statusTable.remove();
    }

    /**
     * Create a text box pop up to provide the user with description of status effects when hovering over with mouse
     */
    private void createTextForHints() {
        hoverTextLabel = new Label("", SKIN, "default-white");
        hoverTextTable = new Table(SKIN);
        hoverTextTable.clear();
        hoverTextTable.setBackground("white");  // Set a white background (ensure you have this drawable in your skin)
        hoverTextTable.add(hoverTextLabel).pad(10f);  // Add padding around the text
        hoverTextTable.setVisible(false);  // Initially hidden
        stage.addActor(hoverTextTable);
    }

    /**
     * Create a background for the text hints
     */
    private void createBackgroundForHints() {
        // Create a label and a table to display the hover text
        backgroundImage = new Image(new TextureRegionDrawable(BACKGROUND_TEXTURE));
        backgroundImage.setVisible(false);
        stage.addActor(backgroundImage);
    }

    private void setTextForStatusEffectHint() {
        String effectDescription = "";
        if (playerStats.hasStatusEffect(CombatStatsComponent.StatusEffect.BLEEDING)) {
            effectDescription = "While bleeding, your GUARDs are less effective.";
        } else if (playerStats.hasStatusEffect(CombatStatsComponent.StatusEffect.SHOCKED)) {
            effectDescription = "While shocked, Your ATTACKs are weakened.";
        } else if (playerStats.hasStatusEffect(CombatStatsComponent.StatusEffect.POISONED)) {
            effectDescription = "While poisoned, SLEEPing won't heal you.";
        } else if (playerStats.hasStatusEffect(CombatStatsComponent.StatusEffect.CONFUSED)) {
            effectDescription = "While confused, your animal might make a wrong move.";
        }
        hoverTextLabel.setText(effectDescription);  // Set hover text
        // set the position of the status effect hint text
        hoverTextTable.setPosition(Gdx.graphics.getWidth() * 0.5f,
                Gdx.graphics.getHeight() * 0.70f);
        // set the position of the background for the status effect hint text
        float combatHintBackgroundHeight = Gdx.graphics.getHeight() * 0.1f;  // 7% of the screen height
        // combat background is proportional to the combatHintTextLength
        float combatHintBackgroundWidth = hoverTextLabel.getWidth() + Gdx.graphics.getWidth() * 0.1f;
        backgroundImage.setSize(combatHintBackgroundWidth, combatHintBackgroundHeight);
        backgroundImage.setPosition(Gdx.graphics.getWidth() * 0.5f - backgroundImage.getWidth() * 0.5f
                , Gdx.graphics.getHeight() * 0.7f -
                        combatHintBackgroundHeight * 0.5f);
        backgroundImage.setVisible(true); // Show the background for status effect hints
        hoverTextTable.setVisible(true);  // Show the status effect hint text
    }
    ...

    @Override
    public void dispose() {
        logger.trace("Disposing assets in CombatStatsDisplay");
        super.dispose();
        playerHealthImage.remove();
        enemyHealthImage.remove();
        xpImage.remove();
        playerHealthLabel.remove();
        enemyHealthLabel.remove();
        experienceLabel.remove();
        if (statusEffectLabel != null) {
            statusEffectLabel.remove();
        }
        if (statusEffectImage != null) {
            statusEffectImage.remove();
        }
    }
}
```

### CombatStatsComponent.java
```Java
public class CombatStatsComponent extends Component {
   ...
  /**
   * Adds a status effect to the entity. Status effects can impact combat in different ways.
   * For example, 'CONFUSED' may cause an entity to randomly attack, while 'BLEEDING' may
   * cause gradual health loss over time.
   * @param effect The status effect to add
   */
  public void addStatusEffect(StatusEffect effect) {
    statusEffects.add(effect);
    entity.getEvents().trigger("statusEffectAdded", effect);
    logger.info("Added status effect: {}", effect);
  }

  /**
   * Removes a status effect from the entity. This can be used to stop the negative
   * impact of certain effects, such as stopping health loss from 'BLEEDING'.
   *
   * @param effect The status effect to remove
   */
  public void removeStatusEffect(StatusEffect effect) {
    if (statusEffects.contains(effect)) {
      statusEffects.remove(effect);
      logger.info("Removed status effect: {}", effect);
      entity.getEvents().trigger("statusEffectRemoved");
    }
  }
}

```

### Step-by-Step Explanation of Usage:
1. Whenever the boss NPC uses their special move, and a status effect is applied to the CombatStatsComponent of the player, a trigger is sent in that component within the addStatusEffect() method containing the StatusEffect enum that has just been applied to the player entity.
```Java
  /**
   * Adds a status effect to the entity. Status effects can impact combat in different ways.
   * For example, 'CONFUSED' may cause an entity to randomly attack, while 'BLEEDING' may
   * cause gradual health loss over time.
   * @param effect The status effect to add
   */
  public void addStatusEffect(StatusEffect effect) {
    statusEffects.add(effect);
    entity.getEvents().trigger("statusEffectAdded", effect);
    logger.info("Added status effect: {}", effect);
  }
```

2. This trigger is being listened for in the CombatStatsDisplay, and when picked up by listener, it uses the StatusEffect sent in the updateStatusEffectUI() method in CombatStatsDisplay.
```Java
    @Override
    public void create() {
        ...
        entity.getEvents().addListener("statusEffectAdded", (CombatStatsComponent.StatusEffect statusEffect) -> {
            updateStatusEffectUI(statusEffect);
        });
        entity.getEvents().addListener("statusEffectRemoved", this::removeStatusUI);

        createBackgroundForHints();
        createTextForHints();
    }
```


3. Within this method, it uses the StatusEffect enum to dynamically construct the filepath to the relevant bar image. This image, and a label are initialised and added to the statusTable class variable. This Table is formatted and then added to the stage being used by the Combat Screen.
```Java

```


4. When the status effect wears off, and the removeStatusEffect() method is called within the player's CombatStatsComponent, another trigger is sent with "statusEffectRemoved"
```Java
  /**
   * Removes a status effect from the entity. This can be used to stop the negative
   * impact of certain effects, such as stopping health loss from 'BLEEDING'.
   *
   * @param effect The status effect to remove
   */
  public void removeStatusEffect(StatusEffect effect) {
    if (statusEffects.contains(effect)) {
      statusEffects.remove(effect);
      logger.info("Removed status effect: {}", effect);
      entity.getEvents().trigger("statusEffectRemoved");
    }
  }
}

5. This is picked up by the listener in CombatStatsDisplay, executing the method to remove the statusTable class variable from the stage.
```Java
```Java
    @Override
    public void create() {
        ...
        entity.getEvents().addListener("statusEffectAdded", (CombatStatsComponent.StatusEffect statusEffect) -> {
            updateStatusEffectUI(statusEffect);
        });
        entity.getEvents().addListener("statusEffectRemoved", this::removeStatusUI);

        createBackgroundForHints();
        createTextForHints();
    }
   ...
  /**
   * Removes a status effect from the entity. This can be used to stop the negative
   * impact of certain effects, such as stopping health loss from 'BLEEDING'.
   *
   * @param effect The status effect to remove
   */
  public void removeStatusEffect(StatusEffect effect) {
    if (statusEffects.contains(effect)) {
      statusEffects.remove(effect);
      logger.info("Removed status effect: {}", effect);
      entity.getEvents().trigger("statusEffectRemoved");
    }
  }
```

## Sequence Diagrams:
### Addition of Status Effect UI:
The following is a sequence diagram beginning after the player and enemy NPCs have made their moves, and the NPC has applied a status effect on the player entity.
![image](https://github.com/user-attachments/assets/733d7bad-e43a-4ff4-8716-08a762dfd348)

### Removal of Status Effect UI:
The following is a sequence diagram that starts after the player has made a move, and the status effect has worn off. 
![image](https://github.com/user-attachments/assets/4167e36b-47bc-4687-ae29-bc9f588ea84b)

## Testing
The testing for this feature was solely completed through visual testing due to the nature of the software being used not allowing for efficient and effective testing of UI components. The procedure for this visual testing is highlighted in the [Combat Visual Asset Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plan:-Combat-Visual-Assets). Testing was completed on all three bosses, however to keep the duration of the visual testing video to a reasonable size, it only displays the kanga boss. However visual testing was also conducted for the gryffin boss of the sky area and of the water thing in the sea kingdom.
