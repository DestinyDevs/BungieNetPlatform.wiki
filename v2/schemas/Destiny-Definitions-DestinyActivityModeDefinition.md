<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [#/components/schemas/Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition] | 
pgcrImage | string | 
modeType | [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType] | 
activityModeCategory | [#/components/schemas/Destiny.DestinyActivityModeCategory] | 
parentHashes | integer:uint32[] | 
friendlyName | string | 
activityModeMappings | Dictionary<integer:uint32,[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType]> | 
display | boolean | If FALSE, we want to ignore this type when we're showing activity modes in BNet UI.  It will still be returned in case<br/>3rd parties want to use it for any purpose.
order | integer:int32 | The relative ordering of activity modes.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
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
    // Type: string
    "pgcrImage": "",
    // Type: [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType]
    "modeType": 0,
    // Type: [#/components/schemas/Destiny.DestinyActivityModeCategory]
    "activityModeCategory": 0,
    // Type: integer:uint32[]
    "parentHashes": [
       // Type: integer:uint32
        0
    ],
    // Type: string
    "friendlyName": "",
    // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType]>
    "activityModeMappings": {},
    // Type: boolean
    "display": false,
    // Type: integer:int32
    "order": 0,
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyActivityModeDefinition.html#schema_Destiny-Definitions-DestinyActivityModeDefinition
