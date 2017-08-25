<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
An artificial construct provided by Bungie.Net, where we attempt to group talent nodes
by functionality.

This is a single set of references to Talent Nodes that share a common
trait or purpose.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
identifier | string | Mostly just for debug purposes, but if you find it useful you can have it.<br/>This is BNet's manually created identifier for this category.
isLoreDriven | boolean | If true, we found the localized content in a related DestinyLoreDefinition<br/>instead of local BNet localization files.  This is mostly for ease of my own future investigations.
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | Will contain at least the "name", which will be the title of the category.<br/>We will likely not have description and an icon yet, but I'm going to keep my options<br/>open.
nodeHashes | integer:uint32[] | The set of all hash identifiers for Talent Nodes (DestinyTalentNodeDefinition)<br/>in this Talent Grid that are part of this Category.

## Example
```javascript
{
    // Type: string
    "identifier": "",
    // Type: boolean
    "isLoreDriven": false,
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
    // Type: integer:uint32[]
    "nodeHashes": [
       // Type: integer:uint32
        0
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyTalentNodeCategory.html#schema_Destiny-Definitions-DestinyTalentNodeCategory
