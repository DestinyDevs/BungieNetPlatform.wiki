<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
These are the definitions for Vendors.

In Destiny, a Vendor can be a lot of things - some things that you wouldn't expect, and some things
that you don't even see directly in the game.  Vendors are the Dolly Levi of the Destiny universe.

- Traditional Vendors as you see in game: people who you come up to and who give you quests, rewards, or who
you can buy things from.

- Kiosks/Collections, which are really just Vendors that don't charge currency (or charge some pittance of a currency)
and whose gating for purchases revolves more around your character's state.

- Previews for rewards or the contents of sacks.  These are implemented as Vendors, where you can't actually purchase from
them but the items that they have for sale and the categories of sale items reflect the rewards or contents of the sack.
This is so that the game could reuse the existing Vendor display UI for rewards and save a bunch of wheel reinvention.

- Item Transfer capabilities, like the Vault and Postmaster.  Vendors can have "acceptedItem" buckets that determine
the source and destination buckets for transfers.  When you interact with such a vendor, these buckets are what
gets shown in the UI instead of any items that the Vendor would have for sale.  Yep, the Vault is a vendor.

It is pretty much guaranteed that they'll be used for even more features in the future.  They have come
to be seen more as generic categorized containers for items than "vendors" in a traditional sense, for
better or worse.

Where possible and time allows, we'll attempt to split those out into their own more
digestible derived "Definitions": but often time does not allow that, as you can see from the above ways
that vendors are used which we never split off from Vendor Definitions externally.

Since Vendors are so many things to so many parts of the game, the definition is understandably complex.
You will want to combine this data with live Vendor information from the API when it is available.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.DestinyVendorDisplayPropertiesDefinition|Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition]] | 
buyString | string | If the vendor has a custom localized string describing the "buy" action, that is<br/>returned here.
sellString | string | Ditto for selling.  Not that you can sell items to a vendor anymore.  Will it come back?<br/>Who knows.  The string's still there.
displayItemHash | integer:uint32 | If the vendor has an item that should be displayed as the "featured" item, this is<br/>the hash identifier for that DestinyVendorItemDefinition.<br/><br/>Apparently this is usually a related currency, like a reputation token.  But it need not be restricted to that.
inhibitBuying | boolean | If this is true, you aren't allowed to buy whatever the vendor is selling.
inhibitSelling | boolean | If this is true, you're not allowed to sell whatever the vendor is buying.
factionHash | integer:uint32 | If the Vendor has a faction, this hash will be valid and point to a DestinyFactionDefinition.<br/><br/>The game UI and BNet often mine the faction definition for additional elements and details to place<br/>on the screen, such as the faction's Progression status (aka "Reputation").
resetIntervalMinutes | integer:int32 | A number used for calculating the frequency of a vendor's inventory resetting/refreshing.<br/><br/>Don't worry about calculating this - we do it on the server side and send you the next refresh<br/>date with the live data.
resetOffsetMinutes | integer:int32 | Again, used for reset/refreshing of inventory.  Don't worry too much about it.  Unless you want to.
failureStrings | string[] | If an item can't be purchased from the vendor, there may be many "custom"/game state specific reasons why not.<br/><br/>This is a list of localized strings with messages for those custom failures.  The live BNet data will return a<br/>failureIndexes property for items that can't be purchased: using those values to index into this array,<br/>you can show the user the appropriate failure message for the item that can't be bought.
unlockRanges | [[Dates.DateRange|Dates-DateRange]][] | If we were able to predict the dates when this Vendor will be visible/available, this will be the list<br/>of those date ranges.  Sadly, we're not able to predict this very frequently, so this will often be useless data.
vendorIdentifier | string | The internal identifier for the Vendor.  A holdover from the old days of Vendors, but we don't have<br/>time to refactor it away.
vendorPortrait | string | A portrait of the Vendor's smiling mug.  Or frothing tentacles.
vendorBanner | string | If the vendor has a custom banner image, that can be found here.
enabled | boolean | If a vendor is not enabled, we won't even save the vendor's definition, and we won't return any items or info about them.<br/>It's as if they don't exist.
visible | boolean | If a vendor is not visible, we still have and will give vendor definition info, but we won't use them<br/>for things like Advisors or UI.
vendorCategoryIdentifier | string | The identifier of the VendorCategoryDefinition for this vendor.
vendorSubcategoryIdentifier | string | The identifier of the VendorCategoryDefinition for this vendor's subcategory.
consolidateCategories | boolean | If TRUE, consolidate categories that only differ by trivial properties (such as having minor differences in name)
actions | [[Destiny.Definitions.DestinyVendorActionDefinition|Destiny-Definitions-DestinyVendorActionDefinition]][] | Describes "actions" that can be performed on a vendor.  Currently, none of these exist.  But theoretically<br/>a Vendor could let you interact with it by performing actions.  We'll see what these end up looking<br/>like if they ever get used.
categories | [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]][] | These are the headers for sections of items that the vendor is selling.<br/>When you see items organized by category in the header, it is these categories<br/>that it is showing.<br/><br/>Well, technically not *exactly* these.  On BNet, it doesn't make sense to have categories<br/>be "paged" as we do in Destiny, so we run some heuristics to attempt to aggregate pages of<br/>categories together.  <br/><br/>These are the categories post-concatenation, if the vendor had concatenation<br/>applied.  If you want the pre-aggregated category data, use originalCategories.
originalCategories | [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]][] | See the categories property for a description of categories and why originalCategories exists.
displayCategories | [[Destiny.Definitions.DestinyDisplayCategoryDefinition|Destiny-Definitions-DestinyDisplayCategoryDefinition]][] | Display Categories are different from "categories" in that these are specifically for visual grouping<br/>and display of categories in Vendor UI.  <br/><br/>The "categories" structure is for validation of the contained<br/>items, and can be categorized entirely separately from "Display Categories", there need be and often will be<br/>no meaningful relationship between the two.
interactions | [[Destiny.Definitions.DestinyVendorInteractionDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition]][] | In addition to selling items, vendors can have "interactions": UI where you "talk" with the vendor<br/>and they offer you a reward, some item, or merely acknowledge via dialog that you did something cool.
inventoryFlyouts | [[Destiny.Definitions.DestinyVendorInventoryFlyoutDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition]][] | If the vendor shows you items from your own inventory - such as the Vault vendor does -<br/>this data describes the UI around showing those inventory buckets and which ones get shown.
itemList | [[Destiny.Definitions.DestinyVendorItemDefinition|Destiny-Definitions-DestinyVendorItemDefinition]][] | If the vendor sells items (or merely has a list of items to show like the "Sack" vendors do),<br/>this is the list of those items that the vendor can sell.  From this list, only a subset will be<br/>available from the vendor at any given time, selected randomly and reset on the vendor's refresh interval.<br/><br/>Note that a vendor can sell the same item multiple ways: for instance, nothing stops a vendor from selling<br/>you some specific weapon but using two different currencies, or the same weapon at multiple "item levels".
services | [[Destiny.Definitions.DestinyVendorServiceDefinition|Destiny-Definitions-DestinyVendorServiceDefinition]][] | BNet doesn't use this data yet, but it appears to be an optional list of flavor text<br/>about services that the Vendor can provide.
acceptedItems | [[Destiny.Definitions.DestinyVendorAcceptedItemDefinition|Destiny-Definitions-DestinyVendorAcceptedItemDefinition]][] | If the Vendor is actually a vehicle for the transferring of items (like the Vault and Postmaster<br/>vendors), this defines the list of source->destination buckets for transferring.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[Destiny.Definitions.DestinyVendorDisplayPropertiesDefinition|Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition]]
    "displayProperties": {
        // Type: string
        "largeIcon": "",
        // Type: string
        "subtitle": "",
        // Type: [[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]][]
        "requirementsDisplay": [
           // Type: [[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]]
            {
                // Type: string
                "icon": "",
                // Type: string
                "name": "",
                // Type: string
                "source": "",
                // Type: string
                "type": ""
            }
        ],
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
    "buyString": "",
    // Type: string
    "sellString": "",
    // Type: integer:uint32
    "displayItemHash": 0,
    // Type: boolean
    "inhibitBuying": false,
    // Type: boolean
    "inhibitSelling": false,
    // Type: integer:uint32
    "factionHash": 0,
    // Type: integer:int32
    "resetIntervalMinutes": 0,
    // Type: integer:int32
    "resetOffsetMinutes": 0,
    // Type: string[]
    "failureStrings": [
       // Type: string
        ""
    ],
    // Type: [[Dates.DateRange|Dates-DateRange]][]
    "unlockRanges": [
       // Type: [[Dates.DateRange|Dates-DateRange]]
        {
            // Type: string:date-time
            "start": "",
            // Type: string:date-time
            "end": ""
        }
    ],
    // Type: string
    "vendorIdentifier": "",
    // Type: string
    "vendorPortrait": "",
    // Type: string
    "vendorBanner": "",
    // Type: boolean
    "enabled": false,
    // Type: boolean
    "visible": false,
    // Type: string
    "vendorCategoryIdentifier": "",
    // Type: string
    "vendorSubcategoryIdentifier": "",
    // Type: boolean
    "consolidateCategories": false,
    // Type: [[Destiny.Definitions.DestinyVendorActionDefinition|Destiny-Definitions-DestinyVendorActionDefinition]][]
    "actions": [
       // Type: [[Destiny.Definitions.DestinyVendorActionDefinition|Destiny-Definitions-DestinyVendorActionDefinition]]
        {
            // Type: string
            "description": "",
            // Type: integer:int32
            "executeSeconds": 0,
            // Type: string
            "icon": "",
            // Type: string
            "name": "",
            // Type: string
            "verb": "",
            // Type: boolean
            "isPositive": false,
            // Type: string
            "actionId": "",
            // Type: integer:uint32
            "actionHash": 0,
            // Type: boolean
            "autoPerformAction": false
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]][]
    "categories": [
       // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]]
        {
            // Type: integer:int32
            "categoryIndex": 0,
            // Type: string
            "categoryId": "",
            // Type: integer:uint32
            "categoryHash": 0,
            // Type: integer:int32
            "quantityAvailable": 0,
            // Type: boolean
            "showUnavailableItems": false,
            // Type: boolean
            "hideIfNoCurrency": false,
            // Type: boolean
            "hideFromRegularPurchase": false,
            // Type: string
            "buyStringOverride": "",
            // Type: string
            "disabledDescription": "",
            // Type: string
            "displayTitle": "",
            // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition]]
            "overlay": {
                // Type: string
                "choiceDescription": "",
                // Type: string
                "description": "",
                // Type: string
                "icon": "",
                // Type: string
                "title": ""
            }
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]][]
    "originalCategories": [
       // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]]
        {
            // Type: integer:int32
            "categoryIndex": 0,
            // Type: string
            "categoryId": "",
            // Type: integer:uint32
            "categoryHash": 0,
            // Type: integer:int32
            "quantityAvailable": 0,
            // Type: boolean
            "showUnavailableItems": false,
            // Type: boolean
            "hideIfNoCurrency": false,
            // Type: boolean
            "hideFromRegularPurchase": false,
            // Type: string
            "buyStringOverride": "",
            // Type: string
            "disabledDescription": "",
            // Type: string
            "displayTitle": "",
            // Type: [[Destiny.Definitions.DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition]]
            "overlay": {
                // Type: string
                "choiceDescription": "",
                // Type: string
                "description": "",
                // Type: string
                "icon": "",
                // Type: string
                "title": ""
            }
        }
    ],
    // Type: [[Destiny.Definitions.DestinyDisplayCategoryDefinition|Destiny-Definitions-DestinyDisplayCategoryDefinition]][]
    "displayCategories": [
       // Type: [[Destiny.Definitions.DestinyDisplayCategoryDefinition|Destiny-Definitions-DestinyDisplayCategoryDefinition]]
        {
            // Type: string
            "identifier": "",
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
            }
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition]][]
    "interactions": [
       // Type: [[Destiny.Definitions.DestinyVendorInteractionDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition]]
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
    ],
    // Type: [[Destiny.Definitions.DestinyVendorInventoryFlyoutDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition]][]
    "inventoryFlyouts": [
       // Type: [[Destiny.Definitions.DestinyVendorInventoryFlyoutDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition]]
        {
            // Type: string
            "lockedDescription": "",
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
            // Type: [[Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutBucketDefinition]][]
            "buckets": [
               // Type: [[Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutBucketDefinition]]
                {
                    // Type: boolean
                    "collapsible": false,
                    // Type: integer:uint32
                    "inventoryBucketHash": 0,
                    // Type: [[Destiny.DestinyItemSortType|Destiny-DestinyItemSortType]]
                    "sortItemsBy": 0
                }
            ],
            // Type: integer:uint32
            "flyoutId": 0,
            // Type: boolean
            "suppressNewness": false
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorItemDefinition|Destiny-Definitions-DestinyVendorItemDefinition]][]
    "itemList": [
       // Type: [[Destiny.Definitions.DestinyVendorItemDefinition|Destiny-Definitions-DestinyVendorItemDefinition]]
        {
            // Type: integer:int32
            "vendorItemIndex": 0,
            // Type: integer:uint32
            "itemHash": 0,
            // Type: integer:int32
            "quantity": 0,
            // Type: integer:int32[]
            "failureIndexes": [
               // Type: integer:int32
                0
            ],
            // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]][]
            "currencies": [
               // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                {
                    // Type: integer:uint32
                    "itemHash": 0,
                    // Type: integer:int64:nullable
                    "itemInstanceId": 0,
                    // Type: integer:int32
                    "quantity": 0
                }
            ],
            // Type: [[Destiny.DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]]
            "refundPolicy": 0,
            // Type: integer:int32
            "refundTimeLimit": 0,
            // Type: [[Destiny.Definitions.DestinyItemCreationEntryLevelDefinition|Destiny-Definitions-DestinyItemCreationEntryLevelDefinition]][]
            "creationLevels": [
               // Type: [[Destiny.Definitions.DestinyItemCreationEntryLevelDefinition|Destiny-Definitions-DestinyItemCreationEntryLevelDefinition]]
                {
                    // Type: integer:int32
                    "level": 0
                }
            ],
            // Type: integer:int32
            "displayCategoryIndex": 0,
            // Type: integer:int32
            "categoryIndex": 0,
            // Type: integer:int32
            "originalCategoryIndex": 0,
            // Type: integer:int32
            "minimumLevel": 0,
            // Type: integer:int32
            "maximumLevel": 0,
            // Type: [[Destiny.Definitions.DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition|Destiny-Definitions-DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition]]
            "action": {
                // Type: number:float
                "executeSeconds": 0,
                // Type: boolean
                "isPositive": false
            },
            // Type: string
            "displayCategory": "",
            // Type: integer:uint32
            "inventoryBucketHash": 0,
            // Type: [[Destiny.DestinyGatingScope|Destiny-DestinyGatingScope]]
            "visibilityScope": 0,
            // Type: [[Destiny.DestinyGatingScope|Destiny-DestinyGatingScope]]
            "purchasableScope": 0
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorServiceDefinition|Destiny-Definitions-DestinyVendorServiceDefinition]][]
    "services": [
       // Type: [[Destiny.Definitions.DestinyVendorServiceDefinition|Destiny-Definitions-DestinyVendorServiceDefinition]]
        {
            // Type: string
            "name": ""
        }
    ],
    // Type: [[Destiny.Definitions.DestinyVendorAcceptedItemDefinition|Destiny-Definitions-DestinyVendorAcceptedItemDefinition]][]
    "acceptedItems": [
       // Type: [[Destiny.Definitions.DestinyVendorAcceptedItemDefinition|Destiny-Definitions-DestinyVendorAcceptedItemDefinition]]
        {
            // Type: integer:uint32
            "acceptedInventoryBucketHash": 0,
            // Type: integer:uint32
            "destinationInventoryBucketHash": 0
        }
    ],
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyVendorDefinition.html#schema_Destiny-Definitions-DestinyVendorDefinition
