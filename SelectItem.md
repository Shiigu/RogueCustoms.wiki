# SelectItem

**Description**:

Opens up a Select Item prompt for the player to select an item from a list of items.

**Required Parameters**: 
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Cancellable`: If `true`, the prompt includes a Cancel button.
- `Items`: Class Ids split as `Id`. There can be multiple parameters set as `Items`, each read as a different item in the prompt.
- `OptionFlag`: The Key of the Flag where the selected option will be stored.

**Optional Parameters**: None

**Result**:

If the player didn't select the Cancel button, the selected Item Class Id will be stored in `OptionFlag`.

Returns `true` (Success) if the player selected an Item. Returns `false` if the player selected the Cancel button.