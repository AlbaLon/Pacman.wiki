Design

Narrative structure

Pac-Man Arrangement continues with the initial premise of its predecessor version: we control a yellow sphere with a mouth that opens and closes every second in a maze, whose purpose in the game is to gobble up the so-called "pac-dots", luminescent dots that cover the corridors and nooks of the labyrinth in which the game’s action takes place.

The first differences in relation to the 1980’s Pac-Man would be the three-dimensional environment, a new enemy ghost ("Kinky"), a much more limited number of levels (23, in contrast to the 255 that had the original) and the presence of a visual narrative evolution. making use of five different "worlds" or scenarios and a final boss, something unusual for the type of game that was Pac-Man (at least at that time).

As always, Pac-Man's objective will be eating all the pac-dots in the screen and deal with the ghosts that chase him, although this time he will attempt to defeat them and not just try to escape from them.

Analysis of each level
(difficulty, items / power-ups / enemies / bosses/ collision layout)

As mentioned above, Pac-Man Arrangement has five different worlds and each one of them searches for the implementation of new mechanics to the game, such as the dash and jumping.

The main idea for the level design is simple: every time the scenario changes, the first appearance of this will be only with the presence of the basic mechanics, in summary, when the background changes, in that new level won’t be new mechanics other than dodging ghosts and hunting them right after consuming “power pellets” (luminescent spheres bigger than pac-dots which give Pac-Man the power to eat the ghosts) until having eaten all of the pac-dots in the scene - this is what we will call “basic Pac-Man features”. Right after those levels, the next one will be focusing on the implementation of dashes or of jumping.

The next scheme explains the design of the levels:

WORLD
STAGE
DESIGN PURPOSE
DESCRIPTION












0 - ‘Toy Box World’
(levels 1 to 2)
1






Introduce the basic
features










Childish looking scenarios made out of blocks of different vivid colours, resembling the aesthetics of a playground or a toy box, as its title says

2






stage 1 + introducing the dash

























1 - ‘Retro World’
(levels 3 to 6)
3






basic features






















The appearance of this world is a clear reference to the aesthetic of the original 1980 Pac-Man, with the black background and electric blue neon walls.
4



5



6


























2 - ‘Water World’
(levels 7 to 10)
7
























An aquatic world, the first two levels with natural platforms and algae and the last two with artificial platforms above sea level
8





9



10


























3 - ‘Green World’
(levels 11 to 14)
11
























A jungle world, the first two levels are more lively and eye-catching and the last two are more gloomy
12



13



14





















4 - ‘Ancient Ruins’
(levels 15 to 18)
15



















levels endowed with an architecture similar to that of the Mayan, Inca and Aztec civilizations, with earthy, ocher, brown and gold colours








16



17



18

























5 - ‘Monster Secret Base’
(levels 19 to 22)
19






















technological world with an industrial aesthetic; the presence of greenish and gray tones predominates, providing a metallic appearance to all the machinery
20



21



22















Last Boss
(level 23)
FINAL ROUND


















follows the aesthetics of the previous world, mechanical ambience


Gameplay 

(Describe the mechanics of how the player actually plays the game. What rules does the game implement? What objects need to be defined, what events need to be raised, and what actions are fired for each event? It may be useful to break the objects down into subcategories - player character, 'non-player characters' (e.g. 'monsters'), room objects (walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits etc.), controller objects etc.)

Playable characters

Sprite
Name
Description

Pac-Man
The main character, a yellow sphere with mouth and eyes whose main purpose is eating pac-dots and escaping from ghosts. Has 3 lives.


Enemies

Ghosts

Sprite
Name
Description

Blinky - ‘Urchin’
The red one, the leader of the ghost gang and the most aggressive one, in chase mode it will be very difficult to get rid of him by giving him the slip.

Pinky - ‘Romp’
The pink one, in this version is still a male but later would be represented as a female. In chase mode tends to block your way by trying to get in front of the player (ambush-maker).

Inky - ‘Stylist’
The blue one, has unpredictable movement patterns and acts a bit randomly.

Clyde - ‘Crybaby’
The orange one, as its nickname says, it's sort of a "crybaby", tends not to get close to the player and stays out of the action.

Kinky - ‘?????’
The golden one, the fifth, the new ghost. Doesn't chase the player, instead, chases other ghosts to fuse with them and create new mini-boss ghosts with new appearances and new characteristics and powers.


As seen in the previous table, each ghost has its own ‘personality’, meaning the five of them have their own modus operandi and their objectives. In addition, all ghosts have three patterns or modes of behaviour: ‘chase’, ‘scattered’ and ‘frightened’ or ‘vulnerable’.

Scattered mode: is a momentary break from chase mode, which consists of stopping chasing Pac-Man and heading aimlessly around a corner.

Chase mode: this mode consists of a constant chase towards Pac-Man until it is interrupted by one of the other two modes. Each ghost, following his own personality, will chase Pac-Man in his own pattern, for example, Blinky will go straight to Pac-Man, Pinky will try to block his path, Inky will have a more or less random path and Clyde will go freelance. Kinky does not have chase mode as Pac-Man is not his target.

Frightened mode: this mode is activated for all ghosts when Pac-Man consumes a 'Power Pellet', leaving them vulnerable for about 5.5 seconds. While the ghosts are in this mode they can be eaten by Pac-Man; if this were to happen, a pair of eyes would shoot out from the 'crime' scene to the ghost spawn location.

Consuming 1 ghost brings the player 200 points; if, right after, another ghost is consumed, chained, the score goes up 400 points, a third ghost contributes 800 points, a fourth 1600 and finally a fifth another 3200 points more.

It is worth mentioning that if one of these ghosts is a fusion of Kinky with another, the consumption of this will be equivalent to the points deserved by the order mentioned above but multiplied by 2.

Fusions

The addition of kinky, the fifth ghost, changes the gameplay considerably. This is due to the fact that its function is to merge with the other four ghosts, creating four new mini-bosses with new powers.

Sprite
Name
Description

Blinky + Kinky
Blinky turns into an angry boxing bull who will charge Pac-Man with a quick sprint when Pac-Man is in the same aisle as it.

Pinky + Kinky
Pinky transforms into a rabbit and gets the ability to jump wherever Pac-Man is (the landing location gets printed to the floor with circles before it gets to it.

Inky + Kinky
Inky gets a new cool pair of glasses and the ability to create a shadow-clone of itself on the other side of the screen.

Clyde + Kinky
Clyde turns obese and also gets a new power which allows it to create 20 addicional pac-dots, aiming to make Pac-Man stay in the level longer.




Final Boss

Sprite
Name
Description



Final Boss





Bonus items


a

Controls

Pac-Man Arrangement, at least the 1996 original arcade version, was released inside a pack of Namco’s best games called “Namco Classic Collection Vol.2” and was one of the last games to be made using the ND-1 hardware. The control panel used in that arcade machine is the following one: 




As it can be seen, it is a very simple control system: two red joysticks for mobility, one yellow button for firing, two buttons for starting the game and for the coin and finally two buttons for the exit and to pause the game.

Moving on to the explanation of the operation of each part of the control panel, it can be appreciated that there are two different types of input peripherals: the joystick and the buttons.

The first one is a controller used to determine the position and movement of the character being controlled by the player on the screen. The person controlling the joystick grabs the red ball on top of the metallic stick and moves it wherever they want to bring their character to. Next, the joystick translates this movement input to useful information for the arcade machine, making the character move where the player wants and how the player wants. When the player moves the joystick to the left, the computer in the arcade machine moves the character to the left, taking into account the direction and time in which it has been moved. This controller can be “substituted” in our project to the keys “WASD” or the keyboard arrows, to replace the source of movement input.

Following with the next control element we should focus on the buttons, parts that when exerting force with the finger on them generate an action, such as starting the game, opening the slot to retrieve a coin, exiting or pausing the game or firing a projectile, actions that have the buttons of the Namco Classic Collection Vol.2 arcade machine control panel.

In this project, our proposal is to exchange those buttons to the keys “Enter” (to start the game), “Esc” (to exit the game) and “Pause” (to pause the game). We do not need the fire button because our game only requires movement inputs.





