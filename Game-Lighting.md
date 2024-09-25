# Lighting System
The Lighting System in our game is responsible for creating and managing light sources, as well as rendering lighting effects throughout the game world. This system uses Box2D's RayHandler through LibGDX to manage real-time lighting and shadow effects. Below, is the break-down of the key components involved in the lighting system, including how to integrate lights with entities, and how to customize lighting properties.

## Overview
The Lighting System provides:
- **Dynamic Light Sources**: Includes point lights, cone lights, directional lights, and chain lights.
- **Real-time Shadows**: Light objects interact with physical objects in the game world to create shadows.
- **Ambient Lighting**: A global light setting to create a dark or bright environment, which can be adjusted dynamically.
- **Light Effects:** Lights can be customized with different colors, distances, and softness to achieve specific visual effects.
- **Entity Lighting:** Lights can be attached to entities and will follow them as they move around the game world.

# Core Components
### 1. Lighting Service
The LightingService acts as the entry point to the lighting system, providing access to the LightingEngine. Entities can use this to interact with the lighting system for creating and controlling lights.
```java
public class LightingService {
  private final LightingEngine engine;

  public LightingService(LightingEngine engine) {
    this.engine = engine;
  }

  public LightingEngine getLighting() {
    return engine;
  }
}
```
#### Key Method:

getLighting(): Returns the LightingEngine, which is responsible for managing all light objects in the game.