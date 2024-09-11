# Overview
The CombatStatsDisplay extends UIComponent, and is added as a component to a UI entity that is registered into the entity service. The main purpose of this UIComponent is to display the stats bars of the players (health, hunger and experience) and enemy (health bar), as well as handling the functionality to update these stats bars based on CombatActions completed by the enemy and player. These stats bars can be seen below:

![Capture](https://github.com/user-attachments/assets/49b6bbfe-123c-450d-aa06-23dcd13afa68)

## Usage
The CombatStatsDisplay is instantiated and called within the createUI() method in CombatScreen.java:
``` Java
public CombatScreen(GdxGame game, Screen screen, ServiceContainer container, Entity player, Entity enemy) {
   ...
  /**
   * Creates the main game's ui including components for rendering ui elements to the screen and
   * capturing and handling ui input.
   */
  private void createUI() {
    ...
    Entity ui = new Entity();
    ui.addComponent(new InputDecorator(stage, 10))
        .addComponent(manager)
        .addComponent(new CombatActions(this.game, manager, oldScreen, oldScreenServices))
        .addComponent(new CombatExitDisplay())
        .addComponent(new CombatStatsDisplay(playerCombatStats, enemyCombatStats))
        .addComponent(new Terminal())
        .addComponent(inputComponent)
        .addComponent(playerCombatStats)
        .addComponent(enemyCombatStats)
        .addComponent(new TerminalDisplay())
        .addComponent(new CombatButtonDisplay(oldScreen, oldScreenServices));
    ServiceLocator.getEntityService().register(ui);
  }
```