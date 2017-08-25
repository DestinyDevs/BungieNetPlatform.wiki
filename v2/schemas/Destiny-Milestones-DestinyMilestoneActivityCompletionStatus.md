<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents this player's personal completion status for the Activity under a Milestone, if the
activity has trackable completion and progress information. (most activities won't, or the concept
won't apply.  For instance, it makes sense to talk about a tier of a raid as being Completed or having
progress, but it doesn't make sense to talk about a Crucible Playlist in those terms.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
completed | boolean | If the activity has been "completed", that information will be returned here.
phases | [[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]][] | If the Activity has discrete "phases" that we can track, that info will be here.  Otherwise,<br/>this value will be NULL.<br/>Note that this is a list and not a dictionary: the order implies the ascending order of phases<br/>or progression in this activity.

## Example
```javascript
{
    // Type: boolean
    "completed": false,
    // Type: [[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]][]
    "phases": [
       // Type: [[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]]
        {
            // Type: boolean
            "complete": false
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestoneActivityCompletionStatus.html#schema_Destiny-Milestones-DestinyMilestoneActivityCompletionStatus
