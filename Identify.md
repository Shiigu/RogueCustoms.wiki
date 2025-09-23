# Identify

**Description**:

`Source` will try to Identify an Item with Id `ItemId`

**Required Parameters**: 
- `ItemId`: The Id of the Item to be Identified.
- `Accuracy`: The odds (0 to 100) for `Source` to Identify the Item. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.

**Optional Parameters**: None

**Result**:

`Source` will Identify the Item if it was Unidentified. It won't do anything otherwise.

Returns `true` (Success) if the player Identified the Item. Returns `false` otherwise.