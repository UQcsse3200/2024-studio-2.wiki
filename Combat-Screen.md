# Overview
Upon collision with an enemy, a new instance of `CombatScreen` is created in the `GdxGame` class, with the `player` and `enemy` (as instances of the `Entity` class) involved in the collision being passed in.

An instance of `CombatScreen` is created with the following components:
* `CombatArea` (extends `GameArea`)
* `CombatActions` (extends `Component`): contains listeners and corresponding functions to handle combat related events. At the moment, this is just used to exit the combat screen back to the main game screen.
* `CombatExitDisplay` (extends `UIComponent`): contains buttons set up as triggers to exit the combat screen.
* `CombatEnvironmentDisplay` (extends `UIComponent`): intialises the background image of the combat screen.
* `CombatStatsDisplay` (extends `UIComponent`): Display of the player and enemy's stats. Contains Animations and Images of different statistics bars, that change based on listeners (listen for combat button clicks).

## Entering Combat Sequence of Events

This section covers how a combat screen is triggered and resolved. This example will use The interaction between `Player` and default game `Entity` `Ghost` and will reference from the simplified UML class diagram below:


![UML_Animals](https://github.com/user-attachments/assets/fa51bda4-c34c-448a-b287-cc72b1c43b5d)


The sequence of events is as followed:
* The [event system](https://github.com/UQcsse3200/2024-studio-2/wiki/Event-System) is used to trigger an event `"startCombat"` that signals the start of moving over to the Combat Screen. The trigger `"startCombat"` is attached to the `TouchAttackComponent` that the `Ghost` has as a component by default
* The `PlayerActions` which has a listener for `"startCombat"` that the `Player` has as a component by default that calls the function `startCombat(Entity enemyToFight)` which calls `game.addCombatScreen(enemyToFight)`
* a new `Screen CombatScreen` is created in `GdxGame` that saves the state of the game before setting the screen to be `CombatScreen`

## Combat Screen

The combat screen is the screen that will be loaded when players are required to engage in a fight or combat sequence against enemies. It will be loaded from the main game screen once the player comes into contact with an enemy character. This is achieved through adding a listener to Class `PlayerActions` and adding a trigger to another Entity's component such as the class `TouchAttackComponent`. 

#### Class `Combat Screen`
* Loads combat screen and instantiates resource, physics, and rendering services.
* Contains code for button functionality and will link button functionality to combat logic function/class later on
* Utilises CombatGameArea to render individual components to screen e.g. entities, obstacles, and assets
* _see Rough Wireframe Design for Combat Screen below_

#### Class `Combat Game Area`
* Handles spawning of individual entities and obstacles to combat screen

#### Associated Files Added
`source/core/assets/images/combat_base.png // Combat Base for Enemy and Player to Spawn on`

`source/core/assets/images/combatBase.atlas // Texture Atlas file to accompany and control positioning of combat_base.png`

_Rough Wireframe Design for Combat Screen_
![image](https://github.com/user-attachments/assets/9bafbdbd-3c2b-4988-90e1-d4fda5a888d3)

## Video Testing
* [Loading Combat Screen from Main Screen](https://imgur.com/i1GCkSz)
* [Combat Screen Activation at Enemy Contact](https://imgur.com/HLjX46k)