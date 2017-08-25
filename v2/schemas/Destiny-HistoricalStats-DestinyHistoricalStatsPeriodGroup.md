<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
period | string:date-time | Period for the group.  If the stat periodType is day, then this will have a specific day. If the type is monthly, then<br/>this value will be the first day of the applicable month. This value is not set when the periodType is 'all time'.
activityDetails | [[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]] | If the period group is for a specific activity, this property will be set.
values | Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]]> | Collection of stats for the period.

## Example
```javascript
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

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup.html#schema_Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup
