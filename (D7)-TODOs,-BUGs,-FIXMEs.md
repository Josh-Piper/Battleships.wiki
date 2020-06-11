# Details
This document lists all the TODOs, BUGs and FIXMEs in the codebase.  
This document is structured as follows:  
- {file}.vb
  - {function}
    - details
<br>

# ToDo
- ## DeploymentController.vb
  - ### DrawDeployment
    - Add text for the move direction (left/right or up/down)
    - Add a rectangle for each ship if selected or not
    - Show rectangle and text if the human player is ready to be deployed

- ## GameResources.vb
  - ### ShowMessage
    - There are two lines of code commented out, indicating this function could be unfinished.
    - Protected memory issue, line 284

- ## Model.SeaGrid.vb
  - ### New
    - Clean up source code formatting issues
  - ### AddShip
    - Clean up source code formatting issues

- ## Model.MenuController.vb
  - ### DrawMainMenu
    - Add text for Main Menu
  - ### DrawGameMenu
    - Add text for Game Menu
  - ### DrawSettings
    - Add text for Settings
  - ### DrawButtons
    - Show a rectangle for Buttons

- ## Other
  - Merge Unnessary Enum classes

# Bugs
NOTE: This cannot be completed yet as the Visual Basic codebase does not work. Once the codebase has been converted to C# then we will find the bugs in the code.

# FixMes
NOTE: This cannot be completed yet as the Visual Basic codebase does not work. Once the codebase has been converted to C# then we will find the things that need to be fixed in the code.
  - Commenting within the code needs to maintain consistency and standards **_(fixed)_**
  - Coding standards, camelCase or PascalCase needs to be universal **_(fixed)_**
  - Fix Surrender and Quit buttons **_(fixed)_**
  - Fix top buttons when playing (buttons that do not work; right arrow, top arrow, replay and play button) **_(fixed)_**
  - Fix AI issue when playing, text unreadable at button
  - Fix issue with placing ships **_(fixed)_**
  - Fix text and images overlapping **_(fixed)_**
  - Fix background music **_(fixed)_**
  - Fix difficulty selection **_(fixed)_**
  - Fix 'Play' button compiling issue **_(fixed)_**
  - Fix dysfunctional load bar **_(fixed)_**
  - Fix issue with Audio.FreeSoundEffect() crashing the game **_(fixed)_**
  - Draw main screen at start menu **_(fixed)_**
 
## Redundant Appearances

What is the difference between CS_Codebase -> Resources &
CS_Codebase -> Bin -> Debug -> Resources


This is doubling up resources:
* When clicking button to place ship, does not place as intended; places the selected ship in weird positions.

