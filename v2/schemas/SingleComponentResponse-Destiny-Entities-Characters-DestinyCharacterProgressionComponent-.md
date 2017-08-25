<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterProgressionComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterProgressionComponent]
    "data": {
        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyProgression]>
        "progressions": {},
        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Progression.DestinyFactionProgression]>
        "factions": {},
        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Milestones.DestinyMilestone]>
        "milestones": {},
        // Type: [#/components/schemas/Destiny.Quests.DestinyQuestStatus][]
        "quests": [
           // Type: [#/components/schemas/Destiny.Quests.DestinyQuestStatus]
            {
                // Type: integer:uint32
                "questHash": 0,
                // Type: integer:uint32
                "stepHash": 0,
                // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]
                "stepObjectives": [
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
                ],
                // Type: boolean
                "tracked": false,
                // Type: integer:int64
                "itemInstanceId": 0,
                // Type: boolean
                "completed": false,
                // Type: boolean
                "redeemed": false,
                // Type: boolean
                "started": false,
                // Type: integer:uint32:nullable
                "vendorHash": 0
            }
        ],
        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]>
        "uninstancedItemObjectives": {}
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-
