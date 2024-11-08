# Stats

This contains all the information for Stats used by Characters.

Its fields are:
- `Id`: The Stat's Id. Used internally for identification.
- `Name`: The Stat's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `StatType`: The Stat's type indicates its behaviour. For Custom Stats, the only possible values are `Integer`, `Decimal`, `Percentage` and `Regeneration` (which looks like `Decimal` but it has extra behaviours).
- `HasMax`: If `true`, it has a current maximum value, and will be displayed in-game as `Current/Max`.
- `RegeneratesStatId`: **Only applies for `Regeneration` Stats.** Indicates the Id of the Stat it will attempt to regenerate each turn.
- `MinCap`: The Stat's minimum possible value.
- `MaxCap`: The Stat's maximum possible value.