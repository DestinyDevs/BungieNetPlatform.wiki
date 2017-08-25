<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
standing | integer:int32 | Standing of the player
score | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue] | Score of the player if available
player | [#/components/schemas/Destiny.HistoricalStats.DestinyPlayer] | Identity details of the player
characterId | integer:int64 | ID of the player's character used in the activity.
values | Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]> | Collection of stats for the player in this activity.
extended | [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportExtendedData] | Extended data extracted from the activity blob.

## Example
```javascript
{
    // Type: integer:int32
    "standing": 0,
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
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPlayer]
    "player": {
        // Type: [#/components/schemas/User.UserInfoCard]
        "destinyUserInfo": {
            // Type: string
            "supplementalDisplayName": "",
            // Type: string
            "iconPath": "",
            // Type: [#/components/schemas/BungieMembershipType]
            "membershipType": 0,
            // Type: integer:int64
            "membershipId": 0,
            // Type: string
            "displayName": ""
        },
        // Type: string
        "characterClass": "",
        // Type: integer:int32
        "characterLevel": 0,
        // Type: integer:int32
        "lightLevel": 0,
        // Type: [#/components/schemas/User.UserInfoCard]
        "bungieNetUserInfo": {
            // Type: string
            "supplementalDisplayName": "",
            // Type: string
            "iconPath": "",
            // Type: [#/components/schemas/BungieMembershipType]
            "membershipType": 0,
            // Type: integer:int64
            "membershipId": 0,
            // Type: string
            "displayName": ""
        },
        // Type: string
        "clanName": "",
        // Type: string
        "clanTag": ""
    },
    // Type: integer:int64
    "characterId": 0,
    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
    "values": {},
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportExtendedData]
    "extended": {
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportEntry.html#schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportEntry
