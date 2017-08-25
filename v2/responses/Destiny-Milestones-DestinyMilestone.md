<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents a runtime instance of a user's milestone status.
Live Milestone data should be combined with DestinyMilestoneDefinition data to show the user
a picture of what is available for them to do in the game, and their status in regards to said "things to do."
Consider it a big, wonky to-do list, or Advisors 3.0 for those who remember the Destiny 1 API.

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestone]
    "Response": {
        // Type: integer:uint32
        "milestoneHash": 0,
        // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneQuest][]
        "availableQuests": [
           // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneQuest]
            {
                // Type: integer:uint32
                "questItemHash": 0,
                // Type: [#/components/schemas/Destiny.Quests.DestinyQuestStatus]
                "status": {
                    // Type: integer:uint32
                    "questHash": 0,
                    // Type: integer:uint32
                    "stepHash": 0,
                    // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]
                    "stepObjectives": [
                       // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress]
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
                // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivity]
                "activity": {
                    // Type: integer:uint32
                    "activityHash": 0,
                    // Type: integer:uint32[]
                    "modifierHashes": [
                       // Type: integer:uint32
                        0
                    ],
                    // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityVariant][]
                    "variants": [
                       // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityVariant]
                        {
                            // Type: integer:uint32
                            "activityHash": 0,
                            // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityCompletionStatus]
                            "completionStatus": {
                                // Type: boolean
                                "completed": false,
                                // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityPhase][]
                                "phases": [
                                   // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityPhase]
                                    {
                                        // Type: boolean
                                        "complete": false
                                    }
                                ]
                            }
                        }
                    ]
                },
                // Type: [#/components/schemas/Destiny.Challenges.DestinyChallengeStatus][]
                "challenges": [
                   // Type: [#/components/schemas/Destiny.Challenges.DestinyChallengeStatus]
                    {
                        // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress]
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
        ],
        // Type: Dictionary<string,number:float>
        "values": {},
        // Type: integer:uint32[]
        "vendorHashes": [
           // Type: integer:uint32
            0
        ],
        // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardCategory][]
        "rewards": [
           // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardCategory]
            {
                // Type: integer:uint32
                "rewardCategoryHash": 0,
                // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardEntry][]
                "entries": [
                   // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardEntry]
                    {
                        // Type: integer:uint32
                        "rewardEntryHash": 0,
                        // Type: boolean
                        "earned": false,
                        // Type: boolean
                        "redeemed": false
                    }
                ]
            }
        ],
        // Type: string:date-time:nullable
        "startDate": "",
        // Type: string:date-time:nullable
        "endDate": ""
    },
    // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary<string,string>
    "MessageData": {},
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestone.html#schema_Destiny-Milestones-DestinyMilestone
