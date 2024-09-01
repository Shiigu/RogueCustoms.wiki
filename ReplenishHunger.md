# ReplenishHunger

**Description**:

`Source` will use `This` to recover some of `Target`'s lost Hunger.

**Required Parameters**:
- `Source`: Who is going to replenish Hunger. Generally will be the same object as in `Source`.
- `Target`: Who is going to get Hunger replenished. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: The amount of Hunger that is trying to be replenished. Can be written in Dice Notation.

**Optional Parameters**: None

**Result**:

`Target` will replenish Hunger by an amount equal to `Power`. If the replenishment would take them over `MaxHunger`, it will only replenish up to `MaxHunger` instead.

Returns `true` (Success) when `Target`'s `Hunger` was lower than their `MaxHunger` upon trying to replenish. Returns `false` (Failure) otherwise, or if `Target` does not have a Hunger stat.