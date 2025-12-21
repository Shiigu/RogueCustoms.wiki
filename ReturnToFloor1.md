# ReturnToFloor1

**Description**:

`This` will try to reset `Target`'s experience.

**Required Parameters**:
- `ExperiencePercentageToKeep`: A number between 0 and 100 representing the percentage of Experience Points `Target` will keep after returning to Floor 1.
- `EquipmentPercentageToKeep`: A number between 0 and 100 representing the percentage of Equipped Items `Target` will keep after returning to Floor 1.
- `InventoryPercentageToKeep`:  A number between 0 and 100 representing the percentage of Inventory Items `Target` will keep after returning to Floor 1.
- `LearnedScriptsPercentageToKeep`: A number between 0 and 100 representing the percentage of learned `Script`s `Target` will keep after returning to Floor 1.
- `TagalongNPCsPercentageToKeep`: A number between 0 and 100 representing the percentage of NPCs that will follow `Target` when returning to Floor 1.

**Optional Parameters**: None

**Result**:

If `Target` is the Player, they will be sent back all the way back to Floor 1, potentially losing experience, items, skills, scripts and tagalong NPCs, depending on the parameters, while recovering all `HP`, `MP` and `Hunger`, and removes all stat alterations. Their `Learnset` will be reset. It also abandons and deletes all `Quests`.

The lost items, scripts and tagalong NPCs are picked randomly from the percentage not specified to be kept.

The lost experience can trigger a level down in the process.

Tagalong NPCs will also have their `Learnset` reset, lose experience, recover all `HP`, `MP` and `Hunger`, and remove all stat alterations.

This Action effectively converts the Roguelike experience into a Roguelike.

This also prevents deleting the savegame if Hardcore Mode is enabled.

Note that the new Floor 1 may not be the same as the original Floor 1.

It does nothing if `Target` is not the Player.

Always returns `true` (Success).