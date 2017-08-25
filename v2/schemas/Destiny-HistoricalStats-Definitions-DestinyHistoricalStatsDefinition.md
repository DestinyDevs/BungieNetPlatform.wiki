<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
statId | string | Unique programmer friendly ID for this stat
group | [[Destiny.HistoricalStats.Definitions.DestinyStatsGroupType|Destiny-HistoricalStats-Definitions-DestinyStatsGroupType]] | Statistic group
periodTypes | [[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]][] | Time periods the statistic covers
modes | [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]][] | Game modes where this statistic can be reported.
category | [[Destiny.HistoricalStats.Definitions.DestinyStatsCategoryType|Destiny-HistoricalStats-Definitions-DestinyStatsCategoryType]] | Category for the stat.
statName | string | Display name
statDescription | string | Description of a stat if applicable.
unitType | [[Destiny.HistoricalStats.Definitions.UnitType|Destiny-HistoricalStats-Definitions-UnitType]] | Unit, if any, for the statistic
iconImage | string | Optional URI to an icon for the statistic
mergeMethod | integer:int32:nullable | Optional icon for the statistic
unitLabel | string | Localized Unit Name for the stat.
weight | integer:int32 | Weight assigned to this stat indicating its relative impressiveness.
medalTierHash | integer:uint32:nullable | The tier associated with this medal - be it implicitly or explicitly.

## Example
```javascript
{
    // Type: string
    "statId": "",
    // Type: [[Destiny.HistoricalStats.Definitions.DestinyStatsGroupType|Destiny-HistoricalStats-Definitions-DestinyStatsGroupType]]
    "group": 0,
    // Type: [[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]][]
    "periodTypes": [
       // Type: [[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]]
        0
    ],
    // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]][]
    "modes": [
       // Type: [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]]
        0
    ],
    // Type: [[Destiny.HistoricalStats.Definitions.DestinyStatsCategoryType|Destiny-HistoricalStats-Definitions-DestinyStatsCategoryType]]
    "category": 0,
    // Type: string
    "statName": "",
    // Type: string
    "statDescription": "",
    // Type: [[Destiny.HistoricalStats.Definitions.UnitType|Destiny-HistoricalStats-Definitions-UnitType]]
    "unitType": 0,
    // Type: string
    "iconImage": "",
    // Type: integer:int32:nullable
    "mergeMethod": 0,
    // Type: string
    "unitLabel": "",
    // Type: integer:int32
    "weight": 0,
    // Type: integer:uint32:nullable
    "medalTierHash": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition.html#schema_Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition
