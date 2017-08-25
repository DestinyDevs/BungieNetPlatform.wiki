<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
If defined, the item has at least one socket.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
detail | string | This was supposed to be a string that would give per-item details about sockets.<br/>In practice, it turns out that all this ever has is the localized word "details".<br/>... that's lame, but perhaps it will become something cool in the future.
socketEntries | [[Destiny.Definitions.DestinyItemSocketEntryDefinition|Destiny-Definitions-DestinyItemSocketEntryDefinition]][] | Each socket on an item is defined here.  Check inside for more info.
socketCategories | [[Destiny.Definitions.DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]][] | A convenience property, that refers to the sockets in the "sockets" property, pre-grouped<br/>by category and ordered in the manner that they should be grouped in the UI.<br/>You could form this yourself with the existing data, but why would you want to?  Enjoy life man.

## Example
```javascript
{
    // Type: string
    "detail": "",
    // Type: [[Destiny.Definitions.DestinyItemSocketEntryDefinition|Destiny-Definitions-DestinyItemSocketEntryDefinition]][]
    "socketEntries": [
       // Type: [[Destiny.Definitions.DestinyItemSocketEntryDefinition|Destiny-Definitions-DestinyItemSocketEntryDefinition]]
        {
            // Type: integer:uint32
            "socketTypeHash": 0,
            // Type: integer:uint32
            "singleInitialItemHash": 0,
            // Type: [[Destiny.Definitions.DestinyItemSocketEntryPlugItemDefinition|Destiny-Definitions-DestinyItemSocketEntryPlugItemDefinition]][]
            "reusablePlugItems": [
               // Type: [[Destiny.Definitions.DestinyItemSocketEntryPlugItemDefinition|Destiny-Definitions-DestinyItemSocketEntryPlugItemDefinition]]
                {
                    // Type: integer:uint32
                    "plugItemHash": 0
                }
            ]
        }
    ],
    // Type: [[Destiny.Definitions.DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]][]
    "socketCategories": [
       // Type: [[Destiny.Definitions.DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]]
        {
            // Type: integer:uint32
            "socketCategoryHash": 0,
            // Type: integer:int32[]
            "socketIndexes": [
               // Type: integer:int32
                0
            ]
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemSocketBlockDefinition.html#schema_Destiny-Definitions-DestinyItemSocketBlockDefinition
