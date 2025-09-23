# OpenSellPrompt

**Description**:

Opens up a Select Item prompt for the player to sell an item from their Inventory to `Target`'s. Items with a Value of 0 can't be sold.

**Required Parameters**: 
- `Target`: Who would be buying the Item. Normally the same object as in `Target`.
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Cancellable`: If `true`, the prompt includes a Cancel button.

**Optional Parameters**: None

**Result**:

If the player didn't select the Cancel button, the Item will be sold to `Target`, and will get some Currency in exchange.

Returns `true` (Success) if the player selected an Item. Returns `false` if the player selected the Cancel button, or if `Target`'s Inventory is full (in which case the Prompt will never be opened).