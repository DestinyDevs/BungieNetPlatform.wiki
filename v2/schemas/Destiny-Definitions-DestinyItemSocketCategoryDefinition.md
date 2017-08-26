<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Sockets are grouped into categories in the UI.  These define which category
and which sockets are under that category.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
socketCategoryHash | [[DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]]:integer:uint32 | The hash for the Socket Category: a quick way to go get the header display information for the category.<br/>Use it to look up DestinyItemSocketCategoryDefinition info.
socketIndexes | integer:int32[] | Use these indexes to look up the sockets in the "sockets.socketEntries" property on the item definition.<br/>These are the indexes under the category, in game-rendered order.

## Example
```javascript
{
    // Type: [[DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]]:integer:uint32
    "socketCategoryHash": 0,
    // Type: integer:int32[]
    "socketIndexes": [
       // Type: integer:int32
        0
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemSocketCategoryDefinition.html#schema_Destiny-Definitions-DestinyItemSocketCategoryDefinition
