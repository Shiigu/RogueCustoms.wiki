# GiveItem

**Description**:

`Source` attempts to give `Target` an Item.

**Required Parameters**:
- `Target`: The one who will get an Item given. Normally the same object as in `Target`.
- `Id`: The Id of the Item that will be given.
- `FromInventory`: If `true`, the Item to be given must be present in `Source`'s inventory, and will be removed from it once given. If `false`, the Item will come 'from thin air' to be given.
- `Accuracy`: The odds (1 to 100) for `Target` to get an Item given. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Target` will be given an Item of type `Id` from `Source`.

Returns `true` (Success) if the Item was given. Returns `false` (Failure) if it misses, `Target` has their inventory full or, if `FromInventory` is `true`, `Source` does not have an Item of type `Id` in their inventory.