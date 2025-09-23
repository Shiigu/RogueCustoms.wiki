# IdentifyAllItems

**Description**:

`Source` will try to Identify all the Items in `Target`'s Inventory and Equipment.

**Required Parameters**: 
- `Target`: The one who will get Items identified. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for `Source` to Identify the Items. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Source` will Identify all the Unidentified Items in `Target`'s Inventory and Equipment.

Returns `true` (Success) if the player Identified at least one Item. Returns `false` otherwise.