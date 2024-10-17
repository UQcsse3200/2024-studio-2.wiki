## Overview ##
Upon the defeat of an enemy NPC, the entity is transformed into a "friendly" version of itself. This new friendly NPC can then participate in combat alongside the player, providing support and assistance. The conversion process involves altering the entity’s AI, behaviour, animations, and attributes to reflect its new role as an ally. This not only changes the entity's interaction with the player but also adjusts its behaviour towards other enemies, making it a valuable asset in the player's team.

## Methods Called ##
On the game win screen, `spawnConvertedNPCs(defeatedEnemy)` is called. This method systematically converts the enemy into a friendly NPC by removing components specific to its hostile nature, such as attack capabilities and enemy AI behaviours. It then replaces these with a friendly AI controller that enables cooperative behaviours like wandering near the player, avoiding other enemies, and pausing to interact with the player or other friendly NPCs.

### Steps in the Conversion Process:

* **Remove Enemy Components:** Enemy-specific components such as TouchAttackComponent and CombatStatsComponent are removed to disable hostile behaviours.
* **Update AI Behaviour:** The enemy's aggressive AI is replaced with a friendly AI that includes tasks like wandering around, pausing to interact, and avoiding other enemies, making the NPC act more like an ally.

* **Adjust Animations:** The entity's animations are updated to reflect its new friendly status, using configurations that are specific to friendly NPCs, such as idle or float animations.

* **Enhance Interaction:** Event triggers are added to facilitate interactions with the player.

### Entity-Specific Documentation 
Each entity has unique characteristics like whether they provide general game hints, quest specific hints, drop items that can prove fruitful later etc. Their details can be found below: 

<div align="center">

| NPC    | Image                                                                 | Documentation Link                                             |
|--------|-----------------------------------------------------------------------|----------------------------------------------------------------|
| Chicken    | <img src="https://github.com/user-attachments/assets/c5e54335-a6e5-4415-a53d-ea59305a3cc7" width="100">  | [Chicken Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Chicken)                                  |
| Frog   | <img src="https://github.com/user-attachments/assets/83cdeb91-744b-4e99-859f-c6277f206c84" width="100">  | [Frog Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Frog)                                |
| Monkey | <img src="https://github.com/user-attachments/assets/e5ddd4f4-09eb-469e-aae9-b415f08f172b" width="100">  | [Monkey Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Monkey)                            |
| Bear  | <img src="https://github.com/user-attachments/assets/37b8b48e-dc0e-403f-be8e-bed91fdcf58d" width="100">  | [Bear Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Bear)                              |
| Eel  | <img src="https://github.com/user-attachments/assets/235cf4ac-4c5d-4a43-8642-375cb9c830e4" width="100">  | [Eel Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Eel)                              |
| Octopus   | <img src="https://github.com/user-attachments/assets/0b186df0-67c0-487b-8898-f035496ab8ff" width="100">  | [Octopus Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Octopus)                                |
| Bee | <img src="https://github.com/user-attachments/assets/75eddd83-6ab9-42fe-ac0d-218574d4b609" width="100">  | [Bee Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Bee) |
| Pigeon   | <img src="https://github.com/user-attachments/assets/add0272f-547e-431c-ba68-ad5e33eac8e7" width="100">  | [Pigeon Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Pigeon)                                |
| Bigsawfish | <img src="https://github.com/user-attachments/assets/b0e50e9f-0998-44f8-acec-95fe37f3efdd" width="100">  | [Bigsawfish Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Bigsaw-Fish)                            |
| Macaw  | <img src="https://github.com/user-attachments/assets/bc95b333-39c2-4680-9305-2b14f8793023" width="100">  | [Macaw Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Macaw)                              |

</div>

## Event Triggers ##
Triggered upon game win in combat.

* **Dialogue Initiation:** Upon conversion, the NPC can trigger dialogues or sound effects that provide hints or encouragement, using the `initiateDialogue` method from `NPCFactory`. 

* **Behavioural Adjustments:** Specific events like `PauseStart` and `PauseEnd` are used to manage how and when the NPC interacts with the player.

## Testing Plan
[EntityConverter Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/EntityConverter-Testing)