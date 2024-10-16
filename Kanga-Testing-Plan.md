# Testing Kanga Boss Entity

This section details the tests performed on the creation of the [Kanga](https://github.com/UQcsse3200/2024-studio-2/wiki/Kanga) boss entity. It verifies various features and components to ensure the correct functionality of the Kanga NPC. These tests are located in `BossFactoryTest.java` between lines 32 to 138.

## Test Breakdown

### 1. `TestKangaCreation`
   - Verifies that the Kanga boss entity is successfully created, ensuring the object is not null.
   - **Assertion:** `assertNotNull(kanga, "Kanga should not be null.");`

### 2. `TestKangaIsEntity`
   - Ensures that the Kanga boss is of type `Entity`, verifying the correct inheritance.
   - **Assertion:** `assertEquals(kanga.getClass(), Entity.class);`

### 3. `TestKangaHasComponents`
   - Checks the presence of necessary components for Kanga, including:
     - `PhysicsComponent` for handling physical interactions.
     - `PhysicsMovementComponent` for movement physics.
     - `ColliderComponent` for collision detection.
     - `BossAnimationController` for managing animations.
     - `CombatStatsComponent` to track combat stats like health.
   - **Assertions:**
     ```java
     assertNotNull(kanga.getComponent(PhysicsComponent.class));
     assertNotNull(kanga.getComponent(PhysicsMovementComponent.class));
     assertNotNull(kanga.getComponent(ColliderComponent.class));
     assertNotNull(kanga.getComponent(BossAnimationController.class));
     assertNotNull(kanga.getComponent(CombatStatsComponent.class));
     ```

### 4. `TestKangaStats`
   - Ensures the Kanga boss has the correct combat stats, starting with 150 health points.
   - **Assertion:** `assertEquals(150, kanga.getComponent(CombatStatsComponent.class).getHealth(), "Kanga should have 150 HP.");`

### 5. `TestKangaAnimation`
   - Validates that the Kanga boss has the correct animation, specifically checking for the "wander" animation.
   - **Assertion:** `assertTrue(kanga.getComponent(AnimationRenderComponent.class).hasAnimation("wander"), "Kanga should have wander animation.");`

### 6. `TestKangaSetPosition`
   - Verifies that the Kanga boss can be positioned correctly at the specified location, such as (0,0).
   - **Assertion:**
     ```java
     Vector2 pos = new Vector2(0f, 0f);
     kanga.setPosition(pos);
     assertEquals(pos, kanga.getPosition());
     ```

---

These tests confirm that the Kanga boss entity is properly initialized with all essential components and configurations for interaction, movement, and combat.

## Visual Testing ##
https://youtu.be/Ny-1nAlynto?si=Xhmcj2f9uXhYmb0O&t=25

