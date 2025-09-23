# ApplyAlteredStatus

**Description**:

`Source` attempts to cause an altered status to `Target`.

**Required Parameters**:
- `Id`: The Altered Status's `ClassId`.
- `Target`: Who is going to recieve the Altered Status. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for the Altered Status to be applied. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `Power`: Sets the Altered Status's `Power` value.
- `TurnLength`: The amount of turns the Altered Status will last. If lower than 0, it will last forever until Cleansed.
- `AnnounceStatusRefresh`:  If `false` and the Altered Status has `CanStack` at `false` and `CanOverwrite` at `true`, the Altered Status overwriting won't be printed in the Message Log.

**Optional Parameters**: None

**Result**:

`Target` will be inflicted the Altered Status, if it succeeds. It can fail if the Altered Status's `CanStack` and `CanOverwrite` are both at `false` and `Target` is already inflicted by this status.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus the Altered Status is applied. Returns `false` (Failure) otherwise, or if `Target` is not a Character.