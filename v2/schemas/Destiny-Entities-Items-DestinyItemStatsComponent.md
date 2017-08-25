<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
If you want the stats on an item's instanced data, get this component.

These are stats like Attack, Defense etc... and *not* historical stats.

Note that some stats have additional computation in-game at runtime - for instance, 
Magazine Size - and thus these stats might not be 100% accurate compared to what you see
in-game for some stats.  I know, it sucks.  I hate it too.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
stats | Dictionary<integer:uint32,[[Destiny.DestinyStat|Destiny-DestinyStat]]> | If the item has stats that it provides (damage, defense, etc...), it will be given here.

## Example
```javascript
{
    // Type: Dictionary<integer:uint32,[[Destiny.DestinyStat|Destiny-DestinyStat]]>
    "stats": {}
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Entities-Items-DestinyItemStatsComponent.html#schema_Destiny-Entities-Items-DestinyItemStatsComponent
