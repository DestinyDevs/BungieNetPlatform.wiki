<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Any data we need to figure out whether this Quest Item is the currently active one for the conceptual Milestone.
Even just typing this description, I already regret it.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
questItemHash | integer:uint32 | The item representing this Milestone quest.  Use this hash to look up the DestinyInventoryItemDefinition<br/>for the quest to find its steps and human readable data.
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | The individual quests may have different definitions from the overall milestone: if there's a specific active<br/>quest, use these displayProperties instead of that of the overall DestinyMilestoneDefinition.
overrideImage | string | If populated, this image can be shown instead of the generic milestone's image when this quest is live,<br/>or it can be used to show a background image for the quest itself that differs from that of the Activity<br/>or the Milestone.
questRewards | [[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardsDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition]] | The rewards you will get for completing this quest, as best as we could extract them from<br/>our data.  Sometimes, it'll be a decent amount of data.  Sometimes, it's going to be sucky.  Sorry.
activities | Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneActivityDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityDefinition]]> | The full set of all possible "conceptual activities" that are related to this Milestone.<br/>Tiers or alternative modes of play within these conceptual activities will be defined as sub-entities.<br/>Keyed by the Conceptual Activity Hash.  Use the key to look up DestinyActivityDefinition.

## Example
```javascript
{
    // Type: integer:uint32
    "questItemHash": 0,
    // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
    "displayProperties": {
        // Type: string
        "description": "",
        // Type: string
        "name": "",
        // Type: string
        "icon": "",
        // Type: boolean
        "hasIcon": false
    },
    // Type: string
    "overrideImage": "",
    // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardsDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition]]
    "questRewards": {
        // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]][]
        "items": [
           // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]]
            {
                // Type: integer:uint32:nullable
                "vendorHash": 0,
                // Type: integer:int32:nullable
                "vendorItemIndex": 0,
                // Type: integer:uint32
                "itemHash": 0,
                // Type: integer:int64:nullable
                "itemInstanceId": 0,
                // Type: integer:int32
                "quantity": 0
            }
        ]
    },
    // Type: Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneActivityDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityDefinition]]>
    "activities": {}
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition.html#schema_Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition
