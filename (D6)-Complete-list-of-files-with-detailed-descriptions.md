# src

DeploymentController.vb: _The DeploymentController controls the players actions during the deployment phase._	

DiscoveryController.vb: _The DiscoveryController controls the players actions during the battle phase._	

EndingGameController.vb: _The EndingGameController is responsible for managing the interactions at the end of a game._	

GameController.vb: _The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game._	

GameLogic.vb: _Opens a new Graphics Window, Loads Resources, Runs Game Loop, and then Frees Resources and Closes Audio, to end the program._ 	

GameResources.vb: _Loads all fonts, images, sounds, music, has functions to return/show/play these resources, and then frees them all after they have been used._ 	

GameState.vb: _The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player._ 	

HighScoreController.vb: _Controls displaying and collecting high score data. Data is saved to a file._ 	

MenuController.vb: _The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu._ 

UtilityFunctions.vb: _This includes a number of utility methods for drawing and interacting with the Mouse._ 

# src/Model
AIHardPlayer.vb: AIHardPlayer is a type of player which will know directions of ships
AlMediumPlayer.vb: The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship
AlOption.vb: AIOption controls shoots and hits.
AlPlayer.vb: the AIPlayer is a type of player which can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

AttackResult.vb: AttackResult gives the result after a shot has been made.
BattleShipsGame.vb: The BattleShipsGame controls a big part of the game which will add the two players to the game and make sure that both players ships are all deployed before starting the game.
Direction.vb: It controls the direction of the ship

ISeaGrid.vb: The ISeaGrid defines the read only interface of a Grid

Player.vb: Player has its own _PlayerGrid, and can see an _EnemyGrid

ResultOfAttack.vb: The result of an attack

SeaGrid.vb: The SeaGrid is the grid upon which the ships are deployed.

SeaGridAdapter.vb: The SeaGridAdapter allows for the change in a sea grid view

Ship.vb: A Ship has all the details about itself

ShipName.vb: The names of all of the ships in the game

Tile.vb: Tile knows its location on the grid

TileView.vb: The values that are visable for a given tile


