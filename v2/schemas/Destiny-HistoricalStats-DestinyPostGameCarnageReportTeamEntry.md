<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
teamId | integer:int32 | Integer ID for the team.
standing | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue] | Team's standing relative to other teams.
score | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue] | Score earned by the team
teamName | string | Alpha or Bravo

## Example
```javascript
{
    // Type: integer:int32
    "teamId": 0,
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]
    "standing": {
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
    },
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]
    "score": {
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
    },
    // Type: string
    "teamName": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportTeamEntry.html#schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportTeamEntry
