# SelectOfferedItem

**Description**:

Opens up a Select Item prompt for the player to select an item from `Target`'s Inventory.

**Required Parameters**: 
- `Target`: Whose Inventory will be shown for selection. Normally the same object as in `Target`. If it's the same as `Source`, the Character's Equipment will also be included for selection.
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Cancellable`: If `true`, the prompt includes a Cancel button.
- `OptionFlag`: The Key of the Flag where the selected option will be stored.

**Optional Parameters**: None

**Result**:

If the player didn't select the Cancel button, the selected Item Id will be stored in `OptionFlag`.

Returns `true` (Success) if the player selected an Item. Returns `false` if the player selected the Cancel button.