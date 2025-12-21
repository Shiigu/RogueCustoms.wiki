# Characters

This contains all the characters in the Dungeon - in more technical descriptions, anyone that can die.

The list of Characters is split into two: PlayerClasses (which must only include the Classes the Player can become, and must have at least one), and NPCs (which represents everyone else).

Its fields are:
- `Id`: The Character's Id. Used internally for identification.
- `Name`: The Character's name. Can be the name of a Key in the `Locales` Key-Pair section. If `RequiresNamePrompt` is `true`, this will show up as a default name in the Select Name's Console Client window.
- `Description`: Currently unused in the Console Client. Can be the name of a Key in the `Locales` Key-Value pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `Faction`: The Id belonging to the Player's faction.
- `StartsVisible`: If `false`, the Character will be invisible until an action involving them is performed.
- `OnTurnStart`: Indicates an Action that can be autonomously performed at the start of a turn, regardless of equipped items. Actions are explained [Here][actionsandeffects].
- `Stats`: Indicates the Character's stats that are going to be used, their initial values, and how much they increase by level up. Stats are explained [Here][stats]. For every Stat in, the following info is stored in the Character:
    - `StatId`: The Id of the Stat in question.
    - `Base`: Its value at Level 1. Whether it accepts decimal places or not depends on the Stat type.
    - `IncreasePerLevel`: How much it increases per level-up. Always accepts decimal places although, for `Integer` stats, it will only make a difference once it jumps to the next integer.
    - `Minimum`: The Stat's current value cannot drop below this amount.
    - `Maximum`: The Stat's current value cannot rise above this amount.
- `BaseSightRange`: Indicates the Character's FOV. Can be `FullMap` (indicating they know the entire map from the start), `FullRoom` (indicating they can see the whole room they are in, or only the nearby tiles if in a Hallway) or an integer indicating how far they can see (this is lower in a Hallway). For Players, it also indicates how much of a map is shown in screen.
- `InventorySize`: Indicates how many items the Character can carry (not counting equipped ones).
- `AvailableSlots`: Indicates the Ids of all the Slots the Character can Equip items on. Item Slots are explained [Here][itemslotinfos].
- `InitialEquipment`: Indicates the Ids of all the Items the Character starts equipped with.
- `StartingInventory`: Indicates the Ids of all the Items (either Consumables or Equippable) the Character starts with. Can be empty, and cannot be larger than `InventorySize`. To have more than one of each Item, you have to include them more than once.
- `CanGainExperience`: Indicates if the Character is a valid recipient of the `GainExperience` action.
- `Learnset`: Indicates the Id of the `Learnset` the Character will learn and forget `Scripts` from when leveling up. Learnsets are explained [Here][learnsetinfos].
- `DefaultOnAttack`: Indicates a single Action that can be performed if there are no `OnAttack` actions provided by Equipment or Inventory. Depending on the Functions that get called, `OnAttack` can trigger a target's `OnAttacked` Actions. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates a set of actions that can be performed when targeting, regardless of the owned items. Depending on the Functions that get called, `OnAttack` can trigger a target's `OnAttacked` Actions. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed when attacked, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `OnDeath`: Indicates an Action that will be autonomously performed once the Character dies, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `OnLevelUp`: Indicates an Action that will be autonomously performed once the Character raises a Level, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `MaxLevel`: Indicates the level in which the Character can't gain any more experience.
- `ExperiencePayoutFormula`: Indicates the mathematical formula to calculate how much experience this Character gives when it uses the `GainExperience` action. `Level` can be used as a variable in the formula.
- `ExperienceToLevelUpFormula`: Indicates the mathematical formula to calculate how much experience this Character needs to level up. `Level` can be used as a variable in the formula.

The following fields are exclusive to a Player Class:
- `RequiresNamePrompt`: If `true`, the Game Client will request to enter a name for the Player Character if this Class is picked.
- `SaleValuePercentage`: It's a percentage that, when multiplied with an Item's `Value`, indicates how much the Player Character would get from selling it. Must be a positive number.
- `NeedsToIdentifyItems`: If `false`, all Items that would normally spawn Unidentified will instead spawn Identified.

The following fields are exclusive to an NPC Class:
- `KnowsAllCharacterPositions`: If `true`, the NPC will be aware of all the Characters that are present in the Floor, allowing it to chase those Characters, even if it hasn't seen them yet. It makes absolutely no difference if `BaseSightRange` is `FullMap`, of course.
- `AIType`: Indicates the way the NPC will decide to pick an Action. Currently, there are the following types:
    - `Default`: The initial weights to pick an Action take the relation between its MP Cost and the Character's remaining MP. Less expensive Actions will be preferred, but not by much.
    - `Random`: This was the only AI Type present in the original Release. It will pick Actions at random, with no semblance of strategy.
    - `Cost-Efficient`: The initial weights to pick an Action take heavy importance on the relation between its MP Cost and the Character's remaining MP. Less expensive Actions will be preferred most of the time.
    - `All-Out`: It has no concern on how MP-consuming an Action is. It will prefer taking the best course of strategy, even if that means running out of MP quickly.
    - `None`: The NPC will not do anything.
- `BeforeProcessAI`: Indicates an Action that gets performed before the NPC has to take a decision. Unlike other Actions, this does not turn an invisible NPC visible. This Action is mainly meant for NPCs with more than 1 Movement, allowing them to reassess their situation before taking another step (otherwise, it's identical to `OnTurnStart`). Actions are explained [Here][actionsandeffects].
- `OnSpawn`: Indicates an Action that can be autonomously performed when the NPC is generated. Unlike other Actions, this does not turn an invisible NPC visible. Actions are explained [Here][actionsandeffects].
- `OnInteracted`: Indicates a set of actions that, when the Player targets the NPC, will show up as selectable Actions. These Actions will never trigger an NPC's `OnAttacked`, and may not end the turn when used. Actions are explained [Here][actionsandeffects].
- `DropsEquipmentOnDeath`: If `true`, the NPC drop all their Equipment, alongside their Inventory and possible Loot Table drops, on Death.
- `ReappearsOnTheNextFloorIfAlliedToThePlayer`: If `true` and the NPC is Allied to the Player, when the Player uses the Stairs, the NPC will appear alongside them in the next Floor.
- `RegularLootTable`: Indicates the Loot Table that will be used when the NPC dies in most circumnstances. Loot Tables are explained [Here][loottableinfos]. It has the following fields:
    - `LootTableId`: The Id of the Loot Table to use.
    - `DropPicks`: The amount of drop rolls that will be performed. Thus, it also indicates the maximum amount of drops.
- `ModifierData`: Indicates the amount of NPC Modifiers per level. NPC Modifiers are explained [Here][npcmodifierinfos]. It has the following fields:
    - `Level`: The Minimum Level for this entry to apply.
    - `ModifierAmount`: The amount of Modifiers to be added at this Level.
- `OddsForModifier`: Indicates the probability for the NPC, regardless of the level, to have NPC Modifiers. Must be a non-negative number.
- `RandomizesForecolorIfWithModifiers`: If `true` and the NPC has Modifiers, their `ConsoleRepresentation` Foreground Color will be randomized. Console Representations are explained [Here][consolerepresentation].
- `BaseHPMultiplierIfWithModifiers`: Indicates how much the NPC's HP stat will be multiplied if they have Modifiers. Must be a number no lower than 1, and can accept decimal places.
- `ExperienceYieldMultiplierIfWithModifiers`: Indicates how much the NPC's Experience Payout will be multiplied if they have Modifiers. Must be a number no lower than 1, and can accept decimal places.
- `LootTableWithModifiers`: Indicates the Loot Table that will be used when the NPC dies and if they have Modifiers. Loot Tables are explained [Here][loottableinfos]. It has the following fields:
    - `LootTableId`: The Id of the Loot Table to use.
    - `DropPicks`: The amount of drop rolls that will be performed. Thus, it also indicates the maximum amount of drops.

There are also two dynamically calculated stats in a Character:
- `Damage`: Indicates the overall damage-dealing capabilities. It`s a combination of the Character's Attack, the current Weapon's Power, and any Attack boosts and nerfs that currently apply.
- `Mitigation`: Indicates the overall damage-taking reduction capabilities. It`s a combination of the Character's Defemse, the current Armor's Power, and any Defense boosts and nerfs that currently apply.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[stats]: https://github.com/Shiigu/RogueCustoms/wiki/Stats
[loottableinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LootTableInfos
[npcmodifierinfos]: https://github.com/Shiigu/RogueCustoms/wiki/NPCModifierInfos
[itemslotinfos]: https://github.com/Shiigu/RogueCustoms/wiki/ItemSlotInfos
[learnsetinfos]: https://github.com/Shiigu/RogueCustoms/wiki/LearnsetInfos
