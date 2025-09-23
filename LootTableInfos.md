# Loot Tables

Loot Tables are probability tables that are rolled when one needs to know if an NPC is going to drop items on Death, or when the `GenerateInventoryFromLootTable` Action is called.

It has the following fields:
- `Id`: The Loot Table's identifier. Used internally.
- `Entries`: The drop probabilities in the Loot Table.
- `OverridesQualityLevelOddsOfItems`: If `true`, the Items dropped will use the Loot Table's `QualityLevelOdds` table instead of the Item's own.
- `QualityLevelOdds`: The Quality Level probability odds table of the Loot Table. Ignored if `OverridesQualityLevelOddsOfItems` is set to `false`. Quality Levels are explained [Here][qualitylevelinfos].

## Loot Table Entries

Each Entry is composed of two fields:
- `PickId`: The Entry's identifier. Used internally.
- `Weight`: A positive number used for weighted randomization. In other words, its probability.

The `PickId` field can have one of the following values:
- `No Drop`: Nothing will be picked.
- `Equippable`: Any Equippable Item will be picked.
- An Item `ClassId`: An Item of the specified `ClassId` will be picked.
- A `LootTableId`: The `Entries` of the Loot Table with the given `LootTableId` will be rolled. You can chain as many `LootTableId`s as you want, but be careful... don't cause an infinite loop!
- An `ItemTypeId`: An Item of the specified `ItemTypeId` will be picked.
- A Currency `(CurrencyPileId)`: A `Currency` Pile of the specified `CurrencyPileId` will be picked. Currency is explained [Here][qualitylevelinfos].

[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
[currencyinfo]: https://github.com/Shiigu/RogueCustoms/wiki/CurrencyInfo