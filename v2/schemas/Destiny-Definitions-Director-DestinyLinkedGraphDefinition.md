<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This describes links between the current graph and others, as well as when that link is relevant.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
description | string | 
name | string | 
unlockExpression | [#/components/schemas/Destiny.Definitions.DestinyUnlockExpressionDefinition] | 
linkedGraphId | integer:uint32 | 
linkedGraphs | [#/components/schemas/Destiny.Definitions.Director.DestinyLinkedGraphEntryDefinition][] | 
overview | string | 

## Example
```javascript
{
    // Type: string
    "description": "",
    // Type: string
    "name": "",
    // Type: [#/components/schemas/Destiny.Definitions.DestinyUnlockExpressionDefinition]
    "unlockExpression": {
        // Type: [#/components/schemas/Destiny.DestinyGatingScope]
        "scope": 0
    },
    // Type: integer:uint32
    "linkedGraphId": 0,
    // Type: [#/components/schemas/Destiny.Definitions.Director.DestinyLinkedGraphEntryDefinition][]
    "linkedGraphs": [
       // Type: [#/components/schemas/Destiny.Definitions.Director.DestinyLinkedGraphEntryDefinition]
        {
            // Type: integer:uint32
            "activityGraphHash": 0
        }
    ],
    // Type: string
    "overview": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-Director-DestinyLinkedGraphDefinition.html#schema_Destiny-Definitions-Director-DestinyLinkedGraphDefinition
