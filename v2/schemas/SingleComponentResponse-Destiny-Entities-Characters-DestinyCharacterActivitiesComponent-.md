<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Characters.DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Characters.DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]]
    "data": {
        // Type: string:date-time
        "dateActivityStarted": "",
        // Type: [[Destiny.DestinyActivity|Destiny-DestinyActivity]][]
        "availableActivities": [
           // Type: [[Destiny.DestinyActivity|Destiny-DestinyActivity]]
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
                // Type: [[Destiny.DestinyActivityDifficultyTier|Destiny-DestinyActivityDifficultyTier]]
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
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-
