<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Information about milestones, presented in a character state-agnostic manner.
Combine this data with DestinyMilestoneDefinition to get a full picture of the milestone, which
is basically a checklist of things to do in the game.  Think of this as GetPublicAdvisors 3.0, for 
those who used the Destiny 1 API.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
milestoneHash | integer:uint32 | The hash identifier for the milestone.  Use it to look up the DestinyMilestoneDefinition for<br/>static data about the Milestone.
availableQuests | [[Destiny.Milestones.DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]][] | A milestone not need have even a single quest, but if there are active quests they will be returned here.
vendorHashes | integer:uint32[] | Sometimes milestones - or activities active in milestones - will have relevant vendors.<br/>These are the vendors that are currently relevant.
startDate | string:date-time:nullable | If known, this is the date when the Milestone started/became active.
endDate | string:date-time:nullable | If known, this is the date when the Milestone will expire/recycle/end.

## Example
```javascript
{
    // Type: integer:uint32
    "milestoneHash": 0,
    // Type: [[Destiny.Milestones.DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]][]
    "availableQuests": [
       // Type: [[Destiny.Milestones.DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]]
        {
            // Type: integer:uint32
            "questItemHash": 0,
            // Type: [[Destiny.Milestones.DestinyPublicMilestoneActivity|Destiny-Milestones-DestinyPublicMilestoneActivity]]
            "activity": {
                // Type: integer:uint32
                "activityHash": 0,
                // Type: integer:uint32[]
                "modifierHashes": [
                   // Type: integer:uint32
                    0
                ],
                // Type: [[Destiny.Milestones.DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]][]
                "variants": [
                   // Type: [[Destiny.Milestones.DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]]
                    {
                        // Type: integer:uint32
                        "activityHash": 0
                    }
                ]
            },
            // Type: [[Destiny.Milestones.DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]][]
            "challenges": [
               // Type: [[Destiny.Milestones.DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]]
                {
                    // Type: integer:uint32
                    "objectiveHash": 0,
                    // Type: integer:uint32:nullable
                    "activityHash": 0
                }
            ]
        }
    ],
    // Type: integer:uint32[]
    "vendorHashes": [
       // Type: integer:uint32
        0
    ],
    // Type: string:date-time:nullable
    "startDate": "",
    // Type: string:date-time:nullable
    "endDate": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyPublicMilestone.html#schema_Destiny-Milestones-DestinyPublicMilestone
