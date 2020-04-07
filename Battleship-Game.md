Welcome to the BattleShip wiki!

1. [Team and Title Details](#Team-and-Title-Details)
2. [Overview of the Gameplay](#Overview-of-the-Gameplay)
3. [Game Screen and Flow](#Game-Screen-and-Flow)
4. [User Interface](#User-Interface)
5. [Gameplay](#Gameplay) 
6. [Assets](#Assets)
7. [Files Description](#Files-Description)
8. [Tools for Conversion](#Tools-for-Conversion)
9. [Code Documentation](#Code-Documentation)
10. [Coding Standard](#Coding-Standard)
11. [TODO, BUG or FIXME)(#TODO,-BUG,-or-FIXME)

## Team and Title Details
1. Stefanus Liono - Team Leader - 102447641
2. Vanya Vaid - 102419284
3. Vincent Abraham Taufik - 102614403
4. Evan Sadler - 5859247

## Overview of the Gameplay

The game is played on four grids, two for each player. The grids are typically square – usually 10×10 – and the individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid, the player records their own shots.

Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The type of the ship determines the number of squares for each ship. The ships cannot overlap (i.e., only one ship can occupy any given square in the grid). The types and numbers of ships allowed are the same for each player. These may vary depending on the rules.

## Game Screen and Flow
This is the display screen containing the menu. There is space to enter your name and on top bar there are other options for new game and so forth.

![](https://github.com/ivychiew/Battleship/wiki/splashupdated.png)


![](https://i.pinimg.com/originals/15/dc/7c/15dc7c8870a8d599ad314db54d12fe9c.jpg)

Both teams receive empty grids and choice of ships for player 1 to place on their individual grid. The opponent needs to draw x on their grid to signify their moves in the game.


![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/65/Battleship_game_board.svg/1200px-Battleship_game_board.svg.png)

The next gameplay joins the grids to show the ships placed by player 1 and the crosses from opponent. Shows which ships are damaged and what shots are missed (by the opponent).

![](https://lh3.googleusercontent.com/proxy/JYJO7pekdsCFGEmilcG0hOD637IZxSSjF0cQ035BRxrz7UhL4XkGNODgZMWanW7KfsOxgBNWkFqIk2EIchZWImuD28h9tQEHTt4-vkQUfmpaj2Ij5EW2gSPI5qH51F--)

Final screen shows player the score and give the option to play again. This is the final screen.





![](https://github.com/ivychiew/Battleship/wiki/endgamescore.png)







## User Interface

1. [Game Screen](#Game-Screen)
2. [Hit](#Hit)
3. [Miss](#Miss)


## Game Screen
[[https://github.com/Purelime/battleship/blob/master/game%20screen.PNG]]

This is the initial screen seen upon startup of the game. The program randomly placed for the player's ships and the enemy's ships. It is separated into two sides, which is the player's ships are on the left side, and the enemy's ships are on the right side. Player attack enemy by click one area of the enemy side. The player will also see attacks against himself drawn on that side of the screen when he begins to crossfire with the enemy. Finally, his attacks will be shown on the right hand of the screen, the second graph. Attacks will show up a red cross-block if they hit, and a dot with yellow background colour if they miss.

## Hit
[[https://github.com/Purelime/BattleShip/blob/master/hit%20(enemy's%20ship).PNG]]

This is a screenshot taken when the player's attacks hit on the enemy's ship. It will turn the enemy's area into red cross-block.

[[https://github.com/Purelime/BattleShip/blob/master/hit%20(player's%20ship).PNG]]

This is a screenshot taken when the enemy's attacks hit on the player's ship. It also will turn the player's area into red cross-block

## Miss
[[https://github.com/Purelime/BattleShip/blob/master/miss%20(enemy's%20ship).png]]

This is a screenshot taken when the player's attacks miss on the enemy's ship. It will turn the enemy's area into a dot.

[[https://github.com/Purelime/BattleShip/blob/master/miss%20(player's%20ship).PNG]]

This is a screenshot taken when the enemy's attacks miss on the player's ship. It also will turn the player's area into a dot with the yellow background colour.

## Gameplay

Before the game starts
Each player must
* secretly arranges their ships on their own grid
* the ships can be arranged either horizontally or vertically
* the ships can't overlap. (a ship can't occupy a given square that is occupied by another ship)
* Different Ship have different Sizes

**Class of Ship / Size**
  1. Carrier      _5_
  2. Battleship   _4_
  3. Cruiser      _3_
  4. Submarine    _3_
  5. Destroyer    _2_

(Note: there are many variations of the game, the ships' size and the number of ships allowed on the grid may be different)

The game starts in a series of rounds. Each player takes a turn announcing the square they want to shot at. The opponent will announce whether or not the square is occupied by a ship.

If it's a "hit" the player, who got hit, must mark it on their grid. Each player will keep track of their "hits" or "misses" by marking the square with a red pen for hit and/or another pen can be used to mark a "miss". When all of the squares of a ship have been hit, the player, who owns the ship, announce the sinking ships.
If one of the player's ships have been sunk, that player will lose the game. If both players' ships are all sunk by the round, the game is a draw. 

reference
https://en.wikipedia.org/wiki/Battleship_(game)

## Assets

1. Ship textures
2. Sound Effects
3. Water Textures
4. Explosion Effects
5. "Miss" water splash Effects
6. Damaged ship textures
7. Destroyed ship textures

## Files Description

**List of all files**

### src 
The files in **src** folder

* DeploymentController.vb

_Description_: The DeploymentController controls the players' actions during the deployment phase.

* DiscoveryController.vb

_Description_: The battle phase is handled by the DiscoveryController. it handles input during the discovery phase of the game.
* EndingGameController.vb

_Description_: The EndingGameController is responsible for managing the interactions at the end of a game. Draw the end of the game screen, shows the win/lose state
* GameController.vb

_Description_: The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
* GameLogic.vb

_Description_: GameLogic is responsible for loading resources and running the game.

* GameResources.vb

_Description_: Gets a Font Loaded in the Resources

Gets an image loaded in the Resources

Gets a sound loaded in the Resources

Gets the music loaded in the Resources

The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

* GameState.vb

_Description_: The GameStates represent the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.

* HighScoreController.vb

_Description_: Controls displaying and collecting high score data.

* UtilityFunctions.vb

_Description_: This includes a number of utility methods for drawing and interacting with the Mouse.

### Model 
There's a folder **Model** in the **src** folder

* AIHardPlayer.vb

 _Description_: AIHardPlayer is a type of player. This AI will know directions of ships. When it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If the Ship is not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

* AIMediumPlayer.vb

_Description_: The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship. Similar to AI hard player but this AI is not as "smart" as AI hard player.

* AIOption.vb

_Description_: enumeration for different AI levels.

* AIPlayer.vb

_Description_: The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. AI player is not as "smart" as AI medium player.

* AttackResult.vb

_Description_: AttackResult gives the result after a shot has been made.

* BattleShipsGame.vb

_Description_: The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

* Direction.vb

_Description_: The direction the ship can be oriented. enumeration for the direction.

* ISeaGrid.vb

_Description_: The ISeaGrid defines the read-only interface of a Grid. This allows each player to see and attack their opponent's grid. 

* Player.vb

_Description_: Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

* ResultOfAttack.vb

_Description_: The result of an attack.

* SeaGrid.vb

_Description_: The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.vb

_Description_: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship.vb

_Description_: A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It is able to add tiles remove hits taken and if it's deployed and destroyed.

* ShipName.vb

_Description_: The names of all of the ships in the game

* Tile.vb

_Description_: Tile knows its location on the grid, if it is a ship and if it has been shot before

* TileView.vb

_Description_: The values that are visible for a given tile.

* MenuController.vb

_Description_: The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, the game menu and the settings menu.

### Resources

The files in **Resources** folder

* animations

_Description_: contain files that draw the splash screen and startup of the game.
* bundles

_Description_: contain files for images, sound, and text dialog.
* fonts
 
_Description_: contain fonts used in the game.
* Font folder

_Description_: This folder contains the font of the game.

* Images folder

_Description_: This folder contains all the images of the battleship game.

* Panels folder

_Description_: This folder contains the FileDialog of the battleship game.

## Tools for Conversion

Tools that can be used:

* Carlosag Code Translator: [Link](https://www.carlosag.net/tools/codetranslator/)
* Telerik Code Converter: [Link](https://converter.telerik.com/)
* Developer Fusion: [Link](https://www.developerfusion.com/tools/convert/vb-to-csharp/)
* IC Sharp Code Converter: [Link](https://codeconverter.icsharpcode.net/)

## Code Documentation

Looking through the codebase, the program is currently quite well-documented structure-wise however the comments may need to be updated if there are any changes in-game logic. Comments are currently in an XML format, providing additional context to the comments and allowing integration with visual studio. The XML needs to be adjusted to work with C# however it appears that just replacing the triple apostrophes with triple slashes should work, however further integration work may be required.

## Coding Standard

# [C Sharp Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

# Naming Conventions
* Use namespace qualifications.
* Qualified names can be broken after a dot (.) if they are too long for a single line.

# Layout Conventions
* Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces).
* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent.
`if ((val1 > val2) && (val1 > val3))
{
    // Take appropriate action.
}`

# Language Guidelines

## String Data Type

* Use string interpolation to concatenate short strings.
Implicitly Typed Local Variables
* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
* Do not use var when the type is not apparent from the right side of the assignment.
* Do not rely on the variable name to specify the type of the variable. It might not be correct.
* Avoid the use of var in place of dynamic.
* Use implicit typing to determine the type of the loop variable in for and foreach loops.

## Unsigned Data Type

* In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.

## Arrays

* Use the concise syntax when you initialize arrays on the declaration line.

## Delegates

* Use the concise syntax to create instances of a delegate type.

## try-catch and using Statements in Exception Handling

* Use a try-catch statement for most exception handling
* Simplify your code by using the C# using statement. If you have a try-finally statement in which the only code in the finally block is a call to the Dispose method, use a using statement instead.

## && and || Operators

* To avoid exceptions and increase performance by skipping unnecessary comparisons, use && instead of & and || instead of | when you perform comparisons.

## New Operator

* Use the concise form of object instantiation, with implicit typing, as shown in the following declaration.
* Use object initializers to simplify object creation.

## Event Handling

* If you are defining an event handler that you do not need to remove later, use a lambda expression.

## Static Members

* Call static members by using the class name: ClassName.StaticMember. This practice makes code more readable by making static access clear. Do not qualify a static member defined in a base class with the name of a derived class. While that code compiles, the code readability is misleading, and the code may break in the future if you add a static member with the same name to the derived class.

## LINQ Queries

* Use meaningful names for query variables.
* Use aliases to make sure that property names of anonymous types are correctly capitalized, using Pascal casing.
* Rename properties when the property names in the result would be ambiguous. For example, if your query returns a customer name and a distributor ID, instead of leaving them as Name and ID in the result, rename them to clarify that Name is the name of a customer, and ID is the ID of a distributor.
* Use implicit typing in the declaration of query variables and range variables.
* Align query clauses under the from clause.
* Use where clauses before other query clauses to ensure that later query clauses operate on the reduced, filtered set of data.
* Use multiple from clauses instead of a join clause to access inner collections. For example, a collection of Student objects might each contain a collection of test scores. When the following query is executed, it returns each score that is over 90, along with the last name of the student who received the score.

## TODO, BUG or FIXME

This document consists of the list of TODO, BUG or FIXME comments in the code base everyone should know about.

*List of all files*

- DeploymentController.vb

-----Line 118: FIXME

-----Line 119: FIXME

-----Line 122: FIXME

-----Line 123: FIXME

-----Line 133: BUG

-----Line 134: BUG

-----Line 135: BUG

-----Line 138: FIXME

-----Line 139: FIXME

-----Line 146: FIXME

-----Line 147: FIXME

- GameController.vb

-----Line 84: FIXME

-----Line 96: FIXME

- MenuController.vb

-----Line 117: TODO

-----Line 127: TODO

-----Line 140: TODO

-----Line 175: BUG

- UtilityFunctions.vb

-----Line 101: TODO

-----Line 121: BUG