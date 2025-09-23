# GiveItem

**Description**:

`Source` attempts to give `Target` an Item.

**Required Parameters**:
- `Target`: The one who will get an Item given. Normally the same object as in `Target`.
- `Id`: The Id of the Item that will be given. If set to `<<CUSTOM>>`, the `CustomId` field will be used instead.
- `CustomId`: The Id of the Item that will be given. Unused if `Id` is **NOT** set to `<<CUSTOM>>`.
- `FromInventory`: If `true`, the Item to be given must be present in `Source`'s inventory, and will be removed from it once given. If `false`, the Item will come 'from thin air' to be given.
- `Accuracy`: The odds (0 to 100) for `Target` to get an Item given. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformOfSource`: If `false`, whoever gave the Item won't be mentioned.
- `InformThePlayer`: If `false`, the giving won't be printed to the Message Log.

**Optional Parameters**: None

**Result**:

`Target` will be given an Item of type `Id` or `CustomId` from `Source`. The Item will always be Identified.

Returns `true` (Success) if the Item was given. Returns `false` (Failure) if it misses, `Target` has their inventory full or, if `FromInventory` is `true`, `Source` does not have an Item of type `Id` in their inventory.