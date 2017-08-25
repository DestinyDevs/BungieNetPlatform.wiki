<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
If a Milestone has one or more Quests, this will contain the live information for the character's status with
one of those quests.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
questItemHash | integer:uint32 | Quests are defined as Items in content.  As such, this is the hash identifier <br/>of the DestinyInventoryItemDefinition that represents this quest.  It will have pointers to all of the steps<br/>in the quest, and display information for the quest (title, description, icon etc)<br/>Individual steps will be referred to in the Quest item's DestinyInventoryItemDefinition.setData<br/>property, and themselves are Items with their own renderable data.
status | [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]] | The current status of the quest for the character making the request.
activity | [[Destiny.Milestones.DestinyMilestoneActivity|Destiny-Milestones-DestinyMilestoneActivity]] | *IF* the Milestone has an active Activity that can give you greater details<br/>about what you need to do, it will be returned here.<br/>Remember to associate this with the DestinyMilestoneDefinition's activities<br/>to get details about the activity, including what specific quest it is related to if you<br/>have multiple quests to choose from.
challenges | [[Destiny.Challenges.DestinyChallengeStatus|Destiny-Challenges-DestinyChallengeStatus]][] | The activities referred to by this quest can have many associated challenges.<br/>They are all contained here, with activityHashes so that you can associate them with<br/>the specific activity variants in which they can be found.<br/>In retrospect, I probably should have put these under the specific Activity Variants,<br/>but it's too late to change it now.<br/>Theoretically, a quest without Activities can still have Challenges, which is why<br/>this is on a higher level than activity/variants, but it probably should have been<br/>in both places.  That may come as a later revision.

## Example
```javascript
{
    // Type: integer:uint32
    "questItemHash": 0,
    // Type: [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]]
    "status": {
        // Type: integer:uint32
        "questHash": 0,
        // Type: integer:uint32
        "stepHash": 0,
        // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]
        "stepObjectives": [
           // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
            {
                // Type: integer:uint32
                "objectiveHash": 0,
                // Type: integer:uint32:nullable
                "destinationHash": 0,
                // Type: integer:uint32:nullable
                "activityHash": 0,
                // Type: integer:int32:nullable
                "progress": 0,
                // Type: boolean
                "complete": false
            }
        ],
        // Type: boolean
        "tracked": false,
        // Type: integer:int64
        "itemInstanceId": 0,
        // Type: boolean
        "completed": false,
        // Type: boolean
        "redeemed": false,
        // Type: boolean
        "started": false,
        // Type: integer:uint32:nullable
        "vendorHash": 0
    },
    // Type: [[Destiny.Milestones.DestinyMilestoneActivity|Destiny-Milestones-DestinyMilestoneActivity]]
    "activity": {
        // Type: integer:uint32
        "activityHash": 0,
        // Type: integer:uint32[]
        "modifierHashes": [
           // Type: integer:uint32
            0
        ],
        // Type: [[Destiny.Milestones.DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]][]
        "variants": [
           // Type: [[Destiny.Milestones.DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]]
            {
                // Type: integer:uint32
                "activityHash": 0,
                // Type: [[Destiny.Milestones.DestinyMilestoneActivityCompletionStatus|Destiny-Milestones-DestinyMilestoneActivityCompletionStatus]]
                "completionStatus": {
                    // Type: boolean
                    "completed": false,
                    // Type: [[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]][]
                    "phases": [
                       // Type: [[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]]
                        {
                            // Type: boolean
                            "complete": false
                        }
                    ]
                }
            }
        ]
    },
    // Type: [[Destiny.Challenges.DestinyChallengeStatus|Destiny-Challenges-DestinyChallengeStatus]][]
    "challenges": [
       // Type: [[Destiny.Challenges.DestinyChallengeStatus|Destiny-Challenges-DestinyChallengeStatus]]
        {
            // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
            "objective": {
                // Type: integer:uint32
                "objectiveHash": 0,
                // Type: integer:uint32:nullable
                "destinationHash": 0,
                // Type: integer:uint32:nullable
                "activityHash": 0,
                // Type: integer:int32:nullable
                "progress": 0,
                // Type: boolean
                "complete": false
            }
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestoneQuest.html#schema_Destiny-Milestones-DestinyMilestoneQuest
