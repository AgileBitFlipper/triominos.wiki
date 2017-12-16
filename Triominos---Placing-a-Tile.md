# Placing a Tile
Placing a tile on the board requires us to determine if the tile will fit on the board at the location in any orientation and rotation.  The placement of a tile is as follows:

## First Tile
Once the correct player to start is determined, based on the set of rules described in [https://github.com/AgileBitFlipper/triominos/wiki](Design and Architecture), a tile is chosen from the Player's tray.  This tile is placed at location (56,56) in the downward orientation.  Orientation is determined by adding the row and column values; if even, the tile is oriented downward, if odd the tile is oriented upward.  The first tile placement doesn't need to follow any placement rules other then the location.  However, all other tile placements depend on the open faces of tiles already played on the board.

## Face Comparison
As indicated earlier, the next tile to be placed is determined by matching a tile in a player's tray to any open face on a tile on the board.  The following diagram demonstrates how faces are examined to find a match.  A face match is determined by comparing the matching corners from two adjacent tiles.  Every open face on the board is tried against every face on each tile in the Player's tray.  If a match is found, a score is determined for the placement of that tile and that choice is kept in a list of all the other matches.  The match with the highest score is chosen and played.

![Open Face Matching](https://github.com/AgileBitFlipper/triominos/blob/rounds/images/facetoface_tests_for_placement.png)

## Corner Comparison

## Hexagon

## Bridge