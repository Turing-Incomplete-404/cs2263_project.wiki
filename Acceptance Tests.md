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

**GIVEN**: The tile the player wants to place would merge two safe corporations (is unplayable)

**WHEN**: The player tries to play the tile

**THEN**: The player UI says that the tile is unplayable

Statement 2

**GIVEN**: The tile the player wants to play is playable

**WHEN**: The player tries to play the tile

**THEN**: The tile is removed from the player hand, added to the board, and corporation/merge logic is carried out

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

# Merge Corporations (5)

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
