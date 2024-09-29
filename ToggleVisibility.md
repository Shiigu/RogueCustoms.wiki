# ToggleVisibility

**Description**:

`Source` attempts to make `Target` invisible if it's visible, or viceversa.

**Required Parameters**:
- `Accuracy`: The odds (0 to 100) for `Target` to get their visibility changed. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `Target`: The one who will get their visibility changed. Normally the same object as in `Target`.

**Optional Parameters**: None

**Result**:

`Target` will be turned invisible if it was visible (or visible if it was invisible), if it succeeds.

Returns `true` (Success) if `Target` was teleported. Returns `false` (Failure) if the `Accuracy` check failed, or if `Target` is not a Character.