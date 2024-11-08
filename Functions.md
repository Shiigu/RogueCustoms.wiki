# Parsing Functions

This contains all the functions that can be used in an Action or Effect to calculate your expressions. Actions are explained [Here][actionsandeffects].

Functions and parameters are case-insensitive. Calling `Rng(1,3)`, `RNG(1,3)` and `rng(1,3)` will have the exact same result.

- `Rng(X,Y)`: It returns an integer number no lower than `X` and no higher than `Y`. `X` and `Y` must both be integers.
- `FlagExists(FlagName)`: Returns `true` if there's a Flag whose name is `FlagName`.
- `HasStatus(EntityName, StatusId)`: Returns `true` if `EntityName` has an Altered Status of Id `StatusId`. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.
- `DoesNotHaveStatus(EntityName, StatusId)`: Returns `true` if `EntityName` does not have an Altered Status of Id `StatusId`. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.
- `Concat(m,n)`: Returns a string that concatenates the strings `m` and `n`. `m` and `n` must both be strings.
- `Replace(x,m,n)`: Returns string `x`, but replacing all ocurrences of `m` with `n`. `x`, `m` and `n` must all be strings.
- `Lower(m)`: Returns string `m`, but in lowercase. `m` must be a string.
- `Upper(m)`: Returns string `m`, but in uppercase. `m` must be a string.
- `Trim(m)`: Returns string `m`, but without surrounding white-spaces. `m` must be a string.
- `Floor(x, y)`: Returns decimal `x`, but truncated to `y` digits, rounded down. `x` must be a decimal, and `y` must be an integer.
- `Ceiling(x, y)`: Returns decimal `x`, but truncated to `y` digits, rounded up regardless of how far-away it is from the middle point. `x` must be a decimal, and `y` must be an integer.
- `UsesStat(EntityName, StatId)`: Returns `true` if `EntityName` has a Stat of Id `StatId`. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.
- `CurrentWeapon(EntityName)`: Returns the `ClassId` of `EntityName`'s currently-equipped Weapon. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.
- `CurrentArmor(EntityName)`: Returns the `ClassId` of `EntityName`'s currently-equipped Armor. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.
- `TileIsOccupied()`: Returns `true` if the target Tile is occupied or is a Door.
- `TileHasDeadAllies(EntityName)`: Returns `true` if the target Tile has dead Characters that were allied to `EntityName`. `EntityName` must be one of `This`, `Source`, `Target` or `Player`.

[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects