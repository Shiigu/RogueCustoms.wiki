# DealDamage

**Description**:

`Source` deals damage to someone else using `This`.

**Required Parameters**:
- `Attack`: A formula of the Attack Power used to deal damage. It's an integer (non-integer values will be truncated).
- `Defense`: A formula for the Power used to reduce the damage dealt. It's an integer (non-integer values will be truncated).
- `Attacker`: Who will be dealing damage. Generally will be the same object as in `Source`.
- `Target`: Who is going to take damage. Must be a Character. Generally will be the same object as in `Target`.
- `Accuracy`: The odds (1 to 100) for the attack to hit. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will take damage equal to `Attack - Defense` if the attack hits. If this becomes 0 or lower, `Target` does not take damage.

Returns `true` (Success) when the attack hits and `Attack - Defense > 0`. Returns `false` (Failure) if the attack misses, or if it hits but `Attack - Defense <= 0`, or if `Target` is not a Character.