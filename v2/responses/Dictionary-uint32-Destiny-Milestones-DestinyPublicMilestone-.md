<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Example
```javascript
{
    // Type: Dictionary&lt;integer:uint32,[[DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]]&gt;
    "Response": {
        "0": {
            // Type: [[DestinyMilestoneDefinition|Destiny-Definitions-Milestones-DestinyMilestoneDefinition]]:integer:uint32
            "milestoneHash": 0,
            // Type: [[DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]][]
            "availableQuests": [
               // Type: [[DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]]
                {
                    // Type: [[DestinyMilestoneDefinition|Destiny-Definitions-Milestones-DestinyMilestoneDefinition]]:integer:uint32
                    "questItemHash": 0,
                    // Type: [[DestinyPublicMilestoneActivity|Destiny-Milestones-DestinyPublicMilestoneActivity]]
                    "activity": {
                        // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32
                        "activityHash": 0,
                        // Type: [[DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]]:integer:uint32[]
                        "modifierHashes": [
                           // Type: integer:uint32
                            0
                        ],
                        // Type: [[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]][]
                        "variants": [
                           // Type: [[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]]
                            {
                                // Type: integer:uint32
                                "activityHash": 0
                            }
                        ]
                    },
                    // Type: [[DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]][]
                    "challenges": [
                       // Type: [[DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]]
                        {
                            // Type: [[DestinyObjectiveDefinition|Destiny-Definitions-DestinyObjectiveDefinition]]:integer:uint32
                            "objectiveHash": 0,
                            // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32:nullable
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
    },
    // Type: [[PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary&lt;string,string&gt;
    "MessageData": {
        "key": ""
    },
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/schema_Dictionary-uint32-Destiny-Milestones-DestinyPublicMilestone-.html#schema_Dictionary-uint32-Destiny-Milestones-DestinyPublicMilestone-
