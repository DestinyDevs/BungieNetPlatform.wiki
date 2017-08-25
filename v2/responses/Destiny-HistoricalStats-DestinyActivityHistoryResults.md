<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyActivityHistoryResults]
    "Response": {
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
        "activities": [
           // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
            {
                // Type: string:date-time
                "period": "",
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsActivity]
                "activityDetails": {
                    // Type: integer:uint32
                    "referenceId": 0,
                    // Type: integer:int64
                    "instanceId": 0,
                    // Type: [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType]
                    "mode": 0,
                    // Type: integer:uint32
                    "activityTypeHashOverride": 0,
                    // Type: boolean
                    "isPrivate": false
                },
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "values": {}
            }
        ]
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
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyActivityHistoryResults.html#schema_Destiny-HistoricalStats-DestinyActivityHistoryResults
