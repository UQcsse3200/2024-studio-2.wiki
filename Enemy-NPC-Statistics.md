# Overview #

Enemy NPC strength varies within and between the different map settings. This page is dedicated to giving an overview of the strength of each of these enemies, as well as some other miscellaneous attributes.

## Strength Calculations ##

The enemy statistics have been implemented so that there is a gradient of strengths within each kingdom, with at least a weak enemy, and mediocre enemy and a strong enemy. To represent the overall strength of an enemy, the 'Base Stats' is calculated for each enemy with the following formula:

$`BaseStats = Health + Attack + Defense + 0.5 * Speed`$

Speed is deemed to have less importance as it only acts as a binary in combat, for which party moves first.

The statistics were calculated by comparison to the player character. Statistics for how much each attack does to the player and vice versa were calculated to give an approximate in-game strength value, and then tinkered with until reasonable.

See the 'Total Turns' in Column D in the Excel file: 
[Combat System & Enemy Stats Simulator.xlsx](https://github.com/user-attachments/files/17406260/Combat.System.Enemy.Stats.Simulator.xlsx)
The file also contains all the other calculation relevant to the stat choices.

## Base Statistics ## 
### Forest Biome ###
Chicken
* Total Base Stats: 75
* Health: 5
* Attack: 10
* Defense: 10
* Speed: 100
* Experience: 40

Monkey
* Total Base Stats: 102.5
* Health: 15
* Attack: 30
* Defense: 20
* Speed: 75
* Experience: 80

Bear
* Total Base Stats: 147.5
* Health: 25
* Attack: 55
* Defense: 30
* Speed: 37
* Experience: 200

### Underwater Biome ###
Frog
* Total Base Stats: 92.5
* Health: 10
* Attack: 60
* Defense: 10
* Speed: 25
* Experience: 60

Electric Eel
* Total Base Stats: 105
* Health: 20
* Attack: 20
* Defense: 15
* Speed: 100
* Experience: 100


Big Sawfish
* Total Base Stats: 123.5
* Health: 30
* Attack: 45
* Defense: 30
* Speed: 37
* Experience: 140

Octopus
* Total Base Stats: 100.5
* Health: 25
* Attack: 3
* Defense: 30
* Speed: 85
* Experience: 120

### Sky Biome ###
Bee
* Total Base Stats: 102.5
* Health: 5
* Attack: 25
* Defense: 5
* Speed: 135
* Experience: 60

Pigeon
* Total Base Stats: 120
* Health: 20
* Attack: 25
* Defense: 25
* Speed: 100
* Experience: 25

Macaw
* Total Base Stats: 124
* Health: 30
* Attack: 40
* Defense: 29
* Speed: 50
* Experience: 160


