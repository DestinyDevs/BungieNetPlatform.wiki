<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Sometimes, we know the specific activity that the Milestone wants you to play.
This entity provides additional information about that Activity and all of its
variants.  (sometimes there's only one variant, but I think you get the point)

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
activityHash | [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32 | The hash of an arbitrarily chosen variant of this activity.  We'll go ahead and<br/>call that the "canonical" activity, because if you're using this value you should<br/>only use it for properties that are common across the variants: things like the<br/>name of the activity, it's location, etc...<br/>Use this hash to look up the DestinyActivityDefinition of this activity for rendering data.
modifierHashes | [[DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]]:integer:uint32[] | If the activity has modifiers, this will be the list of modifiers that all variants<br/>have in common.  Perform lookups against<br/>DestinyActivityModifierDefinition which defines the modifier being applied to get<br/>at the modifier data.<br/>Note that, in the DestiyActivityDefinition, you will see many more modifiers than this<br/>being referred to: those are all *possible* modifiers for the activity, not the active ones.<br/>Use only the active ones to match what's really live.
variants | [[DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]][] | If you want more than just name/location/etc... you're going to have to dig into<br/>and show the variants of the conceptual activity.  These will differ in seemingly<br/>arbitrary ways, like difficulty level and modifiers applied.  Show it in whatever<br/>way tickles your fancy.

## Example
```javascript
{
    // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32
    "activityHash": 0,
    // Type: [[DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]]:integer:uint32[]
    "modifierHashes": [
       // Type: integer:uint32
        0
    ],
    // Type: [[DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]][]
    "variants": [
       // Type: [[DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]]
        {
            // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32
            "activityHash": 0,
            // Type: [[DestinyMilestoneActivityCompletionStatus|Destiny-Milestones-DestinyMilestoneActivityCompletionStatus]]
            "completionStatus": {
                // Type: boolean
                "completed": false,
                // Type: [[DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]][]
                "phases": [
                   // Type: [[DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]]
                    {
                        // Type: boolean
                        "complete": false
                    }
                ]
            }
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestoneActivity.html#schema_Destiny-Milestones-DestinyMilestoneActivity
