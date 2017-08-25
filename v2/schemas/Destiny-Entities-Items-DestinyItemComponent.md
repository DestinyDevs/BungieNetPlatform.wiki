<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The base item component, filled with properties that are generally useful to know in any item request or that
don't feel worthwhile to put in their own component.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
itemHash | integer:uint32 | The identifier for the item's definition, which is where most of the useful static information for the item<br/>can be found.
itemInstanceId | integer:int64:nullable | If the item is instanced, it will have an instance ID.  Lack of an instance ID implies<br/>that the item has no distinct local qualities aside from stack size.
quantity | integer:int32 | The quantity of the item in this stack.  Note that Instanced items cannot stack.<br/>If an instanced item, this value will always be 1 (as the stack has exactly one item in it)
bindStatus | [[Destiny.ItemBindStatus|Destiny-ItemBindStatus]] | If the item is bound to a location, it will be specified in this enum.
location | [[Destiny.ItemLocation|Destiny-ItemLocation]] | An easy reference for where the item is located.  Redundant if you got the item<br/>from an Inventory, but useful when making detail calls on specific items.
bucketHash | integer:uint32 | The hash identifier for the specific inventory bucket in which the item is located.
transferStatus | [[Destiny.TransferStatuses|Destiny-TransferStatuses]] | If there is a known error state that would cause this item to not be transferable, this Flags enum will<br/>indicate all of those error states.  Otherwise, it will be 0 (CanTransfer).
lockable | boolean | If the item can be locked, this will indicate that state.
state | [[Destiny.ItemState|Destiny-ItemState]] | A flags enumeration indicating the states of the item: whether it's tracked or locked for example.

## Example
```javascript
{
    // Type: integer:uint32
    "itemHash": 0,
    // Type: integer:int64:nullable
    "itemInstanceId": 0,
    // Type: integer:int32
    "quantity": 0,
    // Type: [[Destiny.ItemBindStatus|Destiny-ItemBindStatus]]
    "bindStatus": 0,
    // Type: [[Destiny.ItemLocation|Destiny-ItemLocation]]
    "location": 0,
    // Type: integer:uint32
    "bucketHash": 0,
    // Type: [[Destiny.TransferStatuses|Destiny-TransferStatuses]]
    "transferStatus": 0,
    // Type: boolean
    "lockable": false,
    // Type: [[Destiny.ItemState|Destiny-ItemState]]
    "state": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Entities-Items-DestinyItemComponent.html#schema_Destiny-Entities-Items-DestinyItemComponent
