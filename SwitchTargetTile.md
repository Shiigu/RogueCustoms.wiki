# SwitchTargetTile

**Description**:

The Action will try to replace `Target` with another Tile.

**Required Parameters**: 
- `SelectionCondition`: The boolean condition that a Tile must return as `true` to be selectable.
- `SearchArea`: The portion of the map that will be scanned for selectable Tiles. Can be `Whole Room`, `Whole Map` or `Circle (Diametre N)` or `Square (NxN)` (where `N` is a number between 2 and 10).
- `CanPickWalls`: If `true`, Walls can be selected.
- `CanPickHallways`: If `true`, Hallways can be selected.
- `CanPickInvisibles`: If `true`, Tiles `This` cannot see can be selected.
- `CanRepeatAPick`: If `true`, Tiles that had already been selected via a `SwitchTargetCharacter` call during the current Action execution can be selected. **WARNING:** Setting this to `true` while this is executed in a `For` or `While` loop can risk causing infinite loops.

**Optional Parameters**: None

**Result**:

If successful, `Target` will be switched with the chosen Tile.

Returns `true` (Success) if `Target` was switched. Returns `false` otherwise.