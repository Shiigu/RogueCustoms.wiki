# Teleport

**Description**:

`Source` attempts to teleport `Target` to another empty tile.

**Required Parameters**:
- `Target`: The one who will be teleported. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for `Target` to be teleported. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `TargetTile`: Which tile of Tile will be the destination. If `NearStairs`, it will be an empty Tile as close as possible to the Stairs. If there are no Stairs yet, or if `AnyTile`, it will be any empty Tile.

**Optional Parameters**: None

**Result**:

`Target` will be teleported to an empty Floor tile somewhere in the Floor, if it succeeds. It may fail, either because the `Accuracy` check failed, or because `Target` was in a Hallway tile.

Returns `true` (Success) if `Target` was teleported. Returns `false` (Failure) otherwise, or if `Target` is not a Character.

**WARNING: This can teleport you to a Room with locked doors and with no way out of it.**