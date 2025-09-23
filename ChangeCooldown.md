# ChangeCooldown

**Description**:

`Source` changes the Cooldown of some (or all) of `Target`'s `OnAttack` Actions that don't originate from non-Equippable items.

**Required Parameters**:
- `Target`: Who is going to get Cooldowns modified. Must be a Character. Generally will be the same object as in `Target`.
- `ActionSchool`: The Id of the Action School that will get their Cooldown changed. Can be `All` (in which case all Actions get targeted), or `<<CUSTOM>>` (in which case only the Action with the Selection Id specified in `CustomId` will be affected).
- `CustomId`: The specific Action Selection Id to change the Cooldown of. Unused if `ActionSchool` is not `<<CUSTOM>>`.
- `Amount`: Indicates the new Cooldown for the affected Action(s). Can't be a negative number.
- `Accuracy`: The odds (0 to 100) for the Action to apply. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformThePlayer`: If `false`, the Cooldown modification will not be informed.

**Optional Parameters**: None

**Result**:

`Target`'s affected Actions will get their Cooldown changed to the value stated in `Amount`. This applies even if they normally don't have a Cooldown.

Returns `true` (Success) if at least one Action got their Cooldown changed. Returns `false` (Failure) otherwise.