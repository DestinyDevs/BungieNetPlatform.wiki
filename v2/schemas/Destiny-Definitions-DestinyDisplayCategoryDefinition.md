<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Display Categories are different from "categories" in that these are specifically for visual grouping
and display of categories in Vendor UI.  The "categories" structure is for validation of the contained
items, and can be categorized entirely separately from "Display Categories", there need be and often will be
no meaningful relationship between the two.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
identifier | string | A string identifier for the display category.
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 

## Example
```javascript
{
    // Type: string
    "identifier": "",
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
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyDisplayCategoryDefinition.html#schema_Destiny-Definitions-DestinyDisplayCategoryDefinition
