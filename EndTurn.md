# EndTurn

**Description**:

`Source` attempts to make `Target` end the current turn prematurely.

**Required Parameters**:
- `Target`: The one whose turn will end. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for `Target` to end their turn. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target`'s turn will be ended, if it succeeds. It may fail, either because the `Accuracy` check failed, or because `Target` was already going to miss their next turn.

Returns `true` (Success) if `Target`'s turn is going to be skipped. Returns `false` (Failure) otherwise, or if `Target` is not a Character.