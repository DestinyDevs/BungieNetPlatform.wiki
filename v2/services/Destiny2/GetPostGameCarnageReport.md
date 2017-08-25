<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets the available post game carnage report for the activity ID.

* **URI:** [[/Destiny2/Stats/PostGameCarnageReport/{activityId}/|https://bungie.net/Platform/Destiny2/Stats/PostGameCarnageReport/{activityId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
activityId | integer:int64 | Yes | The ID of the activity whose PGCR is requested.

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Destiny2/Stats/PostGameCarnageReport/{activityId}/

### Response
Schema: [#/components/responses/Destiny.HistoricalStats.DestinyPostGameCarnageReportData]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportData]
    "Response": {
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
    },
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetPostGameCarnageReport.html#operation_get_Destiny2-GetPostGameCarnageReport
