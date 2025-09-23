# Reveal

**Description**:

`Source` attempts to reveal part of the map to `Target`.

**Required Parameters**:
- `Target`: Who is going to get a revelation. Normally the same object as in `Target`.
- `WhatToReveal`: Indicates what of the Floor will be revealed to `Target`. Can be `Floor`, upon which it reveals (but does not make visible) all Tiles on the Map, or `Traps`, upon which it reveals all Traps on the Floor.
- `Accuracy`: The odds (0 to 100) for the revelation to happen. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformThePlayer`: If `false`, the Tile/Trap Revelation won't be informed.

**Optional Parameters**: None

**Result**:

`Target` will gain knowledge of all Tiles or Traps, if it succeeds.

Returns `true` (Success) if `WhatToReveal` is `Traps`, or `WhatToReveal` is `Floor` and `Target` can't already see the whole Floor. Returns `false` (Failure) otherwise, or if `Target` is not a Character.