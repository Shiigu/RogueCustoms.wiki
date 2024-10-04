# Characters

This contains all the characters in the Dungeon - in more technical descriptions, anyone that can die.

The list of Characters is split into two: PlayerClasses (which must only include the Classes the Player can become, and must have at least one), and NPCs (which represents everyone else).

Its fields are:
- `Id`: The Character's Id.
- `Name`: The Character's name. Can be the name of a Key in the `Locales` Key-Pair section. If `RequiresNamePrompt` is `true`, this will show up as a default name in the Select Name's Console Client window.
- `Description`: Currently unused in the Console Client. Can be the name of a Key in the `Locales` Key-Value pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `RequiresNamePrompt`: **Only applies to PlayerClass**. If `true`, the Console Client will request to enter a name for the Player Character if this Class is picked.
- `Faction`: The Id belonging to the Player's faction.
- `StartsVisible`: If `false`, the Character will be invisible until an action involving them is performed.
- `OnTurnStart`: Indicates an Action that can be autonomously performed at the start of a turn, regardless of equipped items. Actions are explained [Here][actionsandeffects].
- `UsesMP`: Indicates whether the Character will have an MP and MP Regeneration stat. For Player Characters, this also indicates whether the MP bar will be visible.
- `UsesHunger`: Indicates whether the Character will have a Hunger and Hunger Degeneration stat. For Player Characters, this also indicates whether the Hunger bar will be visible.
- `BaseHP`: The initial HP stat. Must be an integer.
- `BaseMP`: The initial MP stat. Must be an integer.
- `BaseAttack`: The initial Attack stat. Must be an integer.
- `BaseDefense`: The initial Defense stat. Must be an integer.
- `BaseMovement`: The initial Movement stat, indicating how many tiles the Character can move per turn. Must be an integer.
- `BaseHunger`: The initial Hunger stat. Must be an integer.
- `BaseHPRegeneration`: The initial rate in which HP will be increased per turn.
- `BaseMPRegeneration`: The initial rate in which MP will be increased per turn.
- `HungerDegeneration`: The rate in which Hunger will be reduced per turn. This is not set on the character, but rather by the Floor they are present in.
- `BaseSightRange`: Indicates the Character's FOV. Can be `FullMap` (indicating they know the entire map from the start), `FullRoom` (indicating they can see the whole room they are in, or only the nearby tiles if in a Hallway) or an integer indicating how far they can see (this is lower in a Hallway). For Players, it also indicates how much of a map is shown in screen.
- `KnowsAllCharacterPositions`: **Only applies for NPCs**. If `true`, the NPC will be aware of all the Characters that are present in the Floor, allowing it to chase those Characters, even if it hasn't seen them yet. It makes absolutely no difference if `BaseSightRange` is `FullMap`, of course.
- `InventorySize`: Indicates how many items the Character can carry (not counting equipped ones).
- `AIType`: **Only applies for NPCs**. Indicates the way the NPC will decide to pick an Action. Currently, there are four types:
    - `Default`: The initial weights to pick an Action take the relation between its MP Cost and the Character's remaining MP. Less expensive Actions will be preferred, but not by much.
    - `Random`: This was the only AI Type present in the original Release. It will pick Actions at random, with no semblance of strategy.
    - `Cost-Efficient`: The initial weights to pick an Action take heavy importance on the relation between its MP Cost and the Character's remaining MP. Less expensive Actions will be preferred most of the time.
    - `All-Out`: It has no concern on how MP-consuming an Action is. It will prefer taking the best course of strategy, even if that means running out of MP quickly.
- `AIOddsToUseActionsOnSelf`: **Only applies for NPCs**. Indicates the odds in which each NPC can use an Action that targets themselves instead of an Action that targets a valid target they can see. An NPC cannot try to perform the same Action on themselves in consecutive turns.
- `StartingWeapon`: Indicates the Id of the `Weapon` the Character starts with. Said Weapon must be defined in the Items section. **This MUST be set!**
- `StartingArmor`: Indicates the Id of the `Armor` the Character starts with. Said Armor must be defined in the Items section. **This MUST be set!**
- `StartingInventory`: Indicates the Ids of all the Items (either Consumables or Equippable) the Character starts with. Can be empty, and cannot be larger than `InventorySize`. To have more than one of each Item, you have to include them more than once.
- `CanGainExperience`: Indicates if the Character is a valid recipient of the `GainExperience` action.
- `OnSpawn`: **Only applies for NPCs**. Indicates an Action that can be autonomously performed when the NPC is generated. Unlike other Actions, this does not turn an invisible NPC visible. Actions are explained [Here][actionsandeffects].
- `OnAttack`: Indicates a set of actions that can be performed when targeting, regardless of the owned items. Depending on the Functions that get called, `OnAttack` can trigger a target's `OnAttacked` Actions. Actions are explained [Here][actionsandeffects].
- `OnInteracted`: **Only applies for NPCs**. Indicates a set of actions that, when the Player targets the NPC, will show up as selectable Actions. These Actions will never trigger an NPC's `OnAttacked`, and may not end the turn when used. Actions are explained [Here][actionsandeffects].
- `OnAttacked`: Indicates an Action that can be autonomously performed when attacked, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `OnDeath`: Indicates an Action that will be autonomously performed once the Character dies, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `MaxLevel`: Indicates the level in which the Character can't gain any more experience.
- `ExperiencePayoutFormula`: Indicates the mathematical formula to calculate how much experience this Character gives when it uses the `GainExperience` action. `Level` can be used as a variable in the formula.
- `ExperienceToLevelUpFormula`: Indicates the mathematical formula to calculate how much experience this Character needs to level up. `Level` can be used as a variable in the formula.
- `MaxHPIncreasePerLevel`: How much Max HP the Character gains with every level past 1. **NOTE: Current HP is always maxed out upon leveling up.**
- `MaxMPIncreasePerLevel`: How much Max MP the Character gains with every level past 1. **NOTE: Current MP is always maxed out upon leveling up.**
- `AttackIncreasePerLevel`: How much Attack the Character gains with every level past 1.
- `DefenseIncreasePerLevel`: How much Defense the Character gains with every level past 1.
- `MovementIncreasePerLevel`: How much Movement the Character gains with every level past 1.
- `HPRegenerationIncreasePerLevel`: How much HP Regeneration the Character gains with every level past 1.
- `MPRegenerationIncreasePerLevel`: How much MP Regeneration the Character gains with every level past 1.

There are also two dynamically calculated stats in a Character:
- `Damage`: Indicates the overall damage-dealing capabilities. It`s a combination of the Character's Attack, the current Weapon's Power, and any Attack boosts and nerfs that currently apply.
- `Mitigation`: Indicates the overall damage-taking reduction capabilities. It`s a combination of the Character's Defemse, the current Armor's Power, and any Defense boosts and nerfs that currently apply.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects