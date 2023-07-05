# StealItem

**Description**:

`Source` attempts to take an item from `Target`'s inventory and add it to their own.

**Required Parameters**:
- `Chance`: The odds (1 to 100) for `Target` to get an item stolen. If 100 or higher, a valid item will be guaranteed to be stolen (if there's any).
- `Target`: The one who may get an item stolen. Normally the same object as in `Target`.
- `CanStealEquippables`: If `true`, this Effect will work on items that are `Weapon` or `Armor`. If `false`, they will be ignored.
- `CanStealConsumables`: If `true`, this Effect will work on items that are `Consumable`. If `false`, they will be ignored.

NOTE: While both `CanStealEquippables` and `CanStealConsumables` can be `false`, StealItem will _always_ fail if neither are `true`.

**Optional Parameters**: None

**Result**:

`Target` will lose a non-Equipped item from their Inventory, and it will be transferred to `Source`'s Inventory. It may fail, either because the `Chance` check failed, because `Source`'s Inventory is full, or because `Target` does not have a non-Equipped item that can be stolen (inferred from the values of `CanStealEquippables` and `CanStealConsumables`).

Returns `true` (Success) if `Target` got an item stolen. Returns `false` (Failure) otherwise.