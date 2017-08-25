<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
statId | string | Unique ID for this stat
basic | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair] | Basic stat value.
pga | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair] | Per game average for the statistic, if applicable
weighted | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair] | Weighted value of the stat if a weight greater than 1 has been assigned.

## Example
```javascript
{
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

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyHistoricalStatsValue.html#schema_Destiny-HistoricalStats-DestinyHistoricalStatsValue
