<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The definition for an "inventory flyout": a UI screen where we show you
part of an otherwise hidden vendor inventory: like the Vault inventory buckets.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
lockedDescription | string | If the flyout is locked, this is the reason why.
displayProperties | [#/components/schemas/Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition] | The title and other common properties of the flyout.
buckets | [#/components/schemas/Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition][] | A list of inventory buckets and other metadata to show on the screen.
flyoutId | integer:uint32 | An identifier for the flyout, in case anything else needs to refer to them.
suppressNewness | boolean | If this is true, don't show any of the glistening "this is a new item" UI elements, like we show on the inventory items<br/>themselves in in-game UI.

## Example
```javascript
{
    // Type: string
    "lockedDescription": "",
    // Type: [#/components/schemas/Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition]
    "displayProperties": {
        // Type: string
        "description": "",
        // Type: string
        "name": "",
        // Type: string
        "icon": "",
        // Type: boolean
        "hasIcon": false
    },
    // Type: [#/components/schemas/Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition][]
    "buckets": [
       // Type: [#/components/schemas/Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition]
        {
            // Type: boolean
            "collapsible": false,
            // Type: integer:uint32
            "inventoryBucketHash": 0,
            // Type: [#/components/schemas/Destiny.DestinyItemSortType]
            "sortItemsBy": 0
        }
    ],
    // Type: integer:uint32
    "flyoutId": 0,
    // Type: boolean
    "suppressNewness": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition.html#schema_Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition
