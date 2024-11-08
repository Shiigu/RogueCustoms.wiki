# PlaceTrap

**Description**:

`Source` attempts to place a Trap on a target Tile. The Trap will initially only be visible to `Source` and their allies.

**Required Parameters**:
- `Id`: The Id of the Trap that would be placed.
- `Accuracy`: The odds (0 to 100) for `Source` to place a Trap. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

A Trap of type `Id` will be placed on the target Tile.

Returns `true` (Success) if the Trap was placed. Returns `false` (Failure) if it misses, the Tile already has a Trap or the Tile Type's `AcceptsItem` field is set to `false`.