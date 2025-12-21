# OpenTextPrompt

**Description**:

Opens up a pop-up prompt for the player to enter some text input.

**Required Parameters**: 
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Message`: The prompt window's inner text. Can be the name of a Key in the `Locales` Key-Pair section.
- `DefaultText`: The text that will be present when the prompt is opened. Can be the name of a Key in the `Locales` Key-Pair section.
- `OptionFlag`: The Key of the Flag where the chosen text will be stored.
- `Color`: The prompt window's border and title box color. It's written in this order: `Red,Green,Blue,Alpha`.

**Optional Parameters**: None

**Result**:

A new prompt will be opened where the Player will have to write some text and click on the only button present. Upon clicking the button, the written text will be stored in `OptionFlag`.

Always returns `true` (Success).