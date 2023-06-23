# ForceSkipTurn

**Description**:

`Source` attempts to make `Target` end the next turn prematurely, without making an action.

**Required Parameters**:
- `Chance`: The odds (1 to 100) for `Target` to skip the next turn. If 100 or higher, it will be guaranteed to be skipped.
- `Target`: The one whose turn will be skipped. Normally the same object as in `Target`.

**Optional Parameters**: None

**Result**:

`Target` will be unable to do anything the next turn, if it succeeds. It may fail, either because the `Chance` check failed, or because `Target` was already going to miss their next turn.

Returns `true` (Success) if `Target`'s turn is going to be skipped. Returns `false` (Failure) otherwise.