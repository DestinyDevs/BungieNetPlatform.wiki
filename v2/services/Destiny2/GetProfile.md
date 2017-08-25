<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns Destiny Profile information for the supplied membership.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
destinyMembershipId | integer:int64 | Yes | Destiny membership ID.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/

### Response
Schema: [[Destiny.Responses.DestinyProfileResponse|Destiny-Responses-DestinyProfileResponse]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.Responses.DestinyProfileResponse|Destiny-Responses-DestinyProfileResponse]]
    "Response": {
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyVendorReceiptsComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-]]
        "vendorReceipts": {
            // Type: [[Destiny.Entities.Profiles.DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]]
            "data": {
                // Type: [[Destiny.Vendors.DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]][]
                "receipts": [
                   // Type: [[Destiny.Vendors.DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]]
                    {
                        // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]][]
                        "currencyPaid": [
                           // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                            {
                                // Type: integer:uint32
                                "itemHash": 0,
                                // Type: integer:int64:nullable
                                "itemInstanceId": 0,
                                // Type: integer:int32
                                "quantity": 0
                            }
                        ],
                        // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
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
                        // Type: [[Destiny.DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]]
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
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "profileInventory": {
            // Type: [[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]
            "data": {
                // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]][]
                "items": [
                   // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0,
                        // Type: [[Destiny.ItemBindStatus|Destiny-ItemBindStatus]]
                        "bindStatus": 0,
                        // Type: [[Destiny.ItemLocation|Destiny-ItemLocation]]
                        "location": 0,
                        // Type: integer:uint32
                        "bucketHash": 0,
                        // Type: [[Destiny.TransferStatuses|Destiny-TransferStatuses]]
                        "transferStatus": 0,
                        // Type: boolean
                        "lockable": false,
                        // Type: [[Destiny.ItemState|Destiny-ItemState]]
                        "state": 0
                    }
                ]
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "profileCurrencies": {
            // Type: [[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]
            "data": {
                // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]][]
                "items": [
                   // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0,
                        // Type: [[Destiny.ItemBindStatus|Destiny-ItemBindStatus]]
                        "bindStatus": 0,
                        // Type: [[Destiny.ItemLocation|Destiny-ItemLocation]]
                        "location": 0,
                        // Type: integer:uint32
                        "bucketHash": 0,
                        // Type: [[Destiny.TransferStatuses|Destiny-TransferStatuses]]
                        "transferStatus": 0,
                        // Type: boolean
                        "lockable": false,
                        // Type: [[Destiny.ItemState|Destiny-ItemState]]
                        "state": 0
                    }
                ]
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyProfileComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyProfileComponent-]]
        "profile": {
            // Type: [[Destiny.Entities.Profiles.DestinyProfileComponent|Destiny-Entities-Profiles-DestinyProfileComponent]]
            "data": {
                // Type: [[User.UserInfoCard|User-UserInfoCard]]
                "userInfo": {
                    // Type: string
                    "supplementalDisplayName": "",
                    // Type: string
                    "iconPath": "",
                    // Type: [[BungieMembershipType|BungieMembershipType]]
                    "membershipType": 0,
                    // Type: integer:int64
                    "membershipId": 0,
                    // Type: string
                    "displayName": ""
                },
                // Type: string:date-time
                "dateLastPlayed": "",
                // Type: [[Destiny.DestinyGameVersions|Destiny-DestinyGameVersions]]
                "versionsOwned": 0,
                // Type: integer:int64[]
                "characterIds": [
                   // Type: integer:int64
                    0
                ]
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|SingleComponentResponse-Destiny-Components-Kiosks-DestinyKiosksComponent-]]
        "profileKiosks": {
            // Type: [[Destiny.Components.Kiosks.DestinyKiosksComponent|Destiny-Components-Kiosks-DestinyKiosksComponent]]
            "data": {
                // Type: Dictionary<integer:uint32,[[Destiny.Components.Kiosks.DestinyKioskItem|Destiny-Components-Kiosks-DestinyKioskItem]][]>
                "kioskItems": {}
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterComponent-]]
        "characters": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Characters.DestinyCharacterComponent|Destiny-Entities-Characters-DestinyCharacterComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "characterInventories": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]]
        "characterProgressions": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Characters.DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]]
        "characterRenderData": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Characters.DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]]
        "characterActivities": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Characters.DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "characterEquipment": {
            // Type: Dictionary<integer:int64,[[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Components-Kiosks-DestinyKiosksComponent-]]
        "characterKiosks": {
            // Type: Dictionary<integer:int64,[[Destiny.Components.Kiosks.DestinyKiosksComponent|Destiny-Components-Kiosks-DestinyKiosksComponent]]>
            "data": {},
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DestinyItemComponentSet&lt;int64&gt;|DestinyItemComponentSet-int64-]]
        "itemComponents": {
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemInstanceComponent-]]
            "instances": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemObjectivesComponent-]]
            "objectives": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemPerksComponent-]]
            "perks": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemRenderComponent-]]
            "renderData": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemStatsComponent-]]
            "stats": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemSocketsComponent-]]
            "sockets": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemTalentGridComponent-]]
            "talentGrids": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;uint32,Destiny.Components.Items.DestinyItemPlugComponent&gt;|DictionaryComponentResponse-uint32-Destiny-Components-Items-DestinyItemPlugComponent-]]
            "plugStates": {
                // Type: Dictionary<integer:uint32,[[Destiny.Components.Items.DestinyItemPlugComponent|Destiny-Components-Items-DestinyItemPlugComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            }
        }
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetProfile.html#operation_get_Destiny2-GetProfile
