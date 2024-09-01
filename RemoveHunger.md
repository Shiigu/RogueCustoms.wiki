# RemoveHunger

**Description**:

`Source` will reduce part of someone else's Hunger using `This`.

**Required Parameters**:
- `Attacker`: Who will be reducing Hunger. Generally will be the same object as in `Source`.
- `Target`: Who is going to get Hunger reduced. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: A formula of the Amount of Hunger being reduced. It's an integer (non-integer values will be truncated).
- `Accuracy`: The odds (1 to 100) for Hunger to be reduced. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will get `Power` Hunger reduced if the attempt hits. If this becomes 0 or lower, `Target` does not get Hunger reduced.

Returns `true` (Success) when the atempt hits and `Power > 0`. Returns `false` (Failure) if the attempt misses, `Target` does not have a Hunger stat, or if it hits but `Power <= 0`, or if `Target` is not a Character.