<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets historical stats for indicated character.  PREVIEW: This endpoint is still in beta, and may experience rough edges.  The schema is in final form, but there may be bugs that prevent desirable operation.

* **URI:** [[/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/|https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | The id of the character to retrieve. You can omit this character ID or set it to 0 to get aggregate stats across all characters.
destinyMembershipId | integer:int64 | Yes | The Destiny membershipId of the user to retrieve.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
dayend | string:date-time | No | Last day to return when daily stats are requested.  Use the format YYYY-MM-DD.
daystart | string:date-time | No | First day to return when daily stats are requested. Use the format YYYY-MM-DD
groups | [[Destiny.HistoricalStats.Definitions.DestinyStatsGroupType|Destiny-HistoricalStats-Definitions-DestinyStatsGroupType]][] | No | Group of stats to include, otherwise only general stats are returned. Comma separated list is allowed. Values: General, Weapons, Medals
modes | [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]][] | No | Game modes to return. See the documentation for DestinyActivityModeType for valid values, and pass in string representation, comma delimited.
periodType | [[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]] | No | Indicates a specific period type to return. Optional. May be: Daily, AllTime, or Activity

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/

### Response
Schema: [[Destiny.HistoricalStats.DestinyHistoricalStatsResults|Destiny-HistoricalStats-DestinyHistoricalStatsResults]]
PlatformErrorCode: 200
```javascript
{
    // Type: Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]>
    "Response": {},
    // Type: [[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetHistoricalStats.html#operation_get_Destiny2-GetHistoricalStats
