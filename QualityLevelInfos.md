# Quality Levels

Quality Levels are the indicator of how good an Item can be.

Its fields are:
- `Id`: The Quality Level's Id. Used Internally
- `Name`: The Quality Level's name. Can be the name of a Key in the `Locales` Key-Pair section. If, `AttachesWhatToItemName` is `QualityLevel`, if it includes `{baseName}` it will add the Item's name to its own when applying the Quality Level.
- `MinimumAffixes`: Indicates the Quality Level's lowest possible amount of Affixes. Cannot be a negative number. Affixes are explaned [here][affixinfos].
- `MaximumAffixes`: Indicates the Quality Level's highest possible amount of Affixes. Cannot be a negative number and cannot be lower than `MinimumAffixes` - though they can be equal, and have the Quality Level produce the same amount of Affixes. Affixes are explaned [here][affixinfos].
- `AttachesWhatToItemName`: Indicates how it modify the Item's name. If it's `None`, the Item's name won't be modified. If it's `Affixes`, it will modify the Item's name according to the Affixes and their `{baseName}` placements. If it's `QualityLevel`, it will change the Item's name according to the Quality Level's own `{baseName}` placement.
- `ItemNameColor`: The Item's name will be printed with this Color in the Game Client. It's written in this order: `Red,Green,Blue,Alpha`.

**DEFINITIONS**:
- A Quality Level is "superior" to another if it has a higher maximum amount of Affixes. Affixes are explaned [here][affixinfos].
- A Quality Level is "inferior" to another if it has a lower maximum amount of Affixes. Affixes are explaned [here][affixinfos]..
- Two Quality Levels are "equivalent" to each other they have the same maximum amount of Affixes. Affixes are explaned [here][affixinfos].
- Once the amount of Affixes is defined, it will be distributed into an equal amount of Prefixes and Suffixes. If the amount is not even, an extra place will be given to either Prefixes or Suffixes, picked at random.

[affixinfos]: https://github.com/Shiigu/RogueCustoms/wiki/AffixInfos