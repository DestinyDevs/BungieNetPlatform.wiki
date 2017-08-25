<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This Block defines the rendering data associated with the item, if any.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
weaponPatternIdentifier | string | 
weaponPatternHash | integer:uint32 | 
defaultDyes | [[Destiny.DyeReference|Destiny-DyeReference]][] | 
lockedDyes | [[Destiny.DyeReference|Destiny-DyeReference]][] | 
customDyes | [[Destiny.DyeReference|Destiny-DyeReference]][] | 
arrangements | [[Destiny.Definitions.DestinyGearArtArrangementReference|Destiny-Definitions-DestinyGearArtArrangementReference]][] | 
hasGeometry | boolean | 

## Example
```javascript
{
    // Type: string
    "weaponPatternIdentifier": "",
    // Type: integer:uint32
    "weaponPatternHash": 0,
    // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
    "defaultDyes": [
       // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
    "lockedDyes": [
       // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
    "customDyes": [
       // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
        {
            // Type: integer:uint32
            "channelHash": 0,
            // Type: integer:uint32
            "dyeHash": 0
        }
    ],
    // Type: [[Destiny.Definitions.DestinyGearArtArrangementReference|Destiny-Definitions-DestinyGearArtArrangementReference]][]
    "arrangements": [
       // Type: [[Destiny.Definitions.DestinyGearArtArrangementReference|Destiny-Definitions-DestinyGearArtArrangementReference]]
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
