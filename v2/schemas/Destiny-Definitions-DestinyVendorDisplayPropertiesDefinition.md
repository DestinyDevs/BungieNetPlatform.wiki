<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
largeIcon | string | 
subtitle | string | 
requirementsDisplay | [[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]][] | Vendors, in addition to expected display property data, may also show<br/>some "common requirements" as statically defined definition data.  This might be when<br/>a vendor accepts a single type of currency, or when the currency is unique to the vendor<br/>and the designers wanted to show that currency when you interact with the vendor.
description | string | 
name | string | 
icon | string | Note that "icon" is sometimes misleading, and should be interpreted in the context of the entity.<br/>For instance, in Destiny 1 the DestinyRecordBookDefinition's icon was a big picture of a book.<br/><br/>But usually, it will be a small square image that you can use as... well, an icon.
hasIcon | boolean | 

## Example
```javascript
{
    // Type: string
    "largeIcon": "",
    // Type: string
    "subtitle": "",
    // Type: [[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]][]
    "requirementsDisplay": [
       // Type: [[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]]
        {
            // Type: string
            "icon": "",
            // Type: string
            "name": "",
            // Type: string
            "source": "",
            // Type: string
            "type": ""
        }
    ],
    // Type: string
    "description": "",
    // Type: string
    "name": "",
    // Type: string
    "icon": "",
    // Type: boolean
    "hasIcon": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition.html#schema_Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition
