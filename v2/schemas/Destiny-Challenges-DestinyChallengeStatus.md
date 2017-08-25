<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents the status and other related information for a challenge that is - or was - available
to a player.  

A challenge is a bonus objective, generally tacked onto Quests or Activities, that
provide additional variations on play.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
objective | [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]] | The progress - including completion status - of the active challenge.

## Example
```javascript
{
    // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
    "objective": {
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Challenges-DestinyChallengeStatus.html#schema_Destiny-Challenges-DestinyChallengeStatus
