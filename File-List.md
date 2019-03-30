# Files List
_BattleShips Directory_
**Build.sh**
* Compiles all project files.
**Run.sh**
*Runs the program
**Clean.sh**
* Cleans out the tmp folder and the bin folder
_SRC FOLDER_
**HighscoreContoller.vb**
*Controls displaying and collecting high score data.
**GameLogic.vb**
*Opens the window, preloads resources and plays the music. It also stops the music and closes the window when the game is closed.
**GameResources.vb**
*Specifies all the resources required for the game such as images, fonts, music and other sounds.
**GameState.vb**
*Controls the actions and the different views displayed to the user.
**MenuController.vb**
*Handles the drawing and user interactions from the menus within the game.
**UtilityFunctions.vb**
*Contains a number of methods used for drawing and interacting with the mouse.
**DeploymentController.vb**
*Controls the players actions during the deployment phase of the game.
**DiscoveryController.vb**
*Handles the battle phase. Controls inputs and attacks during this phase.
**EndingGameController.vb**
*Responsible for managing the interactions at the end of the game. Shows the win/lose screen.
**GameController.vb**
*Responsible for controlling the game, managing user input and displaying the current sate of the game.

_SRC/Models folder_
**BattleShipsGame.vb**
*The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
**Direction.vb**
*Controls the direction in which the ship can be oriented.
**ISeaGrid.vb**
*Defines the read only interface of a grid. This allows each player to see and attack their opponents grid.
**Player.vb**
*Player has its own grid, and can see an enemy grid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attack.
**ResultOfAttack.vb**
*Returns the result text of an attack. Eg, Hit, Miss, Destroyed, ShotAlready etc.
**SeaGrid.vb**
*The SeaGrid is the grid on which the ships are deployed. It is viewable as read only via ISeaGrid and is used with SeaGridAdaptor to mask the position of the ships.
**SeaGridAdaptor.vb**
*Allows for the change in a sea grid view. Whenever a ship is presented it changes the view to a sea tile instead of a ship tile.
**Ship.vb**
*A ship has all the details about itself. Eg, name, size, hits taken, and if it is destroyed.
**ShipName.vb**
*The names of all the ships in the game.
**Tile.vb**
*Tile knows its location on the grid, if it is a ship and if it has been shot.
**TileView.vb**
*The different values that a visible tile can have. Eg, Sea, Miss, Hit, Ship.
**AIHardPlayer.vb**
*A type of player. Will know directions of ships when it has found 2 tiles and will try to destroy that ship.

**AIMediumPlayer.vb**
*A type of player. If it finds a ship tile it will try to destroy it.
**AIOption.vb**
*The different AI difficulty levels.
**AIPlayer.vb**
*The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.
**AttackResult.vb**
*Gives the result after a shot has been made.
_Resources Folder_
**Images**
*Contains all the image files to be used in the folder such as ship sprites, tiles, splashes, and animation sprites.
**Sounds**
*Contains the different sounds used in the game such as the music and the sound effects.
**Animations**
*Contains the filed for the splash and startup animation.
