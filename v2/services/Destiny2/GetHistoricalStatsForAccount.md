<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets aggregate historical stats organized around each character for a given account.  PREVIEW: This endpoint is still in beta, and may experience rough edges.  The schema is in final form, but there may be bugs that prevent desirable operation.

* **URI:** [[/Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/|https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
destinyMembershipId | integer:int64 | Yes | The Destiny membershipId of the user to retrieve.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
groups | [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyStatsGroupType][] | No | Groups of stats to include, otherwise only general stats are returned.  Comma separated list is allowed. Values: General, Weapons, Medals.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/

### Response
Schema: [#/components/responses/Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult]
    "Response": {
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged]
        "mergedDeletedCharacters": {
            // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]>
            "results": {},
            // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]
            "merged": {
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTime": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier1": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier2": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier3": {},
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                "daily": [
                   // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                        // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                        "values": {}
                    }
                ],
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                "monthly": [
                   // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                        // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                        "values": {}
                    }
                ]
            }
        },
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged]
        "mergedAllCharacters": {
            // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]>
            "results": {},
            // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]
            "merged": {
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTime": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier1": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier2": {},
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                "allTimeTier3": {},
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                "daily": [
                   // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                        // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                        "values": {}
                    }
                ],
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                "monthly": [
                   // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                        // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                        "values": {}
                    }
                ]
            }
        },
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter][]
        "characters": [
           // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter]
            {
                // Type: integer:int64
                "characterId": 0,
                // Type: boolean
                "deleted": false,
                // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]>
                "results": {},
                // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]
                "merged": {
                    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                    "allTime": {},
                    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                    "allTimeTier1": {},
                    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                    "allTimeTier2": {},
                    // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                    "allTimeTier3": {},
                    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                    "daily": [
                       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                            // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                            "values": {}
                        }
                    ],
                    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
                    "monthly": [
                       // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup]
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
                            // Type: Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue]>
                            "values": {}
                        }
                    ]
                }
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetHistoricalStatsForAccount.html#operation_get_Destiny2-GetHistoricalStatsForAccount
