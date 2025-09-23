# SwitchTargetCharacter

**Description**:

The Action will try to replace `Target` with another Character.

**Required Parameters**: 
- `SelectionCondition`: The boolean condition that a Character must return as `true` to be selectable.
- `SearchArea`: The portion of the map that will be scanned for selectable Characters. Can be `Whole Room`, `Whole Map` or `Circle (Diametre N)` or `Square (NxN)` (where `N` is a number between 2 and 10).
- `CanPickSelf`: If `true`, `This` can be selected.
- `CanPickAllies`: If `true`, Characters allied to `This` can be selected.
- `CanPickNeutral`: If `true`, Characters neutral to `This` can be selected.
- `CanPickEnemies`: If `true`, Characters enemy to `This` can be selected.
- `CanPickInvisibles`: If `true`, invisible Characters to `This` can be selected.
- `CanRepeatAPick`: If `true`, Characters that had already been selected via a `SwitchTargetCharacter` call during the current Action execution can be selected. **WARNING:** Setting this to `true` while this is executed in a `For` or `While` loop can risk causing infinite loops.

**Optional Parameters**: None

**Result**:

If successful, `Target` will be switched with the chosen Character.

Returns `true` (Success) if `Target` was switched. Returns `false` otherwise.