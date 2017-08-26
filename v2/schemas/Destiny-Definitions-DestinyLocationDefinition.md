<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
A "Location" is a sort of shortcut for referring to a specific
combination of Activity, Destination, Place, and even Bubble or NavPoint within
a space.

Most of this data isn't intrinsically useful to us, but Objectives refer to
locations, and through that we can at least infer the Activity, Destination, and Place
being referred to by the Objective.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
vendorHash | [[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]]:integer:uint32 | If the location has a Vendor on it, this is the hash identifier for that Vendor.<br/>Look them up with DestinyVendorDefinition.
locationReleases | [[DestinyLocationReleaseDefinition|Destiny-Definitions-DestinyLocationReleaseDefinition]][] | A Location may refer to different specific spots in the world based on the world's current state.<br/>This is a list of those potential spots, and the data we can use at runtime to determine<br/>which one of the spots is the currently valid one.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]]:integer:uint32
    "vendorHash": 0,
    // Type: [[DestinyLocationReleaseDefinition|Destiny-Definitions-DestinyLocationReleaseDefinition]][]
    "locationReleases": [
       // Type: [[DestinyLocationReleaseDefinition|Destiny-Definitions-DestinyLocationReleaseDefinition]]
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
            // Type: integer:uint32
            "spawnPoint": 0,
            // Type: [[DestinyDestinationDefinition|Destiny-Definitions-DestinyDestinationDefinition]]:integer:uint32
            "destinationHash": 0,
            // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32
            "activityHash": 0,
            // Type: integer:uint32
            "activityGraphHash": 0,
            // Type: integer:uint32
            "activityGraphNodeHash": 0,
            // Type: integer:uint32
            "activityBubbleName": 0,
            // Type: integer:uint32
            "activityPathBundle": 0,
            // Type: integer:uint32
            "activityPathDestination": 0,
            // Type: [[DestinyActivityNavPointType|Destiny-DestinyActivityNavPointType]]
            "navPointType": 0,
            // Type: integer:int32[]
            "worldPosition": [
               // Type: integer:int32
                0
            ]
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
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyLocationDefinition.html#schema_Destiny-Definitions-DestinyLocationDefinition
