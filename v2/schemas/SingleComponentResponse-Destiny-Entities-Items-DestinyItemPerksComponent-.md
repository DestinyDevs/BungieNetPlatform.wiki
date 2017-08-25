<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]
    "data": {
        // Type: [#/components/schemas/Destiny.Perks.DestinyPerkReference][]
        "perks": [
           // Type: [#/components/schemas/Destiny.Perks.DestinyPerkReference]
            {
                // Type: integer:uint32
                "perkHash": 0,
                // Type: string
                "iconPath": "",
                // Type: boolean
                "isActive": false,
                // Type: boolean
                "visible": false
            }
        ]
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-
