<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The response for GetDestinyProfile, with components for character and item-level data.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
vendorReceipts | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyVendorReceiptsComponent>] | Recent, refundable purchases you have made from vendors.  When will you use it?  Couldn't say...<br/><br/>COMPONENT TYPE: VendorReceipts
profileInventory | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>] | The profile-level inventory of the Destiny Profile.<br/><br/>COMPONENT TYPE: ProfileInventories
profileCurrencies | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>] | The profile-level currencies owned by the Destiny Profile.<br/><br/>COMPONENT TYPE: ProfileCurrencies
profile | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyProfileComponent>] | The basic information about the Destiny Profile (formerly "Account").<br/><br/>COMPONENT TYPE: Profiles
profileKiosks | [#/components/schemas/SingleComponentResponse<Destiny.Components.Kiosks.DestinyKiosksComponent>] | Items available from Kiosks that are available Profile-wide (i.e. across all characters)<br/><br/>This component returns information about what Kiosk items are available to you on a *Profile*<br/>level.  It is theoretically possible for Kiosks to have items gated by specific Character as well.<br/>If you ever have those, you will find them on the characterKiosks property.<br/><br/>COMPONENT TYPE: Kiosks
characters | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterComponent>] | Basic information about each character, keyed by the CharacterId.<br/><br/>COMPONENT TYPE: Characters
characterInventories | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Inventory.DestinyInventoryComponent>] | The character-level non-equipped inventory items, keyed by the Character's Id.<br/><br/>COMPONENT TYPE: CharacterInventories
characterProgressions | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent>] | Character-level progression data, keyed by the Character's Id.<br/><br/>COMPONENT TYPE: CharacterProgressions
characterRenderData | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent>] | Character rendering data - a minimal set of info needed to render a character in 3D - keyed by the Character's Id.<br/><br/>COMPONENT TYPE: CharacterRenderData
characterActivities | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent>] | Character activity data - the activities available to this character and its status, keyed by the Character's Id.<br/><br/>COMPONENT TYPE: CharacterActivities
characterEquipment | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Inventory.DestinyInventoryComponent>] | The character's equipped items, keyed by the Character's Id.<br/><br/>COMPONENT TYPE: CharacterEquipment
characterKiosks | [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Components.Kiosks.DestinyKiosksComponent>] | Items available from Kiosks that are available to a specific character as opposed to the account as a whole.<br/>It must be combined with data from the profileKiosks property to get a full picture of the character's available<br/>items to check out of a kiosk.<br/><br/>This component returns information about what Kiosk items are available to you on a *Character*<br/>level.  Usually, kiosk items will be earned for the entire Profile (all characters) at once.<br/>To find those, look in the profileKiosks property.<br/><br/>COMPONENT TYPE: Kiosks
itemComponents | [#/components/schemas/DestinyItemComponentSet<int64>] | Information about instanced items across all returned characters, keyed by the item's instance ID.<br/><br/>COMPONENT TYPE: [See inside the DestinyItemComponentSet contract for component types.]

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Responses-DestinyProfileResponse.html#schema_Destiny-Responses-DestinyProfileResponse
