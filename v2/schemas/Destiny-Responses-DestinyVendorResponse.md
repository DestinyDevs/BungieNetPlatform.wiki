<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
A response containing all of the components for a vendor.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
vendor | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorComponent>] | The base properties of the vendor.<br/><br/>COMPONENT TYPE: Vendors
categories | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorCategoriesComponent>] | Categories that the vendor has available, and references to the sales therein.<br/><br/>COMPONENT TYPE: VendorCategories
sales | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent>] | Sales, keyed by the vendorItemIndex of the item being sold.<br/><br/>COMPONENT TYPE: VendorSales
items | [#/components/schemas/DestinyItemComponentSet<int32>] | Item components, keyed by the vendorItemIndex of the active sale items.<br/><br/>COMPONENT TYPE: [See inside the DestinyItemComponentSet contract for component types.]

## Example
```javascript
{
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorComponent>]
    "vendor": {
        // Type: [#/components/schemas/Destiny.Entities.Vendors.DestinyVendorComponent]
        "data": {
            // Type: integer:uint32
            "vendorHash": 0,
            // Type: [#/components/schemas/User.AckState]
            "ackState": {
                // Type: boolean
                "needsAck": false,
                // Type: string
                "ackId": ""
            },
            // Type: string:date-time
            "nextRefreshDate": "",
            // Type: boolean
            "enabled": false,
            // Type: boolean
            "canPurchase": false,
            // Type: [#/components/schemas/Destiny.DestinyProgression]
            "progression": {
                // Type: integer:uint32
                "progressionHash": 0,
                // Type: integer:int32
                "dailyProgress": 0,
                // Type: integer:int32
                "dailyLimit": 0,
                // Type: integer:int32
                "weeklyProgress": 0,
                // Type: integer:int32
                "weeklyLimit": 0,
                // Type: integer:int32
                "currentProgress": 0,
                // Type: integer:int32
                "level": 0,
                // Type: integer:int32
                "levelCap": 0,
                // Type: integer:int32
                "stepIndex": 0,
                // Type: integer:int32
                "progressToNextLevel": 0,
                // Type: integer:int32
                "nextLevelAt": 0
            }
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorCategoriesComponent>]
    "categories": {
        // Type: [#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategoriesComponent]
        "data": {
            // Type: [#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategory][]
            "categories": [
               // Type: [#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategory]
                {
                    // Type: integer:int32
                    "categoryIndex": 0,
                    // Type: integer:int32[]
                    "itemIndexes": [
                       // Type: integer:int32
                        0
                    ]
                }
            ]
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent>]
    "sales": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Vendors.DestinyVendorSaleItemComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DestinyItemComponentSet<int32>]
    "items": {
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemInstanceComponent>]
        "instances": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemObjectivesComponent>]
        "objectives": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemPerksComponent>]
        "perks": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemRenderComponent>]
        "renderData": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemStatsComponent>]
        "stats": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemSocketsComponent>]
        "sockets": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]>
            "data": {},
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemTalentGridComponent>]
        "talentGrids": {
            // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]>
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
1. https://bungie-net.github.io/multi/schema_Destiny-Responses-DestinyVendorResponse.html#schema_Destiny-Responses-DestinyVendorResponse
