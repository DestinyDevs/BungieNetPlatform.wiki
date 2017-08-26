<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Activate a Talent Node, which may result in swapping or payment of activation cost.  You must have a valid Destiny Account, and either be in a social space, in orbit, or offline.  PREVIEW: This service is not yet active, but we are returning the planned schema of the endpoint for review, comment, and preparation for its eventual implementation.

* **URI:** [[/Destiny2/Actions/Items/ActivateTalentNode/|https://bungie.net/Platform/Destiny2/Actions/Items/ActivateTalentNode/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** POST
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** MoveEquipDestinyItems
* **Officially Supported:** Yes

## Parameters
### Path Parameters
None

### Query String Parameters
None

## Example
### Request
POST https://bungie.net/Platform/Destiny2/Actions/Items/ActivateTalentNode/
Schema: [[DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]]
```javascript
{
    // Type: integer:int64
    "itemId": 0,
    // Type: integer:int64
    "characterId": 0,
    // Type: [[BungieMembershipType|BungieMembershipType]]
    "membershipType": 0,
    // Type: [[DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]]
    // Type: [[DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]]
    // Type: [[DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]]
}

```

### Response
Schema: [[int32|int32]]
PlatformErrorCode: 200
```javascript
{
    // Type: integer:int32
    "Response": 0,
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
1. https://bungie-net.github.io/multi/operation_post_Destiny2-ActivateTalentNode.html#operation_post_Destiny2-ActivateTalentNode
