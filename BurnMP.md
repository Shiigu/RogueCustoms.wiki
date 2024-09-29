# BurnMP

**Description**:

`Source` will destroy part of someone else's MP using `This`.

**Required Parameters**:
- `Attacker`: Who will be burning MP. Generally will be the same object as in `Source`.
- `Target`: Who is going to get MP burned. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: A formula of the Amount of MP being burned. It's an integer (non-integer values will be truncated).
- `Accuracy`: The odds (0 to 100) for MP to be burned. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will get `Power` MP destroyed if the attempt hits. If this becomes 0 or lower, `Target` does not get MP burned.

Returns `true` (Success) when the atempt hits and `Power > 0`. Returns `false` (Failure) if the attempt misses, `Target` does not have an MP stat, or if it hits but `Power <= 0`, or if `Target` is not a Character.