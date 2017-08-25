<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Equip a list of items by itemInstanceIds.  You must have a valid Destiny Account, and either be in a social space, in orbit, or offline.  Any items not found on your character will be ignored.

* **URI:** [[/Destiny2/Actions/Items/EquipItems/|https://bungie.net/Platform/Destiny2/Actions/Items/EquipItems/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** POST
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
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
Schema: [#/components/schemas/Destiny.Requests.Actions.DestinyItemSetActionRequest]
```javascript
{
    // Type: integer:int64[]
    "itemIds": [
       // Type: integer:int64
        0
    ],
    // Type: integer:int64
    "characterId": 0,
    // Type: [#/components/schemas/BungieMembershipType]
    "membershipType": 0,
    // Type: [#/components/schemas/Destiny.Requests.Actions.DestinyItemSetActionRequest]
}

```

### Response
Schema: [#/components/responses/Destiny.DestinyEquipItemResults]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.DestinyEquipItemResults]
    "Response": {
        // Type: [#/components/schemas/Destiny.DestinyEquipItemResult][]
        "equipResults": [
           // Type: [#/components/schemas/Destiny.DestinyEquipItemResult]
            {
                // Type: integer:int64
                "itemInstanceId": 0,
                // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
                "equipStatus": 0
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
1. https://bungie-net.github.io/multi/operation_post_Destiny2-EquipItems.html#operation_post_Destiny2-EquipItems
