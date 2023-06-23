# CleanseAlteredStatus

**Description**:

`Source` attempts to remove one of `Target`'s Altered Statuses.

**Required Parameters**:
- `Id`: The Altered Status's `ClassId`.
- `Target`: Who is going to lose the Altered Status. Normally the same object as in `Target`.
- `Chance`: The odds (1 to 100) for the Altered Status to be removed. If 100 or higher, it will always be removed.

**Optional Parameters**: None

**Result**:

`Target` will lose the Altered Status, if it succeeds. If there's a Stat Alteration that is tied to the Altered Status, the Stat Alteration will be removed as well.

Returns `true` (Success) if the Altered Status is removed. Returns `false` (Failure) otherwise.