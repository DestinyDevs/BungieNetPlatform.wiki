<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-
