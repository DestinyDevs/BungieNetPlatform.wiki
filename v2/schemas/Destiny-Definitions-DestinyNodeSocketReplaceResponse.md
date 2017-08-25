<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This is a bit of an odd duck.  Apparently, if talent nodes steps have this data, the game will go through on
step activation and alter the first Socket it finds on the item that has a type matching the given
socket type, inserting the indicated plug item.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
socketTypeHash | integer:uint32 | The hash identifier of the socket type to find amidst the item's sockets (the item to which this<br/>talent grid is attached).  See DestinyInventoryItemDefinition.sockets.socketEntries to find<br/>the socket type of sockets on the item in question.
plugItemHash | integer:uint32 | The hash identifier of the plug item that will be inserted into the socket found.

## Example
```javascript
{
    // Type: integer:uint32
    "socketTypeHash": 0,
    // Type: integer:uint32
    "plugItemHash": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyNodeSocketReplaceResponse.html#schema_Destiny-Definitions-DestinyNodeSocketReplaceResponse
