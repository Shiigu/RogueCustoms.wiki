# ChangeSightRange

**Description**:

`Source` attempts to modify `Target`'s Sight Range.

**Required Parameters**:
- `Target`: Who is going to get their Sight Range modified. Normally the same object as in `Target`.
- `Value`: Indicates the new value for `Target`'s Sight Range. Can be `FullMap`, which changes visibility to the entire Floor, `Room`, which changes it to making the entire Room visible (or a distance of 1 for `Hallways`), or `SpecificValue`, which is a flat value in a Room (or a distance of 1 for `Hallways`).
- `Amount`: If `Value` is `SpecificValue`, this will indicate the new value for `Target`'s Sight Range. Unused otherwise.
- `TurnLength`: The amount of turns the Sight Range alteration will last. If lower than 0, it will last forever until overwritten.
- `Accuracy`: The odds (0 to 100) for the Stat Alteration to be applied. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `DisplayOnLog`: If `true`, the player will be informed, through the Message Log, that the Sight Range has been altered. Setting it on `false` can be useful for passive Sight Range modifiers.

**Optional Parameters**: None

**Result**:

`Target`'s Sight Range will be modified, if it succeeds.

If `DisplayOnLog` is true, the player will be informed, via the Message Log, about the Sight Range alteration.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus the Sight Range is modified. Returns `false` (Failure) otherwise, or if `Target` is not a Character.