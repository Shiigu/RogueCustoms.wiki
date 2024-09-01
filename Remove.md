# Remove

**Description**:

`This` will try to remove `Target`

**Required Parameters**:
- `Target`: What is going to get removed. Must be an Item. Generally will be the same object as in `Target`.
- `Accuracy`: The odds (1 to 100) for `Target` to be removed. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will disappear from the game, if it succeeds.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus `Target` is removed. Returns `false` (Failure) otherwise, or if `Target` is not an Item.