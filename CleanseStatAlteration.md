# CleanseStatAlteration

**Description**:

`Source` attempts to remove all Stat Alterations on one of `Target`'s Stats.

**Required Parameters**:
- `Stat`: The name of the Stat whose alterations will try to be removed.
- `Target`: Who is going to get the Stat's Alterations removed. Normally the same object as in `Target`.
- `Chance`: The odds (1 to 100) for the Stat's Alterations to be removed. If 100 or higher, they will always be removed.

**Optional Parameters**: None

**Result**:

`Target` will lose all the alterations on their `Stat`, if it succeeds. If any of the stat alterations are tied to an Altered Status, the Altered Status will be removed as well.

Returns `true` (Success) if `Stat`'s Alterations are removed. Returns `false` (Failure) otherwise.