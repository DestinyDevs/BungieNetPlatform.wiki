<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This component returns anything that could be considered "Progression" on a user: data
where the user is gaining levels, reputation, completions, rewards, etc...

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
progressions | Dictionary<integer:uint32,[[Destiny.DestinyProgression|Destiny-DestinyProgression]]> | A Dictionary of all known progressions for the Character, keyed by the Progression's hash.<br/><br/>Not all progressions have user-facing data, but those who do will have that data contained in the DestinyProgressionDefinition.
factions | Dictionary<integer:uint32,[[Destiny.Progression.DestinyFactionProgression|Destiny-Progression-DestinyFactionProgression]]> | A dictionary of all known Factions, keyed by the Faction's hash.  It contains data about this character's<br/>status with the faction.
milestones | Dictionary<integer:uint32,[[Destiny.Milestones.DestinyMilestone|Destiny-Milestones-DestinyMilestone]]> | Milestones are related to the simple progressions shown in the game, but return additional and<br/>hopefully helpful information for users about the specifics of the Milestone's status.
quests | [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]][] | If the user has any active quests, the quests' statuses will be returned here.<br/><br/>Note that quests have been largely supplanted by Milestones, but that doesn't mean that<br/>they won't make a comeback independent of milestones at some point.
uninstancedItemObjectives | Dictionary<integer:uint32,[[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]> | Sometimes, you have items in your inventory that don't have instances, but still have<br/>Objective information.  This provides you that objective information for uninstanced<br/>items.  <br/><br/>This dictionary is keyed by the item's hash: which you can use to look up the<br/>name and description for the overall task(s) implied by the objective.<br/>The value is the list of objectives for this item, and their statuses.

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Entities-Characters-DestinyCharacterProgressionComponent.html#schema_Destiny-Entities-Characters-DestinyCharacterProgressionComponent
