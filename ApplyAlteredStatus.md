# ApplyAlteredStatus

**Description**:

`Source` attempts to cause an altered status to `Target`.

**Required Parameters**:
- `Id`: The Altered Status's `ClassId`.
- `Target`: Who is going to recieve the Altered Status. Normally the same object as in `Target`.
- `Chance`: The odds (1 to 100) for the Altered Status to be applied. If 100 or higher, it will always be applied.
- `Power`: Sets the Altered Status's `Power` value.
- `TurnLength`: The amount of turns the Altered Status will last. If lower than 0, it will last forever until Cleansed.

**Optional Parameters**: None

**Result**:

`Target` will be inflicted the Altered Status, if it succeeds. It can fail if the Altered Status's `CanStack` and `CanOverwrite` are both at `false` and `Target` is already inflicted by this status.

Returns `true` (Success) if the Altered Status is applied. Returns `false` (Failure) otherwise.