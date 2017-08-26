<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets leaderboards with the signed in user's friends and the supplied destinyMembershipId as the focus.  PREVIEW: This endpoint is still in beta, and may experience rough edges.  The schema is in final form, but there may be bugs that prevent desirable operation.

* **URI:** [[/Destiny2/Stats/Leaderboards/{membershipType}/{destinyMembershipId}/{characterId}/|https://bungie.net/Platform/Destiny2/Stats/Leaderboards/{membershipType}/{destinyMembershipId}/{characterId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | The specific character to build the leaderboard around for the provided Destiny Membership.
destinyMembershipId | integer:int64 | Yes | The Destiny membershipId of the user to retrieve.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
maxtop | integer:int32 | No | Maximum number of top players to return. Use a large number to get entire leaderboard.
modes | string | No | List of game modes for which to get leaderboards. See the documentation for DestinyActivityModeType for valid values, and pass in string representation, comma delimited.
statid | string | No | ID of stat to return rather than returning all Leaderboard stats.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/Stats/Leaderboards/{membershipType}/{destinyMembershipId}/{characterId}/

### Response
Schema: [[DestinyLeaderboardResults|Destiny-HistoricalStats-DestinyLeaderboardResults]]
PlatformErrorCode: 200
```javascript
{
    // Type: Dictionary&lt;string,Dictionary&lt;string,[[DestinyLeaderboard|Destiny-HistoricalStats-DestinyLeaderboard]]&gt;&gt;
    "Response": {
        "key": {
            "key": null
        }
    },
    // Type: [[PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary&lt;string,string&gt;
    "MessageData": {
        "key": ""
    },
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetLeaderboardsForCharacter.html#operation_get_Destiny2-GetLeaderboardsForCharacter
