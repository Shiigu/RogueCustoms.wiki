# QuestInfos

Quests are tasks given to the Player via the `GiveQuest` action. Quests have a set of conditions that, when fulfilled, will give the Player rewards.

Its fields are:
- `Id`: The Quest's Id.
- `Name`: The Quest's Name. Can be the name of a Key in the `Locales` Key-Pair section.
- `Description`: The Quest's Description. Can be the name of a Key in the `Locales` Key-Pair section.
- `IsRepeatable`: If `false`, `GiveQuest` will fail if the Player has accepted the Quest at least once.
- `AbandonedOnFloorChange`: If `true`, the Quest will be instantly abandoned if the Player uses the Stairs before completing it.
- `Conditions`: This is an array of entries whose fields are:
    - `QuestConditionType`: There are the following possible Conditions:
        - `KillNPCs`: Get credit from causing the death of an NPC.
        - `DealDamage`: Deal damage to anyone.
        - `HealDamage`: Recover lost `HP` from anyone.
        - `StatusNPCs`: Inflict an Altered Status to an NPC.
        - `StatusSelf`: Inflict an Altered Status to yourself.
        - `CollectItems`: Carry an Item in your inventory.
        - `UseItems`: Use a consumable Item.
        - `ReachFloor`: Reach a certain Floor Level.
        - `ReachLevel`: Reach a certain Character Level.
        - `ObtainCurrency`: Carry a certain amount of Currency.
    - `TargetId`: The `Id` of the type of object that fulfills a condition. Depending on the condition, it can be:
        - `KillNPCs`: A specific NPC, a specific Faction, or any NPC.
        - `StatusNPCs`: A specific Altered Status, or any Status.
        - `StatusSelf`: A specific Altered Status, or any Status.
        - `CollectItems`: A specific Item, a specific Item Type, or any Item.
        - `UseItems`: A specific Item, a specific Item Type, or any Item.
    - `CompletionType`: There are the following possible Quest Completion Types:
        - `AllConditions`: All Conditions must be fulfilled to complete the Quest.
        - `AnyCondition`: At least one Condition must be fulfilled to complete the Quest.
- `GuaranteedMonetaryReward`: Must be a non-negative number. Indicates how much Currency the Player will get from completing the Quest.
- `GuaranteedExperienceReward`: Must be a non-negative number. Indicates how many Experience Points the Player will get from completing the Quest.
- `GuaranteedItemRewards`: Indicates the Item rewards the Player will get from completing the Quest, so long as they have enough free Inventory slots. Its fields are:
    - `ItemId`: Contains the `Id` of a specific Item or a specific Item Type, or `Any`, to indicate any random Item can be the Reward.
    - `ItemLevel`: Indicates the Item Level of the Reward.
    - `QualityLevel`: Indicates the required `Quality Level` of the Reward. If the `ItemId` is an Item Type or `Any`, it prevents rolling Items that cannot reach that Quality Level. Quality Levels are explained [Here][qualitylevelinfos].
- `SelectableItemRewards`: Indicates the Item rewards the Player will have to choose on from, upon completing the Quest, so long as they have enough free Inventory slots. Must have at least two of them. Its fields are:
    - `ItemId`: Contains the `Id` of a specific Item or a specific Item Type, or `Any`, to indicate any random Item can be the Reward.
    - `ItemLevel`: Indicates the Item Level of the Reward.
    - `QualityLevel`: Indicates the required `Quality Level` of the Reward. If the `ItemId` is an Item Type or `Any`, it prevents rolling Items that cannot reach that Quality Level. Quality Levels are explained [Here][qualitylevelinfos].
- `CompensatoryMonetaryReward`: Must be a non-negative number. Indicates how much more Currency the Player will get from completing the Quest, if there are not enough Inventory Slots to get the Quest's Item Rewards. Ignored if there are no Item Rewards.
- `CompensatoryExperienceReward`: Must be a non-negative number. Indicates how many more Experience Points the Player will get from completing the Quest, if there are not enough Inventory Slots to get the Quest's Item Rewards. Ignored if there are no Item Rewards.

To receive the Item Rewards, the Player must have as many free Inventory Slots as `GuaranteedItemRewards` are there, plus one more if there are any `SelectableItemRewards`.

[actionsandeffects]: https://github.com/Shiigu/RogueCustoms/wiki/Actions-and-Effects
[qualitylevelinfos]: https://github.com/Shiigu/RogueCustoms/wiki/QualityLevelInfos
