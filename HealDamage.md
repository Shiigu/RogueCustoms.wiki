# HealDamage

**Description**:

`Source` will use `This` to heal some of `Target`'s lost HP.

**Required Parameters**:
- `Source`: Who is going to heal. Generally will be the same object as in `Source`.
- `Target`: Who is going to get healed. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: The amount of damage that is trying to be healed. Can be written in Dice Notation.

**Optional Parameters**: None

**Result**:

`Target` will be healed by an amount equal to `Power`. If the healing would take them over `MaxHP`, it will only heal up to `MaxHP` instead.

Returns `true` (Success) when `Target`'s `HP` was lower than their `MaxHP` upon trying to heal. Returns `false` (Failure) otherwise.