# Equip

**Description**:

`Target` will try to equip `This`.

**Required Parameters**: None

**Optional Parameters**: None

**Result**:

`Target` will now have `This` equipped. If there was another Item in their equipped slot (that was neither the `StartingWeapon` nor the `StartingArmor`), the previous Item will be placed where `This` used to be (either the floor or the inventory).

**Throws an error if `This` is not a `Weapon` or `Armor`, or if `Target` is not a Character.**

Always returns `true` (Success).

**NOTE:** Equip is not available to add on the Dungeon Editor as it's expected to only be used by equippable items.