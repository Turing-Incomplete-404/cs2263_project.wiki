Assignment requirements link:
https://elearn.isu.edu/moodle/mod/assign/view.php?id=2333461

Lucidcharts System analysis link:
https://lucid.app/lucidchart/069d2581-31c3-4507-adb5-58f373ba8bd5/edit?invitationId=inv_02b0fed0-f839-4a74-becb-9e5da7cf2f13

Table generator link:
https://www.tablesgenerator.com/markdown_tables

Use cases:
- Start Game (1)
- Play a tile (2)
- Buy stocks (3)
- End Turn(4)

<img src="images/usecaseV2.png" alt="Use case" width="300" style="display:block;margin-left:auto;margin-right:auto;width:50%;" />

# Start Game (1)
| Start UI                    | Game                                       | Game UI                 |
|-----------------------------|--------------------------------------------|-------------------------|
| 1. Player clicks start game |                                            |                         |
|                             | 2. Game is created                         |                         |
|                             |                                            | 3. Game UI is created   |
|                             | 4. GameUI Observer is registered with game |                         |
|                             |                                            | 5. Game UI is displayed |

# Playing a Tile (2)

| Game UI                                        | Game                                                                          | Game Board                                   |
|------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------|
| 1. Player attempts to play a tile using the UI |                                                                               |                                              |
|                                                | 2. The game class asks the board class if the tile is playable                |                                              |
|                                                |                                                                               | 3. The board returns if the tile is playable |
|                                                | 4. If playable, tile is added to the board and removed from the player's hand |                                              |
| 5. If not playable, display an error           |                                                                               |                                              |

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

# End Turn (4)

| Game UI                        | Game                                                                                                  | Tile Deque                        | Player                                         |
|--------------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------|------------------------------------------------|
| 1. Player has pressed end turn |                                                                                                       |                                   |                                                |
|                                | 2. The game class automatically recycles any unplayable tiles                                         |                                   |                                                |
|                                |                                                                                                       | 3. A Tile is drawn from the deque |                                                |
|                                |                                                                                                       |                                   | 4. The tile is inserted into the player's hand |
|                                | 5. If the player has signalled end game, and the conditions are met, pay out bonuses and stock values |                                   |                                                |
| 6. Display game over and score |                                                                                                       |                                   |                                                |
