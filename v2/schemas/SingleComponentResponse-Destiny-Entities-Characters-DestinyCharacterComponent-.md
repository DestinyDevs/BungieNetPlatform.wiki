<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterComponent]
    "data": {
        // Type: integer:int64
        "membershipId": 0,
        // Type: [#/components/schemas/BungieMembershipType]
        "membershipType": 0,
        // Type: integer:int64
        "characterId": 0,
        // Type: string:date-time
        "dateLastPlayed": "",
        // Type: integer:int64
        "minutesPlayedThisSession": 0,
        // Type: integer:int64
        "minutesPlayedTotal": 0,
        // Type: integer:int32
        "light": 0,
        // Type: Dictionary<integer:uint32,integer:int32>
        "stats": {},
        // Type: integer:uint32
        "raceHash": 0,
        // Type: integer:uint32
        "genderHash": 0,
        // Type: integer:uint32
        "classHash": 0,
        // Type: [#/components/schemas/Destiny.DestinyRace]
        "raceType": 0,
        // Type: [#/components/schemas/Destiny.DestinyClass]
        "classType": 0,
        // Type: [#/components/schemas/Destiny.DestinyGender]
        "genderType": 0,
        // Type: string
        "emblemPath": "",
        // Type: string
        "emblemBackgroundPath": "",
        // Type: integer:uint32
        "emblemHash": 0,
        // Type: [#/components/schemas/Destiny.DestinyProgression]
        "levelProgression": {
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
        },
        // Type: integer:int32
        "baseCharacterLevel": 0,
        // Type: number:float
        "percentToNextLevel": 0
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterComponent-
