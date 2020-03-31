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