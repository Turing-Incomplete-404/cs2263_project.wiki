Assignment requirements link:
https://elearn.isu.edu/moodle/mod/assign/view.php?id=2333461

Lucidcharts System analysis link:
https://lucid.app/lucidchart/069d2581-31c3-4507-adb5-58f373ba8bd5/edit?invitationId=inv_02b0fed0-f839-4a74-becb-9e5da7cf2f13

Table generator link:
https://www.tablesgenerator.com/markdown_tables

Use cases:
- Drawing Tiles (1)
- Play a tile (2)
- Buy stocks (3)
- Vote on show/hide assets (4)
- Merge Corporations (5)
- Defunct Stock Decision (6)
- Count stocks (7)
- Announce End of Game (8)

<img src="images/use_case.png" alt="Use case" width="300" style="display:block;margin-left:auto;margin-right:auto;width:50%;" />

# Drawing a Tile (1)

| Player UI                     	| Player class                                                                                                                                                                        	| Tile Deque                                                                          	|
|-------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-------------------------------------------------------------------------------------	|
| 1. Player signals end of turn 	|                                                                                                                                                                                     	|                                                                                     	|
|                               	| 2. The player class checks requests a  Tile from the tile container                                                                                                                 	|                                                                                     	|
|                               	|                                                                                                                                                                                     	| 3. The tile container removes &  returns a tile to the player class  (if not empty) 	|
|                               	| 4. The player class adds the tile  to the player's tile "hand", and signals  the success to the player                                                                              	|                                                                                     	|
|                               	| 5. The player class checks if any of the  tile owns are unplayable. If they are,  send them to the unplayable tile container  and request a new tile from the tile deque  for each. 	|                                                                                     	|
|                               	|                                                                                                                                                                                     	| 6. Provide and remove a tile for  each requested in part 5                          	|
|                               	| 7. Add the new tiles to the player's "hand"                                                                                                                                         	|                                                                                     	|

# Playing a Tile (2)

| Player UI                                      	| Player class                                                                                                                     	| Tile Deque                                                            	| Game Board                                                                                                         	|
|------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------	|
| 1. Player attempts to play a tile using the UI 	|                                                                                                                                  	|                                                                       	|                                                                                                                    	|
|                                                	| 2. The player class asks the tile if it is playable                                                                              	|                                                                       	|                                                                                                                    	|
|                                                	|                                                                                                                                  	| 3. The tile communicates with the game board to see if it is playable 	|                                                                                                                    	|
|                                                	|                                                                                                                                  	|                                                                       	| 4. The game board checks if the tile is unplayable because of protected corporations, and returns if it is able to 	|
|                                                	|                                                                                                                                  	| 5. Returns to the player if the tile is playable                      	|                                                                                                                    	|
|                                                	| 6. If the tile is playable, adds the tile to the board (removing it from the player). If not playable, sends a message to the UI 	|                                                                       	|                                                                                                                    	|
|                                                	|                                                                                                                                  	|                                                                       	| 7. The board adds the tile and resolves any corporations/merges that occur.                                        	|

# Buying Stocks (3)

| Player UI                                    	| Player class                                                                                  	| Game Board                                                                                          	| Extra Stocks collection                                                                                                                              	|
|----------------------------------------------	|-----------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------	|
| 1. Player requests to buy a particular stock 	|                                                                                               	|                                                                                                     	|                                                                                                                                                      	|
|                                              	| 2. Player class checks that it hasn't already purchased the limit of 3 stocks per turn        	|                                                                                                     	|                                                                                                                                                      	|
|                                              	| 3. Player class requests the price of the stock from the board                                	|                                                                                                     	|                                                                                                                                                      	|
|                                              	|                                                                                               	| 4. The board calculates the price of the stock based on the current state of the board & returns it 	|                                                                                                                                                      	|
|                                              	| 5. The player class checks that the player has sufficient funds to purchase the stocks        	|                                                                                                     	|                                                                                                                                                      	|
|                                              	| 6. The player class interfaces with the extra stock collection, requesting the specific stock 	|                                                                                                     	|                                                                                                                                                      	|
|                                              	|                                                                                               	|                                                                                                     	| 7. If the requested stock has greater than 0 stocks unpurchased, it removes one from the count of unpurchased stocks and returns a success statement 	|
|                                              	| 8. The player count of that stock is increased by one                                         	|                                                                                                     	|                                                                                                                                                      	|

# Vote for Visibility (4)

| Player UI                                                      | Player Class                                                    |
|----------------------------------------------------------------|-----------------------------------------------------------------|
| 1. Asks the player  whether assets should be  shown or hidden  |                                                                 |
|                                                                | 2. Sets the value in the player class whether assets are hidden |
| 3. Reads for each other player whether to display their assets |                                                                 |

# Merge Corporations (5)

| Player UI                                                             | Game Board                     |
|-----------------------------------------------------------------------|--------------------------------|
|                                                                       | 1. Calculates winner of merge  |
| 2. In event of a tie, present the player with choice for winner       |                                |
|                                                                       | 3. Check for defunct companies |
| 4. Present players with defunct stock choice on what to do with stock |                                |

# Defunct Stock Decision (6)

| Player UI                                                      | Game Board                                             | Player                                                |
|----------------------------------------------------------------|--------------------------------------------------------|-------------------------------------------------------|
|                                                                | 1. Detects a company has gone  defunct during a merger |                                                       |
| 2. Present player with choice on what to do with defunct stock |                                                        |                                                       |
|                                                                |                                                        | 3. Loop over stocks player has until they're all gone |
|                                                                | 4. Loop over each player until each player is handled  |                                                       |

# Count Stocks (7)
|                      Player UI                     |                        Player Class                       |                        GameBoard Class                       |
|:--------------------------------------------------:|:---------------------------------------------------------:|:------------------------------------------------------------:|
|   1. Player decides to  count a property's stock.  |                                                           |                                                              |
|                                                    | 2. Player class asks gameBoard  class for property count. |                                                              |
|                                                    |                                                           | 3. GameBoard class returns the  property count to Player UI. |
| 4. The property count is  displayed to the player. |                                                           |                                                              |

# Announce End of Game (8)

| Player UI                                          	| Player class                                                                         	| Game Board                                                                                                                               	| Game Class                                    	|
|----------------------------------------------------	|--------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------	|
| 1. Player attempts to announce the end of the game 	|                                                                                      	|                                                                                                                                          	|                                               	|
|                                                    	| 2. The player class receives and passes the request to the gameboard                 	|                                                                                                                                          	|                                               	|
|                                                    	|                                                                                      	| 3. The game board checks if either of the endgame conditions are met (all corporations are safe, or there is a corporation of 41+ tiles) 	|                                               	|
|                                                    	| 4. The player finishes their turn and signifies the game class that the game is over 	|                                                                                                                                          	|                                               	|
|                                                    	|                                                                                      	|                                                                                                                                          	| 5. The game class does end-of-game procedures 	|
