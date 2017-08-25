<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Milestones are an in-game concept where they're attempting to tell you what you can do next in-game.

If that sounds a lot like Advisors in Destiny 1, it is!  So we threw out Advisors in the Destiny 2
API and tacked all of the data we would have put on Advisors onto Milestones instead.

Each Milestone represents something going on in the game right now:

- A "ritual activity" you can perform, like nightfall

- A "special event" that may have activities related to it, like Taco Tuesday (there's no Taco Tuesday in Destiny 2)

- A checklist you can fulfill, like helping your Clan complete all of its weekly objectives

- A tutorial quest you can play through, like the introduction to the Crucible.

Most of these milestones appear in game as well.  Some of them are BNet only, because we're so extra.  You're welcome.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | 
image | string | A custom image someone made just for the milestone.  Isn't that special?
milestoneType | [[Destiny.Definitions.Milestones.DestinyMilestoneType|Destiny-Definitions-Milestones-DestinyMilestoneType]] | An enumeration listing one of the possible types of milestones.  Check out the<br/>DestinyMilestoneType enum for more info!
recruitable | boolean | If True, then the Milestone has been integrated with BNet's recruiting feature.
friendlyName | string | If the milestone has a friendly identifier for association with other features - such as Recruiting - that<br/>identifier can be found here.  This is "friendly" in that it looks better in a URL than whatever<br/>the identifier for the Milestone actually is.
showInExplorer | boolean | If TRUE, this entry should be returned in the list of milestones for the "Explore Destiny"<br/>(i.e. new BNet homepage) features of Bungie.net (as long as the underlying event is active)
hasPredictableDates | boolean | A shortcut for clients - and the server - to understand whether we can predict the start and end dates<br/>for this event.  In practice, there are multiple ways that an event could have predictable date ranges, but not all<br/>events will be able to be predicted via any mechanism (for instance, events that are manually triggered on and off)
quests | Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneQuestDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition]]> | The full set of possible Quests that give the overview of the Milestone event/activity in question.<br/>Only one of these can be active at a time for a given Conceptual Milestone, but many of them may be<br/>"available" for the user to choose from. (for instance, with Milestones you can choose from the three<br/>available Quests, but only one can be active at a time)<br/>Keyed by the quest item.
rewards | Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneRewardCategoryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition]]> | If this milestone can provide rewards, this will define the categories<br/>into which the individual reward entries are placed.
vendors | [[Destiny.Definitions.Milestones.DestinyMilestoneVendorDefinition|Destiny-Definitions-Milestones-DestinyMilestoneVendorDefinition]][] | Sometimes, milestones will have rewards provided by Vendors.  This definition gives the information needed<br/>to understand which vendors are relevant, the order in which they should be returned if order matters,<br/>and the conditions under which the Vendor is relevant to the user.
values | Dictionary<string,[[Destiny.Definitions.Milestones.DestinyMilestoneValueDefinition|Destiny-Definitions-Milestones-DestinyMilestoneValueDefinition]]> | Sometimes, milestones will have arbitrary values associated with them that are of interest to us<br/>or to third party developers.  This is the collection of those values' definitions, keyed by the identifier<br/>of the value and providing useful definition information such as localizable names and descriptions for the value.
isInGameMilestone | boolean | Some milestones are explicit objectives that you can see and interact with in the game.<br/>Some milestones are more conceptual, built by BNet to help advise you on activities and events<br/>that happen in-game but that aren't explicitly shown in game as Milestones.<br/>If this is TRUE, you can see this as a milestone in the game.<br/>If this is FALSE, it's an event or activity you can participate in, but you won't see it as<br/>a Milestone in the game's UI.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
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
    // Type: string
    "image": "",
    // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneType|Destiny-Definitions-Milestones-DestinyMilestoneType]]
    "milestoneType": 0,
    // Type: boolean
    "recruitable": false,
    // Type: string
    "friendlyName": "",
    // Type: boolean
    "showInExplorer": false,
    // Type: boolean
    "hasPredictableDates": false,
    // Type: Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneQuestDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition]]>
    "quests": {},
    // Type: Dictionary<integer:uint32,[[Destiny.Definitions.Milestones.DestinyMilestoneRewardCategoryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition]]>
    "rewards": {},
    // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneVendorDefinition|Destiny-Definitions-Milestones-DestinyMilestoneVendorDefinition]][]
    "vendors": [
       // Type: [[Destiny.Definitions.Milestones.DestinyMilestoneVendorDefinition|Destiny-Definitions-Milestones-DestinyMilestoneVendorDefinition]]
        {
            // Type: integer:uint32
            "vendorHash": 0
        }
    ],
    // Type: Dictionary<string,[[Destiny.Definitions.Milestones.DestinyMilestoneValueDefinition|Destiny-Definitions-Milestones-DestinyMilestoneValueDefinition]]>
    "values": {},
    // Type: boolean
    "isInGameMilestone": false,
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-Milestones-DestinyMilestoneDefinition.html#schema_Destiny-Definitions-Milestones-DestinyMilestoneDefinition
