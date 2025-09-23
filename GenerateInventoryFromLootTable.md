# GenerateInventoryFromLootTable

**Description**:

`Source` attempts to fill their own Inventory with items, using a Loot Table as a reference.

**Required Parameters**:
- `LootTable`: The Id of the Loot Table to be used as a Reference. Loot Tables are explained [Here][loottables].
- `Amount`: Indicates the amount of rolls to be done to the Loot Table. Simultaneously indicates the maximum amount of Items that will be added.

**Optional Parameters**: None

**Result**:

`Target` get an amount of Items lower than or equal to `Amount` (and not higher than their Inventory Size) in their inventory. All Items will be Identified.

Always returns `true` (Success).