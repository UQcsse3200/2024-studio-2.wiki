# 1. Overview/Description 
The Mini Map feature provides players with a visual representation of their current location and surrounding entities in the game world. This feature enhances the player’s navigation by displaying player positions, and enemy locations in a simplified, top-down view.

![minimap 2](https://github.com/user-attachments/assets/5b189512-b855-45c9-96b8-96397087ee4d)

![minimap 3](https://github.com/user-attachments/assets/39d5995e-621b-41c9-857c-2230dc27a60a)

The minimap will be housed in a different frame depending on the player's animal of choice.

- The red dot represent all hostile entities on the map.
- The blue dot represents the player.
- The minimap's background texture will be made to represent the terrain.

# 2. Features:
There are some features of mini map, including:
* Dynamic Updating: Both player and enemy positions are displayed as dot point (green dot point and red dot point) in real-time as the game progresses.


# 3. Implementation:
Firstly, we need to transfer real-world position to mini map's position. Player will have the coordination of (0,0), which is center of the mini map.
```Java
private Vector2 transferToMiniMapPos(Entity entity) {
        Vector2 playerPos = player.getPosition();
        Vector2 entityPos = entity.getPosition();

        Vector2 enityMiniMapPos = new Vector2(
                (entityPos.x - playerPos.x) / scaleFactor * miniMapSize,
                (entityPos.y - playerPos.y) / scaleFactor * miniMapSize
        );
        enityMiniMapPos.add(miniMapX + miniMapSize/2, miniMapY + miniMapSize/2);

        return enityMiniMapPos;
    }
```
The update() will be called once per frame, so I used it to update the position of player and enemies in the mini map.
``` Java
@Override
    public void update() {
        float centerX = miniMapX + miniMapSize / 2;
        float centerY = miniMapY + miniMapSize / 2;
        float minimapRadius = miniMapSize / 2;

        //Update green point position (player in minimap)
        Vector2 playerMiniMapPos = transferToMiniMapPos(player);
        greenDotPointImage.setPosition(playerMiniMapPos.x, playerMiniMapPos.y);

        //Update red points position (enemies in minimap)
        for (int i = 0; i < enemies.size(); i++) {
            Entity enemy = enemies.get(i);
            Vector2 enemyMiniMapPos = transferToMiniMapPos(enemy);

            //Hide enemyDotPoints if these are outside the minimap
            float distanceFromCenter = Vector2.dst(centerX, centerY, enemyMiniMapPos.x, enemyMiniMapPos.y);
            if (distanceFromCenter <= minimapRadius) {
                redDotPointImages.get(i).setVisible(true);
                redDotPointImages.get(i).setPosition(enemyMiniMapPos.x, enemyMiniMapPos.y);
            } else {
                redDotPointImages.get(i).setVisible(false);
            }
            System.out.println(enemyMiniMapPos);
        }
        // Try to take check enemies and put to the minimap
    }
```

# 4. UML
<p align="center">
<img src="https://github.com/UQcsse3200/2024-studio-2/blob/main/assets/wiki/UML/gamearea/MiniMap.png" width="800">
</p>

# 5. Test Cases
## 5.1 Test Player Position In Mini Map
```Java
    @Test
    public void testPlayerMiniMapPos() {
        Vector2 playerMiniMapPos = miniMapDisplay.transferToMiniMapPos(player);
        assertEquals(new Vector2(miniMapDisplay.miniMapSize/2, miniMapDisplay.miniMapSize/2), playerMiniMapPos);
    }
```

## 5.2 Test Enemy1 Position In Mini Map
``` Java
    @Test
    public void testEnemyOneMiniMapPos() {
        Vector2 enemyOneMiniMapPos = miniMapDisplay.transferToMiniMapPos(enemy1);
        assertEquals(new Vector2(-150, -150), enemyOneMiniMapPos);
    }
```

## 5.3 Test Enemy2 Position In Mini Map
```Java 
    @Test
    public void testEnemyTwoMiniMapPos() {
        Vector2 enemyTwoMiniMapPos = miniMapDisplay.transferToMiniMapPos(enemy2);
        assertEquals(new Vector2(250, 250), enemyTwoMiniMapPos);
    }
```