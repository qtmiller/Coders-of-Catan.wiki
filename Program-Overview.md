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

## General Game Flow
+ simplified flow chart showing player turn
+ GM rotates through each player until VP>10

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

## Notes on my code
+ currently no input checks , exception handling, or input checks. all things a programmer should implement
+ I tried to document as best I could
+ learned a lot while developing so there may be inconsistencies between code written at different times