### Placing Objects on Tiles

In the game, the world is built from tiles that form different regions, like the Forest Kingdom, Sky Kingdom, or Ocean Kingdom. Each tile represents a small part of the map and can hold various objects, such as trees, obstacles, or characters.

#### How to Place Objects on Specific Tiles

1. **Identify the Tile's Position**:  
   Tiles are located using grid coordinates (e.g., `(x, y)`). These coordinates map the tile’s position in the world. The tile’s size and orientation (orthogonal, isometric, or hexagonal) determine how the grid coordinates are converted to world coordinates.

   ```java
   GridPoint2 tilePos = new GridPoint2(5, 3);  // Example tile position