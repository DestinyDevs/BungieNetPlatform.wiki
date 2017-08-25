<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets details about unique weapon usage, including all exotic weapons.  PREVIEW: This endpoint is still in beta, and may experience rough edges.  The schema is in final form, but there may be bugs that prevent desirable operation.

* **URI:** [[/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/UniqueWeapons/|https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/UniqueWeapons/]]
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
None

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/UniqueWeapons/

### Response
Schema: [#/components/responses/Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData]
    "Response": {
        // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats][]
        "weapons": [
           // Type: [#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats]
            {
                // Type: integer:uint32
                "referenceId": 0,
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetUniqueWeaponHistory.html#operation_get_Destiny2-GetUniqueWeaponHistory
