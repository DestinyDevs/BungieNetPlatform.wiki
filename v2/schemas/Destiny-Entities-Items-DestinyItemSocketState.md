<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The status of a given item's socket.  (which plug is inserted, if any: whether it is enabled, what "reusable"
plugs can be inserted, etc...)

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
plugHash | [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32:nullable | The currently active plug, if any.<br/><br/>Note that, because all plugs are statically defined, its effect on stats and perks can be<br/>statically determined using the plug item's definition.  The stats and perks can be taken at face<br/>value on the plug item as the stats and perks it will provide to the user/item.
isEnabled | boolean | Even if a plug is inserted, it doesn't mean it's enabled.<br/><br/>This flag indicates whether the plug is active and providing its benefits.
enableFailIndexes | integer:int32[] | If a plug is inserted but not enabled, this will be populated with indexes into the plug item definition's plug.enabledRules<br/>property, so that you can show the reasons why it is not enabled.
reusablePlugHashes | [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32[] | If the item supports reusable plugs, this is the list of plug item hashes that are currently<br/>allowed to be used for this socket.  (sometimes restrictions may cause reusable plugs defined <br/>on the item definition to not be valid, so you should trust the instanced reusablePlugHashes list<br/>rather than the definition's list)<br/><br/>A Reusable Plug is a plug that you can *always* insert into this socket, regardless of whether or not<br/>you have the plug in your inventory.  In practice, a socket will *either* have reusable plugs *or*<br/>it will allow for plugs in your inventory to be inserted.  See DestinyInventoryItemDefinition.socket<br/>for more info.

## Example
```javascript
{
    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32:nullable
    "plugHash": 0,
    // Type: boolean
    "isEnabled": false,
    // Type: integer:int32[]
    "enableFailIndexes": [
       // Type: integer:int32
        0
    ],
    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32[]
    "reusablePlugHashes": [
       // Type: integer:uint32
        0
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Entities-Items-DestinyItemSocketState.html#schema_Destiny-Entities-Items-DestinyItemSocketState
