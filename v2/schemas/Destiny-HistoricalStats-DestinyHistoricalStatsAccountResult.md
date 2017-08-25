<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
mergedDeletedCharacters | [[Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]] | 
mergedAllCharacters | [[Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]] | 
characters | [[Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter|Destiny-HistoricalStats-DestinyHistoricalStatsPerCharacter]][] | 

## Example
```javascript
{
    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]]
    "mergedDeletedCharacters": {
        // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]>
        "results": {},
        // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]
        "merged": {
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTime": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier1": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier2": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier3": {},
            // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
            "daily": [
               // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                {
                    // Type: string:date-time
                    "period": "",
                    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                    "activityDetails": {
                        // Type: integer:uint32
                        "referenceId": 0,
                        // Type: integer:int64
                        "instanceId": 0,
                        // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                        "mode": 0,
                        // Type: integer:uint32
                        "activityTypeHashOverride": 0,
                        // Type: boolean
                        "isPrivate": false
                    },
                    // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                    "values": {}
                }
            ],
            // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
            "monthly": [
               // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                {
                    // Type: string:date-time
                    "period": "",
                    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                    "activityDetails": {
                        // Type: integer:uint32
                        "referenceId": 0,
                        // Type: integer:int64
                        "instanceId": 0,
                        // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                        "mode": 0,
                        // Type: integer:uint32
                        "activityTypeHashOverride": 0,
                        // Type: boolean
                        "isPrivate": false
                    },
                    // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                    "values": {}
                }
            ]
        }
    },
    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]]
    "mergedAllCharacters": {
        // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]>
        "results": {},
        // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]
        "merged": {
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTime": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier1": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier2": {},
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
            "allTimeTier3": {},
            // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
            "daily": [
               // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                {
                    // Type: string:date-time
                    "period": "",
                    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                    "activityDetails": {
                        // Type: integer:uint32
                        "referenceId": 0,
                        // Type: integer:int64
                        "instanceId": 0,
                        // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                        "mode": 0,
                        // Type: integer:uint32
                        "activityTypeHashOverride": 0,
                        // Type: boolean
                        "isPrivate": false
                    },
                    // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                    "values": {}
                }
            ],
            // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
            "monthly": [
               // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                {
                    // Type: string:date-time
                    "period": "",
                    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                    "activityDetails": {
                        // Type: integer:uint32
                        "referenceId": 0,
                        // Type: integer:int64
                        "instanceId": 0,
                        // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                        "mode": 0,
                        // Type: integer:uint32
                        "activityTypeHashOverride": 0,
                        // Type: boolean
                        "isPrivate": false
                    },
                    // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                    "values": {}
                }
            ]
        }
    },
    // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter|Destiny-HistoricalStats-DestinyHistoricalStatsPerCharacter]][]
    "characters": [
       // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter|Destiny-HistoricalStats-DestinyHistoricalStatsPerCharacter]]
        {
            // Type: integer:int64
            "characterId": 0,
            // Type: boolean
            "deleted": false,
            // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]>
            "results": {},
            // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]
            "merged": {
                // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                "allTime": {},
                // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                "allTimeTier1": {},
                // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                "allTimeTier2": {},
                // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                "allTimeTier3": {},
                // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
                "daily": [
                   // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                    {
                        // Type: string:date-time
                        "period": "",
                        // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                        "activityDetails": {
                            // Type: integer:uint32
                            "referenceId": 0,
                            // Type: integer:int64
                            "instanceId": 0,
                            // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                            "mode": 0,
                            // Type: integer:uint32
                            "activityTypeHashOverride": 0,
                            // Type: boolean
                            "isPrivate": false
                        },
                        // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                        "values": {}
                    }
                ],
                // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]][]
                "monthly": [
                   // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]]
                    {
                        // Type: string:date-time
                        "period": "",
                        // Type: [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]]
                        "activityDetails": {
                            // Type: integer:uint32
                            "referenceId": 0,
                            // Type: integer:int64
                            "instanceId": 0,
                            // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
                            "mode": 0,
                            // Type: integer:uint32
                            "activityTypeHashOverride": 0,
                            // Type: boolean
                            "isPrivate": false
                        },
                        // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]>
                        "values": {}
                    }
                ]
            }
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyHistoricalStatsAccountResult.html#schema_Destiny-HistoricalStats-DestinyHistoricalStatsAccountResult
