## Overview ##
Upon defeat of the enemy NPC, the enemy will become a "friendly" version of itself. This new friendly NPC will now be able to be used in combat and aid the player.

## Methods Called ##
On the game win screen, `convertToFriendly(enemy, plater, enemies)` is called. This removes the enemy AI and replaces it with a friendly AI and updates attributes accordingly. This is done by removing the enemy specific components and adding a friendly AI controller.

## Event Triggers ##
Triggered upon game win in combat.

## Testing Plan
[EntityConverter Test Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/EntityConverter-Test-Plan)