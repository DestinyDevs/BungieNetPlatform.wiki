<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The definition of a category of rewards, that contains many individual rewards.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
categoryHash | integer:uint32 | Identifies the reward category.  Only guaranteed unique within this specific component!
categoryIdentifier | string | The string identifier for the category, if you want to use it for some end.  Guaranteed unique<br/>within the specific component.
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | Hopefully this is obvious by now.
rewardEntries | Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneRewardEntryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardEntryDefinition]]> | If this milestone can provide rewards, this will define the sets<br/>of rewards that can be earned, the conditions under which they can be acquired,<br/>internal data that we'll use at runtime to determine whether you've<br/>already earned or redeemed this set of rewards,<br/>and the category that this reward should be placed under.
order | integer:int32 | If you want to use BNet's recommended order for rendering categories programmatically,<br/>use this value and compare it to other categories to determine the order in which<br/>they should be rendered.  I don't feel great about putting this here, I won't lie.

## Example
```javascript
{
    // Type: integer:uint32
    "categoryHash": 0,
    // Type: string
    "categoryIdentifier": "",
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
    // Type: Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneRewardEntryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardEntryDefinition]]>
    "rewardEntries": {},
    // Type: integer:int32
    "order": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition.html#schema_Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition
