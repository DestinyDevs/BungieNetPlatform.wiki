<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]
    "data": {
        // Type: [[Destiny.DamageType|Destiny-DamageType]]
        "damageType": 0,
        // Type: integer:uint32:nullable
        "damageTypeHash": 0,
        // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
        "primaryStat": {
            // Type: integer:uint32
            "statHash": 0,
            // Type: integer:int32
            "value": 0,
            // Type: integer:int32
            "maximumValue": 0
        },
        // Type: integer:int32
        "itemLevel": 0,
        // Type: integer:int32
        "quality": 0,
        // Type: boolean
        "isEquipped": false,
        // Type: boolean
        "canEquip": false,
        // Type: integer:int32
        "equipRequiredLevel": 0,
        // Type: integer:uint32[]
        "unlockHashesRequiredToEquip": [
           // Type: integer:uint32
            0
        ],
        // Type: [[Destiny.EquipFailureReason|Destiny-EquipFailureReason]]
        "cannotEquipReason": 0
    },
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-
