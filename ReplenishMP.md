# ReplenishMP

**Description**:

`Source` will use `This` to heal some of `Target`'s lost MP.

**Required Parameters**:
- `Source`: Who is going to replenish MP. Generally will be the same object as in `Source`.
- `Target`: Who is going to get MP replenished. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: The amount of MP that is trying to be replenished. Can be written in Dice Notation.

**Optional Parameters**: None

**Result**:

`Target` will recover MP equal to `Power`. If the recovery would take them over `MaxMP`, it will only replenish up to `MaxMP` instead.

Returns `true` (Success) when `Target`'s `MP` was lower than their `MaxMP` upon trying to replenish. Returns `false` (Failure) otherwise, or it `Target` does not have an MP stat.