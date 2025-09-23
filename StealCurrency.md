# StealItem

**Description**:

`Source` attempts to take Currency from `Target`'s pockets and add it to their own.

**Required Parameters**:
- `Target`: The one who may get Currency stolen. Normally the same object as in `Target`.
- `Amount`: How much of the Currency will be stolen. Must be a positive number.
- `Accuracy`: The odds (0 to 100) for `Target` to get an item stolen. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will lose Currency equal to `Amount` their pockets, and it will be transferred to `Source`'s. If `Amount` is more than what `Target`'s pockets have, then only as much as `Target`'s pockets have will be stolen.

It may fail, either because the `Accuracy` check failed, because `Target` has no Currency.

Returns `true` (Success) if `Target` got Currency stolen. Returns `false` (Failure) otherwise, or if `Target` is not a Character.

**Throws an error if `Source` is not a Character.**