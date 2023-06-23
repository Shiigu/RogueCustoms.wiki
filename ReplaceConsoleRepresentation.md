# ReplaceConsoleRepresentation

**Description**:

`Source` changes its Console Representation Character, Color, or both.

**Required Parameters**: None, but at least one of the Optional Parameters is required.

**Optional Parameters**:
- `Character`: The displayCharacter in which the Console Representation will turn into.
- `Color`: The ForegroundColor in which the Console Representation will turn into. It's written in this order: `{Red,Green,Blue,Alpha}`.

**Result**:

`Source` will change its Console Representation's `Character` and `ForegroundColor` to the Effect's `Character` and `Color`, if present.

Always returns `true` (Success).