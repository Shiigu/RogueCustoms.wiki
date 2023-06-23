## The root

Present at the root of the JSON file, this contains all the information pertaining the entire dungeon.

Its fields are:
- `Name`: The dungeon name, which will be used in the **Pick a Dungeon** screen and all Message Boxes created by it in-game.
- `Author`: The dungeon's author, which will be used in the **Pick a Dungeon** screen.
- `WelcomeMessage`: Before the dungeon begins, a **BRIEFING** screen will show up with this field's contents. This is expected to be an entry in the `LocaleInfos` section, but it can be put separately (not recommended, though).
- `EndingMessage`: After getting through the stairs of the dungeon's last floor, a **THE END** screen will show up with this field's contents. This is expected to be an entry in the `LocaleInfos` section, but it can be put separately (not recommended, though).
- `AmountOfFloors`: The amount of floors in a dungeon. In a more practical way, the amount of stairs the player will have to cross before meeting the **THE END** screen.
- `DefaultLocale`: If the Client contains a Locale that is not recognized by the dungeon, it will use the entries contained in the Locale whose `Language` matches this field.
- `LocaleInfos`: