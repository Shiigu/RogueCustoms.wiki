# Characters

This contains all the characters in the Dungeon - in more technical descriptions, anyone that can die.

Its fields are:
- `Id`: The Character's Id.
- `Name`: The Character's name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: Currently unused in the Console Client. Can be the name of a Key in the `Locales` Key-Pair section.
- `ConsoleRepresentation`: Indicates how it will be shown in the Console Client. Console Representations are explained [Here][consolerepresentation].
- `EntityType`: For a Character, it will either be `Player` or `NPC`. **There can only be one Character with the `Player` EntityType per Dungeon!**
- `Faction`: The Id belonging to the Player's faction.
- `StartsVisible`: If `false`, the Character will be invisible until an action involving them is performed.
- `OnTurnStartActions`: Indicates a set of actions that can be autonomously performed at the start of a turn, regardless of equipped items. Actions are explained [Here][actionsandeffects].
- `BaseHP`: The initial HP stat. Must be an integer.
- `BaseAttack`: The initial Attack stat. Must be an integer.
- `BaseDefense`: The initial Defense stat. Must be an integer.
- `BaseMovement`: The initial Movement stat, indicating how many tiles the Character can move per turn. Must be an integer.
- `BaseHPRegeneration`: The initial HP Regeneration stat.
- `BaseSightRange`: Indicates the Character's FOV. Can be `FullMap` (indicating they know the entire map from the start), `FullRoom` (indicating they can see the whole room they are in, or only the nearby tiles if in a Hallway) or an integer indicating how far they can see (this is lower in a Hallway). For Players, it also indicates how much of a map is shown in screen.
- `InventorySize`: Indicates how many items the Character can carry (not counting equipped ones).
- `StartingWeapon`: Indicates the Id of the `Weapon` the Character starts with. Said Weapon must be defined in the Items section. **This MUST be set!**
- `StartingArmor`: Indicates the Id of the `Armor` the Character starts with. Said Armor must be defined in the Items section. **This MUST be set!**
- `CanGainExperience`: Indicates if the Character is a valid recipient of the `GainExperience` action.
- `OnAttackActions`: Indicates a set of actions that can be performed when targeting, regardless of the owned items. Actions are explained [Here][actionsandeffects].
- `OnAttackedActions`: Indicates a set of actions that can be autonomously performed when attacked, regardless of the equipped  items. Actions are explained [Here][actionsandeffects].
- `OnDeathActions`: Indicates a set of actions that will be autonomously performed once the Character dies, regardless of the equipped items. Actions are explained [Here][actionsandeffects].
- `MaxLevel`: Indicates the level in which the Character can't gain any more experience.
- `ExperiencePayoutFormula`: Indicates the mathematical formula to calculate how much experience this Character gives when it uses the `GainExperience` action. `Level` can be used as a variable in the formula.
- `ExperienceToLevelUpFormula`: Indicates the mathematical formula to calculate how much experience this Character needs to level up. `Level` can be used as a variable in the formula.
- `MaxHPIncreasePerLevel`: How much Max HP the Character gains with every level past 1. **NOTE: Current HP is always maxed out upon leveling up.**
- `AttackIncreasePerLevel`: How much Attack the Character gains with every level past 1.
- `DefenseIncreasePerLevel`: How much Defense the Character gains with every level past 1.
- `MovementIncreasePerLevel`: How much Movement the Character gains with every level past 1.
- `HPRegenerationIncreasePerLevel`: How much HP Regeneration the Character gains with every level past 1.

There are also two dynamically calculated stats in a Character:
- `Damage`: Indicates the overall damage-dealing capabilities. It`s a combination of the Character's Attack, the current Weapon's Power, and any Attack boosts and nerfs that currently apply.
- `Mitigation`: Indicates the overall damage-taking reduction capabilities. It`s a combination of the Character's Defemse, the current Armor's Power, and any Defense boosts and nerfs that currently apply.

[consolerepresentation]: https://github.com/Shiigu/RogueCustoms/wiki/ConsoleRepresentation
[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects