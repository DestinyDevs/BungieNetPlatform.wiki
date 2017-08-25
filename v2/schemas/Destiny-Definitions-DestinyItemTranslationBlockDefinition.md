<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This Block defines the rendering data associated with the item, if any.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
weaponPatternIdentifier | string | 
weaponPatternHash | integer:uint32 | 
defaultDyes | [#/components/schemas/Destiny.DyeReference][] | 
lockedDyes | [#/components/schemas/Destiny.DyeReference][] | 
customDyes | [#/components/schemas/Destiny.DyeReference][] | 
arrangements | [#/components/schemas/Destiny.Definitions.DestinyGearArtArrangementReference][] | 
hasGeometry | boolean | 

## Example
```javascript
{
    // Type: string
    "weaponPatternIdentifier": "",
    // Type: integer:uint32
    "weaponPatternHash": 0,
    // Type: [#/components/schemas/Destiny.DyeReference][]
    "defaultDyes": [
       // Type: [#/components/schemas/Destiny.DyeReference]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [#/components/schemas/Destiny.DyeReference][]
    "lockedDyes": [
       // Type: [#/components/schemas/Destiny.DyeReference]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [#/components/schemas/Destiny.DyeReference][]
    "customDyes": [
       // Type: [#/components/schemas/Destiny.DyeReference]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [#/components/schemas/Destiny.Definitions.DestinyGearArtArrangementReference][]
    "arrangements": [
       // Type: [#/components/schemas/Destiny.Definitions.DestinyGearArtArrangementReference]
        {
            // Type: integer:uint32
            "classHash": 0,
            // Type: integer:uint32
            "artArrangementHash": 0
        }
    ],
    // Type: boolean
    "hasGeometry": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemTranslationBlockDefinition.html#schema_Destiny-Definitions-DestinyItemTranslationBlockDefinition
