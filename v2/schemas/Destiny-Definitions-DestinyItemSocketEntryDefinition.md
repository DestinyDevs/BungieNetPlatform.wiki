<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The definition information for a specific socket on an item.
This will determine how the socket behaves in-game.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
socketTypeHash | integer:uint32 | All sockets have a type, and this is the hash identifier for this particular type.<br/>Use it to look up the DestinySocketTypeDefinition: read there for more information on<br/>how socket types affect the behavior of the socket.
singleInitialItemHash | integer:uint32 | If a valid hash, this is the hash identifier for the DestinyInventoryItemDefinition<br/>representing the Plug that will be initially inserted into the item on item creation.<br/>Otherwise, this Socket will either start without a plug inserted, or will have one randomly<br/>inserted.
reusablePlugItems | [[Destiny.Definitions.DestinyItemSocketEntryPlugItemDefinition|Destiny-Definitions-DestinyItemSocketEntryPlugItemDefinition]][] | This is a list of pre-determined plugs that can *always* be plugged into this socket, without<br/>the character having the plug in their inventory.<br/><br/>If this list is populated, you will not be allowed to plug an arbitrary item in the socket: you<br/>will only be able to choose from one of these reusable plugs.

## Example
```javascript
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

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemSocketEntryDefinition.html#schema_Destiny-Definitions-DestinyItemSocketEntryDefinition
