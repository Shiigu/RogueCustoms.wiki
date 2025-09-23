# SelectYesNo

**Description**:

Opens up a pop-up prompt for the player to select between two options.

**Required Parameters**: 
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Message`: The prompt window's inner text. Can be the name of a Key in the `Locales` Key-Pair section.
- `YesButtonText`: The text for the left button. Can be the name of a Key in the `Locales` Key-Pair section.
- `NoButtonText`: The text for the right button. Can be the name of a Key in the `Locales` Key-Pair section.
- `Color`: The prompt window's border and title box color. It's written in this order: `Red,Green,Blue,Alpha`.

**Optional Parameters**: None

**Result**:

Returns `true` (Success) if the player selected the button on the left. Returns `false` otherwise.