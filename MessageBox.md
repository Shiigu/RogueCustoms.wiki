# MessageBox

**Description**:

Produce a Message Box for the game Client.

**Required Parameters**:
- `Title`: The Message Box's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Text`: The Message Box's inner text. Can be the name of a Key in the `Locales` Key-Pair section.
- `Color`: The Message Box's border and title box color. It's written in this order: `{Red,Green,Blue,Alpha}`.

**Optional Parameters**: None

**Result**:

Before the player's next turn, a Message Box will pop up in their Client.

Always returns `true` (Success).