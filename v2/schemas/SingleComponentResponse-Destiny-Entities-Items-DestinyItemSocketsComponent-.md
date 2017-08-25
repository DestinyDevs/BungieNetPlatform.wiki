<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]
    "data": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketState][]
        "sockets": [
           // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketState]
            {
                // Type: integer:uint32:nullable
                "plugHash": 0,
                // Type: boolean
                "isEnabled": false,
                // Type: integer:int32[]
                "enableFailIndexes": [
                   // Type: integer:int32
                    0
                ],
                // Type: integer:uint32[]
                "reusablePlugHashes": [
                   // Type: integer:uint32
                    0
                ]
            }
        ]
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-
