<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gender is a social construct, and as such we have definitions for Genders.  Right now there happens
to only be two, but we'll see what the future holds.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
genderType | [[Destiny.DestinyGender|Destiny-DestinyGender]] | This is a quick reference enumeration for all of the currently defined Genders.  We use the enumeration<br/>for quicker lookups in related data, like DestinyClassDefinition.genderedClassNames.
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[Destiny.DestinyGender|Destiny-DestinyGender]]
    "genderType": 0,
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
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyGenderDefinition.html#schema_Destiny-Definitions-DestinyGenderDefinition
