# DealDamage

**Description**:

`Source` deals damage to `Target` using `This`. Can be a Critical Hit.

**Required Parameters**:
- `Attack`: A formula of the Attack Power used to deal damage. It's an integer (non-integer values will be truncated).
- `Defense`: A formula for the Power used to reduce the damage dealt. It's an integer (non-integer values will be truncated).
- `Attacker`: Who will be dealing damage. Generally will be the same object as in `Source`.
- `Target`: Who is going to take damage. Must be a Character. Generally will be the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for the attack to hit. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `CriticalHitChance`: The odds for the attack to score a Critical Hit, if it lands and deals damage. Can be a formula. Set to 0 if you don't want the attack to be able to critically hit.
- `CriticalHitFormula`: The Damage formula to use if the attack scores a Critical Hit. It is calculated after the normal damage calculation, and you can use `{CalculatedDamage}` to apply the normal damage calculation results onto the formula (e.g. A formula of `{CalculatedDamage} * 2` will make Critical Hits double the damage dealt).
- `Element`: Indicates the `Element` used by the Action to deal damage. Elements are explaned [here][elementsinfos].
- `BypassesResistances`: If `true`, the Damage dealt will not be reduced by the percentage indicated by the `Element`'s Resistance Stat, if it has any. It also means that the `Element`'s `ExcessResistanceCausesHealDamage` field will always be ignored.
- `BypassesElementEffect`: If `true`, the `Element`'s `OnAfterAttack` will not be called at the end of this Action.
- `InformOfFailure`: If `false`, there won't be a logged message or a sound played when the attack misses, or if it hits but `(Attack - Defense) * Resistance <= 0`.

**Optional Parameters**: None

**Result**:

`Target` will take damage equal to `(Attack - Defense) * Resistance` if the attack hits, or the formula equal to `CriticalHitFormula` if it's a critical Hit. If `BypassesResistances` is `true`, Resistance is not calculated. If this becomes 0 or lower, `Target` does not take damage.

Returns `true` (Success) when the attack hits and `(Attack - Defense) * Resistance > 0`. Returns `false` (Failure) if the attack misses, or if it hits but `(Attack - Defense) * Resistance <= 0`, or if `Target` is not a Character.

If `BypassesElementEffect` is `false`, the `Element`'s `OnAfterAttack` Action is called afterwards.

If `BypassesResistances` is `false`, the `Element`'s `ExcessResistanceCausesHealDamage` is `true`, and `Resistance` > `Attack`, `HealDamage` will be called instead. If `BypassesElementEffect` is `false`, the `Element`'s `OnAfterAttack` Action is called afterwards.

[elementinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ElementInfos