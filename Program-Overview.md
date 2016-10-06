# Program Overview

## Table of Contents
+ Code Structure
+ General Game Flow
+ Navigating the Repository
+ Game Log Files
+ Notes on my Code

## Code Structure
+ Hierarchical map
+ quick explanation of flow
+ what the player interacts with

The entire game is setup hierarchically with the 'GameMaster' at the head. The 'GameMaster' verifies any action involving both cards and the board; the 'GameDeck' handles any action relating to cards, the cards themselves are just data structures; the 'GameBoard' handles any action involving multiple pieces of the board; the individual board pieces (ie. tiles) handle anything directly related to them. 

The 'QuinnLogger', 'GameBoardView', and 'BasePlayer' scripts operate outside this heirarchy. 'QuinnLogger' is responsible for recording all in game actions. It is used by the main game components ('GameMaster', 'GameBoard', 'GameDeck') as their log. 'GameBoardView' acts as a buffer between the players and the actual 'GameBoard', it separates the utility functions with the modifying functions. 

The 'BasePlayer' is entirely separate from the game group and only interacts with the 'GameMaster' and 'GameBoardView' as detailed in the [Player Guide](https://github.com/qtmiller/Coders-of-Catan/wiki/Player-Guide).

## General Game Flow
+ simplified flow chart showing player turn
+ GM rotates through each player until VP>10

The 'GameMaster' controls the flow of the game and function calls between players and the board. The game loops through each of the players' 'beginTurn' functions. The active player will then call any internal method or approved 'GameMaster' and 'GameBoardView' method to act during their turn. Once a player is finished their turn, they return their 'beginTurn' function and the GM will continue with the next player.

There are some player functions, such as 'moveRobber', which will be called directly from the 'GameMaster'. These external methods should only do what is necessary to return the requested information.

The diagram below provides a simplified overview of the game flow.
![gameflow_overview](https://github.com/qtmiller/Coders-of-Catan/blob/master/Reference/Game%20Overview.png)

## Navigating the Repository
Description of Folders:
+ Games: Contains all game log files. Files are named using the datetime when the file was created.
+ Players: All player scripts must be contained here. The class inside the script must be named BasePlayer.
+ Reference: Supporting documentation for development will be located here including bug reporting.
+ Resources: Persistent data needed to setup the game will be stored here. The map data and player list used for each game are located here.
+ Source: Contains all code excluding player AIs. Feel free to inspect.
+ UnitTests: Created to contain unit tests for each module but importing cross folder was a pain in the ass so it's empty.

## Game Log Files
+ overview of file
+ the header
+ interpreting each turn

When a game is simulated, the program writes all information necessary to recreate the game to a log file located in the "Games" directory. The log file is a human readable text file; in the future, a graphical interface may be used to review completed games.

The start of the file contains all the necessary information to recreate the match including script names, script order, and map layout. These could be used to re-simulate a game with similar conditions or to initiate the GUI viewer.

The majority of the log file recounts each players turns. The beginning of each line lists the game round and player's turn; the remainder of the line is a log of each action taken during a particular player's turn. After each players turn the current victory points are recorded.

## Notes on my code
+ currently no exception handling, or input checks. Things a half-decent programmer would implement.
+ I tried to document as best I could
+ learned a lot while developing so there may be inconsistencies between code written at different times