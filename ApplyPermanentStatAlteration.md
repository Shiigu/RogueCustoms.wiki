# ApplyStatAlteration

**Description**:

`Source` attempts to permanently modify one of `Target`'s Stats.

**Required Parameters**:
- `Id`: The Stat Alteration's identifier. Two Stat Alterations are considered the same if their `Id`s are the same.
- `Name`: The Stat Alteration's display name. It's used to inform of the alteration's presence in the Player Info screen, or to notify in the Message Log when it expires.
- `Target`: Who is going to recieve the Stat Alteration. Normally the same object as in `Target`.
- `Stat`: The name of the Stat that is going to be altered (Max HP, Attack, Defense, Movement or HP Regeneration). The name is just as with the dynamic parameters (case-insensitive and without spaces).
- `Accuracy`: The odds (0 to 100) for the Stat Alteration to be applied. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `Amount`: Sets how much of the Stat will be modified.
- `CanBeStacked`: If `true`, multiple copies of the same Stat Alteration can be present.
- `DisplayOnLog`: If `true`, the player will be informed, through the Message Log, that the stat has been altered. Setting it on `false` can be useful for some permanent "On Equip" effects to avoid redundant prints.

**Optional Parameters**: None

**Result**:

`Target` will be inflicted the Stat Alteration, if it succeeds. This Stat Alteration is permanent and passive, and can't be removed by any means (other than via a `ReturnToFloor1` call)

It can fail if `Target` already has a Stat Alteration with the same `Id` and `CanBeStacked` is `false`.

If `DisplayOnLog` is true, the player will be informed, via the Message Log, about the stat alteration.

Returns `true` (Success) if the `Accuracy` check succeeds, and thus the Stat Alteration is applied. Returns `false` (Failure) otherwise, or if `Target` is not a Character.