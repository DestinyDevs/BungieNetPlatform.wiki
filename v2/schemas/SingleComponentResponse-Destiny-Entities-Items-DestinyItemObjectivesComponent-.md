<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]
    "data": {
        // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]
        "objectives": [
           // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress]
            {
                // Type: integer:uint32
                "objectiveHash": 0,
                // Type: integer:uint32:nullable
                "destinationHash": 0,
                // Type: integer:uint32:nullable
                "activityHash": 0,
                // Type: integer:int32:nullable
                "progress": 0,
                // Type: boolean
                "complete": false
            }
        ]
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-
