# Player Guide

## Table of Contents
+ Foreword
+ Where to Place Player AI Scripts
+ Turn Overview
+ Game Board and Deck Overview
+ BasePlayer Class Requirements
+ GameMaster Methods
+ GameBoardView Methods


## Foreword
Cheating is possible. Players must follow the rules in this document. Please correct main code if you have a cheat proof solution. The player is only to call methods listed in this document with simple examples.

## Where to Place PlayerAIs
AI scripts are to be placed in the "Players" folder with a unique name. For the player script to be used in a game, it must be added to the "players.txt" file in the "Resources" folder. Ensure there are always 4 scripts to be loaded: they do not have to be unique.

## Turn Overview
At the beginning of your turn, the Game Master will call your player's 'beginTurn' function. Your player class may then call any function from 'GBview' and any approved function from the 'GameMaster'; your script may also use any of it's internal methods. To complete your player's turn, return the 'beginTurn' function.

## GameBoard and GameDeck Overview
+ example of board
+ board made of hexes, vertices, and edges
+ deck keeps track of who hold which cards

The 'GameMaster' utilizes 2 classes to keep track of the game state: GameBoard and GameDeck. The implementation of these classes are not particularly important for player developers but, a general overview provides an understanding of what is actually happening during the game. The entire game is setup hierarchically with the 'GameMaster' at the head. The 'GameMaster' verifies any action involving both cards and the board; the 'GameDeck' handles any action relating to cards; the 'GameBoard' handles any action involving multiple pieces of the board; the individual board pieces (ie. tiles) handle anything directly related to them.

The 'GameBoard' is made up of 3 smaller classes: tiles, vertices, and edges. These smaller pieces are arranged in a grid as seen below. The pattern in the grid system is non-obvious, and a bit of a pain, so the 'GameBoardView' class has several methods for finding adjacent coordinates.

![gameboard_grid](https://github.com/qtmiller/Coders-of-Catan/raw/master/Reference/20161002_193508.jpg)

The 'GameDeck' class maintains two lists of card objects: resource and development cards. The list never changes but the individual cards and assigned and retracted to players as needed during the game. Once assigned, the development cards can only be played: they will never be retracted. 

## BasePlayer Class Requirements
This section outlines the methods your 'BasePlayer' class must have. All code excerpts are from random_ai.py.

### initialPlacement
This function is called twice for each player at the beginning of the game. You must build one settlement and one road then return. This is another opportunity to cheat; changes to the GameMaster will be made soon to prevent additional buildings being created.

    def initialPlacement(self):
        x,y = None, None
        ## pick random settlement location ##
        while(True):
            x = random.randint(0,len(self.GBview.vertices)-1)
            y = random.randint(0,len(self.GBview.vertices[x])-1)
            ## check if valid and empty ##
            if self.GBview.vertices[x][y].valid and self.GBview.vertices[x][y].playerID == None:
                if self.GM.buy('Settlement',[x,y]):
                    ## find adj edges ##
                    adj = self.GBview.vertEdges([x,y])
                    self.GM.buy('Road',adj[random.randint(0,len(adj)-1)])
                    break
        return True

### beginTurn
This method is called each time your turn comes up. This is where you will place the main logic for your player. You can call the GameMaster and GameBoardView methods listed later in the document to perform game actions. Calls to other private functions within the player script are completely allowed. A simplified version of the random_ai turn logic is below; for more details, see 'random_ai' script (add link).

    def beginTurn(self):
        ## if player has necessary cards to buy an item ##
            ## random chance to buy ##
                ## random location selected if required ##
            
        ## if any res, rand chance to offer trade. offer 1 for 1 ##
            ## offer random card for random != card ##

        ## rand chance (~10%) to play any dev cards in hand ##
            ## play random development card in hand ###

### incomingTrade
This will be called anytime another player has offered a trade to you. You'll know who is offering, what they are offering, and what they want in return. You will return a counter offer (can be equal to the original offer) or 'False' if you decline.

    def incomingTrade(self, trade_offer):
        ## 50/50 chance of accepting ##
        if not random.randint(0,1):
            return [trade_offer[1],trade_offer[0],self.playerID]
        return False

### selectTrade
If multiple players accept one of your trade offers you will receive a list of counter offers. You need to return the index number of the trade you accept or a negative number to refuse all offers.

    def selectTrade(self, trade_offers):
        return random.randint(0,len(trade_offers)-1)

### moveRobber
The 'GameMaster' will call this function when a 7 is rolled on your turn. You will have to return a tile coordinate, playerID to steal from, and a random number to select a resource card.

    def moveRobber(self):
        ## pick random opponent settlement ##
        x,y,settle_player = None,None,None
        while(True):
            x = random.randint(0,len(self.GBview.vertices)-1)
            y = random.randint(0,len(self.GBview.vertices[x])-1)
            settle_player = self.GBview.vertices[x][y].playerID
            if (settle_player != None) and (settle_player != self.playerID):
                break
        ## place on random tile near opp settle ##
        tiles = self.GBview.vertTiles([x,y])
        location = tiles[random.randint(0,len(tiles)-1)]
        
        ## pick random card from player ##
        seed = random.randint(1,20)

        return [location, seed, settle_player]

### over7Cards
If a 7 is rolled and you have more than 7 cards you will need to select which ones to discard. Return a list of resources to discard. 

    def over7Cards(self):
        ## randomly select cards to throwaway ##
        hands = self.GM.playerHand(self.playerID)
        throwaway = []
        num_cards = len(hands[self.playerID])
        for j in range(int(num_cards/2)):
            throwaway.append(hands[self.playerID][random.randint(0,num_cards-1)])
        return throwaway 

## GameMaster Methods
The player scripts should only call the 'GameMaster' methods listed below. All other methods are for game execution only and are not to be called.

### trade(offer, want, wantPlayers=[])
Use this method to offer trades to other players. Offer and want arguments are string lists with resource types. The trade offer will be broadcast to all players unless playerIDs are specified in the wantPlayer argument; the wantPlayer argument is an integer list of the player IDs you want to offer the trade to. If a player wishes to trade with the bank through a harbor or direct 4 to 1, pass a negative number for the wantPlayer argument. See the simple examples below.

This method will return 'True' if the trade is completed with any player. The player's 'selectTrade' method will be called if multiple opponents make counter offers.

You can only offer trades during your own turn. You can counter offer trades during other players turn. See BasePlayer.incomingTrade (add internal link) for more.

    offer1 = ['Wh','Sh']
    want1 = ['Wo','Br']
    self.GameMaster.trade(offer1,want1)
    
    offer2 = ['Wh']
    want2 = ['Or','Or']
    self.GameMaster.trade(offer2,want2,[1,3])
    
    offer3 = ['Wo','Wo','Wo']
    want3 = ['Br']
    self.GameMaster.trade(offer3,want3,-1)

### buy(item, location=None)
Use this function to purchase buildings and development cards. Pass the string name as item and a 2 item list as location ([x,y]). The item will be change to an integer in the future.

This function will return 'True' if the build is successful; in the future it will throw an exception stating the reason for failure.

    self.GameMaster.buy('Settlement',[3,3])
    self.GameMaster.buy('City',[3,3])
    self.GameMaster.buy('Road',[7,6])
    self.GameMaster.buy('Dev')

### playerHand(playerID)
Returns an array with resources in that player's row and a card count in the others. Player AIs must supply their player ID: one of those cheating opportunities.

    # playerID = 2
    self.GameMaster.playerHand(self.playerID)
    # example return [[3],[2],['Sh','Wh','Or'],[]]

### playerHandDev(playerID)
Returns an array with unplayed development cards in that player's row and a card count in the others. Player AIs must supply their player ID: another one of those cheating opportunities.

    # playerID = 2
    self.GameMaster.playerHandDev(self.playerID)
    # example return [[2],[],[],[1]]
    
    # playerID = 0
    self.GameMaster.playerHandDev(self.playerID)
    # example return [['Kn','Vi'],[],[],[1]]

### playDevCard(card_value, extras=None)
Call this function to play one of the development cards in your hand. Give the card_value as a string with the first 2 characters of the card name. (eg. Knight = "Kn", Year of Plenty = "Ye"). This will be changed to integers some day.

The extras argument is dependent on the type of development card played: _Knight_ is handled by the moveRobber player method and does not require any extras; _Year of Plenty_ requires the two resource cards you wish to receive; _Monopoly_ requires the resource type to collect; _Road Building_ requires a pair of coordinates to build the roads; _Victory Points_ require no extras.

    self.GameMaster.playDevCard('Kn')
    self.GameMaster.playDevCard('Ye',['Sh','Wo'])
    self.GameMaster.playDevCard('Mo',['Sh'])
    self.GameMaster.playDevCard('Ro',[[4,6],[4,7]])
    self.GameMaster.playDevCard('Vi')

### calcVPs()
Returns an array with the total victory points of each player. You can get the victory points from cards by subtracting the 'GameBoardView.calcVPs' array.

    self.GameMaster.calcVPs()
    # example return [4,6,3,6]

## GameBoardView Methods
All GameBoardView methods are available to the player. They are listed below.

### calcVPs()
This will return a list containing the victory points for each player from only the game board.

    self.GameBoardView.calcVPs()
    # example return [3,3,2,4]

### maritimeTrade(cards, playerID)
Provided a string list of cards and a playerID, this method will return 'True' if a given maritime trade is valid. Note that this does not actually execute the trade. To execute the trade you must call the 'GameMaster.trade' function with a -1 for the wantPlayer arguement.

    # Player has a settlement adjacent to a 3 to 1 harbor
    self.GameBoardView.maritimeTrade(['Sh','Sh','Sh'],self.playerID)
    
    # Player has a settlement next to an Ore port
    self.gameBoardView.maritimeTrade(['Or','Or'],self.playerID)

### tileVerts(hexTile)
Returns a list of adjacent vertices for a given hex tile. Only valid vertices will be returned.

    self.GameBoardView.tileVerts([3,5])
    # returns [[2,9],[2,10],[2,11],[3,9],[3,10],[3,11]]

### tileEdges(hexTile)
Returns a list of adjacent edges for a given hex tile. Only valid edges will be returned.

    self.GameBoardView.tileEdges([3,5])
    # returns [[4,9],[4,10],[5,4],[5,5],[6,9],[6,10]]

### vertTiles(vertex)
Returns a list of adjacent hex tiles for a given vertex. Only valid hex tiles will be returned.

    self.GameBoardView.tileVerts([3,5])
    # returns [[3,2],[3,3],[4,3]]

### vertEdges(vertex)
Returns a list of adjacent edges for a given vertex. Only valid edges will be returned.

    self.GameBoardView.vertEdges([3,5])
    # returns [[5,2],[6,4],[6,5]]

### edgeTiles(edge)
Returns a list of adjacent hex tiles for a given edge. Only valid hex tiles will be returned.

    self.GameBoardView.edgeTiles([3,5])
    # returns [[2,5],[2,6]]

### edgeVerts(edge)
Returns a list of adjacent vertices for a given edge. Only valid vertices will be returned.

    self.GameBoardView.edgeVerts([3,5])
    # returns [[1,10],[2,10]]
