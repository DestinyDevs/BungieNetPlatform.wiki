<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
A milestone may have one or more conceptual Activities associated with it, and each of those conceptual
activities could have a variety of variants, modes, tiers, what-have-you.
Our attempts to determine what qualifies as a conceptual activity are, unfortunately, janky.  So if
you see missing modes or modes that don't seem appropriate to you, let us know and I'll buy you a beer
if we ever meet up in person.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
activityHash | [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32 | The hash identifier of the activity that's been chosen to be considered the canonical <br/>"conceptual" activity definition.  This may have many variants, defined herein.
modifierHashes | [[DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]]:integer:uint32[] | The activity may have 0-to-many modifiers: if it does, this will contain the hashes<br/>to the DestinyActivityModifierDefinition that defines the modifier being applied.
variants | [[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]][] | Every relevant variation of this conceptual activity, including the conceptual activity itself,<br/>have variants defined here.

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
    // Type: [[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]][]
    "variants": [
       // Type: [[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]]
        {
            // Type: integer:uint32
            "activityHash": 0
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyPublicMilestoneActivity.html#schema_Destiny-Milestones-DestinyPublicMilestoneActivity
