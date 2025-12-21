# ChangeLearnset

**Description**:

`Source` attempts to change `Target`'s `Learnset`.

**Required Parameters**:
- `Target`: Who is going to get their `Learnset` changed. Normally the same object as in `Target`.
- `LearnsetId`: Indicates the `Learnset` that will be applied to `Target`.
- `Accuracy`: The odds (0 to 100) for the `Learnset` change to happen. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `InformThePlayer`: If `false`, the `Learnset` change won't be informed.

**Optional Parameters**: None

**Result**:

`Target`'s `Learnset` will be changed, if it succeeds. Every `Script` they had learned by their previous `Learnset` will be overwritten by the `Scripts` they'd have at the current level and new `Learnset`.

Returns `true` (Success) if the accuracy check passes and `Target`'s current `Learnset` is not the same as the one to set. Returns `false` (Failure) otherwise, or if `Target` is not a Character.