<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]
    "data": {
        // Type: integer:uint32
        "talentGridHash": 0,
        // Type: [#/components/schemas/Destiny.DestinyTalentNode][]
        "nodes": [
           // Type: [#/components/schemas/Destiny.DestinyTalentNode]
            {
                // Type: integer:int32
                "nodeIndex": 0,
                // Type: integer:uint32
                "nodeHash": 0,
                // Type: [#/components/schemas/Destiny.DestinyTalentNodeState]
                "state": 0,
                // Type: boolean
                "isActivated": false,
                // Type: integer:int32
                "stepIndex": 0,
                // Type: [#/components/schemas/Destiny.Definitions.DestinyMaterialRequirement][]
                "materialsToUpgrade": [
                   // Type: [#/components/schemas/Destiny.Definitions.DestinyMaterialRequirement]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: boolean
                        "deleteOnAction": false,
                        // Type: integer:int32
                        "count": 0,
                        // Type: boolean
                        "omitFromRequirements": false
                    }
                ],
                // Type: integer:int32
                "activationGridLevel": 0,
                // Type: number:float
                "progressPercent": 0,
                // Type: boolean
                "hidden": false,
                // Type: [#/components/schemas/Destiny.DestinyTalentNodeStatBlock]
                "nodeStatsBlock": {
                    // Type: [#/components/schemas/Destiny.DestinyStat][]
                    "currentStepStats": [
                       // Type: [#/components/schemas/Destiny.DestinyStat]
                        {
                            // Type: integer:uint32
                            "statHash": 0,
                            // Type: integer:int32
                            "value": 0,
                            // Type: integer:int32
                            "maximumValue": 0
                        }
                    ],
                    // Type: [#/components/schemas/Destiny.DestinyStat][]
                    "nextStepStats": [
                       // Type: [#/components/schemas/Destiny.DestinyStat]
                        {
                            // Type: integer:uint32
                            "statHash": 0,
                            // Type: integer:int32
                            "value": 0,
                            // Type: integer:int32
                            "maximumValue": 0
                        }
                    ]
                }
            }
        ],
        // Type: boolean
        "isGridComplete": false,
        // Type: [#/components/schemas/Destiny.DestinyProgression]
        "gridProgression": {
            // Type: integer:uint32
            "progressionHash": 0,
            // Type: integer:int32
            "dailyProgress": 0,
            // Type: integer:int32
            "dailyLimit": 0,
            // Type: integer:int32
            "weeklyProgress": 0,
            // Type: integer:int32
            "weeklyLimit": 0,
            // Type: integer:int32
            "currentProgress": 0,
            // Type: integer:int32
            "level": 0,
            // Type: integer:int32
            "levelCap": 0,
            // Type: integer:int32
            "stepIndex": 0,
            // Type: integer:int32
            "progressToNextLevel": 0,
            // Type: integer:int32
            "nextLevelAt": 0
        }
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-
