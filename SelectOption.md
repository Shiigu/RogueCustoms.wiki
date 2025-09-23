# SelectOption

**Description**:

Opens up a pop-up prompt for the player to select an option from a list of options.

**Required Parameters**: 
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Message`: The prompt window's inner text. Can be the name of a Key in the `Locales` Key-Pair section.
- `Cancellable`: If `true`, the prompt includes a Cancel button.
- `Options`: Elements split as `Key|Text`. There can be multiple parameters set as `Options`, each read as a different item in the prompt. The `Text` can be the name of a Key in the `Locales` Key-Pair section.
- `OptionFlag`: The Key of the Flag where the selected option will be stored.
- `Color`: The prompt window's border and title box color. It's written in this order: `Red,Green,Blue,Alpha`.

**Optional Parameters**: None

**Result**:

If the player didn't select the Cancel button, the selected option Key will be stored in `OptionFlag`.

Returns `true` (Success) if the player selected an option. Returns `false` if the player selected the Cancel button.