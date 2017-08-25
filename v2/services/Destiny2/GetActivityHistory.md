<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets activity history stats for indicated character.  PREVIEW: This endpoint is still in beta, and may experience rough edges.  The schema is in final form, but there may be bugs that prevent desirable operation.

* **URI:** [[/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/Activities/|https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/Activities/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | The id of the character to retrieve.
destinyMembershipId | integer:int64 | Yes | The Destiny membershipId of the user to retrieve.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
count | integer:int32 | No | Number of rows to return
mode | [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType] | No | A filter for the activity mode to be returned. None returns all activities. See the documentation for DestinyActivityModeType for valid values, and pass in string representation.
page | integer:int32 | No | Page number to return, starting with 0.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/Activities/

### Response
Schema: [#/components/responses/Destiny.HistoricalStats.DestinyActivityHistoryResults]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyActivityHistoryResults]
    "Response": {
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup][]
        "activities": [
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetActivityHistory.html#operation_get_Destiny2-GetActivityHistory
