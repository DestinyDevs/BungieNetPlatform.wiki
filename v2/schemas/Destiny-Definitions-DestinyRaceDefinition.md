<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
In Destiny, "Races" are really more like "Species".  Sort of.  I mean, are the Awoken a separate species from
humans?  I'm not sure.  But either way, they're defined here.  You'll see Exo, Awoken, and Human as examples
of these Species.  Players will choose one for their character.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 
raceType | [[Destiny.DestinyRace|Destiny-DestinyRace]] | An enumeration defining the existing, known Races/Species for player characters.  This value<br/>will be the enum value matching this definition.
genderedRaceNames | Dictionary<[[Destiny.DestinyGender|Destiny-DestinyGender]],string> | A localized string referring to the singular form of the Race's name when referred to in gendered form.<br/>Keyed by the DestinyGender.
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
    // Type: [[Destiny.DestinyRace|Destiny-DestinyRace]]
    "raceType": 0,
    // Type: Dictionary<[[Destiny.DestinyGender|Destiny-DestinyGender]],string>
    "genderedRaceNames": {},
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyRaceDefinition.html#schema_Destiny-Definitions-DestinyRaceDefinition
