<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns a list of Destiny memberships given a full Gamertag or PSN ID.

* **URI:** [[/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/|https://bungie.net/Platform/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
displayName | string | Yes | The full gamertag or PSN id of the player. Spaces and case are ignored.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type, or All.

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/

### Response
Schema: [#/components/responses/IEnumerable<User.UserInfoCard>]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/User.UserInfoCard][]
    "Response": [
       // Type: [#/components/schemas/User.UserInfoCard]
        {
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
        }
    ],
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-SearchDestinyPlayer.html#operation_get_Destiny2-SearchDestinyPlayer
