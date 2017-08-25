<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategoriesComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorCategoriesComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorCategoriesComponent-
