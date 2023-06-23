# CleanseAllAlteredStatuses

**Description**:

`Source` attempts to remove all of `Target`'s Altered Statuses.

**Required Parameters**:
- `Target`: Who is going to lose the Altered Status. Normally the same object as in `Target`.
- `Chance`: The odds (1 to 100) for the Altered Status to be removed. If 100 or higher, it will always be removed.

**Optional Parameters**: None

**Result**:

`Target` will lose all Altered Statuses, if it succeeds. If there's a Stat Alteration that is tied to any of the Altered Statuses, the Stat Alteration will be removed as well.

Returns `true` (Success) if all Altered Statuses are removed. Returns `false` (Failure) otherwise.