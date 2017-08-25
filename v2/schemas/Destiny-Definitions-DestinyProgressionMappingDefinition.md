<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Aggregations of multiple progressions.

These are used to apply rewards to multiple progressions
at once.  They can sometimes have human readable data as well, but only extremely sporadically.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | Infrequently defined in practice.  Defer to the individual progressions' display properties.
displayUnits | string | The localized unit of measurement for progression across the progressions defined in this<br/>mapping.  Unfortunately, this is very infrequently defined.  Defer to the individual<br/>progressions' display units.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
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
    // Type: string
    "displayUnits": "",
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyProgressionMappingDefinition.html#schema_Destiny-Definitions-DestinyProgressionMappingDefinition
