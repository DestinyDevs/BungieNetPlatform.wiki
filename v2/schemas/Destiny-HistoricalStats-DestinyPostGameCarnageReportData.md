<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
period | string:date-time | Date and time for the activity.
activityDetails | [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsActivity] | Details about the activity.
entries | [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportEntry][] | Collection of players and their data for this activity.
teams | [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportTeamEntry][] | Collection of stats for the player in this activity.

## Example
```javascript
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
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportEntry][]
    "entries": [
       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportEntry]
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
    ],
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportTeamEntry][]
    "teams": [
       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportTeamEntry]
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
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportData.html#schema_Destiny-HistoricalStats-DestinyPostGameCarnageReportData
