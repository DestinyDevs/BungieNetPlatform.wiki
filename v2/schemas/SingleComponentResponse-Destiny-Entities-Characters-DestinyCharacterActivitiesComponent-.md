<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterActivitiesComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterActivitiesComponent]
    "data": {
        // Type: string:date-time
        "dateActivityStarted": "",
        // Type: [#/components/schemas/Destiny.DestinyActivity][]
        "availableActivities": [
           // Type: [#/components/schemas/Destiny.DestinyActivity]
            {
                // Type: integer:uint32
                "activityHash": 0,
                // Type: boolean
                "isNew": false,
                // Type: boolean
                "canLead": false,
                // Type: boolean
                "canJoin": false,
                // Type: boolean
                "isCompleted": false,
                // Type: boolean
                "isVisible": false,
                // Type: integer:int32:nullable
                "displayLevel": 0,
                // Type: integer:int32:nullable
                "recommendedLight": 0,
                // Type: [#/components/schemas/Destiny.DestinyActivityDifficultyTier]
                "difficultyTier": 0
            }
        ],
        // Type: integer:uint32
        "currentActivityHash": 0,
        // Type: integer:uint32
        "currentActivityModeHash": 0,
        // Type: integer:uint32
        "lastCompletedStoryHash": 0
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-
