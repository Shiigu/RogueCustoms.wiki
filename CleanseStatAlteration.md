# CleanseStatAlteration

**Description**:

`Source` attempts to remove all Stat Alterations on one of `Target`'s Stats.

**Required Parameters**:
- `Stat`: The name of the Stat whose alterations will try to be removed.
- `Target`: Who is going to get the Stat's Alterations removed. Normally the same object as in `Target`.
- `Accuracy`: The odds (1 to 100) for the Stat's Alterations to be removed. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will lose all the alterations on their `Stat`, if it succeeds. If any of the stat alterations are tied to an Altered Status, the Altered Status will be removed as well.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus `Stat`'s Alterations are removed. Returns `false` (Failure) otherwise, or if `Target` is not a Character.