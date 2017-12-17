Placing a tile on the board requires us to determine if the tile will fit on the board at the location in any orientation and rotation.  In the following paragraphs I hope to show you how we can establish a set of simple rules and procedures for automating the placement of a tile at various stages of the Round.

## First Tile
Once the correct player to start is determined, based on the set of rules described in [https://github.com/AgileBitFlipper/triominos/wiki](Design and Architecture), a tile is chosen from the Player's tray.  This tile is placed at location (56,56) in the downward orientation.  Orientation is determined by adding the row and column values; if even, the tile is oriented downward, if odd the tile is oriented upward.  The first tile placement doesn't need to follow any placement rules other then the location.  However, all other tile placements depend on the open faces of tiles already played on the board.

## Face Comparison
As indicated earlier, the next tile to be placed is determined by matching a tile in a player's tray to any open face on a tile on the board.  The following diagram demonstrates how faces are examined to find a match.  A face match is determined by comparing the matching corners from two adjacent tiles.  Every open face on the board is tried against every face on each tile in the Player's tray.  If a match is found, a score is determined for the placement of that tile and that choice is kept in a list of all the other matches.  The match with the highest score is chosen and played.

![Open Face Matching](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/facetoface_tests_for_placement.png)

## Corner Comparison
Even when a matching face is found, a corner matching should also be performed to make sure that the every corner of the choice also matches placement on the board.  The diagram below shows how each corner is examined to determine if it matches each of matching corners of the adjacent tiles.  This comes into play most importantly when the third corner completes a bridge.

![Corner Comparison](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/corner_comparison_for_tile_placement.png)

## Hexagon
When a tile is placed on the board, and that placement results in the completion of a hexagon, a bonus of 50 points is awarded to the player.  Determining if a placement completes a hexagon is challenging since each tile has the potential of completing up to three hexagons.  
The following diagram shows the three possibilities.  The placement of 'Tile 10' (green) can complete the hexagon
to the left (orange), to the right (purple), and the hexagon to the top (red).

![Possible Hexagons](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/possible_hexagons.png)

## Bridge
When a tile is placed on the board, and that placement results in the completion of a bridge, a bonus of 40 points is awarded to the player.  Determining if a piece that is played completes a bridge can be seen in the image below.  Since a piece requires at least a single face to match, the easiest bridge would be composed of a single face and the opposite corner matching like 'Tile 13'.  Face BC on 'Tile 16' matches Face BC on 'Tile 13', and Corner A matches both Corner A on 'Tile 5' and Corner B on 'Tile 4'.  Since there is no adjacent tile on Face CA on 'Tile 13' this placement completes a bridge.

![Hexagon and Bridge](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/hexagon_and_bridge.png)

Determining if a bridge has occurred is a bit tricky, but do-able.  The diagram below should help understand what is needed.  A bridge is complete for placing Tile 10 if at least one of the following is found to be true.

* (( Tile 11 or Tile 12 or Tile 13 ) and ( Tile 2  or Tile 3  or Tile 4  ) and ( Face CA is empty )) 
* (( Tile 2  or Tile 3  or Tile 4  ) and ( Tile 16 or Tile 15 or Tile 14 ) and ( Face AB is empty ))
* (( Tile 16 or Tile 15 or Tile 14 ) and ( Tile 11 or Tile 12 or Tile 13 ) and ( Face BC is empty ))
  
![Determine If Piece Completes a Bridge](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/bridge_calculations.png)