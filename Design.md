The design of the game is the first step in setting up automated gameplay and finally pooling the results to start analyzing gameplay.  So, on to the design.

As I see it, we can represent the game by describing a Game, Board, Player, Tile, Face, and Choice objects.
* Game - Constructs, sets up and "plays" the game to conclusion.
* Board - A two-dimension array, of 112 x 112 size, representing locations for Tiles to be played.  The board's tile locations alternate between UP and DOWN orientation for each NSEW adjacent position and same orientation for NE, NW, SE, SW positions.
* Player - A single player with a name, tray (for tiles in hand), and score.
* Tile - A triangular game piece with a unique three-digit value, with each digit inscribed in a corner, moving in a clockwise fashion around the tile.
* Face - A single side of a tile, consisting of two corner values.  Faces are __always__ described as left, right and middle with a single frame of reference regardless of orientation or rotation.
* Choice - A single playable action, describing the placement of a tile on the board in a specific location, orientation, and rotation.  Choices are used to evaluate the "optimal" placement of a tile for whatever goal is set (score, coverage, etc).

**Game**: Gameplay is automated for the purpose of this study.  Gameplay is concluded as described in the rules.  A single round is represented at each run.  _At the moment, no recording of the gameplay is done, but this will be in a future version for analysis._
There are 56 tiles in the game, all produced using the following programmatic method.  This method eliminates duplicate tiles, and also follows the original Pressman Toy Corporation design.  There have been others produced that change the order of a few of the tiles, but I like to stick with the original.  The generation I came up with is as follows:
`    private void generateTiles() {`
        `int id = 1 ;`
        `int cStart ;                                    // The 56-pieces generated should match this table`
                                                        `// -----------------------------------------------`
        `for (int a = 0; a <= 5; a++) {                  // 01 0-0-0 1-1-1 2-2-2 3-3-3 4-4-4 5-5-4`
            `for (int b = a; b <= 5; b++) {              // 02 0-0-1 1-1-2 2-2-3 3-3-4 4-4-5 5-5-5`
                `if (a == 5) {                           // 03 0-0-2 1-1-3 2-2-4 3-3-5`
                        `cStart = 4;                     // 04 0-0-3 1-1-4 2-2-5 3-4-4`
                `} else if (a == 4 && b == 5) {          // 05 0-0-4 1-1-5 2-3-3 3-4-5`
                    `continue;                           // 06 0-0-5 1-2-2 2-3-4 3-5-5`
                `} else {                                // 07 0-1-1 1-2-3 2-3-5`
                    `cStart = b;                         // 08 0-1-2 1-2-4 2-4-4`
                `}                                       // 09 0-1-3 1-2-5 2-4-5`
                `for (int c = cStart; c <= 5; c++) {     // 10 0-1-4 1-3-3 2-5-5`
                    `Tile tile = new Tile(a, b, c);      // 11 0-1-5 1-3-4`
                    `tile.setId(id++);                   // 12 0-2-2 1-3-5`
                    `tiles.add(tile);                    // 13 0-2-3 1-4-4`
                `}                                       // 14 0-2-4 1-4-5`
            `}                                           // 15 0-2-5 1-5-5`
        `}                                               // 16 0-3-3`
    `}                                                   // 17 0-3-4`
                                                        `// 18 0-3-5`
                                                        `// 19 0-4-4`
                                                        `// 20 0-4-5`
                                                        `// 21 0-5-5`

_Note:  Each time the game is played, the tiles should be shuffled as to produce a different result._

**Tile**:  A tile can be described as a triangle with a specific set of three values, each one marked in single corner in a clockwise fashion.  Each corner is internally described by A, B, and C that remain with the tiles as it is rotated.  Orientation of the tile is described as UP or DOWN as can be seen below.  Rotation is described as 0, 120, and 240, and accounts for the clockwise rotation of the tile from the original 'A-B-C' position.

For example, '0-1-2' describes a tile that looks like the following in both the UP and DOWN orientations:
`      /A\          /0\       ---------       /2\`
     `/   \        /   \      \1     2/      /   \`
    `/     \      /     \      \     /      /     \`
   `/C     B\    /2     1\      \   /      /1     0\`
   `---------    ---------       \0/       ---------`
     `model         UP           DOWN     UP - 120 rot`

**Face**:  A face is described by the corner values of a side of the Tile.  The face's values are always described in clockwise order, and they are always in the frame of reference of the viewer of the board.  Left face faces left, right face faces right, and middle face faces up or down depending on the orientation of the Tile.  In the example above, the UP oriented tile's left face would be described by '2-0' and the DOWN oriented tile's left face would be '0-1'.  Note, that these two tiles are the same tile in two different orientations.  The tiles could also be rotated by 120 or 240 degrees, thus changing the left, right and middles faces again.

**Board**:  The board is currently 112x112 as there are 56 tiles.  If the gameplay could go in a single direction playing all of the tiles, this board could accommodate the situation.  I'm sure after analysis this board could be shrunk considerably as all gameplay rarely goes even 10 tiles from center.  Gameplay starts with the first piece being played at (56,56).
It doesn't make much sense to display the full board, so display is dynamic with the code "zooming" to the smallest displayable X,Y representation of the board.

**Player**:  The players, for now, are all automated.  Each player has a name, a tray of tiles, a score, and the will to win!  The starting player is chosen following the Pressman rules, and the play continues in round-robin order from that player.

**Choice**:  Since there can be a multitude of plays per turn, a Choice represents the placement of a tile in a specific place, orientation, and rotation.  This choice should include the score if that placement where chosen so that the algorithm can use that information to choose the most-logical (or valuable) move.