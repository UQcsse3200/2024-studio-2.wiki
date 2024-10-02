# 1. Overview/Description 
The Mini Map feature provides players with a visual representation of their current location and surrounding entities in the game world. This feature enhances the player’s navigation by displaying player positions, and enemy locations in a simplified, top-down view.

# 2. Features:
There are some features of mini map, including:
* * Dynamic Updating: Both player and enemy positions are displayed as dot point (green dot point and red dot point) in real-time as the game progresses.

# 3. Implementation:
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

# 4. UML.
