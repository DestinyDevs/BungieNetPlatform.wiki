<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns Destiny Profile information for the supplied membership.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
destinyMembershipId | integer:int64 | Yes | Destiny membership ID.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/

### Response
Schema: [#/components/responses/Destiny.Responses.DestinyProfileResponse]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.Responses.DestinyProfileResponse]
    "Response": {
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyVendorReceiptsComponent>]
        "vendorReceipts": {
            // Type: [#/components/schemas/Destiny.Entities.Profiles.DestinyVendorReceiptsComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.Vendors.DestinyVendorReceipt][]
                "receipts": [
                   // Type: [#/components/schemas/Destiny.Vendors.DestinyVendorReceipt]
                    {
                        // Type: [#/components/schemas/Destiny.DestinyItemQuantity][]
                        "currencyPaid": [
                           // Type: [#/components/schemas/Destiny.DestinyItemQuantity]
                            {
                                // Type: integer:uint32
                                "itemHash": 0,
                                // Type: integer:int64:nullable
                                "itemInstanceId": 0,
                                // Type: integer:int32
                                "quantity": 0
                            }
                        ],
                        // Type: [#/components/schemas/Destiny.DestinyItemQuantity]
                        "itemReceived": {
                            // Type: integer:uint32
                            "itemHash": 0,
                            // Type: integer:int64:nullable
                            "itemInstanceId": 0,
                            // Type: integer:int32
                            "quantity": 0
                        },
                        // Type: integer:uint32
                        "licenseUnlockHash": 0,
                        // Type: integer:int64
                        "purchasedByCharacterId": 0,
                        // Type: [#/components/schemas/Destiny.DestinyVendorItemRefundPolicy]
                        "refundPolicy": 0,
                        // Type: integer:int32
                        "sequenceNumber": 0,
                        // Type: integer:int64
                        "timeToExpiration": 0,
                        // Type: string:date-time
                        "expiresOn": ""
                    }
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "profileInventory": {
            // Type: [#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent][]
                "items": [
                   // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0,
                        // Type: [#/components/schemas/Destiny.ItemBindStatus]
                        "bindStatus": 0,
                        // Type: [#/components/schemas/Destiny.ItemLocation]
                        "location": 0,
                        // Type: integer:uint32
                        "bucketHash": 0,
                        // Type: [#/components/schemas/Destiny.TransferStatuses]
                        "transferStatus": 0,
                        // Type: boolean
                        "lockable": false,
                        // Type: [#/components/schemas/Destiny.ItemState]
                        "state": 0
                    }
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "profileCurrencies": {
            // Type: [#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent][]
                "items": [
                   // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0,
                        // Type: [#/components/schemas/Destiny.ItemBindStatus]
                        "bindStatus": 0,
                        // Type: [#/components/schemas/Destiny.ItemLocation]
                        "location": 0,
                        // Type: integer:uint32
                        "bucketHash": 0,
                        // Type: [#/components/schemas/Destiny.TransferStatuses]
                        "transferStatus": 0,
                        // Type: boolean
                        "lockable": false,
                        // Type: [#/components/schemas/Destiny.ItemState]
                        "state": 0
                    }
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyProfileComponent>]
        "profile": {
            // Type: [#/components/schemas/Destiny.Entities.Profiles.DestinyProfileComponent]
            "data": {
                // Type: [#/components/schemas/User.UserInfoCard]
                "userInfo": {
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
                // Type: string:date-time
                "dateLastPlayed": "",
                // Type: [#/components/schemas/Destiny.DestinyGameVersions]
                "versionsOwned": 0,
                // Type: integer:int64[]
                "characterIds": [
                   // Type: integer:int64
                    0
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Components.Kiosks.DestinyKiosksComponent>]
        "profileKiosks": {
            // Type: [#/components/schemas/Destiny.Components.Kiosks.DestinyKiosksComponent]
            "data": {
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Components.Kiosks.DestinyKioskItem][]>
                "kioskItems": {}
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterComponent>]
        "characters": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "characterInventories": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent>]
        "characterProgressions": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterProgressionComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent>]
        "characterRenderData": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterRenderComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent>]
        "characterActivities": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterActivitiesComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "characterEquipment": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Components.Kiosks.DestinyKiosksComponent>]
        "characterKiosks": {
            // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Components.Kiosks.DestinyKiosksComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DestinyItemComponentSet<int64>]
        "itemComponents": {
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemInstanceComponent>]
            "instances": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemObjectivesComponent>]
            "objectives": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemPerksComponent>]
            "perks": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemRenderComponent>]
            "renderData": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemStatsComponent>]
            "stats": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemSocketsComponent>]
            "sockets": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemTalentGridComponent>]
            "talentGrids": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<uint32,Destiny.Components.Items.DestinyItemPlugComponent>]
            "plugStates": {
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Components.Items.DestinyItemPlugComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            }
        }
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetProfile.html#operation_get_Destiny2-GetProfile
