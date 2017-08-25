<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
weapons | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats][] | List of weapons and their perspective values.
values | Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]> | Collection of stats for the player in this activity.

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats][]
    "weapons": [
       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats]
        {
            // Type: integer:uint32
            "referenceId": 0,
            // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
            "values": {}
        }
    ],
    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
    "values": {}
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportExtendedData.html#schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportExtendedData
