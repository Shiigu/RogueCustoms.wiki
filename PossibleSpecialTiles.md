# PossibleSpecialTiles

This contains the list of Special Tile Types that can be generated in the current Floor Configuration.

Its fields are:
- `Id`: The Id of the Tile Type.
- `GeneratorType`: Indicates the Tile's type of generation. More information below. Regardless of the Type, Special Tiles will never be generated on Hallway Tiles.
- `MinSpecialTileGenerations`: Indicates the minimum amount of generations of the Tile and Generator Types that will be done.
- `MaxSpecialTileGenerations`: Indicates the maximum amount of generations of the Tile and Generator Types that will be done.

Only one combination of `Id` and `GeneratorType` can be in the Floor Configuration.

## Generator Types

- `River`: The game will pick two squared divisions of the Floor, that are present at different rows. Then, the game will pick an empty Tile in each division, and connect them as if it were a Hallway. If it's valid, each Tile in the connection will be of the Special Tile Type.
- `Lakes`: The game will pick a squared division of the Floor. Then it picks number of empty Tiles, up to 10% of the division's total Tiles, and generate Special Tiles on them. Special Tiles that aren't accessible will be removed. It is possible for the game to pick the same division multiple times for `Lakes`.