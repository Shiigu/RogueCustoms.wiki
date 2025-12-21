# ForgetScript

**Description**:

`Source` attempts to have `Target` forget a Script.

**Required Parameters**: 
- `Target`: The one who will forget a Script. Normally the same object as in `Target`.
- `ScriptId`: The Id of the Script that will be forgotten.
- `Accuracy`: The odds (0 to 100) for `Target` to forget the Script. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

Returns `true` (Success) if `Target` forgets the Script. Returns `false` (Failure) if `Target` didn't already know the `ScriptId` Script.

This ignores `Script`s that have been learned via a `Learnset`.

Throws an error if there's no Script of this Id, or if `Target` is not a Character.