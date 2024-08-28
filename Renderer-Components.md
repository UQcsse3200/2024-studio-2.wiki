## Snake Mini-Game Rendering Components 

### Overview

The rendering components in the Snake mini-game handle the visual representation of various game elements, including the grid, apples, and the snake itself. These components utilise the `SpriteBatch` from LibGDX to draw textures onto the screen. 

### 1. `AppleRenderer`
- Renders the apple on the grid.

**Package**: `com.csse3200.game.components.minigame.snake.rendering`

**Constructor**:
```java
public AppleRenderer(Apple apple, SnakeGrid grid, Texture appleTexture, SpriteBatch spriteBatch)
```

**Methods**:
- **`renderApple()`**: renders the apple on the grid.

### 2. `GridRenderer`
- Renders the grid background.

**Package**: `com.csse3200.game.components.minigame.snake.rendering`

**Constructor**:
```java
public GridRenderer(SnakeGrid grid, Texture grassTexture, SpriteBatch spriteBatch)
```

**Methods**:
- **`renderGrid()`**: Renders the grid background.

### 3. `SnakeRenderer`
- Renders the snake and its segments.

**Package**: `com.csse3200.game.components.minigame.snake.rendering`

**Constructor**:
```java
public SnakeRenderer(Snake snake, SnakeGrid grid, Texture snakeTexture,
                     Texture snakeBodyHorizontalTexture, Texture snakeBodyVerticalTexture,
                     Texture snakeBodyBentTexture, SpriteBatch spriteBatch)
```

**Methods**:
- **`renderSnake()`**: Draws the snake’s head and body segments.
  - Calls `renderSnakeHead()` and `renderSnakeBody()`.

- **`renderSnakeHead(float offsetX, float offsetY)`**: Draws the snake's head with rotation based on direction.
  
- **`renderSnakeBody(float offsetX, float offsetY)`**: Draws the body segments with textures and rotations.

- **`getRotationForDirection(Direction direction)`**: Calculates rotation angle for the snake's head.

- **`getBentRotation(Direction prevDirection, Direction currentDirection)`**: Calculates rotation angle for bent body segments.

### 4. `SnakeGameRenderer`
- Manages rendering of all game elements and the score.

**Package**: `com.csse3200.game.components.minigame.snake.rendering`

**Constructor**:
```java
public SnakeGameRenderer(SnakeGame game)
```

**Methods**:
- **`render(int score)`**: Renders the entire snake game including grid, apple, snake, and scoreboard.
- **`loadAssets()`**: Loads the textures and other assets required for rendering.
- **`unloadAssets()`**: Unloads the assets used in the game to free resources.
- **`dispose()`**: Disposes of resources used by the renderer, including textures and the SpriteBatch.