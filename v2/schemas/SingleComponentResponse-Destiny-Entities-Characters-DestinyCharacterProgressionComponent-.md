<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Characters.DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Characters.DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]]
    "data": {
        // Type: Dictionary<integer:uint32,[[Destiny.DestinyProgression|Destiny-DestinyProgression]]>
        "progressions": {},
        // Type: Dictionary<integer:uint32,[[Destiny.Progression.DestinyFactionProgression|Destiny-Progression-DestinyFactionProgression]]>
        "factions": {},
        // Type: Dictionary<integer:uint32,[[Destiny.Milestones.DestinyMilestone|Destiny-Milestones-DestinyMilestone]]>
        "milestones": {},
        // Type: [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]][]
        "quests": [
           // Type: [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]]
            {
                // Type: integer:uint32
                "questHash": 0,
                // Type: integer:uint32
                "stepHash": 0,
                // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]
                "stepObjectives": [
                   // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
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
        // Type: Dictionary<integer:uint32,[[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]>
        "uninstancedItemObjectives": {}
    },
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-
