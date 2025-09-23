# Item Types

Indicates the possible types Items can have. This defines the Slots they occupy, the Quality Level from which they start unidentified, how their Power adds to a Character and others. Think something like Sword, Bow, Potion, etc..

It has the following fields:
- `Id`: The Item Type's identifier. Used internally.
- `Name`: The Item Type's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Usability`: How an Item with the Type can be used. Can be `Equip`, making the Item Equippable, `Use`, making the Item Consumable, or `Nothing`, for Items that can only be carried in the Inventory and nothing else.
- `ItemPowerType`: How the Item's Power can add to a Character. Can be `Damage`, `Mitigation`, or `UsePower`.
- `Slot1`: Indicates the Item's Primary Equipped `ItemSlot`. It's mandatory if `Usability` is `Equip`, and must be kept empty otherwise. Item Slots are explaned [here][itemslotinfos].
- `Slot2`: Indicates the Item's Secondary Equipped `ItemSlot`. Must be kept empty if `Usability` is **NOT** `Equip`, and is optional and must be different from `Slot1` otherwise. Item Slots are explaned [here][itemslotinfos].
- `MinimumQualityLevelForIdentified`: If an Item of this Type spawns with a Quality Level equivalent or superior to this one, it will spawn Unidentified. Quality Levels are explained [Here][qualitylevelinfos].
- `UnidentifiedItemName`: If an Item of this Type is Unidentified, it will be shown with this Name instead. Can be the name of a Key in the `Locales` Key-Pair section.
- `UnidentifiedItemDescription`: If an Item of this Type is Unidentified, it will be shown with this Description instead. Can be the name of a Key in the `Locales` Key-Pair section.
- `UnidentifiedItemActionName`: If an Item of this Type is Unidentified, all its `OnAttack` Actions will be shown with this Name instead. Can be the name of a Key in the `Locales` Key-Pair section. Actions are explained [Here][actionsandeffects].
- `UnidentifiedItemDescription`: If an Item of this Type is Unidentified, all its `OnAttack` Actions will be shown with this Description instead. Can be the name of a Key in the `Locales` Key-Pair section. Actions are explained [Here][actionsandeffects].

[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[itemslotinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemSlotInfos
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
