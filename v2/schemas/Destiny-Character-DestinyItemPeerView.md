<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Bare minimum summary information for an item, for the sake of 3D rendering the item.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
itemHash | integer:uint32 | The hash identifier of the item in question.  Use it to look up the DestinyInventoryItemDefinition of the item<br/>for static rendering data.
dyes | [#/components/schemas/Destiny.DyeReference][] | The list of dyes that have been applied to this item.

## Example
```javascript
{
    // Type: integer:uint32
    "itemHash": 0,
    // Type: [#/components/schemas/Destiny.DyeReference][]
    "dyes": [
       // Type: [#/components/schemas/Destiny.DyeReference]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Character-DestinyItemPeerView.html#schema_Destiny-Character-DestinyItemPeerView
