<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
If rewards are given in a quest - as opposed to overall in the entire Milestone - there's way less
to track.  We're going to simplify this contract as a result.  However, this also gives us the
opportunity to potentially put more than just item information into the reward data if we're able
to mine it out in the future.  Remember this if you come back and ask "why are quest reward items
nested inside of their own class?"

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
items | [[DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]][] | The items that represent your reward for completing the quest.<br/><br/>Be warned, these could be "dummy" items: items that are only used to<br/>render a good-looking in-game tooltip, but aren't the actual items themselves.<br/><br/>For instance, when experience is given there's often a dummy item representing "experience",<br/>with quantity being the amount of experience you got.  We don't have a programmatic association<br/>between those and whatever Progression is actually getting that experience... yet.

## Example
```javascript
{
    // Type: [[DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]][]
    "items": [
       // Type: [[DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]]
        {
            // Type: [[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]]:integer:uint32:nullable
            "vendorHash": 0,
            // Type: integer:int32:nullable
            "vendorItemIndex": 0,
            // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
            "itemHash": 0,
            // Type: integer:int64:nullable
            "itemInstanceId": 0,
            // Type: integer:int32
            "quantity": 0
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition.html#schema_Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition
