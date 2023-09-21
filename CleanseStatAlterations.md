# CleanseStatAlterations

**Description**:

`Source` attempts to remove all Stat Alterations on all of `Target`'s Stats.

**Required Parameters**:
- `Chance`: The odds (1 to 100) for the Stat Alterations to be removed. If 100 or higher, they will always be removed.
- `Target`: Who is going to get the Stat Alterations removed. Normally the same object as in `Target`.

**Optional Parameters**: None

**Result**:

`Target` will lose all the alterations on their stats, if it succeeds. If any of the stat alterations are tied to an Altered Status, the Altered Status will be removed as well.

Returns `true` (Success) if all Stat Alterations are removed. Returns `false` (Failure) otherwise.