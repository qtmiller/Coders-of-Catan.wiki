# Player Guide

## Table of Contents
+ Foreword
+ Where to Place PlayerAIs
+ Turn Overview
+ Game Board and Deck Overview
+ BasePlayer Class Requirements
+ GameMaster Methods
+ GameBoardView Methods


## Foreword
Cheating is possible. Players must follow the rules in this document. Please correct main code if you have a cheat proof solution.

## Where to Place PlayerAIs
AI scripts are to be placed in the "Players" folder with a unique name. For the player script to be used in a game, it must be added to the "players.txt" file in the "Resources" folder. Ensure there are always 4 scripts to be loaded: they do not have to be unique.

## Turn Overview
At the beginning of your turn, the Game Master will call your player's 'beginTurn' function. Your player class may then call any function from 'GBview' and any approved function from the 'GameMaster'; your script may also use any of it's internal methods. To complete your player's turn, return the 'beginTurn' function.

## GameBoard and GameDeck Overview
+ example of board
+ board made of hexes, vertices, and edges
+ deck keeps track of who hold which cards

## BasePlayer Class Requirements
+ initialPlacement
+ beginTurn
+ incomingTrade
+ selectTrade
+ moveRobber
+ over7Cards

## GameMaster Methods
+ trade
+ buy
+ playerHand
+ playerHandDev
+ playDevCard
+ calcVPs

## GameBoardView Methods
+ calcVPs
+ maritimeTrade (verifies only)
+ tileVerts
+ tileEdges
+ vertTiles
+ vertEdges
+ edgeTiles
+ edgeVerts