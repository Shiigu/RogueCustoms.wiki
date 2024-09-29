# StealItem

**Description**:

`Source` attempts to take an item from `Target`'s inventory and add it to their own.

**Required Parameters**:
- `Accuracy`: The odds (0 to 100) for `Target` to get an item stolen. It multiplies User's Accuracy if it's a Character.
- `BypassesAccuracyCheck`: If `false`, the Action's final Accuracy will be calculated as Accuracy * (`Source`'s Accuracy - `Target`'s Evasion) / 100. If `true`, the final Accuracy will be the same value as in `Accuracy`.
- `Target`: The one who may get an item stolen. Normally the same object as in `Target`.
- `CanStealEquippables`: If `true`, this Effect will work on items that are `Weapon` or `Armor`. If `false`, they will be ignored.
- `CanStealConsumables`: If `true`, this Effect will work on items that are `Consumable`. If `false`, they will be ignored.

NOTE: While both `CanStealEquippables` and `CanStealConsumables` can be `false`, StealItem will _always_ fail if neither are `true`.

**Optional Parameters**: None

**Result**:

`Target` will lose a non-Equipped item from their Inventory, and it will be transferred to `Source`'s Inventory. It may fail, either because the `Accuracy` check failed, because `Source`'s Inventory is full, or because `Target` does not have a non-Equipped item that can be stolen (inferred from the values of `CanStealEquippables` and `CanStealConsumables`).

Returns `true` (Success) if `Target` got an item stolen. Returns `false` (Failure) otherwise, or if `Target` is not a Character.

**Throws an error if `Source` is not a Character.**