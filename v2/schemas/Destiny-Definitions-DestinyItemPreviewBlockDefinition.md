<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Items like Sacks or Boxes can have items that it shows in-game when you view details
that represent the items you can obtain if you use or acquire the item.

This defines those categories, and gives some insights into that data's source.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
previewVendorHash | [[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]]:integer:uint32 | If the preview data is derived from a fake "Preview" Vendor, this will<br/>be the hash identifier for the DestinyVendorDefinition of that fake vendor.
previewActionString | string | If the preview has an associated action (like "Open"), this will be the localized<br/>string for that action.
derivedItemCategories | [[DestinyDerivedItemCategoryDefinition|Destiny-Definitions-Items-DestinyDerivedItemCategoryDefinition]][] | This is a list of the items being previewed, categorized in the same way as they are<br/>in the preview UI.

## Example
```javascript
{
    // Type: [[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]]:integer:uint32
    "previewVendorHash": 0,
    // Type: string
    "previewActionString": "",
    // Type: [[DestinyDerivedItemCategoryDefinition|Destiny-Definitions-Items-DestinyDerivedItemCategoryDefinition]][]
    "derivedItemCategories": [
       // Type: [[DestinyDerivedItemCategoryDefinition|Destiny-Definitions-Items-DestinyDerivedItemCategoryDefinition]]
        {
            // Type: string
            "categoryDescription": "",
            // Type: [[DestinyDerivedItemDefinition|Destiny-Definitions-Items-DestinyDerivedItemDefinition]][]
            "items": [
               // Type: [[DestinyDerivedItemDefinition|Destiny-Definitions-Items-DestinyDerivedItemDefinition]]
                {
                    // Type: integer:uint32:nullable
                    "itemHash": 0,
                    // Type: string
                    "itemName": "",
                    // Type: string
                    "itemDetail": "",
                    // Type: string
                    "itemDescription": "",
                    // Type: string
                    "iconPath": "",
                    // Type: integer:int32
                    "vendorItemIndex": 0
                }
            ]
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemPreviewBlockDefinition.html#schema_Destiny-Definitions-DestinyItemPreviewBlockDefinition
