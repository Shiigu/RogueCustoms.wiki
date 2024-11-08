# Rogue Customs wiki
* [Home][home]
* [How to play][howtoplay]
* [How to make a Dungeon][howtomakeadungeon]
  * [The root][root]
  * [Locales][localeinfos]
  * [Special Tiles][specialtiles]
  * [Tilesets][tilesetinfos]
  * [Floor Types][floorinfos]
    * [Possible Monsters][possiblemonsters]
    * [Possible Items][possibleitems]
    * [Possible Traps][possibletraps]
    * [Possible Special Tiles][possiblespecialtiles]
    * [Keys and Doors][keysanddoors]
    * [Possible GeneratorAlgorithms][possiblelayouts]
  * [Tilesets][tilesetinfos]
  * [Factions][factioninfos]
  * [Attack Elements][elementinfos]
  * [Stats][statinfos]
  * Entities
    * [Characters][characters]
    * [Items][items]
    * [Traps][traps]
    * [Altered Statuses][alteredstatuses]
    * [Console Representation][consolerepresentation]
  * [Actions and Effects][actionsandeffects]
    * [Effects][effects]
    * [Effect Parameters][effectparameters]
    * Available Functions for Effects
      * Meant for Attacks
        * [DealDamage][dealdamage]
        * [BurnMP][burnmp]
        * [RemoveHunger][removehunger]
        * [StealItem][stealitem]
      * Meant for Characters
        * [ReplaceConsoleRepresentation][replaceconsolerepresentation]
        * [ResetConsoleRepresentation][resetconsolerepresentation]
        * [LearnScript][learnscript]
        * [ForgetScript][forgetscript]
      * Meant for Items
        * [Remove][remove]
      * Meant for Anyone
        * [PrintText][printtext]
        * [MessageBox][messagebox]
        * [HealDamage][healdamage]
        * [ReplenishMP][replenishmp]
        * [ReplenishHunger][replenishhunger]
        * [GiveExperience][giveexperience]
        * [GiveItem][giveitem]
        * [ApplyAlteredStatus][applyalteredstatus]
        * [ApplyStatAlteration][applystatalteration]
        * [CleanseAlteredStatus][cleansealteredstatus]
        * [CleanseStatAlteration][cleansestatalteration]
        * [CleanseAllAlteredStatuses][cleanseallalteredstatuses]
        * [CleanseStatAlterations][cleansestatalterations]
        * [ForceSkipTurn][forceskipturn]
        * [PlaceTrap][placetrap]
        * [ReviveNPC][revivenpc]
        * [SpawnNPC][spawnnpc]
        * [Teleport][teleport]
        * [ToggleVisibility][togglevisibility]
        * [TransformTile][transformtile]
        * [GenerateStairs][generatestairs]
        * [CheckCondition][checkcondition]
        * [SetFlag][setflag]
        * [CallScript][callscript]
* [Functions][functions]
* [Glossary of terms][glossary]

[home]: https://github.com/Shiigu/RogueCustoms/wiki
[howtoplay]: https://github.com/Shiigu/RogueCustoms/wiki/How-to-play
[howtomakeadungeon]: https://github.com/Shiigu/RogueCustoms/wiki/How-to-make-a-Dungeon
[root]: https://github.com/Shiigu/RogueCustoms/wiki/The-root
[localeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LocaleInfos
[specialtiles]: https://github.com/Shiigu/RogueCustoms/wiki/SpecialTiles
[tilesetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/TilesetInfos
[floorinfos]: https://github.com/Shiigu/RogueCustoms/wiki/FloorInfos
[possiblemonsters]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleMonsters
[possibleitems]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleItems
[possibletraps]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleTraps
[possiblespecialtiles]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleSpecialTiles
[keysanddoors]: https://github.com/Shiigu/RogueCustoms/wiki/Keys-and-Doors
[possiblelayouts]: https://github.com/Shiigu/RogueCustoms/wiki/PossibleLayouts
[tilesetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/TilesetInfos
[factioninfos]: https://github.com/Shiigu/RogueCustoms/wiki/FactionInfos
[elementinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ElementInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos
[characters]: https://github.com/Shiigu/RogueCustoms/wiki/Characters
[items]: https://github.com/Shiigu/RogueCustoms/wiki/Items
[traps]: https://github.com/Shiigu/RogueCustoms/wiki/Traps
[alteredstatuses]: https://github.com/Shiigu/RogueCustoms/wiki/AlteredStatuses
[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[effects]: https://github.com/Shiigu/RogueCustoms/wiki/Effect
[effectparameters]: https://github.com/Shiigu/RogueCustoms/wiki/Effect-Parameters
[dealdamage]: https://github.com/Shiigu/RogueCustoms/wiki/DealDamage
[burnmp]: https://github.com/Shiigu/RogueCustoms/wiki/BurnMP
[removehunger]: https://github.com/Shiigu/RogueCustoms/wiki/RemoveHunger
[stealitem]: https://github.com/Shiigu/RogueCustoms/wiki/StealItem
[replaceconsolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ReplaceConsoleRepresentation
[resetconsolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ResetConsoleRepresentation
[learnscript]: https://github.com/Shiigu/RogueCustoms/wiki/LearnScript
[forgetscript]: https://github.com/Shiigu/RogueCustoms/wiki/ForgetScript
[remove]: https://github.com/Shiigu/RogueCustoms/wiki/Remove
[printtext]: https://github.com/Shiigu/RogueCustoms/wiki/PrintText
[messagebox]: https://github.com/Shiigu/RogueCustoms/wiki/MessageBox
[healdamage]: https://github.com/Shiigu/RogueCustoms/wiki/HealDamage
[replenishmp]: https://github.com/Shiigu/RogueCustoms/wiki/ReplenishMP
[replenishhunger]: https://github.com/Shiigu/RogueCustoms/wiki/ReplenishHunger
[giveexperience]: https://github.com/Shiigu/RogueCustoms/wiki/GiveExperience
[giveitem]: https://github.com/Shiigu/RogueCustoms/wiki/GiveItem
[applyalteredstatus]: https://github.com/Shiigu/RogueCustoms/wiki/ApplyAlteredStatus
[applystatalteration]: https://github.com/Shiigu/RogueCustoms/wiki/ApplyStatAlteration
[cleansealteredstatus]: https://github.com/Shiigu/RogueCustoms/wiki/CleanseAlteredStatus
[cleansestatalteration]: https://github.com/Shiigu/RogueCustoms/wiki/CleanseStatAlteration
[cleanseallalteredstatuses]: https://github.com/Shiigu/RogueCustoms/wiki/CleanseAllAlteredStatuses
[cleansestatalterations]: https://github.com/Shiigu/RogueCustoms/wiki/CleanseStatAlterations
[forceskipturn]: https://github.com/Shiigu/RogueCustoms/wiki/ForceSkipTurn
[placetrap]: https://github.com/Shiigu/RogueCustoms/wiki/PlaceTrap
[revivenpc]: https://github.com/Shiigu/RogueCustoms/wiki/ReviveNPC
[spawnnpc]: https://github.com/Shiigu/RogueCustoms/wiki/SpawnNPC
[teleport]: https://github.com/Shiigu/RogueCustoms/wiki/Teleport
[togglevisibility]: https://github.com/Shiigu/RogueCustoms/wiki/ToggleVisibility
[transformtile]: https://github.com/Shiigu/RogueCustoms/wiki/TransformTile
[generatestairs]: https://github.com/Shiigu/RogueCustoms/wiki/GenerateStairs
[checkcondition]: https://github.com/Shiigu/RogueCustoms/wiki/CheckCondition
[setflag]: https://github.com/Shiigu/RogueCustoms/wiki/SetFlag
[callscript]: https://github.com/Shiigu/RogueCustoms/wiki/CallScript
[functions]: https://github.com/Shiigu/RogueCustoms/wiki/Functions
[glossary]: https://github.com/Shiigu/RogueCustoms/wiki/Glossary