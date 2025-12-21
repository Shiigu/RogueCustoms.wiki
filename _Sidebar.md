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
  * [Action Schools][actionschoolinfos]
  * [Stats][statinfos]
  * [Loot Tables][loottableinfos]
  * [Currency][currencyinfo]
  * [Affixes][affixinfos]
  * [NPC Modifiers][npcmodifierinfos]
  * [Quality Levels][qualitylevelinfos]
  * [Item Slots][itemslotinfos]
  * [Item Types][itemtypeinfos]
  * [Learnsets][learnsetinfos]
  * [Quests][questinfos]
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
      * Control Blocks
        * [For][for]
        * [While][while]
      * User Prompts
        * [OpenBuyPrompt][openbuyprompt]
        * [OpenSellPrompt][opensellprompt]
        * [OpenTextPrompt][opentextprompt]
        * [SelectAction][selectaction]
        * [SelectItem][selectitem]
        * [SelectOfferedItem][selectoffereditem]
        * [SelectOption][selectoption]
        * [SelectYesNo][selectyesno]
      * Meant for Attacks
        * [DealDamage][dealdamage]
        * [BurnMP][burnmp]
        * [RemoveHunger][removehunger]
        * [StealItem][stealitem]
      * Meant for Characters
        * [ApplyAlteredStatus][applyalteredstatus]
        * [ApplyPermanentStatAlteration][applypermanentstatalteration]
        * [ApplyStatAlteration][applystatalteration]
        * [ChangeCooldown][changecooldown]
        * [ChangeExperiencePayoutFormula][changeexperiencepayoutformula]
        * [ChangeLearnset][changelearnset]
        * [ChangeSightRange][changesightrange]
        * [ChangeUses][changeuses]
        * [CleanseAlteredStatus][cleansealteredstatus]
        * [CleanseStatAlteration][cleansestatalteration]
        * [CleanseAllAlteredStatuses][cleanseallalteredstatuses]
        * [CleanseStatAlterations][cleansestatalterations]
        * [ClearInventory][clearinventory]
        * [EndTurn][endturn]
        * [FollowWaypoint][followwaypoint]
        * [ForceSkipTurn][forceskipturn]
        * [ForgetScript][forgetscript]
        * [GenerateInventoryFromLootTable][generateinventoryfromloottable]
        * [GiveCurrency][givecurrency]
        * [GiveExperience][giveexperience]
        * [GiveItem][giveitem]
        * [GiveQuest][givequest]
        * [HealDamage][healdamage]
        * [LearnScript][learnscript]
        * [ReplaceConsoleRepresentation][replaceconsolerepresentation]
        * [ReplenishMP][replenishmp]
        * [ReplenishHunger][replenishhunger]
        * [Rename][rename]
        * [ResetConsoleRepresentation][resetconsolerepresentation]
        * [ReturnToFloor1][returntofloor1]
        * [Reveal][reveal]
        * [StealCurrency][stealcurrency]
        * [StealItem][stealitem]
        * [StopFollowingWaypoint][stopfollowingwaypoint]
        * [SwitchTargetCharacter][switchtargetcharacter]
        * [Teleport][teleport]
        * [ToggleVisibility][togglevisibility]
      * Meant for Items
        * [Identify][identify]
        * [IdentifyAllItems][identifyallitems]
      * Meant for Tiles
        * [GenerateStairs][generatestairs]
        * [PlaceTrap][placetrap]
        * [ReviveNPC][revivenpc]
        * [SpawnNPC][spawnnpc]
        * [SwitchTargetTile][switchtargettile]
        * [TransformTile][transformtile]
      * Meant for Anyone
        * [PrintText][printtext]
        * [MessageBox][messagebox]
        * [Remove][remove]
        * [ResetTarget][resettarget]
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
[actionschoolinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ActionSchoolInfos
[statinfos]: https://github.com/Shiigu/RogueCustoms/wiki/StatInfos
[loottableinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LootTableInfos
[currencyinfo]: https://github.com/Shiigu/RogueCustoms/wiki/CurrencyInfo
[affixinfos]: https://github.com/Shiigu/RogueCustoms/wiki/AffixInfos
[npcmodifierinfos]: https://github.com/Shiigu/RogueCustoms/wiki/NPCModifierInfos
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
[itemslotinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemSlotInfos
[itemtypeinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemTypeInfos
[learnsetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LearnsetInfos
[questinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QuestInfos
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
[for]: https://github.com/Shiigu/RogueCustoms/wiki/For
[while]: https://github.com/Shiigu/RogueCustoms/wiki/While
[changecooldown]: https://github.com/Shiigu/RogueCustoms/wiki/ChangeCooldown
[changeexperiencepayoutformula]: https://github.com/Shiigu/RogueCustoms/wiki/ChangeExperiencePayoutFormula
[changesightrange]: https://github.com/Shiigu/RogueCustoms/wiki/ChangeSightRange
[changeuses]: https://github.com/Shiigu/RogueCustoms/wiki/ChangeUses
[clearinventory]: https://github.com/Shiigu/RogueCustoms/wiki/ClearInventory
[endturn]: https://github.com/Shiigu/RogueCustoms/wiki/EndTurn
[followwaypoint]: https://github.com/Shiigu/RogueCustoms/wiki/FollowWaypoint
[generateinventoryfromloottable]: https://github.com/Shiigu/RogueCustoms/wiki/GenerateInventoryFromLootTable
[givecurrency]: https://github.com/Shiigu/RogueCustoms/wiki/GiveCurrency
[identify]: https://github.com/Shiigu/RogueCustoms/wiki/Identify
[identifyallitems]: https://github.com/Shiigu/RogueCustoms/wiki/IdentifyAllItems
[openbuyprompt]: https://github.com/Shiigu/RogueCustoms/wiki/OpenBuyPrompt
[opensellprompt]: https://github.com/Shiigu/RogueCustoms/wiki/OpenSellPrompt
[resettarget]: https://github.com/Shiigu/RogueCustoms/wiki/ResetTarget
[reveal]: https://github.com/Shiigu/RogueCustoms/wiki/Reveal
[selectaction]: https://github.com/Shiigu/RogueCustoms/wiki/SelectAction
[selectitem]: https://github.com/Shiigu/RogueCustoms/wiki/SelectItem
[selectoffereditem]: https://github.com/Shiigu/RogueCustoms/wiki/SelectOfferedItem
[selectoption]: https://github.com/Shiigu/RogueCustoms/wiki/SelectOption
[selectyesno]: https://github.com/Shiigu/RogueCustoms/wiki/SelectYesNo
[stealcurrency]: https://github.com/Shiigu/RogueCustoms/wiki/StealCurrency
[stopfollowingwaypoint]: https://github.com/Shiigu/RogueCustoms/wiki/StopFollowingWaypoint
[switchtargetcharacter]: https://github.com/Shiigu/RogueCustoms/wiki/SwitchTargetCharacter
[switchtargettile]: https://github.com/Shiigu/RogueCustoms/wiki/SwitchTargetTile
[applypermanentstatalteration]: https://github.com/Shiigu/RogueCustoms/wiki/ApplyPermanentStatAlteration
[changelearnset]: https://github.com/Shiigu/RogueCustoms/wiki/ChangeLearnset
[givequest]: https://github.com/Shiigu/RogueCustoms/wiki/GiveQuest
[opentextprompt]: https://github.com/Shiigu/RogueCustoms/wiki/OpenTextPrompt
[rename]: https://github.com/Shiigu/RogueCustoms/wiki/Rename
[returntofloor1]: https://github.com/Shiigu/RogueCustoms/wiki/ReturnToFloor1
[functions]: https://github.com/Shiigu/RogueCustoms/wiki/Functions
[glossary]: https://github.com/Shiigu/RogueCustoms/wiki/Glossary