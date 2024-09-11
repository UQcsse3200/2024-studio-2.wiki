# Overview
All monkeys have the ability to throw bananas in the MainGame. This happens when the player enters a radius (currently set to 5 ingame units) of the monkey entity. 

The behavior of the banana is controlled by the projectile components and tasks, detailed here: --link to projectile stuff--, and is spawned in via an entity event attached to a monkey entity. This event calls the spawnBanana() method in the ForestGameArea class. 

The banana is currently a still image, with future plans of adding an animation.

![banana](https://github.com/user-attachments/assets/eec5b491-b8ca-472f-9926-880c580aa54d)
