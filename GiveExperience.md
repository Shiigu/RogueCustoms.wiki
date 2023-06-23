# GiveExperience

**Description**:

`Source` gives `Target` some experience points, if applicable.

**Required Parameters**:
- `Target`: Who is going to recieve experience points. Normally the same object as in `Target`.
- `Amount`: How many experience points `Target` will receive. Must be higher than 0.

**Optional Parameters**: None

**Result**:

`Target` will receive `Amount` experience points, unless it cannot gain any experience (either because it can never get them, or it's already at Max Level).

Returns `true` (Success) if `Target` got any experience points. Returns `false` (Failure) otherwise.