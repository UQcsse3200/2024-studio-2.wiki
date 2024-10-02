# Overview

This class organizes and implements general animations for players and enemies during combat. It is unique to the entity animations as it is generalised across all types of enemies and players.

## Usage

The Combat Animations are handled within the CombatAnimationDisplay Class which extends UI Component to allow for adding of images to an invisible stage over the Combat Screen.

The class is instantiated in CombatManager, which handles combat logic, as below:

`private final CombatAnimationDisplay combatAnimationDisplay = new CombatAnimationDisplay();`

The methods, outlined in the section below, are called through either `initiateAnimation(animationType)` or `initiateEnemyAnimation(animationType)` to call the correct enemy or player animations depending on the chosen action.

## Prominent Methods

`attackAnimation()`:
* handles fireball animation upon player attack from player position to enemy position
* uses LibGDX 2D Library to spawn a fireball and move it across the screen towards the enemy to stimulate combat

`enemyAttackAnimation()`:
* performs the same as above with a flipped fireball spawning at the enemy and firing towards the player entity's position

`sleepAnimation()`: 
* implements a sleeping animation that causes a 'zzz' image to show up above the player entity with the player selects sleep as their action

`enemySleepAnimation()`:
* performs the same as the sleepAnimation for the enemy

`guardAnimation()`:
* causes a shield to appear as the general guard animation when users select guard as the player action during combat

`enemyGuardAnimation()`:
* performs the same as guardAnimation using a flipped shield image when enemy action is randomized to be guard

`dispose()`:
* ensures all animation related images are removed after their timeout and do not interfere outside of combat

## Other

A notable feature of this class is the use of TimerTask and Timer. These libraries have allowed for animations to be conducted over set periods of time and to run independent of the speed of combat logic (which is exponentially faster). This has allowed more processing time for users as animations are less overwhelming.