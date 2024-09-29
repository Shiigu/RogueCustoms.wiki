# CleanseAllAlteredStatuses

**Description**:

`Source` attempts to remove all of `Target`'s Altered Statuses.

**Required Parameters**:
- `Target`: Who is going to lose the Altered Status. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for the Altered Status to be removed. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will lose all Altered Statuses, if it succeeds. If there's a Stat Alteration that is tied to any of the Altered Statuses, the Stat Alteration will be removed as well.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus all Altered Statuses are removed. Returns `false` (Failure) otherwise, or if `Target` is not a Character.