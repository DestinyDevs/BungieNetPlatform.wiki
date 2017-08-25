<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Equip a list of items by itemInstanceIds.  You must have a valid Destiny Account, and either be in a social space, in orbit, or offline.  Any items not found on your character will be ignored.

* **URI:** [[/Destiny2/Actions/Items/EquipItems/|https://bungie.net/Platform/Destiny2/Actions/Items/EquipItems/]]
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
POST https://bungie.net/Platform/Destiny2/Actions/Items/EquipItems/
Schema: [[Destiny.Requests.Actions.DestinyItemSetActionRequest|Destiny-Requests-Actions-DestinyItemSetActionRequest]]
```javascript
{
    // Type: integer:int64[]
    "itemIds": [
       // Type: integer:int64
        0
    ],
    // Type: integer:int64
    "characterId": 0,
    // Type: [[BungieMembershipType|BungieMembershipType]]
    "membershipType": 0,
    // Type: [[Destiny.Requests.Actions.DestinyItemSetActionRequest|Destiny-Requests-Actions-DestinyItemSetActionRequest]]
}

```

### Response
Schema: [[Destiny.DestinyEquipItemResults|Destiny-DestinyEquipItemResults]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.DestinyEquipItemResults|Destiny-DestinyEquipItemResults]]
    "Response": {
        // Type: [[Destiny.DestinyEquipItemResult|Destiny-DestinyEquipItemResult]][]
        "equipResults": [
           // Type: [[Destiny.DestinyEquipItemResult|Destiny-DestinyEquipItemResult]]
            {
                // Type: integer:int64
                "itemInstanceId": 0,
                // Type: [[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
                "equipStatus": 0
            }
        ]
    },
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
1. https://bungie-net.github.io/multi/operation_post_Destiny2-EquipItems.html#operation_post_Destiny2-EquipItems
