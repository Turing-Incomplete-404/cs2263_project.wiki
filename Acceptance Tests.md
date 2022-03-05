Acceptance tests:

# Drawing Tiles (1)

Statement 1

**GIVEN**: The tile deque contains tiles

**WHEN**: The player goes to draw a tile

**THEN**: A tile is removed from the deque, and added to the player's hand

Statement 2

**GIVEN**: The tile deque is empty

**WHEN**: The player goes to draw a tile

**THEN**: The player UI displays that there are no tiles

# Play a tile (2)

Statement 1

**GIVEN**: The space has no adjacent tiles

**WHEN**: The player plays a tile there

**THEN**: The tile is played and removed from the player's hand

Statement 2

**GIVEN**: The space has one adjacent tile

**WHEN**: The player plays a tile there

**THEN**: The tile is added to the corporation of the adjacent tile and is removed from the player's hand

Statement 3

**GIVEN**: The space has two adjacent tiles of different corporations

**WHEN**: The player plays a tile there

**THEN**: A merger is triggered and the tile is removed from the player's hand

Statement 4

**GIVEN**: The tile the player wants to place would merge two safe corporations (is unplayable)

**WHEN**: The player tries to play the tile

**THEN**: The player UI says that the tile is unplayable

# Buy stocks (3)

Statement 1

**GIVEN**: Stock cost: $500, Funds = $1000, Stock amount: 5, purchases this turn = 3

**WHEN**: The player tries to purchase a stock

**THEN**: The system prevents this and sends notice to the player that they can only purchase 3 stocks per turn

Statement 2

**GIVEN**: Stock cost: $500, Funds = $1000, Stock amount: 0, purchases this turn = 1

**WHEN**: The player tries to purchase a stock

**THEN**: The system prevents the purchase and notifies the player that the stocks are out of stock

Statement 3

**GIVEN**: Stock cost: $500, Funds = $100, Stock amount: 5, purchases this turn = 1

**WHEN**: The player tries to purchase a stock

**THEN**: The system prevents the purchase and notifies the player that the they do not have sufficient funds

Statement 4

**GIVEN**: Stock cost: $500, Funds = $1000, Stock amount: 5, purchases this turn = 1

**WHEN**: The player tries to purchase a stock

**THEN**: The funds are updated to $500, the stock count in the player class is incremented by 1, the count in the extra stock collection is set to 4

# Vote on show/hide assets (4)

Statement 1

**GIVEN**: The game is beginning

**WHEN**: The player selects to hide assets

**THEN**: Assets from all players are hidden

Statement 2

**GIVEN**: The game is beginning

**WHEN**: The player selects to show assets

**THEN**: Assets from all players are shown

# Merge Corporations (5)

Statement 1

**GIVEN**: Two corporations exist nearby each other, with one larger

**WHEN**: A merge occurs between the two

**THEN**: The larger corporation absorbs the smaller, and the rest of the merge process is triggered

Statement 2

**GIVEN**: Two corporations exit nearby each other, both of the same size

**WHEN**: A merge occurs between the two

**THEN**: A tie resolution happends, and the rest of the merge process is triggered

# Defunct Stock Decision (6)

Statement 1

**GIVEN**:

**WHEN**:

**THEN**:

Statement 2

**GIVEN**:

**WHEN**:

**THEN**:

Statement 3

**GIVEN**:

**WHEN**:

**THEN**:

# Count stocks (7)

Statement 1

**GIVEN**:

**WHEN**:

**THEN**:

Statement 2

**GIVEN**:

**WHEN**:

**THEN**:

Statement 3

**GIVEN**:

**WHEN**:

**THEN**:

# Announce End of Game (8)

Statement 1

**GIVEN**: All corporations are safe _or_ a corporation has 41 or more tiles

**WHEN**: A player declares end of game

**THEN**: The turn ends, the game ends, then the player with the most money wins

Statement 2

**GIVEN**: There is an unsafe corporation _and_ no corporation has 41 or more tiles

**WHEN**: A player declares end of game

**THEN**: The ui signals this is not an option at the moment
