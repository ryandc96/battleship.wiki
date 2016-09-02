##Files in /src##

*DeploymentController.vb*
	
 The DeploymentController controls the players actions
during the deployment phase.

*DiscoveryController.vb*

The battle phase is handled by the DiscoveryController.

*EndingGameController.vb*

 The EndingGameController is responsible for managing the interactions at the end of a game.

*GameController.vb*

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

*GameLogic.vb*

Main game loop; Loads resources, handles user inputs and draws/refreshes the screen.


*GameLogic.vb

Responsible for opening/closing of the graphics window, with initial loading screen and music.
Loads resources, handles user inputs and draws/refreshes the screen.

*GameResources.vb*

Responsible for handling all the games resouces.
Loads and stores sounds, music, images and fonts.

*GameState.vb*

The GameStates represent the state of the Battleships game play.
This is used to control the actions and view displayed to the player.

*HighScoreController.vb*

Controls displaying and collecting high score data.

*MenuController.vb*

The menu controller handles the drawing and user interactions
from the menus in the game. These include the main menu, game
menu and the settings menu.

*UtilityFunctions.vb*

This includes a number of utility methods for drawing and interacting with the Mouse.


##Files in /src/Models##

**
**
**
**
**
**
**
Name: TileView.vb
Description: The values that are visible for a given tile.

Name: Tile.vb
Description: The game tile to be used, it knows its location and if a ship has been shot previously.

Name: ShipName.vb
Description: This file describes the names of all the ships in the game.

Name: Ship.vb
Description: This is the ship class. All the information about a ship are encapsulated inside it. Details: shipname,size,numberofhits,and if it has been deployed or destroyed.

Name: SeaGridAdapter.vb
Description: Allows the player to change their view of the sea. Whenever a ship occupies a tile the sea tile will be changed into a ship tile. 

Name: SeaGrid.vb
Description: The sea display upon which the ships are deployed

Name: ResultofAttack
Description: 5 attributes of an enumeration describing the outcome of an attack action.

Name: Player
Description: The player has their own _PlayerGrid which is a normal seagrid where ships can be seen. This describes all the actions a player may make.
This includes all the deployment actions, attack results, result of a miss, scoring, hits, and shots.


