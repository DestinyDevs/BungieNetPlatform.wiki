<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
referenceId | integer:uint32 | Hash ID that can be looked up in the DestinyActivityTable.
instanceId | integer:int64 | This value can be used to get additional data about this activity such as who else was playing.
mode | [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]] | Indicates the game mode of the activity.
activityTypeHashOverride | integer:uint32 | Hash ID that can be looked up in the DestinyActivityTypeTable. Prefer this value over the <br/>type used by the activity if it is specified.
isPrivate | boolean | Whether or not the match was a private match.

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyHistoricalStatsActivity.html#schema_Destiny-HistoricalStats-DestinyHistoricalStatsActivity
