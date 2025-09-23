# Currency

Currency is the running money type in the Dungeon. It is used for buying and selling Items, and for any other custom Action you might want. There is only one Currency type in the Dungeon.

It always has the same Id, `Currency`. Currency Piles are named with the Locale `CurrencyDisplayName`. Locales are explained [Here][localeinfos].

It has the following fields:
- `Name`: The name used for naming Currency Piles. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: The description used for Currency Piles present in the Floor.
- `ConsoleRepresentation`: The `ConsoleRepresentation` icon to display the Currency in piles and pockets. Console Representations are explained [Here][consolerepresentation].
- `CurrencyPiles`: The different types of grouped Currencies that can spawn on the Floor or via Loot Tables. They have the following fields:
    - `Id`: The Currency Pile identificator. Used internally and in the Dungeon Editor (displayed as `Currency (Id)`).
    - `Minimum`: The minimum amount of Currency the Pile can have. Must be a positive number.
    - `Maximum`: The maximum amount of Currency the Pile can have. Must be a positive number and cannot be lower than `Maximum` - though they can be equal, and will make all Piles have the same amount of Currency.

[localeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LocaleInfos
[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation