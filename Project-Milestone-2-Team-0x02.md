1. What is the GitHub URL for your branch's commits?  
2. Which user stories did your team implement?  Include the text of those user stories here (but you do not need to include any associated graphics).
3. What problems did your team encounter during implementation?  How did you solve these?
4. Is there any missing functionality for those user stories?  If so, how does your team plan to address it?
5. How did each team member contribute to this milestone?
6. What did you learn or observe about the style, quantity or quality of the codebase that you were modifying? 
7. What platform(s), compiler, and build flags (TILES, WEBTILES, FULLDEBUG, etc.) did you use for testing?
--------------------------------------

1. Repo (Master Branch): https://github.com/CostnerMagill/CS498-RPG-Project
2. From our user stories we have implemented:
	1. Given that I am playing a retro game inspired RPG, I would like for an art style that is reminiscent of other previous games in the genre, while still being unique and interesting.
	2. As a player I want to see all the characters move with animations so that I feel like my character is moving in the world.
	3. Given that I am in the overworld, when I press the menu hotkey I am provided a menu that displays characters, inventory, options, save, and exit, no in game time has elapsed since opening the menu.
3. There was a small issue implementing User Story 2 that involved importing the animation frames into Godot. To solve this, we exported each animation frame as its own png file.
Connecting the party sub-menu to the pause menu was a big challenge that necessitated learning signals and clever communication between nodes in different scripts. When working on the tile map we considered User Story 1 that is asking for a retro RPG theme and we decided the best way to achieve this was to use this style in the tile set. For this user story, we had problems with the tile map tool in Godot 4.2 that kept causing the program to crash. We solved this problem by rolling the project back to Godot 4.1 which solved the issues with the tile map.
4.For User Story 1 we wanted to add an additional parallax layer under the starting floor which is a common scene attribute in retro RPGs but this has yet to be implemented.
5. Sean headed User Story 2, creating the character sprites and animations. Costner made the tile set to use for tile maps and implemented collision and visibility layers to the tile map.Justin worked on user story 1 by using Aseprite to create various icons to be used in the game. Jake worked on user story 3, creating the images and menus needed to work the pause menu.
6. When working with GDScript, there were several differences between other languages we have worked with. Two most notable differences were the signals system that Godot uses, and how scope is dealt with in Godot. The signals in Godot allow for the communication between different objects in the project, without the direct reference or inclusion of the objects like in more traditional languages. For scope, since objects can be children of other objects, parts of these children objects can also be accessed (if made public) by the parent object, without the direct inclusion in each of the objects scripts, which is different compared to traditional programming languages.
7. Godot, Aseprite, Libresprite