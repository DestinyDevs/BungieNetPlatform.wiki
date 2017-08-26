<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Defines an "Objective".

An objective is a specific task you should accomplish in the game.  These are referred to by:

- Quest Steps (which are DestinyInventoryItemDefinition entities with Objectives)

- Challenges (which are Objectives defined on an DestinyActivityDefintion)

- Milestones (which refer to Objectives that are defined on both Quest Steps and Activities)

- Anything else that the designers decide to do later.

Objectives have progress, a notion of having been Completed, human readable data describing the task
to be accomplished, and a lot of optional tack-on data that can enhance the information provided about
the task.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | Ideally, this should tell you what your task is.  I'm not going to lie to you though.  Sometimes<br/>this doesn't have useful information at all.  Which sucks, but there's nothing either of us can do<br/>about it.
completionValue | integer:int32 | The value that the unlock value defined in unlockValueHash must reach in order for<br/>the objective to be considered Completed.  Used in calculating progress and completion status.
locationHash | [[DestinyLocationDefinition|Destiny-Definitions-DestinyLocationDefinition]]:integer:uint32 | OPTIONAL: a hash identifier for the location at which this objective must be accomplished,<br/>if there is a location defined.  Look up the DestinyLocationDefinition for this hash for that<br/>additional location info.
allowNegativeValue | boolean | If true, the value is allowed to go negative.
allowValueChangeWhenCompleted | boolean | If true, you can effectively "un-complete" this objective if you lose progress after<br/>crossing the completion threshold.  <br/><br/>If False, once you complete the task it will remain<br/>completed forever by locking the value.
isCountingDownward | boolean | If true, completion means having an unlock value less than or equal to the completionValue.<br/><br/>If False, completion means having an unlock value greater than or equal to the completionValue.
valueStyle | [[DestinyUnlockValueUIStyle|Destiny-DestinyUnlockValueUIStyle]] | The UI style applied to the objective.  It's an enum, take a look at DestinyUnlockValueUIStyle for details<br/>of the possible styles.  Use this info as you wish to customize your UI.
progressDescription | string | Text to describe the progress bar.
perks | [[DestinyObjectivePerkEntryDefinition|Destiny-Definitions-DestinyObjectivePerkEntryDefinition]] | If this objective enables Perks intrinsically, the conditions for that enabling are defined here.
stats | [[DestinyObjectiveStatEntryDefinition|Destiny-Definitions-DestinyObjectiveStatEntryDefinition]] | If this objective enables modifications on a player's stats intrinsically, the conditions are defined here.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
    "displayProperties": {
        // Type: string
        "description": "",
        // Type: string
        "name": "",
        // Type: string
        "icon": "",
        // Type: boolean
        "hasIcon": false
    },
    // Type: integer:int32
    "completionValue": 0,
    // Type: [[DestinyLocationDefinition|Destiny-Definitions-DestinyLocationDefinition]]:integer:uint32
    "locationHash": 0,
    // Type: boolean
    "allowNegativeValue": false,
    // Type: boolean
    "allowValueChangeWhenCompleted": false,
    // Type: boolean
    "isCountingDownward": false,
    // Type: [[DestinyUnlockValueUIStyle|Destiny-DestinyUnlockValueUIStyle]]
    "valueStyle": 0,
    // Type: string
    "progressDescription": "",
    // Type: [[DestinyObjectivePerkEntryDefinition|Destiny-Definitions-DestinyObjectivePerkEntryDefinition]]
    "perks": {
        // Type: [[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]]:integer:uint32
        "perkHash": 0,
        // Type: [[DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]]
        "style": 0
    },
    // Type: [[DestinyObjectiveStatEntryDefinition|Destiny-Definitions-DestinyObjectiveStatEntryDefinition]]
    "stats": {
        // Type: [[DestinyItemInvestmentStatDefinition|Destiny-Definitions-DestinyItemInvestmentStatDefinition]]
        "stat": {
            // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
            "statTypeHash": 0,
            // Type: integer:int32
            "value": 0
        },
        // Type: [[DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]]
        "style": 0
    },
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyObjectiveDefinition.html#schema_Destiny-Definitions-DestinyObjectiveDefinition
