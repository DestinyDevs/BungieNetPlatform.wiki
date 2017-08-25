<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
mode | [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType] | The id of the mode of stats (allPvp, allPvE, etc)
statId | string | The id of the stat
value | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue] | Value of the stat for this player

## Example
```javascript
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

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyClanAggregateStat.html#schema_Destiny-HistoricalStats-DestinyClanAggregateStat
