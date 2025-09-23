# GiveCurrency

**Description**:

`Source` attempts to give `Target` some Currency.

**Required Parameters**:
- `Target`: The one who will get an Currency given. Normally the same object as in `Target`.
- `Amount`: How much of the Currency will be given. Must be a positive number.
- `FromPockets`: If `true`, the Currency to be given must be present in `Source`'s pockets, and will be removed from it once given. If `false`, the Currency will come 'from thin air' to be given.
- `Accuracy`: The odds (0 to 100) for `Target` to get an Currency given. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformOfSource`: If `false`, whoever gave the Currency won't be mentioned.
- `InformThePlayer`: If `false`, the giving won't be printed to the Message Log.

**Optional Parameters**: None

**Result**:

`Target` will be given Currency equal to `Amount` from `Source`. If `FromPockets` is `true` and `Amount` is more than what `Source`'s pockets have, then only as much as `Source`'s pockets have will be given.

Returns `true` (Success) if at least 1 Currency was given. Returns `false` (Failure) if it misses or, if `FromPockets` is `true`, `Source` does not have any Currency.