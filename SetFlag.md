# SetFlag

**Description**:

A Flag with the specified `Key`, `Value`, and behaviour when changing Floors will be created.

If the Flag already exists, only its `Value` will be updated

**Required Parameters**: 
- `Key`: The Flag's Identifier.
- `Value`: The Flag's Value to be set. Must be an integer number. If the Flag already exists, it's possible to refer to the Flag itself in this expression (for example, to make a flag that works as a counter).
- `RemoveOnFloorChange`: If `true`, the Flag will be deleted if the Player uses the Stairs to move to a new Floor. If `false`, the Flag will be present for the remainder of the game. If the Flag already exists, this parameter has no effect.

**Optional Parameters**: None

**Result**:

Always returns `true`.

**NOTE:** This throws an error if the Flag is currently being used as a `For` counter!