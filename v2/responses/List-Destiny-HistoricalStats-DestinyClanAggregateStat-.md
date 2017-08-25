<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyClanAggregateStat][]
    "Response": [
       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyClanAggregateStat]
        {
            // Type: [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType]
            "mode": 0,
            // Type: string
            "statId": "",
            // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]
            "value": {
                // Type: string
                "statId": "",
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair]
                "basic": {
                    // Type: number:double
                    "value": 0,
                    // Type: string
                    "displayValue": ""
                },
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair]
                "pga": {
                    // Type: number:double
                    "value": 0,
                    // Type: string
                    "displayValue": ""
                },
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair]
                "weighted": {
                    // Type: number:double
                    "value": 0,
                    // Type: string
                    "displayValue": ""
                }
            }
        }
    ],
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
1. https://bungie-net.github.io/multi/schema_List-Destiny-HistoricalStats-DestinyClanAggregateStat-.html#schema_List-Destiny-HistoricalStats-DestinyClanAggregateStat-
