# Main src folder

UtilityFunctions - Drawing and interacting with mouse

MenuController - Handles interactions and drawing within the menus

HighscoreController - Manages storing and drawing highscores

GameState - Determines what state the game is in, and where the player is within the game

GameResources - List of all the resources that the game uses

GameLogic - Runs the game loop

GameController - Controls the game and manages user input

EndingGameController - Checks if a player won or lost, and handles the related outcomes

DiscoveryController - Handles the battle phase

DeploymentController - Handles deployment


## Models

AIHardPlayer - Controls what actions the AI will take if hard mode is selected, and is the most intelligent

AIMediumPlayer - Controls what actions the AI will take if medium is selected, is somewhat intelligent

AIOption - List of the different AI modes

AIPlayer - Controls what actions the AI will take if the easiest mode is selected, is very unintelligent

AttackResult - Gives the result of each attack

BattleShipsGame - Major file, does things such as adding both players and making sure that all ships are selected before starting the game. Also manages turns, and if a players ships were destroyed.

Direction - List of directions that a ship can be

ISeaGrid - Manages the grid

Player - Handles the state of the player

ResultOfAttack - Similar to AttackResult, it gives the result of an attack (possible duplicate)

SeaGrid - Draws the ships on the grid

SeaGridAdapter - Handles what needs to be redrawn on the grid

Ship - Handles the ship's details

ShipName - List of ship names

Tile - Handles the tile's details

TileView - Determines what should be shown on the tile

