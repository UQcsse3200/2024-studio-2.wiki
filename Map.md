The terrain in the provided example game uses tiles, placed orthogonally. The game includes functionality for creating terrains in different orientations, and converting from tile positions to world-space positions.

## Key Components
- `TerrainComponent`: This component, when attached to an entity, can be used to create and render a terrain. This is generally done through the `TerrainFactory` rather than directly instantiating it.
- `TerrainFactory`: Where terrains get created, by choosing the orientation and filling in the tiles. When creating the factory, the desired tile orientation can be chosen. The `TerrainFactory` can then be used to create all the terrains in your game.
- `TerrainLoaderComponent`: This component is responsible for dynamically loading and unloading terrain chunks based on the player's position, ensuring that only the relevant sections of the terrain are rendered as the player moves through the game world.
- `TerrainTile`: Represents a single tile in the terrain. This can be modified to add features like walking speed, particle effects, and sound effects.
- `GameAreaDisplay`: Represents the UI ascpect of map generation. This class sets up a Minimap frame in the bottom left corner of the screen which will house the minimap. he minimap frame will change aesthetically based on what animal the player is.
- `MinimapDisplay`: Responsible fot the generation of minimap representing the player and all hostile entities in the area.
- 'MapHandler`: The `MapHandler` class manages the switching and retrieval of game maps, specifically `ForestGameArea` and `WaterGameArea`. It allows for transitioning between maps, optionally saving the current state, and provides methods to access the current map and specific map types.

## UML Diagram
![UML](https://github.com/user-attachments/assets/f1f55358-2bc5-45d8-8293-5f8638a63e23)

This UML class diagram presents four main classes along with their attributes, methods, and relationships: `ForestGameArea`, `GameArea`, `TerrainLoaderComponent`, `Component`, and `TerrainFactory`. The UML class diagram provides a detailed description of the collaboration between `ForestGameArea` and `TerrainFactory`, showcasing how `TerrainLoaderComponent` is used to load terrain chunks, thereby illustrating a hierarchical system for creating and managing game areas.

![UML - I](https://github.com/user-attachments/assets/31952267-a562-499a-b1ab-7e31cc104b14)

This UML diagram shows the relationship between the GameAreaDisplay and UIComponent classes. GameAreaDisplay is a concrete class responsible for displaying game area information, such as the title, player icon, and minimap frame. It has attributes like gameAreaName, title, playerIconTexture, and minimapFrameTexture, and methods for creating the display, drawing it, and disposing of resources.

![UML - II](https://github.com/user-attachments/assets/896fbfa7-904c-4e73-82d2-e954bbfc6e0c)

TerrainComponent class manages the game's tiled map, rendering it with a camera and loading or unloading terrain chunks as needed. It uses the TerrainResource class to handle the game's tiles. TerrainResource stores a collection of Tile objects, which represent individual terrain units. Each Tile has a texture and directional connections defined by BitSet attributes (up, right, down, left), which manage how tiles connect to each other. The orientation of each tile is determined by the TerrainOrientation enum, which specifies four possible directions: UP, RIGHT, DOWN, and LEFT.

![UML - II](https://github.com/user-attachments/assets/e1487e10-8781-4e93-b703-3babf30166c2)

The MiniMapDisplay class manages a minimap that shows the player's position (as a blue dot) and the positions of enemies (as red dots) within the game area. It initializes the visual components, converts entity coordinates to minimap positions, updates the visibility and locations of the dots based on proximity, and renders the minimap on the screen.

![UML - III](https://github.com/user-attachments/assets/64b38231-ad1c-435e-af4e-7c3eb87447f3)

The `MapHandler` class manages the switching and retrieval of different game maps, specifically `ForestGameArea` and `WaterGameArea`. It provides a method to switch maps, optionally saving the current map's state, while disposing of the previous map. The class also includes methods to retrieve the current map and access specific maps based on their type, defined by an inner enum (`MapType`). Overall, it centralizes the handling of game areas, enabling smooth transitions between them while allowing state management.

## Sequence Diagram
![Sequence Diagram](https://github.com/user-attachments/assets/11333092-89c9-4df1-bc92-192343f9945c)

### Summary：
- ForestGameArea: Manages the game environment, entities, and music.
- TerrainLoaderComponent: Handles terrain loading and updates.
- TerrainFactory: Creates terrain and renderer.
- TerrainChunk: Represents terrain chunks, managing tiles and grids.

## Minimap

- Note: The appearence and positioning of the minimap frame assets are subject to change.

![minimap 1](https://github.com/user-attachments/assets/d576fe70-cec1-498f-8468-f9d7fc70f5f5)

![minimap 2](https://github.com/user-attachments/assets/5b189512-b855-45c9-96b8-96397087ee4d)

![minimap 3](https://github.com/user-attachments/assets/39d5995e-621b-41c9-857c-2230dc27a60a)

The minimap will be housed in a different frame depending on the player's animal of choice.

- The red dot represent all hostile entities on the map.
- The blue dot represents the player.
- The minimap's background texture will be made to represent the terrain.


## Orientations
### Orthogonal
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/terrain/orthogonal.png" width="500"/>

### Isometric
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/terrain/isometric.png" width="500"/>

### Hexagonal 
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/terrain/hexagonal.png" width="500"/>

### How to change
To change the orientation, you need to:
- Change the `TerrainOrientation` in the constructor of `TerrainFactory`. This will likely be somewhere in the `GameArea`.
- Update `TerrainFactory.createTerrain()` to use the tile textures you've created for your orientation. In the example game, one terrain of each type is given. Orthogonal tile textures should be square, isometric tile textures should be a 'diamond' shape, and hexagonal tiles should be... hexagonal.  

# Test plan
The test plan for map is detailed in [Map Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Map-Testing)