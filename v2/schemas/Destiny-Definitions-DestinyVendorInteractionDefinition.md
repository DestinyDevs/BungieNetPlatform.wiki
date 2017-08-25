<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
A Vendor Interaction is a dialog shown by the vendor other than sale items or transfer screens.
The vendor is showing you something, and asking you to reply to it by choosing an option or reward.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
replies | [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition]][] | The potential replies that the user can make to the interaction.
vendorCategoryIndex | integer:int32 | If >= 0, this is the category of sale items to show along with this interaction dialog.
questlineItemHash | integer:uint32 | If this interaction dialog is about a quest, this is the questline related to the interaction.<br/>You can use this to show the quest overview, or even the character's status with the quest if<br/>you use it to find the character's current Quest Step by checking their inventory against this questlineItemHash's<br/>DestinyInventoryItemDefinition.setData.
sackInteractionList | [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition]][] | If this interaction is meant to show you sacks, this is the list of types of sacks to be shown.<br/>If empty, the interaction is not meant to show sacks.
uiInteractionType | integer:uint32 | A UI hint for the behavior of the interaction screen.  BNet doesn't use this, but you can choose to.
rewardBlockLabel | string | If this interaction is displaying rewards, this is the text to use for the header of the<br/>reward-displaying section of the interaction.
rewardVendorCategoryIndex | integer:int32 | If the vendor's reward list is sourced from one of his categories, this is the index into<br/>the category array of items to show.
flavorLineOne | string | If the vendor interaction has flavor text, this is some of it.
flavorLineTwo | string | If the vendor interaction has flavor text, this is the rest of it.
headerDisplayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | The header for the interaction dialog.
instructions | string | The localized text telling the player what to do when they see this dialog.

## Example
```javascript
{
    // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition]][]
    "replies": [
       // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition]]
        {
            // Type: [[Destiny.DestinyVendorInteractionRewardSelection|Destiny-DestinyVendorInteractionRewardSelection]]
            "itemRewardsSelection": 0,
            // Type: string
            "reply": "",
            // Type: [[Destiny.DestinyVendorReplyType|Destiny-DestinyVendorReplyType]]
            "replyType": 0
        }
    ],
    // Type: integer:int32
    "vendorCategoryIndex": 0,
    // Type: integer:uint32
    "questlineItemHash": 0,
    // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition]][]
    "sackInteractionList": [
       // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition]]
        {
            // Type: integer:uint32
            "sackType": 0
        }
    ],
    // Type: integer:uint32
    "uiInteractionType": 0,
    // Type: string
    "rewardBlockLabel": "",
    // Type: integer:int32
    "rewardVendorCategoryIndex": 0,
    // Type: string
    "flavorLineOne": "",
    // Type: string
    "flavorLineTwo": "",
    // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
    "headerDisplayProperties": {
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
    "instructions": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyVendorInteractionDefinition.html#schema_Destiny-Definitions-DestinyVendorInteractionDefinition
