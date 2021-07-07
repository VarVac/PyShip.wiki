# createPlaceVector(placeCase: int): 

returns a tuple (1,0) to indicate that the ship should be placed horizontally or (0,1) to indicate the ship should be placed vertically
   
    return (int, int)
     
# createPlaceLocation(placeCase: int, gridSize: int, shipSize: int)

returns a random coordinate to place the first "ship space" such that the ship will not go beyond the bounds of the gird

     return (int, int)

# placePyShip(placeLocationX: int, placeLocationY: int, placeVectorX: int, placeVectorY: int, length: int)

Places the ship on the grid by placing one ship space and calling itself to place the next ship space

# fire(fireX: int, fireY: int)

Checks corrdinate (fireX, fireY) for a ship space, returns a two values. The first value indicates HIT or MISS, the second value indicates WIN, LOSE, or CONT

return (string, string)

# hit(hitX: int,hitY: int)

Determines game response when hit, also marks the hit space defined by (hitX, hitY) as no longer being a ship space to prevent the space from being hit multiple times

# miss()

Determines game response on a miss

# checkSunk()

Checks the numHits with the shipSize to see if the ship is sunk

# checkLost()

checks the number of tries to see if the game is lost

# sunk()

determines game behavior when the ship is sunk

# lose

determines game behacior on loss