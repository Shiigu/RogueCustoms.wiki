# ChangeUses

**Description**:

`Source` changes the remaining Uses of some (or all) of `Target`'s `OnAttack` Actions that don't originate from non-Equippable items.

**Required Parameters**:
- `Target`: Who is going to get Uses modified. Must be a Character. Generally will be the same object as in `Target`.
- `ActionSchool`: The Id of the Action School that will get their Uses changed. Can be `All` (in which case all Actions get targeted), or `<<CUSTOM>>` (in which case only the Action with the Selection Id specified in `CustomId` will be affected).
- `CustomId`: The specific Action Selection Id to change the Uses of. Unused if `ActionSchool` is not `<<CUSTOM>>`.
- `Amount`: Indicates the new remaining amount of Uses for the affected Action(s). Can't be a negative number.
- `Accuracy`: The odds (0 to 100) for the Action to apply. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformThePlayer`: If `false`, the Cooldown modification will not be informed.

**Optional Parameters**: None

**Result**:

`Target`'s affected Actions will get their Uses changed to the value stated in `Amount`. If it would be higher than their Maximum Uses, the value will get dropped to their Maximum Uses.

Returns `true` (Success) if at least one Action got their Uses changed. Returns `false` (Failure) otherwise.