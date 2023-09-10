# DealDamage

**Description**:

`Source` deals damage to someone else using `This`.

**Required Parameters**:
- `Attack`: A formula of the Attack Power used to deal damage. It's an integer (non-integer values will be truncated).
- `Defense`: A formula for the Power used to reduce the damage dealt. It's an integer (non-integer values will be truncated).
- `Attacker`: Who will be dealing damage. Must be a Character. Generally will be the same object as in `Source`.
- `Target`: Who is going to take damage. Must be a Character. Generally will be the same object as in `Target`.
- `Accuracy`: The odds (1 to 100) for the attack to hit. If 100 or higher, it will always hit.

**Optional Parameters**: None

**Result**:

`Target` will take damage equal to `Damage - Mitigation` if the attack hits. If this becomes 0 or lower, `Target` does not take damage.

Returns `true` (Success) when the attack hits and `Damage - Mitigation > 0`. Returns `false` (Failure) if the attack misses, or if it hits but `Damage - Mitigation <= 0`.