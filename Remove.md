# Remove

**Description**:

`This` will try to remove `Target`

**Required Parameters**:
- `Target`: What is going to get removed. Must be an Item. Generally will be the same object as in `Target`.
- `Chance`: The odds (1 to 100) for `Target` to be removed. If 100 or higher, they will always be removed.

**Optional Parameters**: None

**Result**:

`Target` will disappear from the game, if it succeeds.

**Throws an error if `Target` is not an Item.**

Returns `true` (Success) if `Target` is removed. Returns `false` (Failure) otherwise.