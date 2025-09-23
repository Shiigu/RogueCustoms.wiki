# SelectAction

**Description**:

Opens up a Select Action prompt for the player to select one of `Target`'s `OnAttack` actions. Actions provided by non-Equippables are ignored.

**Required Parameters**: 
- `Target`: Whose Actions will be shown for selection. Normally the same object as in `Target`.
- `Title`: The prompt window's title. Can be the name of a Key in the `Locales` Key-Pair section.
- `Cancellable`: If `true`, the prompt includes a Cancel button.
- `OptionFlag`: The Key of the Flag where the selected option will be stored.
- `SchoolFlag`: The Key of the Flag where the selected Action's school will be stored.

**Optional Parameters**: None

**Result**:

If the player didn't select the Cancel button, the selected Action's Selection Id will be stored in `OptionFlag`. The selected Action's School Id will be stored in `SchoolFlag`.

Returns `true` (Success) if the player selected an Action. Returns `false` if the player selected the Cancel button.