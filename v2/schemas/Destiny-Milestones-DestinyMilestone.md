<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents a runtime instance of a user's milestone status.
Live Milestone data should be combined with DestinyMilestoneDefinition data to show the user
a picture of what is available for them to do in the game, and their status in regards to said "things to do."
Consider it a big, wonky to-do list, or Advisors 3.0 for those who remember the Destiny 1 API.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
milestoneHash | integer:uint32 | The unique identifier for the Milestone.  Use it to look up the DestinyMilestoneDefinition, so<br/>you can combine the other data in this contract with static definition data.
availableQuests | [[Destiny.Milestones.DestinyMilestoneQuest|Destiny-Milestones-DestinyMilestoneQuest]][] | Indicates what quests are available for this Milestone.<br/>Usually this will be only a single Quest, but some quests have multiple available that you<br/>can choose from at any given time.<br/>All possible quests for a milestone can be found in the DestinyMilestoneDefinition, but they must<br/>be combined with this Live data to determine which one(s) are actually active right now.<br/>It is possible for Milestones to not have any quests.
values | Dictionary<string,number:float> | Milestones may have arbitrary key/value pairs associated with them, for data that users will<br/>want to know about but that doesn't fit neatly into any of the common components such as Quests.<br/>A good example of this would be - if this existed in Destiny 1 - the number of wins you currently have<br/>on your Trials of Osiris ticket.<br/>Looking in the DestinyMilestoneDefinition,<br/>you can use the string identifier of this dictionary to look up more info about the value, including<br/>localized string content for displaying the value.  The value in the dictionary is the floating point<br/>number.  The definition will tell you how to format this number.
vendorHashes | integer:uint32[] | A milestone may have one or more active vendors that are "related" to it (that provide rewards, or that<br/>are the initiators of the Milestone).  I already regret this, even as I'm typing it.<br/>You see, sometimes a milestone may be directly correlated with a set of vendors that provide varying tiers<br/>of rewards.  The player may not be able to interact with one or more of those vendors.  This will return<br/>the hashes of the Vendors that the player *can* interact with, allowing you to show their current inventory<br/>as rewards or related items to the Milestone or its activities.
rewards | [[Destiny.Milestones.DestinyMilestoneRewardCategory|Destiny-Milestones-DestinyMilestoneRewardCategory]][] | If the entity to which this component is attached has known active Rewards for the player, this will detail<br/>information about those rewards, keyed by the RewardEntry Hash. (See DestinyMilestoneDefinition for<br/>more information about Reward Entries)<br/>Note that these rewards are not for the Quests related to the Milestone.  Think of these as "overview/checklist"<br/>rewards that may be provided for Milestones that may provide rewards for performing a variety of tasks that<br/>aren't under a specific Quest.
startDate | string:date-time:nullable | If known, this is the date when the event last began or refreshed.  It will only be populated for events with fixed<br/>and repeating start and end dates.
endDate | string:date-time:nullable | If known, this is the date when the event will next end or repeat.  It will only be populated for events with fixed<br/>and repeating start and end dates.

## Example
```javascript
{
    // Type: integer:uint32
    "milestoneHash": 0,
    // Type: [[Destiny.Milestones.DestinyMilestoneQuest|Destiny-Milestones-DestinyMilestoneQuest]][]
    "availableQuests": [
       // Type: [[Destiny.Milestones.DestinyMilestoneQuest|Destiny-Milestones-DestinyMilestoneQuest]]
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
    ],
    // Type: Dictionary<string,number:float>
    "values": {},
    // Type: integer:uint32[]
    "vendorHashes": [
       // Type: integer:uint32
        0
    ],
    // Type: [[Destiny.Milestones.DestinyMilestoneRewardCategory|Destiny-Milestones-DestinyMilestoneRewardCategory]][]
    "rewards": [
       // Type: [[Destiny.Milestones.DestinyMilestoneRewardCategory|Destiny-Milestones-DestinyMilestoneRewardCategory]]
        {
            // Type: integer:uint32
            "rewardCategoryHash": 0,
            // Type: [[Destiny.Milestones.DestinyMilestoneRewardEntry|Destiny-Milestones-DestinyMilestoneRewardEntry]][]
            "entries": [
               // Type: [[Destiny.Milestones.DestinyMilestoneRewardEntry|Destiny-Milestones-DestinyMilestoneRewardEntry]]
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestone.html#schema_Destiny-Milestones-DestinyMilestone
