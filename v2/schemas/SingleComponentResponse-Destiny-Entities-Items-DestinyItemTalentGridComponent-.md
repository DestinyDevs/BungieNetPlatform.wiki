<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]
    "data": {
        // Type: integer:uint32
        "talentGridHash": 0,
        // Type: [[Destiny.DestinyTalentNode|Destiny-DestinyTalentNode]][]
        "nodes": [
           // Type: [[Destiny.DestinyTalentNode|Destiny-DestinyTalentNode]]
            {
                // Type: integer:int32
                "nodeIndex": 0,
                // Type: integer:uint32
                "nodeHash": 0,
                // Type: [[Destiny.DestinyTalentNodeState|Destiny-DestinyTalentNodeState]]
                "state": 0,
                // Type: boolean
                "isActivated": false,
                // Type: integer:int32
                "stepIndex": 0,
                // Type: [[Destiny.Definitions.DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]][]
                "materialsToUpgrade": [
                   // Type: [[Destiny.Definitions.DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]]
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
                // Type: [[Destiny.DestinyTalentNodeStatBlock|Destiny-DestinyTalentNodeStatBlock]]
                "nodeStatsBlock": {
                    // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]][]
                    "currentStepStats": [
                       // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
                        {
                            // Type: integer:uint32
                            "statHash": 0,
                            // Type: integer:int32
                            "value": 0,
                            // Type: integer:int32
                            "maximumValue": 0
                        }
                    ],
                    // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]][]
                    "nextStepStats": [
                       // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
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
        // Type: [[Destiny.DestinyProgression|Destiny-DestinyProgression]]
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
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-
