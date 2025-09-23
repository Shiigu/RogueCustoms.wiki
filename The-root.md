**NOTE: From here on the information is entirely technical. It's not required to read, given the Dungeon Editor should provide sufficient information. However, if you want to know what each element does, you're welcome.**

## The root

Present at the root of the JSON file, this contains all the information pertaining the entire dungeon.

Its fields are:
- `Name`: The dungeon name, which will be used in the **Pick a Dungeon** screen and all Message Boxes created by it in-game.
- `Author`: The dungeon's author, which will be used in the **Pick a Dungeon** screen.
- `WelcomeMessage`: Before the dungeon begins, a **BRIEFING** screen will show up with this field's contents. This is expected to be an entry in the `LocaleInfos` section, but it can be put separately (not recommended, though).
- `EndingMessage`: After getting through the stairs of the dungeon's last floor, a **THE END** screen will show up with this field's contents. This is expected to be an entry in the `LocaleInfos` section, but it can be put separately (not recommended, though).
- `AmountOfFloors`: The amount of floors in a dungeon. In a more practical way, the amount of stairs the player will have to cross before meeting the **THE END** screen. Used internally, not specified by the user.
- `DefaultLocale`: If the Client contains a Locale that is not recognized by the dungeon, it will use the entries contained in the Locale whose `Language` matches this field.
- `LocaleInfos`: Contains all the Languages and theor Localizable strings in the Dungeon. More information on how to compose them is present at [Locales][localeinfos].
- `TileSets`: Contains all the Console Representations of all the Tiles in the Dungeon. Tilesets are explaned at [Tilesets][tilesetinfos].
- `FloorInfos`: Contains all the Floor Types in the Dungeon. More information on how to compose them is present at [Floor Types][floorinfos].
- `FactionInfos`: Contains all the Factions in the Dungeon, and how they interact with eaach other. More information on how to compose them is present at [Factions][factioninfos].
- `ElementInfos`: Contains all the Attack Elements in the Dungeon. Elements are explaned at [Elements][elementsinfos].
- `ActionSchoolInfos`: Contains all the Action Schools, AKA Action Categories, in the Dungeon. Action Schools are explaned at [Action Schools][actionschoolinfos].
- `CharacterStats`: Contains all the Stats used by Characters in the Dungeon. Stats are explaned at [Stats][statinfos].
- `LootTableInfos`: Contains all the Loot Tables in the Dungeon. Loot Tables are explaned at [Loot Tables][loottableinfos].
- `CurrencyInfo`: Contains all the information pertaining the Currency used in the Dungeon. Currency is explaned at [Currency][currencyinfo].
- `AffixInfos`: Contains all the Item Affixes in the Dungeon. Affixes are explaned at [Affixes][affixinfos].
- `NPCModifierInfos`: Contains all the NPC Modifiers in the Dungeon. NPC Modifiers are explaned at [NPC Modifiers][npcmodifierinfos].
- `QualityLevelInfos`: Contains all the Item Quality Levels in the Dungeon. Quality Levels are explaned at [Quality Levels][qualitylevelinfos].
- `PlayerClasses`: Contains all the possible Player Characters in the Dungeon. Player Characters are explained at [Characters][characters].
- `NPCs`: Contains all the Non-Playable Characters in the Dungeon. NPCs are explained at [Characters][characters].
- `ItemSlotInfos`: Contains all the Item Slots in the Dungeon. Item Slots are explaned at [Item Slots][itemslotinfos].
- `ItemTypeInfos`: Contains all the Item Types in the Dungeon. Item Types are explaned at [Item Types][itemtypeinfos].
- `Items`: Contains all the Items in the Dungeon. More information on how to compose them is present at [Items][items].
- `Traps`: Contains all the Traps in the Dungeon. More information on how to compose them is present at [Traps][traps].
- `AlteredStatuses`: Contains all the Altered Statuses in the Dungeon. More information on how to compose them is present at [Altered Statuses][alteredstatuses].
- `Scripts`: Indicates a set of Actions that don't belong to an object, and can be called, learned and forgotten by demand. Actions are explained [Here][actionsandeffects].

[localeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LocaleInfos
[floorinfos]: https://github.com/Shiigu/RogueCustoms/wiki/FloorInfos
[factioninfos]: https://github.com/Shiigu/RogueCustoms/wiki/FactionInfos
[characters]: https://github.com/Shiigu/RogueCustoms/wiki/Characters
[items]: https://github.com/Shiigu/RogueCustoms/wiki/Items
[traps]: https://github.com/Shiigu/RogueCustoms/wiki/Traps
[alteredstatuses]: https://github.com/Shiigu/RogueCustoms/wiki/AlteredStatuses
[tilesetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/TilesetInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos
[elementinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ElementInfos
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[actionschoolinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ActionSchoolInfos
[loottableinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LootTableInfos
[currencyinfo]: https://github.com/Shiigu/RogueCustoms/wiki/CurrencyInfo
[affixinfos]: https://github.com/Shiigu/RogueCustoms/wiki/AffixInfos
[npcmodifierinfos]: https://github.com/Shiigu/RogueCustoms/wiki/NPCModifierInfos
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
[itemslotinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemSlotInfos
[itemtypeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemTypeInfos
