# App06: Zuul Style Text RPG with added features

## Description:
This is a text based RPG game made in Unity using C#. I have added extra features on top of the base requirements, mainly a basic UI and Buttons that automatically do basic features like movement and dynamic buttons for special features like opening chests and fighting.

## Requirements:
You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose you game should contain a minimum of 8 rooms for individual programmers, 12 rooms for a team of two and 16 rooms for a team of 3.
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use 
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognized command words
5. A clear single objective.

I have created a Zuul style game where the player is going though different layers of a dungeon, fighting monsters and looting chests.
1. I have a player object with energy and a score in the form of gold.
2. There are items that the player can collect when fighting monsters.
3. There is a 10 x 10 map with 4 rooms that randomly generate thought the map.
4. There are 8 command words that I have decided to tie to buttons for ease of use.
5. There is a clear objective. 

## Black Box Testing:

|Test No| Proposed Test | Data Entered | Expected Result| Actual Result|
| ------|:-------------:|:------------:|:--------------:|-------------:|
|01|Walk North|Press North Button|Player moves North|Player moves north|
|02|Walk South|Press South Button|Player moves South|Player moves South|
|03|Walk East|Press East Button|Player moves East|Player moves East|
|04|Walk West|Press West Button|Player moves West|Player moves West|
|05|Attack when outside of combat|Press Attack Button when outside of combat|The button will do nothing|The player can't press that button|
|06|Flee when outside of combat|Press the Flee button when outside of combat|The button will do nothing|The player can't press that button|
|07|Open Chest when not by a chest|Press the open chest button when not by a chest|The button will do nothing|The player can't press that button|
|08|Exit Floor when not by the exit|Press the exit floor button when not by an exit|The button will do nothing|The player can't press that button|
|09|Attack when in combat|Press the attack button when in combat|The player will attack the enemy|As expected|
|10|Flee when in combat| Press the flee button when in combat|The player will exit combat and take a bit of damage| As expected|
|11|Open chest when by a chest|Press the open chest button when in a chest room|The chest will open and one of 4 events will happen|As expected|
|12|Exit Floor when by the exit|Press the exit floor button when in an exit room|The player will go to the net level and the floor counter will increase|As expected|
|13|Can't walk that way|Try to move once you reach the walls of the map|"You can't go that way"|As expected|
|14|The players health changes|Engage in combat or find a health potion| The players health will decrease when taking damage and increase when finding a health potion|As expected|
|15|
|16|
|17|
|18|
|19|
|20|

## Game Walkthough:

Walkthough will be done though a live demonstration, but I will add some images here showing the following:

1. Walking in each direction
2. Opening a chest
3. Combat

[1](https://raw.githubusercontent.com/BNU-Comp-Zak/BlueJ-PartA/master/app6-TextRPG/img/%231.PNG)
[2](https://raw.githubusercontent.com/BNU-Comp-Zak/BlueJ-PartA/master/app6-TextRPG/img/%232.PNG)
[3](https://raw.githubusercontent.com/BNU-Comp-Zak/BlueJ-PartA/master/app6-TextRPG/img/%233.PNG)
[4](https://raw.githubusercontent.com/BNU-Comp-Zak/BlueJ-PartA/master/app6-TextRPG/img/%234.PNG)

## Application evaluation:

The game can be improved with the following:
1. Add more rooms.
2. Add more enemies.
3. Increase the difficulty, the deeper the player goes into the dungeon.
4. Add a shop system, so the player can spend their gold and get better weapons and armor.
5. Add a proper end goal, instead of "play until you die".


