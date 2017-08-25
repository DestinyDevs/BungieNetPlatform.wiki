<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
image | string | 
icon | string | 
title | string | 
subtitle | string | 
dateStart | string:date-time:nullable | 
dateEnd | string:date-time:nullable | 
milestoneDetails | [[Destiny.Milestones.DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]] | A destiny event does not necessarily have a related Milestone, but if it does the details<br/>will be returned here.
eventContent | [[Destiny.Milestones.DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]] | A destiny event will not necessarily have milestone "custom content", but if it does<br/>the details will be here.

## Example
```javascript
{
    // Type: string
    "image": "",
    // Type: string
    "icon": "",
    // Type: string
    "title": "",
    // Type: string
    "subtitle": "",
    // Type: string:date-time:nullable
    "dateStart": "",
    // Type: string:date-time:nullable
    "dateEnd": "",
    // Type: [[Destiny.Milestones.DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]]
    "milestoneDetails": {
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
    },
    // Type: [[Destiny.Milestones.DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]]
    "eventContent": {
        // Type: string
        "about": "",
        // Type: string
        "status": "",
        // Type: string[]
        "tips": [
           // Type: string
            ""
        ],
        // Type: [[Destiny.Milestones.DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]][]
        "itemCategories": [
           // Type: [[Destiny.Milestones.DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]]
            {
                // Type: string
                "title": "",
                // Type: integer:uint32[]
                "itemHashes": [
                   // Type: integer:uint32
                    0
                ]
            }
        ]
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Trending-TrendingEntryDestinyRitual.html#schema_Trending-TrendingEntryDestinyRitual
