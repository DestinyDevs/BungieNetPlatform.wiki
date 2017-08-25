<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents a heuristically-determined "item source" according to Bungie.net.
These item sources are non-canonical: we apply a combination of special configuration
and often-fragile heuristics to attempt to discern whether an item should be part of a given
"source," but we have known cases of false positives and negatives due to our imperfect heuristics.

Still, they provide a decent approximation for people trying to figure out how an item can be obtained.
DestinyInventoryItemDefinition refers to sources in the sourceDatas.sourceHashes property for all sources
we determined the item could spawn from.

An example in Destiny 1 of a Source would be "Nightfall".  If an item has the "Nightfall" source associated
with it, it's extremely likely that you can earn that item while playing Nightfall, either during play
or as an after-completion reward.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 
category | [[Destiny.Definitions.DestinyRewardSourceCategory|Destiny-Definitions-DestinyRewardSourceCategory]] | Sources are grouped into categories: common ways that items are provided.<br/>I hope to see this expand in Destiny 2 once we have time to generate accurate <br/>reward source data.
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
    // Type: [[Destiny.Definitions.DestinyRewardSourceCategory|Destiny-Definitions-DestinyRewardSourceCategory]]
    "category": 0,
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyRewardSourceDefinition.html#schema_Destiny-Definitions-DestinyRewardSourceDefinition
