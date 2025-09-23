# Reveal

**Description**:

`Source` attempts to remove all Items from `Target`'s Inventory.

**Required Parameters**:
- `Target`: Who is going to get their Inventory cleared. Normally the same object as in `Target`.
- `Accuracy`: The odds (0 to 100) for `Target`'s Inventory to be cleared. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `DisplayOnLog`: If `false`, the Inventory clearing won't be informed. This can be useful if handling a Vendor NPC and you want their Inventory to be silently refreshed.

**Optional Parameters**: None

**Result**:

`Target` will lose all of their Items, if it succeeds. The Items will disappear from the game.

Returns `true` (Success) if `Target` had Items in their inventory. Returns `false` (Failure) otherwise, or if `Target` is not a Character.