## Overview ##

The spawn animation for enemy NPCs is designed to enhance the realism of the game. This feature ensures that enemy NPCs do not simply appear out of nowhere but are instead introduced into the game environment through an animation sequence that is triggered only when the player character gets close to them.

<img src="https://github.com/user-attachments/assets/6fa07ad4-4f74-4309-830b-8a59d44cd57c" width="425" height="350">
<img src="https://github.com/user-attachments/assets/5c02d15e-0bfd-4213-9d69-ef469a4a1ab0" width="425" height="350">
<img src="https://github.com/user-attachments/assets/a7c828d4-bfdb-458a-a76e-c022ca27e275" width="425" height="350">
<img src="https://github.com/user-attachments/assets/011a3921-807a-4a4a-badb-86278349f9a5" width="425" height="350">


### Loads a texture atlas for the chicken from the game's assets using a resource service.
```java
  public static Entity createChicken(Entity target) {
    Entity chicken = createBaseNPC(target);
    BaseEntityConfig config = configs.chicken;

    TextureAtlas chickenAtlas = ServiceLocator.getResourceService().getAsset("images/chicken.atlas", TextureAtlas.class);

    AnimationRenderComponent animator = new AnimationRenderComponent(chickenAtlas);

    animator.addAnimation("spawn", 1.0f, Animation.PlayMode.NORMAL);
    animator.addAnimation("walk", 0.25f, Animation.PlayMode.LOOP);

    chicken
            .addComponent(animator)
            .addComponent(new CombatStatsComponent(config.health, config.baseAttack))
            .addComponent(new ChickenAnimationController());

    chicken.getComponent(AnimationRenderComponent.class).scaleEntity();

    return chicken;
  }
```

### Sequence Diagram
```mermaid
sequenceDiagram
Player              -> ProximityComponent    : Player enters proximity range
ProximityComponent  -> Entity                : Trigger proximityTriggered event
ProximityComponent  -> Entity                : Enable entity
ProximityComponent  -> AnimationRenderComponent : Start spawn animation

AnimationRenderComponent -> Entity           : Notify on animationEnd (spawn)
Entity               -> AnimationRenderComponent : Start walk animation
```