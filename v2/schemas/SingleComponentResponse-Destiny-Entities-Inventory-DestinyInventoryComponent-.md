<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-
