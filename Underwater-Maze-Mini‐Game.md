**Overview:**

*MazeUnderwater* is an underwater mini-game in the main game, where the player navigates through a maze to find the lost fish eggs. A big tide has scattered the Fish eggs, and it's the player's mission to recover as many FishEggs as possible while navigating through the underwater dark maze, avoiding dangerous sea creatures. The player controls the lost fish in the maze, and must safely find the eggs and make their way back home. The number of eggs collected directly impacts the medal the player earns, with more eggs leading to a better medal and score.

When the game starts the screen looks like this:
<img width="1278" alt="Screenshot 2024-09-29 at 9 59 45 PM" src="https://github.com/user-attachments/assets/821381a1-73a0-44e0-a363-cf16c285d66e">

**Background Story:**

After a powerful tide swept through the underwater world, group of precious fish eggs were separated from their home. Now, the fish must brave the dangerous waters filled with angler fish, electric eels, jelly fish and also the maze obstacles to rescue the fish eggs and find a way home. However, it’s not going to be easy. The maze is dark, and visibility is limited. The player can only see a small radius around the fish, increasing the challenge of the game.

**Main Objective:**

The goal is to collect as many fish eggs as possible while avoiding enemies such as the angler fish, electric eels, jelly fish and navigating through the maze. The more eggs you collect, the better score and medal the player will earn at the end of the game.

**Controls:**
* W S A D: Navigate the fish in four directions (Up, Down, Left, Right)

### Game Mechanics:

1. **Maze Navigation:**
   - The player moves the fish through a maze with limited visibility. Walls of the maze are represented as squares.
   - The maze design includes complex paths and traps, requiring players to carefully explore in order to find all the hidden fish eggs.

2. **Limited Sight Radius:**
   - The fish has a restricted sight radius, meaning players can only see a small area around the fish. This adds difficulty as players need to remember or guess the path while avoiding dangers.

3. **Fish-Egg Collection:**
   - The fish eggs are scattered throughout the maze. Collecting them is the main task of the game.
   - Each egg has a hit box, which allows the player to pick it up when they come into contact with it.

### UnderWater Maze Pop-Up###

Before the Underwater Maze mini-game starts, a pop-up screen will appear, providing players with important instructions. It will explain how to control the fish as it navigates through the maze, detailing the key actions and movements required to avoid obstacles and enemies. The pop-up will also introduce the main character, the fish, and any special items or challenges it will encounter along the way. The game's objective will be outlined, including how to successfully complete the maze, earn points, and avoid losing health. Additional information such as how to pause/ restart and exit the game will be there.

<img width="701" alt="Screenshot 2024-10-15 at 8 00 03 PM" src="https://github.com/user-attachments/assets/a2d49cb6-b828-4cec-9736-f1232677ea05">

### Fish 

The fish and it's particle effects are shown in the image below: 

<img width="188" alt="Screenshot 2024-10-15 at 1 58 00 PM" src="https://github.com/user-attachments/assets/cdbfca94-c66a-447b-bf64-d37e8e98be17">

More information about the [particle effect](https://github.com/UQcsse3200/2024-studio-2/wiki/Particle-Effects)
### Fish Eggs: 

<img width="325" alt="Screenshot 2024-09-29 at 9 59 57 PM" src="https://github.com/user-attachments/assets/be82545c-9a71-4f17-91fb-34b960c0c183">

<img width="1269" alt="Screenshot 2024-09-29 at 10 26 34 PM" src="https://github.com/user-attachments/assets/0e83ff0f-5e49-4096-84f4-121c5fdcedc5">

#### Fish Animation ####

<img width="970" alt="Screenshot 2024-10-15 at 7 59 10 PM" src="https://github.com/user-attachments/assets/ae359f0a-7cc5-4c9f-a50e-695ab48d646c">

4. **Medal System:**
   - The number of eggs collected determines the medal the player receives at the end of the game:
     - Bronze for a small number of eggs.
     - Silver for a moderate collection.
     - Gold for collecting most or all of the eggs.
   - Medals and scores are saved for future reference.

### Enemies and Hazards:

1. **Angler Fish:**
   - The Angler Fish is the main antagonist of the game. It chases the player throughout the maze using a pathfinding algorithm.
   - It deals 20 damage upon collision and poses a significant threat to the fish.
   - The Angler Fish has a bounding box that determines its hit area, and it chases the player based on the maze's pathfinding system.

The angler Fish turns red showing danger as the game difficulty increases:

<img width="565" alt="Screenshot 2024-09-29 at 10 32 41 PM" src="https://github.com/user-attachments/assets/dbab251f-fe44-4975-b180-5532f38c60a8">

#### Angler Fish Animation ####

<img width="971" alt="Screenshot 2024-10-15 at 7 57 40 PM" src="https://github.com/user-attachments/assets/b04108d8-f4e4-4a04-9a33-fd5a23f4c571">

2. **Electric Eel:**
   - The eels have no light source when they are not charged and can appear to pop out at the player.
   - If the player is hit by an eel, the fish is stunned for a short time.
   - The eel's stun effect temporarily freezes the fish, making it easier for other enemies (like the Angler Fish) to catch up.
   - Eels also illuminate parts of the maze when they stun the player, giving the player a brief view of the surrounding area. 
   - They deal 5 damage upon contact.

The electricity from the Eel:

<img width="657" alt="Screenshot 2024-09-29 at 10 01 53 PM" src="https://github.com/user-attachments/assets/b630fb32-279d-4985-803b-65a548303cd4">

#### Electric Eel Animation ####

<img width="968" alt="Screenshot 2024-10-15 at 7 58 56 PM" src="https://github.com/user-attachments/assets/ec554d85-0144-4c6b-9024-0ecb3de3b6be">

3. **Jellyfish:**
   - Jellyfish float through the maze and can deal 10 damage when they come into contact with the fish.
   - There are green and blue jellyfish.
   - The blue jellyfish have unpredictable movement, but are slow
   - The green jellyfish continually patrol between two points and are faster.
The jellyfish add another layer of difficulty for the player.

<img width="175" alt="Screenshot 2024-10-15 at 1 49 29 PM" src="https://github.com/user-attachments/assets/8a0147a2-74c2-4328-a602-3b68ba71a7cf">

#### Jelly Fish Animation ####

<img width="974" alt="Screenshot 2024-10-15 at 7 59 32 PM" src="https://github.com/user-attachments/assets/3a8d5d76-d8bd-4d2d-a5c7-17d6be77deea">

<img width="971" alt="Screenshot 2024-10-15 at 7 59 51 PM" src="https://github.com/user-attachments/assets/b89035df-a055-40f4-b0ca-4b5f4bada26a">

4. **Octopus:**
   - The octopus will be harmful, affecting the fish. 

<img width="256" alt="Screenshot 2024-10-15 at 1 46 53 PM" src="https://github.com/user-attachments/assets/5bde86c1-9d80-4ecc-916b-dcd0e8368cf8">

   - When the fish collides with the octopus, it will release a splash of ink on the screen.

<img width="981" alt="Screenshot 2024-10-15 at 1 48 12 PM" src="https://github.com/user-attachments/assets/7b480e1c-93a5-492e-bc91-5015cfcfc8ca">

#### Octopus Animation ####

<img width="971" alt="Screenshot 2024-10-15 at 8 00 26 PM" src="https://github.com/user-attachments/assets/0b0bb271-b581-413c-89e1-9cfcd8cf122a">

** Friendly Turtle **: 
   - The turtle will be a friendly creature, not an enemy. 
   - It won’t harm the fish, but instead, it will carry fish eggs on its back.

<img width="162" alt="Screenshot 2024-10-15 at 1 47 34 PM" src="https://github.com/user-attachments/assets/bc730661-fc64-4cf1-bfe0-f30b06e58177">

#### Turtle Animation ####
<img width="973" alt="Screenshot 2024-10-15 at 8 01 16 PM" src="https://github.com/user-attachments/assets/1ab006e6-a657-4564-b4ba-572277ca6bec">

Enemies (Angler Fish, Electric Eel, Jelly Fish and the Octopus):

<img width="642" alt="Screenshot 2024-09-29 at 10 00 04 PM" src="https://github.com/user-attachments/assets/df76195b-e4e6-4ce3-903d-ac20525826c3">

### Health and Damage System:

- Angler Fish starts the game with 100 health points.
- Each collision with an enemy reduces health:
  - Angler fish: 20 damage.
  - Jellyfish: 10 damage.
  - Electric Eel: 5 damage.
  - Octopus: 15 damage
- If the fish's health reaches zero, the game ends, and the player is taken to the end-game screen.

<img width="348" alt="Screenshot 2024-09-29 at 10 27 11 PM" src="https://github.com/user-attachments/assets/43da79da-888e-436b-bcfb-df8335128d7b">

Also, in the this game, indicators display the amount of health lost when the fish collides with enemies, showing how much is subtracted from 100, while collecting fish eggs shows how much score is added. Here are some images below for reference: 

In the image below, the fish collects a fish egg, which increases the score by 1.

<img width="219" alt="Screenshot 2024-10-15 at 7 36 34 PM" src="https://github.com/user-attachments/assets/4f894403-5d80-431d-afc5-c4515b37d21d">

In these images below, the fish collides with enemies, showing how much health is subtracted from 100. **Note: The turtle does not indicate anything as it does not harm the fish.

Fish colliding with the enemy Angler Fish: 

<img width="265" alt="Screenshot 2024-10-15 at 7 39 11 PM" src="https://github.com/user-attachments/assets/627eec87-387f-4299-a525-88481ab340c7">

Fish colliding with the enemy Electric Eel: 

<img width="212" alt="Screenshot 2024-10-15 at 7 41 24 PM" src="https://github.com/user-attachments/assets/6d2fbfd5-832e-4105-b5da-b5ab3ef151f6">

Fish colliding with the enemy Jelly Fish: 

<img width="192" alt="Screenshot 2024-10-15 at 7 28 45 PM" src="https://github.com/user-attachments/assets/629e298c-0d56-45c4-af4c-3d369505e57b">

Fish colliding with the enemy Octopus: 

<img width="296" alt="Screenshot 2024-10-15 at 7 42 32 PM" src="https://github.com/user-attachments/assets/4a94cef6-1ad8-496b-909d-3498d1ff9526">

### Maze/ Path finding
The MazeUnderwater game features a dynamic pathfinding system used primarily by the Angler Fish to chase the fish through the maze. The path finding algorithm allows the Angler Fish to navigate around walls and obstacles, following the fish's movements without getting stuck. This adds a level of difficulty, as the player must constantly avoid being cornered by the Angler Fish while searching for the lost fish eggs. The maze's complexity and the limited sight radius of the player make the pathfinding a crucial aspect of the game, forcing players to think strategically while exploring.

### Status Effects
In MazeUnderwater, different enemies apply unique status effects on the player, making each encounter a new challenge. The key status effects include:

Stun (Electric Eel): When the player is hit by an Electric Eel, the fish is briefly stunned, losing control for a short duration. While stunned, the Electric Eel also illuminates parts of the maze, giving players a temporary advantage in navigating the maze. This effect is a double-edged sword that can help the player get their bearings, but also could lead to them getting hit by a combo attack from multiple enemies.

Pause (Enemies): When the enemies run into the player, they are stunned from a brief period. This prevents the player being hit repeatedly and dying instantly.

### Scoring and Medals System
In MazeUnderwater, the scoring and medal system is based on the number of fish eggs collected by the player. The more fish eggs the player collects, the higher the medal they earn at the end of the game. The game ends once all fish eggs are collected or the player loses all health (out of 100). This system motivates players to explore the maze and strategically collect as many eggs as possible while avoiding enemies.

- A score is calculated based on the number of eggs collected.
- A scoreboard displays the player’s performance and awards a medal based on the number of eggs collected.

The High Score is now saved and carried over for the next gameplay session.

<img width="210" alt="Screenshot 2024-10-15 at 1 50 20 PM" src="https://github.com/user-attachments/assets/ddbf41b6-8258-456e-b965-983d064ed72a">

Medal Criteria:

Bronze Medal: Collect 8 fish eggs.
Silver Medal: Collect 12 fish eggs.
Gold Medal: Collect 16 or more fish eggs.

<img width="313" alt="Screenshot 2024-10-01 at 2 32 14 PM" src="https://github.com/user-attachments/assets/47f270d6-3acf-42ee-925e-a2eb15db26a4">

### End Game Screen and the change of Screen Colour:

After the fish successfully exits the maze, the game will display an end-game screen showing the player’s score, collected medals, and the two options to retry or exit to the Main game screen, also the game's medals will change to reflect the player's performance:

Screen without medals: If the player collects fewer than 8 fish eggs (no medal earned).

<img width="1279" alt="Screenshot 2024-10-15 at 1 54 59 PM" src="https://github.com/user-attachments/assets/d2216062-2a3a-47aa-8a66-a6be0e114ae4">

Bronze Screen: If the player collects 8 or more but fewer than 12 fish eggs, corresponding to a Bronze Medal.

<img width="1280" alt="Screenshot 2024-10-15 at 1 53 00 PM" src="https://github.com/user-attachments/assets/3f0318c5-4a68-4e62-b6cd-89ff99f98191">

Silver Screen: If the player collects 12 or more fish eggs, corresponding to a Silver Medal.

<img width="1281" alt="Screenshot 2024-10-15 at 1 53 47 PM" src="https://github.com/user-attachments/assets/b58015cd-06a9-49be-934a-7128797e6fd9">

Gold Screen: If the player collects 16 or more fish eggs, corresponding to a Gold Medal.

<img width="1282" alt="Screenshot 2024-10-15 at 1 54 20 PM" src="https://github.com/user-attachments/assets/39a67a95-3673-4d7a-bed4-ef0790317a45">

### Lighting Design Decisions
- A limited sight radius was chosen as it fit the theme of a dark underwater labyrinth while also leading to more tense gameplay.

<img width="539" alt="Screenshot 2024-10-01 at 11 27 22 AM" src="https://github.com/user-attachments/assets/99291889-0270-470a-8de4-522f831abc05">

- The angler lighting was made to change colour from green -> yellow -> red-orange -> red as more fish eggs were collected and the difficulty of the game increased. This colour scheme was chosen as green is a colour typically associated with safety whereas red is typically associated with danger. This gives a clear visual indication of difficulty to the player and leads to more tense gameplay.

<img width="310" alt="Screenshot 2024-10-01 at 11 18 47 AM" src="https://github.com/user-attachments/assets/a8d786c0-9423-48f2-b0f2-5e43b85238c2">

<img width="202" alt="Screenshot 2024-10-01 at 11 18 38 AM" src="https://github.com/user-attachments/assets/68a64f99-abe1-4d86-99b1-5371e9e6cf57">

- Small blue and green lights were added to the jellyfish as this fits the underwater aesthetic

<img width="288" alt="Screenshot 2024-10-01 at 2 55 56 PM" src="https://github.com/user-attachments/assets/2014a2de-2f91-463c-babd-f3be7ad82b49">

- A white flickering light appears when the eel is charged with electricity or when it electrocutes the player. This was added to create more juice for the eel.

<img width="387" alt="Screenshot 2024-10-01 at 11 23 07 AM" src="https://github.com/user-attachments/assets/9300c3e3-8dc9-4db5-96c1-7626fa63b93b">

<img width="224" alt="Screenshot 2024-10-01 at 11 23 58 AM" src="https://github.com/user-attachments/assets/b29ca2ff-3db7-41d7-aead-c005eae67106">

### Difficulty Testing
The game progressively gets harder as more fish eggs are collected. This makes the difficulty margin between the medal cutoffs more substantial.
Four methods were employed to increase the difficulty throughout the game. These were:
- Increase number of enemies
- Increase speed of enemies
- Dim lighting of player
- Dim lighting of enemies

To fine-tune the rate of difficulty increase, user-testing was conducted to get an estimate of how many tries it took players to reach each of the medal cutoffs. Our ideal targets were: a Bronze medal should be achievable in 1-3 tries. A Silver medal should take 3-8 tries. Gold was made to be difficult for testers who played the minigame a lot.

### Wireframes
<img width="396" alt="Screenshot 2024-10-01 at 11 02 09 AM" src="https://github.com/user-attachments/assets/61b14d6f-9c31-4c67-bd44-5becd4b77e15">

### UML Diagrams 
![image](https://github.com/user-attachments/assets/6b48ae8e-a7f9-4fa4-bf19-6ba8b94cb55a)

![image](https://github.com/user-attachments/assets/4a55b584-0ee8-47b7-b4b9-d862b0fba095)

![PHOTO-2024-10-02-02-31-21](https://github.com/user-attachments/assets/998bfc1d-0699-4c00-b142-2de385b1500e)

### Sequence Diagram 
<img width="1341" alt="Screenshot 2024-09-30 at 12 36 06 PM" src="https://github.com/user-attachments/assets/01a3a9bc-6a4a-485b-8ec4-f7757cf5a927">

### Testing Plans
For a comprehensive overview of the testing approach, including details on the classes that have been tested as well as those that remain to be tested, please refer to the [UnderWater Maze Testing Plan Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plan-for-MazeUnderwater-Mini%E2%80%90Game)