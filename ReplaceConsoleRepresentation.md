# ReplaceConsoleRepresentation

**Description**:

`Source` changes its Console Representation Character, Background Color, Foreground Color, or a combination of them.

**Required Parameters**: None, but at least one of the Optional Parameters is required.

**Optional Parameters**:
- `Character`: The Display Character in which the Console Representation will turn into.
- `BackColor`: The BackgroundColor in which the Console Representation will turn into. It's written in this order: `{Red,Green,Blue,Alpha}`.
- `ForeColor`: The ForegroundColor in which the Console Representation will turn into. It's written in this order: `{Red,Green,Blue,Alpha}`.

**Result**:

`Source` will change its Console Representation's `Character`, `BackgroundColor` and `ForegroundColor` to the Effect's `Character`, `BackColor` and `ForeColor` respectively, if present.

Always returns `true` (Success).