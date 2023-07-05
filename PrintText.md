# PrintText

**Description**:

Will print some text into the Message Log.

**Required Parameters**:
- `Text`: The text to print into the Message Log. Can be the name of a Key in the `Locales` Key-Pair section.

**Optional Parameters**:
- `Color`: The color in which the text will show up in the MessageLog. It is written in `Red,Green,Blue,Alpha` structure.

**Result**:

If the Player can see either `Source` or `Target`, `Text` will be printed into the Message Log.

Always returns `true` (Success).