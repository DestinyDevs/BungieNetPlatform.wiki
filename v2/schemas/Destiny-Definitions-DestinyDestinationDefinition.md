<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
On to one of the more confusing subjects of the API.  What is a Destination, and what
is the relationship between it, Activities, Locations, and Places?

A "Destination" is a specific region/city/area of a larger "Place".
For instance, a Place might be Earth where a Destination might be Bellevue, Washington.
(Please, pick a more interesting destination if you come to visit Earth).

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 
placeHash | [[DestinyPlaceDefinition|Destiny-Definitions-DestinyPlaceDefinition]]:integer:uint32 | The place that "owns" this Destination.  Use this hash to look up the DestinyPlaceDefinition.
defaultFreeroamActivityHash | [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32 | If this Destination has a default Free-Roam activity, this is the hash for that Activity.<br/>Use it to look up the DestinyActivityDefintion.
activityGraphEntries | [[DestinyActivityGraphListEntryDefinition|Destiny-Definitions-DestinyActivityGraphListEntryDefinition]][] | If the Destination has default Activity Graphs (i.e. "Map") that should be shown<br/>in the director, this is the list of those Graphs.  At most, only one should be active<br/>at any given time for a Destination: these would represent, for example, different<br/>variants on a Map if the Destination is changing on a macro level based on game state.
bubbleSettings | [[DestinyDestinationBubbleSettingDefinition|Destiny-Definitions-DestinyDestinationBubbleSettingDefinition]][] | A Destination may have many "Bubbles" zones with human readable properties.<br/><br/>We don't get as much info as I'd like about them - I'd love to return info like <br/>where on the map they are located - but at least this gives you the name of those bubbles.<br/>bubbleSettings and bubbles both have the identical number of entries, and you should<br/>match up their indexes to provide matching bubble and bubbleSettings data.
bubbles | [[DestinyBubbleDefinition|Destiny-Definitions-DestinyBubbleDefinition]][] | This provides the unique identifiers for every bubble in the destination<br/>(only guaranteed unique within the destination), and any intrinsic properties of the bubble.<br/><br/>bubbleSettings and bubbles both have the identical number of entries, and you should<br/>match up their indexes to provide matching bubble and bubbleSettings data.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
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
    // Type: [[DestinyPlaceDefinition|Destiny-Definitions-DestinyPlaceDefinition]]:integer:uint32
    "placeHash": 0,
    // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32
    "defaultFreeroamActivityHash": 0,
    // Type: [[DestinyActivityGraphListEntryDefinition|Destiny-Definitions-DestinyActivityGraphListEntryDefinition]][]
    "activityGraphEntries": [
       // Type: [[DestinyActivityGraphListEntryDefinition|Destiny-Definitions-DestinyActivityGraphListEntryDefinition]]
        {
            // Type: [[DestinyActivityGraphDefinition|Destiny-Definitions-Director-DestinyActivityGraphDefinition]]:integer:uint32
            "activityGraphHash": 0
        }
    ],
    // Type: [[DestinyDestinationBubbleSettingDefinition|Destiny-Definitions-DestinyDestinationBubbleSettingDefinition]][]
    "bubbleSettings": [
       // Type: [[DestinyDestinationBubbleSettingDefinition|Destiny-Definitions-DestinyDestinationBubbleSettingDefinition]]
        {
            // Type: [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
            "displayProperties": {
                // Type: string
                "description": "",
                // Type: string
                "name": "",
                // Type: string
                "icon": "",
                // Type: boolean
                "hasIcon": false
            }
        }
    ],
    // Type: [[DestinyBubbleDefinition|Destiny-Definitions-DestinyBubbleDefinition]][]
    "bubbles": [
       // Type: [[DestinyBubbleDefinition|Destiny-Definitions-DestinyBubbleDefinition]]
        {
            // Type: integer:uint32
            "hash": 0
        }
    ],
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyDestinationDefinition.html#schema_Destiny-Definitions-DestinyDestinationDefinition
