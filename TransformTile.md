# TransformTile

**Description**:

`Source` attempts to transform the Target tile into the intended type.

**Required Parameters**:
- `TileType`: The type this Tile will be converted to. Currently, it's either `Wall` or `Floor`.
- `Accuracy`: The odds (0 to 100) for the Tile to be transformed. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * `Source`'s Accuracy / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

The target Tile will be changed to the specified `TileType`.

Returns `true` (Success) if the Tile was converted. Returns `false` (Failure) if it misses, the Tile was occupied, adjacent to an Empty tile, it's of a Type where `CanBeTransformed` is set to `false`, or would make part of the Dungeon inaccessible.