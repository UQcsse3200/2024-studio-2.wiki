# Overview
Each boss in the game areas features a unique special interaction designed to introduce distinct behavioral traits, influencing how players approach encounters beyond combat alone.

For Kanga, the Land Area boss, its special ability allows it to summon two smaller joey enemies. Upon spawning, these joeys rush toward the player, initiating combat.

<img width="367" alt="image" src="https://github.com/user-attachments/assets/e8ad1c55-4b17-44a9-8e6e-89690f572c32">

# Implementation

## `KangaJoeyTask` class

```java
/**
 * A task that allows an entity to wait for a set time and then spawn a small kangaroo joey entity near the owner.
 */
public class KangaJoeyTask extends DefaultTask implements PriorityTask {
    private static final Logger logger = LoggerFactory.getLogger(KangaJoeyTask.class);
    private final int priority = 5;
    private final Entity target;  // The target entity to aim at (could be the player or another entity).
    private final float range;    // Range within which to spawn the joey
    private int numSpawns = 0;    // Number of joeys spawned
    private final int maxSpawns;  // Max number of Joeys that can be spawned

    /**
     * A task that allows an entity to wait for a set time and then spawn a small kangaroo joey near the owner.
     *
     * @param target   The target entity (could be the player or another entity).
     * @param range    The distance within which the joey will be spawned.
     * @param maxSpawns Maximum number of Joeys that can be spawned.
     */
    public KangaJoeyTask(Entity target, float range, int maxSpawns) {
        this.target = target;
        this.range = range;
        this.maxSpawns = maxSpawns;
    }

    @Override
    public int getPriority() {
        if (status == Status.ACTIVE) {
            return getActivePriority();
        }
        update();
        return getInactivePriority();
    }

    @Override
    public void start() {
        super.start();
    }

    @Override
    public void update() {
        if (getDistanceToTarget() < range && numSpawns < maxSpawns) {
            spawnJoey();
        }
    }

    /**
     * Returns the distance between the current entity and the target location.
     *
     * @return The distance between the owner's entity and the target location.
     */
    private float getDistanceToTarget() {
        return owner.getEntity().getPosition().dst(target.getPosition());
    }

    /**
     * Gets the priority when the task is active, based on the distance to the target.
     *
     * @return The priority value, or -1 if out of range.
     */
    private int getActivePriority() {
        float dst = getDistanceToTarget();
        if (dst > range) {
            return -1; // Too far, stop spawning
        }
        return priority;
    }

    /**
     * Gets the priority when the task is inactive, based on the distance to the target.
     *
     * @return The priority value, or -1 if out of range.
     */
    private int getInactivePriority() {
        float dst = getDistanceToTarget();
        if (dst <= range) {
            return priority;
        }
        return -1;
    }

    /**
     * Spawns a small kangaroo joey near the owner.
     */
    private void spawnJoey() {
        numSpawns++;
        owner.getEntity().getEvents().trigger("spawnJoey", owner.getEntity());
    }
}
```

## Usage - attached to aiComponent, which is then added to the Entity
```java
AITaskComponent aiComponent = new AITaskComponent();

if (type == Entity.EnemyType.KANGAROO) {
     aiComponent.addTask(new ChaseTask(target, 10, 12f, 14f, true))
         .addTask(new KangaJoeyTask(target, 6f, 2));
}

Entity npc = new Entity().addComponent(aiComponent);
```

# Testing Plan

# UML Diagram
