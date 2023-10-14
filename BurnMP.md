# BurnMP

**Description**:

`Source` will destroy part of someone else's MP using `This`.

**Required Parameters**:
- `Attacker`: Who will be burning MP. Generally will be the same object as in `Source`.
- `Target`: Who is going to get MP burned. Must be a Character. Generally will be the same object as in `Target`.
- `Power`: A formula of the Amount of MP being burned. It's an integer (non-integer values will be truncated).
- `Accuracy`: The odds (1 to 100) for MP to be burned. If 100 or higher, it will be burned.

**Optional Parameters**: None

**Result**:

`Target` will get `Power` MP destroyed if the attempt hits. If this becomes 0 or lower, `Target` does get MP burned.

Returns `true` (Success) when the atempt hits and `Power > 0`. Returns `false` (Failure) if the attempt misses, or if it hits but `Power <= 0`.