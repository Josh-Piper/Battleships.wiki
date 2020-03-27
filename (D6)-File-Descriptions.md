# Deployment Controller
Defining deployment of Ships and checks when deployment is finished.
This includes the code for what happens when a specific button is clicked on that deployment controller for what will happen.
ie. 
Escape => Game Menu
UP/DOWN => Change direction
R => Randomize Deployment
Left Click => Place ship
## Methods include
* HandleDeploymentInput()
* DoDeployClick()
* DrawDeployment()
* GetShipMouseIsOver()


# Discovery Controller
Attacking game mechanics,
Attacking location where mouse is clicked,
draws the game during the attack phase. 
Defining what happens if a shot hits, misses etc. 
## Methods include
* HandleDiscoveryInput()
* DoAttack()
* DrawDiscovery()


# Ending Game Controller
Drawing the end of game screens,
printing for winner/loser. 
## Methods include
* DrawEndGame()
* HandleEndOfGameInput()

# Game Controller
Controls the overall game, recognizing what mode the game is currently in and displaying what is needed for that game state. ie. listening for a grid change and adapting appropriately. 
## Methods include
* StartGame()
* EndGame()
* AttackCompleted()
* EndDeployment ()
* Attack()
* HandleUserInput()
* DrawScreen()
* EndCurrentState()
* SetDifficulty()


# Game Logic
Defines the main of the application
Basic Swingame loop. At the end of game will close everything and free all allocated resources. 
## Methods include
* Main()

# Game Resources
Defining all images and fonts that the game will be using.
Adding delays for the different types of screens that will be loading etc.
Intros/Loading Screen/Ending Screen
etc
## Methods include
* LoadFonts()
* LoadImages
* LoadSounds()
* LoadMusic()
* LoadResources()
* ShowLoadingScreen()
* ShowMessage()
* EndLoadingScreen()
* NewFont()
* NewImage()
* NewTransperentColorImage()
* NewSound
* NewMusic()





# Game State
Creating an Enum for the different states of the game. Controls what views will be displayed for that game state.

# High Score Controller
Controlling the score and rendering which score goes on top etc
High score controller. Loading scores from a text file and drawing to the screen.
## Methods include
* LoadScores()
* SaveScores()
* DrawHighScores()
* ReadHighScores()
* HandleHighScoreInput()

# Menu Controller
Handles interactions within the game menu. How game menu and settings interact etc. Multiple methods can be pulled from menu, ie leave game, surrender or return. 
## Methods include
* HandleGameMenuInput()
* HandleMenuInput()
* DrawMainMenu()
* DrawGameMenu()
* DrawButtons()
* IsMouseOverButton()
* DrawSettings()
* PerformMainMenuAction()
* PerformSetupMenuAction
* PerformGameMenuAction()


# Utility Functions
Defining all constants and colours. All global variables that will be used. As well as defining the grid and UI of the actual game. How animations will occur etc. Determines if mouse is in Grid etc. Drawing the UI, messages and backgrounds.
## Methods include
* IsMouseInRectangle()
* DrawField()
* DrawSmallField()
* DrawCustomField()
* DrawBackground()
* DrawMessage()
* AddAnimation()
* UpdatingAnimation()
* AddExplosion()
* DrawAnimationSequence()

# Models Folder
## AIHardPlayer
AI mechanics for the Hard player
## AIMediumPlayer
AI mechanics for the Medium player. Generating coordinates and targetting location based on an algorithm.
## AI Option
Enum with the following: Easy, Medium and Hard.
## AI Player
Controlling the AI.Inheriting from Player
## AttackResult
Class controlling Attacks.
## BattleShipsGame
AddDeployedPlayer, CompleteDeployment, Shoot, AttackCompleted, AttackCompletedHandler
## Direction
Enum with the following: LeftRight UpDown
## ISeaGrid
Interface for the standard Grid
## Player
Defining the players activity, amount of shots, hits, misses, ships, enemy grid, and the game.
## ResultOfAttack
Enum with the following: Hit, Miss, Destroyed, ShotAlready, GameOver.
## SeaGrid 
Defining Sea Grid, allowing to HitTile() for this grid. 
Allowing Ships to allow move
## SeaGridAdapter
Creates SeaGridAdapter with the sea grid. The game handler. Changing from the sea grid view instead of ship tile. 
## Ship
Defining the ship model. Including its current location, size of ship, hits taken etc.
Methods include Deployed, IsDeployed, IsDestroyed, Hit, Remove
## ShipName
Enum with the following: None,Tug,Submarine, Destroyer, Battleship, AircraftCarrier
## Tile
Defining the tiles in the Game and to return booleans if grid has been shot. 
Defining its row and column values to identify the grid.
## TileView
Enumation with the following: Sea, Miss, Ship and Hit


# Resources in ./Resources
## Images
* deploy.jpg
* deploy_button_hl.png
* deploy_dir_button_horiz
* deploy_dir_button_vert
* deploy_play_button
* deploy_randomize_button
* discover
* explosion
* fdFile
* fdFolder
* FileDialog_Background
* FileDialog_Active
* FileDialog_Inactive
* FileDialog_Scroll
* loader_empty
* FileDialog_ScrollSmall
* loader_full
* main_page
* ship_deploy_horiz_1
* ship_deploy_horiz_2
* ship_deploy_horiz_3
* ship_deploy_horiz_4
* ship_deploy_horiz_5
* ship_deploy_vert_1
* ship_deploy_vert_2
* ship_deploy_vert_3
* ship_deploy_vert_4
* ship_deploy_vert_5
* splash
* SplashBack
* Swinburne
* SwinGameAni

## Sounds
* error
* hit
* horrordrone
* lose
* sink
* SwinGameStart
* watershot
* winner

## Fonts
* arial
* cour
* ffaccess
* maven_pro_regular


# Animations
* splash.txt
* startup.txt

# Bundles
* FileDialog
* splash.txt - Loads all fonts and SwinGameAni


# Unused/Unneeded files
* out.out.log
* /bin -> Empty
* Swinburne -> Not needed for functionality, possibly there for copyright.
* TitleView enum could be within Title
* ShipName enum could be within Ship
* ISeaGrid could be merged into SeaGrid
* AIOption could be merged into GameController



