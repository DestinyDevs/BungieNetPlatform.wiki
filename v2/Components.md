<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## <a name="Schemas"></a>Schemas
Name | Type | Description
---- | ---- | -----------
[[User.GeneralUser|User-GeneralUser]] | object | 
[[User.UserToUserContext|User-UserToUserContext]] | object | 
[[Ignores.IgnoreResponse|Ignores-IgnoreResponse]] | object | 
[[Ignores.IgnoreStatus|Ignores-IgnoreStatus]] | integer:int32 | 
[[User.Models.UserAlias|User-Models-UserAlias]] | object | 
[[Config.UserTheme|Config-UserTheme]] | object | 
[[BungieMembershipType|BungieMembershipType]] | integer:int32 | The types of membership the Accounts system supports.  This is the external facing enum used in place of the internal-only Bungie.SharedDefinitions.MembershipType.
[[User.UserMembershipData|User-UserMembershipData]] | object | 
[[User.UserInfoCard|User-UserInfoCard]] | object | This contract supplies basic information commonly used to display a minimal amount of information about  (truncated)
[[Partnerships.PublicPartnershipDetail|Partnerships-PublicPartnershipDetail]] | object | All the partnership info that's fit to expose externally, if we care to do so.
[[Partnerships.PartnershipType|Partnerships-PartnershipType]] | integer:int32 | Representing external partners to which BNet users can link accounts, but that (truncated)
[[Forum.ForumTopicsCategoryFiltersEnum|Forum-ForumTopicsCategoryFiltersEnum]] | integer:int32 | 
[[Forum.ForumTopicsQuickDateEnum|Forum-ForumTopicsQuickDateEnum]] | integer:int32 | 
[[Forum.ForumTopicsSortEnum|Forum-ForumTopicsSortEnum]] | integer:byte | 
[[Forum.PostSearchResponse|Forum-PostSearchResponse]] | object | 
[[Forum.PostResponse|Forum-PostResponse]] | object | 
[[Forum.ForumMediaType|Forum-ForumMediaType]] | integer:int32 | 
[[Forum.ForumPostPopularity|Forum-ForumPostPopularity]] | integer:int32 | 
[[Forum.ForumPostCategoryEnums|Forum-ForumPostCategoryEnums]] | integer:int32 | 
[[Forum.ForumFlagsEnum|Forum-ForumFlagsEnum]] | integer:int32 | 
[[GroupsV2.GroupResponse|GroupsV2-GroupResponse]] | object | 
[[GroupsV2.GroupV2|GroupsV2-GroupV2]] | object | 
[[GroupsV2.GroupType|GroupsV2-GroupType]] | integer:int32 | 
[[GroupsV2.ChatSecuritySetting|GroupsV2-ChatSecuritySetting]] | integer:int32 | 
[[GroupsV2.GroupHomepage|GroupsV2-GroupHomepage]] | integer:int32 | 
[[GroupsV2.MembershipOption|GroupsV2-MembershipOption]] | integer:int32 | 
[[GroupsV2.GroupPostPublicity|GroupsV2-GroupPostPublicity]] | integer:int32 | 
[[GroupsV2.GroupFeatures|GroupsV2-GroupFeatures]] | object | 
[[GroupsV2.Capabilities|GroupsV2-Capabilities]] | integer:int32 | 
[[BungieMembershipType&#91;&#93;|BungieMembershipType--]] | [[BungieMembershipType|BungieMembershipType]][] | 
[[GroupsV2.HostGuidedGamesPermissionLevel|GroupsV2-HostGuidedGamesPermissionLevel]] | integer:int32 | Used for setting the guided game permission level override (admins and founders can always host guided games).
[[GroupsV2.RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]] | integer:int32 | The member levels used by all V2 Groups API.  Individual group types use their own mappings in their (truncated)
[[GroupsV2.GroupV2ClanInfoAndInvestment|GroupsV2-GroupV2ClanInfoAndInvestment]] | object | The same as GroupV2ClanInfo, but includes any investment data.
[[Destiny.DestinyProgression|Destiny-DestinyProgression]] | object | Information about a current character's status with a Progression. (truncated)
[[Destiny.Definitions.DestinyProgressionDefinition|Destiny-Definitions-DestinyProgressionDefinition]] | object | A "Progression" in Destiny is best explained by an example. (truncated)
[[Destiny.Definitions.DestinyProgressionDisplayPropertiesDefinition|Destiny-Definitions-DestinyProgressionDisplayPropertiesDefinition]] | object | 
[[Destiny.DestinyProgressionScope|Destiny-DestinyProgressionScope]] | integer:int32 | There are many Progressions in Destiny (think Character Level, or Reputation). (truncated)
[[Destiny.Definitions.DestinyProgressionStepDefinition|Destiny-Definitions-DestinyProgressionStepDefinition]] | object | This defines a single Step in a progression (which roughly equates to a level.  See DestinyProgressionDefinition (truncated)
[[Destiny.DestinyProgressionStepDisplayEffect|Destiny-DestinyProgressionStepDisplayEffect]] | integer:int32 | If progression is earned, this determines whether the progression shows visual effects on (truncated)
[[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]] | object | Used in a number of Destiny contracts to return data about an item stack and its quantity. (truncated)
[[Destiny.Definitions.DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]] | object | So much of what you see in Destiny is actually an Item used in a new and creative way. (truncated)
[[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | object | Many Destiny*Definition contracts - the "first order" entities of Destiny (truncated)
[[Destiny.Definitions.DestinyItemActionBlockDefinition|Destiny-Definitions-DestinyItemActionBlockDefinition]] | object | If an item can have an action performed on it (like "Dismantle"), it will be defined here (truncated)
[[Destiny.Definitions.DestinyItemActionRequiredItemDefinition|Destiny-Definitions-DestinyItemActionRequiredItemDefinition]] | object | The definition of an item and quantity required in a character's inventory in order to (truncated)
[[Destiny.Definitions.DestinyProgressionRewardDefinition|Destiny-Definitions-DestinyProgressionRewardDefinition]] | object | Inventory Items can reward progression when actions are performed on them.  A common example (truncated)
[[Destiny.Definitions.DestinyProgressionMappingDefinition|Destiny-Definitions-DestinyProgressionMappingDefinition]] | object | Aggregations of multiple progressions. (truncated)
[[Destiny.Definitions.DestinyItemInventoryBlockDefinition|Destiny-Definitions-DestinyItemInventoryBlockDefinition]] | object | If the item can exist in an inventory - the overwhelming majority of them can and do - (truncated)
[[Destiny.TierType|Destiny-TierType]] | integer:int32 | 
[[Destiny.Definitions.DestinyInventoryBucketDefinition|Destiny-Definitions-DestinyInventoryBucketDefinition]] | object | An Inventory (be it Character or Profile level) is comprised of many Buckets.  An example of (truncated)
[[Destiny.BucketScope|Destiny-BucketScope]] | integer:int32 | 
[[Destiny.BucketCategory|Destiny-BucketCategory]] | integer:int32 | 
[[Destiny.ItemLocation|Destiny-ItemLocation]] | integer:int32 | 
[[Destiny.Definitions.Items.DestinyItemTierTypeDefinition|Destiny-Definitions-Items-DestinyItemTierTypeDefinition]] | object | Defines the tier type of an item.  Mostly this provides human readable properties for types (truncated)
[[Destiny.Definitions.Items.DestinyItemTierTypeInfusionBlock|Destiny-Definitions-Items-DestinyItemTierTypeInfusionBlock]] | object | 
[[Destiny.Definitions.DestinyItemSetBlockDefinition|Destiny-Definitions-DestinyItemSetBlockDefinition]] | object | Primarily for Quests, this is the definition of properties related to the item if it is a quest (truncated)
[[Destiny.Definitions.DestinyItemSetBlockEntryDefinition|Destiny-Definitions-DestinyItemSetBlockEntryDefinition]] | object | Defines a particular entry in an ItemSet (AKA a particular Quest Step in a Quest)
[[Destiny.Definitions.DestinyItemStatBlockDefinition|Destiny-Definitions-DestinyItemStatBlockDefinition]] | object | Information about the item's calculated stats, with as much data as we can find for the stats (truncated)
[[Destiny.Definitions.DestinyInventoryItemStatDefinition|Destiny-Definitions-DestinyInventoryItemStatDefinition]] | object | Defines a specific stat value on an item, and the minimum/maximum range that we could (truncated)
[[Destiny.Definitions.DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]] | object | This represents a stat that's applied to a character or an item (such as a weapon, piece of armor, or a vehicle). (truncated)
[[Destiny.DestinyStatAggregationType|Destiny-DestinyStatAggregationType]] | integer:int32 | When a Stat (DestinyStatDefinition) is aggregated, this is the rules used for determining (truncated)
[[Destiny.Definitions.DestinyStatGroupDefinition|Destiny-Definitions-DestinyStatGroupDefinition]] | object | When an inventory item (DestinyInventoryItemDefinition) has Stats (such as Attack Power), (truncated)
[[Destiny.Definitions.DestinyStatDisplayDefinition|Destiny-Definitions-DestinyStatDisplayDefinition]] | object | Describes the way that an Item Stat (see DestinyStatDefinition) is transformed (truncated)
[[Interpolation.InterpolationPoint|Interpolation-InterpolationPoint]] | object | 
[[Destiny.Definitions.DestinyStatOverrideDefinition|Destiny-Definitions-DestinyStatOverrideDefinition]] | object | Stat Groups (DestinyStatGroupDefinition) has the ability to override the localized text (truncated)
[[Destiny.Definitions.DestinyEquippingBlockDefinition|Destiny-Definitions-DestinyEquippingBlockDefinition]] | object | Items that can be equipped define this block.  It contains information we need to (truncated)
[[Destiny.EquippingItemBlockAttributes|Destiny-EquippingItemBlockAttributes]] | integer:int32 | 
[[Destiny.Definitions.DestinyEquipmentSlotDefinition|Destiny-Definitions-DestinyEquipmentSlotDefinition]] | object | Characters can not only have Inventory buckets (containers of items that are generally matched by their type or (truncated)
[[Destiny.Definitions.DestinyItemTranslationBlockDefinition|Destiny-Definitions-DestinyItemTranslationBlockDefinition]] | object | This Block defines the rendering data associated with the item, if any.
[[Destiny.DyeReference|Destiny-DyeReference]] | object | 
[[Destiny.Definitions.DestinyGearArtArrangementReference|Destiny-Definitions-DestinyGearArtArrangementReference]] | object | 
[[Destiny.Definitions.DestinyItemPreviewBlockDefinition|Destiny-Definitions-DestinyItemPreviewBlockDefinition]] | object | Items like Sacks or Boxes can have items that it shows in-game when you view details (truncated)
[[Destiny.Definitions.Items.DestinyDerivedItemCategoryDefinition|Destiny-Definitions-Items-DestinyDerivedItemCategoryDefinition]] | object | A shortcut for the fact that some items have a "Preview Vendor" (truncated)
[[Destiny.Definitions.Items.DestinyDerivedItemDefinition|Destiny-Definitions-Items-DestinyDerivedItemDefinition]] | object | This is a reference to, and summary data for, a specific item that (truncated)
[[Destiny.Definitions.DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]] | object | These are the definitions for Vendors. (truncated)
[[Destiny.Definitions.DestinyVendorDisplayPropertiesDefinition|Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition]] | object | 
[[Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]] | object | The localized properties of the requirementsDisplay, allowing information about the requirement or (truncated)
[[Dates.DateRange|Dates-DateRange]] | object | 
[[Destiny.Definitions.DestinyVendorActionDefinition|Destiny-Definitions-DestinyVendorActionDefinition]] | object | If a vendor can ever end up performing actions, these are the properties that will be related (truncated)
[[Destiny.Definitions.DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]] | object | This is the definition for a single Vendor Category, into which Sale Items are grouped.
[[Destiny.Definitions.DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition]] | object | 
[[Destiny.Definitions.DestinyDisplayCategoryDefinition|Destiny-Definitions-DestinyDisplayCategoryDefinition]] | object | Display Categories are different from "categories" in that these are specifically for visual grouping (truncated)
[[Destiny.Definitions.DestinyVendorInteractionDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition]] | object | A Vendor Interaction is a dialog shown by the vendor other than sale items or transfer screens. (truncated)
[[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition]] | object | 
[[Destiny.DestinyVendorInteractionRewardSelection|Destiny-DestinyVendorInteractionRewardSelection]] | integer:int32 | When a Vendor Interaction provides rewards, they'll either let you choose one or let you have (truncated)
[[Destiny.DestinyVendorReplyType|Destiny-DestinyVendorReplyType]] | integer:int32 | This determines the type of reply that a Vendor will have during an Interaction.
[[Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition]] | object | 
[[Destiny.Definitions.DestinyVendorInventoryFlyoutDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition]] | object | The definition for an "inventory flyout": a UI screen where we show you (truncated)
[[Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutBucketDefinition]] | object | Information about a single inventory bucket in a vendor flyout UI and how it is shown.
[[Destiny.DestinyItemSortType|Destiny-DestinyItemSortType]] | integer:int32 | Determines how items are sorted in an inventory bucket.
[[Destiny.Definitions.DestinyVendorItemDefinition|Destiny-Definitions-DestinyVendorItemDefinition]] | object | This represents an item being sold by the vendor.
[[Destiny.DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]] | integer:int32 | The action that happens when the user attempts to refund an item.
[[Destiny.Definitions.DestinyItemCreationEntryLevelDefinition|Destiny-Definitions-DestinyItemCreationEntryLevelDefinition]] | object | An overly complicated wrapper for the item level at which the item should spawn.
[[Destiny.Definitions.DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition|Destiny-Definitions-DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition]] | object | 
[[Destiny.DestinyGatingScope|Destiny-DestinyGatingScope]] | integer:int32 | This enumeration represents the most restrictive type of gating that is being performed (truncated)
[[Destiny.Definitions.DestinyVendorServiceDefinition|Destiny-Definitions-DestinyVendorServiceDefinition]] | object | When a vendor provides services, this is the localized name of those services.
[[Destiny.Definitions.DestinyVendorAcceptedItemDefinition|Destiny-Definitions-DestinyVendorAcceptedItemDefinition]] | object | If you ever wondered how the Vault works, here it is. (truncated)
[[Destiny.Definitions.DestinyFactionDefinition|Destiny-Definitions-DestinyFactionDefinition]] | object | These definitions represent Factions in the game.  Factions have ended up unilaterally being (truncated)
[[Destiny.Definitions.DestinyItemQualityBlockDefinition|Destiny-Definitions-DestinyItemQualityBlockDefinition]] | object | An item's "Quality" determines its calculated stats.  The Level at which the item spawns (truncated)
[[Destiny.Definitions.Progression.DestinyProgressionLevelRequirementDefinition|Destiny-Definitions-Progression-DestinyProgressionLevelRequirementDefinition]] | object | These are pre-constructed collections of data that can be used to determine the Level Requirement (truncated)
[[Interpolation.InterpolationPointFloat|Interpolation-InterpolationPointFloat]] | object | 
[[Destiny.Definitions.DestinyItemValueBlockDefinition|Destiny-Definitions-DestinyItemValueBlockDefinition]] | object | This defines an item's "Value". (truncated)
[[Destiny.Definitions.DestinyItemSourceBlockDefinition|Destiny-Definitions-DestinyItemSourceBlockDefinition]] | object | Data about an item's "sources": ways that the item can be obtained.
[[Destiny.Definitions.Sources.DestinyItemSourceDefinition|Destiny-Definitions-Sources-DestinyItemSourceDefinition]] | object | Properties of a DestinyInventoryItemDefinition that store all of the information (truncated)
[[Destiny.Definitions.DestinyRewardSourceDefinition|Destiny-Definitions-DestinyRewardSourceDefinition]] | object | Represents a heuristically-determined "item source" according to Bungie.net. (truncated)
[[Destiny.Definitions.DestinyRewardSourceCategory|Destiny-Definitions-DestinyRewardSourceCategory]] | integer:int32 | BNet's custom categorization of reward sources.  We took a look at the existing (truncated)
[[Destiny.Definitions.DestinyItemObjectiveBlockDefinition|Destiny-Definitions-DestinyItemObjectiveBlockDefinition]] | object | An item can have objectives on it.  In practice, these are the exclusive purview of (truncated)
[[Destiny.Definitions.DestinyObjectiveDefinition|Destiny-Definitions-DestinyObjectiveDefinition]] | object | Defines an "Objective". (truncated)
[[Destiny.DestinyUnlockValueUIStyle|Destiny-DestinyUnlockValueUIStyle]] | integer:int32 | If you're showing an unlock value in the UI, this is the format (truncated)
[[Destiny.Definitions.DestinyObjectivePerkEntryDefinition|Destiny-Definitions-DestinyObjectivePerkEntryDefinition]] | object | Defines the conditions under which an intrinsic perk is applied while participating in an Objective. (truncated)
[[Destiny.DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]] | integer:int32 | Some Objectives provide perks, generally as part of providing some kind of interesting modifier (truncated)
[[Destiny.Definitions.DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]] | object | Perks are modifiers to a character or item that can be applied situationally. (truncated)
[[Destiny.DamageType|Destiny-DamageType]] | integer:int32 | 
[[Destiny.Definitions.DestinyTalentNodeStepGroups|Destiny-Definitions-DestinyTalentNodeStepGroups]] | object | These properties are an attempt to categorize talent node steps by certain common properties.  See (truncated)
[[Destiny.Definitions.DestinyTalentNodeStepWeaponPerformances|Destiny-Definitions-DestinyTalentNodeStepWeaponPerformances]] | integer:int32 | 
[[Destiny.Definitions.DestinyTalentNodeStepImpactEffects|Destiny-Definitions-DestinyTalentNodeStepImpactEffects]] | integer:int32 | 
[[Destiny.Definitions.DestinyTalentNodeStepGuardianAttributes|Destiny-Definitions-DestinyTalentNodeStepGuardianAttributes]] | integer:int32 | 
[[Destiny.Definitions.DestinyTalentNodeStepLightAbilities|Destiny-Definitions-DestinyTalentNodeStepLightAbilities]] | integer:int32 | 
[[Destiny.Definitions.DestinyTalentNodeStepDamageTypes|Destiny-Definitions-DestinyTalentNodeStepDamageTypes]] | integer:int32 | 
[[Destiny.Definitions.DestinyObjectiveStatEntryDefinition|Destiny-Definitions-DestinyObjectiveStatEntryDefinition]] | object | Defines the conditions under which stat modifications will be applied to a Character while (truncated)
[[Destiny.Definitions.DestinyItemInvestmentStatDefinition|Destiny-Definitions-DestinyItemInvestmentStatDefinition]] | object | Represents a "raw" investment stat, before calculated stats are calculated (truncated)
[[Destiny.Definitions.DestinyLocationDefinition|Destiny-Definitions-DestinyLocationDefinition]] | object | A "Location" is a sort of shortcut for referring to a specific (truncated)
[[Destiny.Definitions.DestinyLocationReleaseDefinition|Destiny-Definitions-DestinyLocationReleaseDefinition]] | object | A specific "spot" referred to by a location.  Only one of these can be active at a time for (truncated)
[[Destiny.DestinyActivityNavPointType|Destiny-DestinyActivityNavPointType]] | integer:int32 | 
[[Destiny.Definitions.DestinyDestinationDefinition|Destiny-Definitions-DestinyDestinationDefinition]] | object | On to one of the more confusing subjects of the API.  What is a Destination, and what (truncated)
[[Destiny.Definitions.DestinyActivityGraphListEntryDefinition|Destiny-Definitions-DestinyActivityGraphListEntryDefinition]] | object | Destinations and Activities may have default Activity Graphs that should be shown (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphDefinition|Destiny-Definitions-Director-DestinyActivityGraphDefinition]] | object | Represents a Map View in the director: be them overview views, destination views, or other. (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphNodeDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeDefinition]] | object | This is the position and other data related to nodes in the activity graph that you can click (truncated)
[[Destiny.Definitions.Common.DestinyPositionDefinition|Destiny-Definitions-Common-DestinyPositionDefinition]] | object | 
[[Destiny.Definitions.Director.DestinyActivityGraphNodeFeaturingStateDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeFeaturingStateDefinition]] | object | Nodes can have different visual states.  This object represents a single visual state ("highlight type") (truncated)
[[Destiny.ActivityGraphNodeHighlightType|Destiny-ActivityGraphNodeHighlightType]] | integer:int32 | The various known UI styles in which an item can be highlighted. (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphNodeActivityDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeActivityDefinition]] | object | The actual activity to be redirected to when you click on the node. (truncated)
[[Destiny.Definitions.DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]] | object | The static data about Activities in Destiny 2. (truncated)
[[Destiny.Definitions.DestinyActivityRewardDefinition|Destiny-Definitions-DestinyActivityRewardDefinition]] | object | Activities can refer to one or more sets of tooltip-friendly reward data.  These are the definitions (truncated)
[[Destiny.Definitions.DestinyActivityModifierReferenceDefinition|Destiny-Definitions-DestinyActivityModifierReferenceDefinition]] | object | A reference to an Activity Modifier from another entity, such as an Activity (truncated)
[[Destiny.Definitions.ActivityModifiers.DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]] | object | Modifiers - in Destiny 1, these were referred to as "Skulls" - are changes that can be applied (truncated)
[[Destiny.Definitions.DestinyActivityChallengeDefinition|Destiny-Definitions-DestinyActivityChallengeDefinition]] | object | Represents a reference to a Challenge, which for now is just an Objective.
[[Destiny.Definitions.DestinyActivityUnlockStringDefinition|Destiny-Definitions-DestinyActivityUnlockStringDefinition]] | object | Represents a status string that could be conditionally displayed about an activity. (truncated)
[[Destiny.Definitions.DestinyActivityMatchmakingBlockDefinition|Destiny-Definitions-DestinyActivityMatchmakingBlockDefinition]] | object | Information about matchmaking and party size for the activity.
[[Destiny.Definitions.DestinyActivityGuidedBlockDefinition|Destiny-Definitions-DestinyActivityGuidedBlockDefinition]] | object | Guided Game information for this activity.
[[Destiny.Definitions.DestinyPlaceDefinition|Destiny-Definitions-DestinyPlaceDefinition]] | object | Okay, so Activities (DestinyActivityDefinition) take place in Destinations (truncated)
[[Destiny.Definitions.DestinyActivityTypeDefinition|Destiny-Definitions-DestinyActivityTypeDefinition]] | object | The definition for an Activity Type. (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphArtElementDefinition|Destiny-Definitions-Director-DestinyActivityGraphArtElementDefinition]] | object | These Art Elements are meant to represent one-off visual effects overlaid on the map. (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphConnectionDefinition|Destiny-Definitions-Director-DestinyActivityGraphConnectionDefinition]] | object | Nodes on a graph can be visually connected: this appears to be the information about which nodes to link. (truncated)
[[Destiny.Definitions.Director.DestinyActivityGraphDisplayObjectiveDefinition|Destiny-Definitions-Director-DestinyActivityGraphDisplayObjectiveDefinition]] | object | When a Graph needs to show active Objectives, this defines those objectives as well as an identifier.
[[Destiny.Definitions.Director.DestinyActivityGraphDisplayProgressionDefinition|Destiny-Definitions-Director-DestinyActivityGraphDisplayProgressionDefinition]] | object | When a Graph needs to show active Progressions, this defines those objectives as well as an identifier.
[[Destiny.Definitions.Director.DestinyLinkedGraphDefinition|Destiny-Definitions-Director-DestinyLinkedGraphDefinition]] | object | This describes links between the current graph and others, as well as when that link is relevant.
[[Destiny.Definitions.DestinyUnlockExpressionDefinition|Destiny-Definitions-DestinyUnlockExpressionDefinition]] | object | Where the sausage gets made.  Unlock Expressions are the foundation of the game's gating (truncated)
[[Destiny.Definitions.Director.DestinyLinkedGraphEntryDefinition|Destiny-Definitions-Director-DestinyLinkedGraphEntryDefinition]] | object | 
[[Destiny.Definitions.DestinyDestinationBubbleSettingDefinition|Destiny-Definitions-DestinyDestinationBubbleSettingDefinition]] | object | Human readable data about the bubble.  Combine with DestinyBubbleDefinition - see (truncated)
[[Destiny.Definitions.DestinyBubbleDefinition|Destiny-Definitions-DestinyBubbleDefinition]] | object | Basic identifying data about the bubble.  Combine with DestinyDestinationBubbleSettingDefinition - see (truncated)
[[Destiny.Definitions.Items.DestinyItemPlugDefinition|Destiny-Definitions-Items-DestinyItemPlugDefinition]] | object | If an item is a Plug, its DestinyInventoryItemDefinition.plug property will be populated (truncated)
[[Destiny.Definitions.Items.DestinyPlugRuleDefinition|Destiny-Definitions-Items-DestinyPlugRuleDefinition]] | object | Dictates a rule around whether the plug is enabled or insertable. (truncated)
[[Destiny.Definitions.DestinyMaterialRequirementSetDefinition|Destiny-Definitions-DestinyMaterialRequirementSetDefinition]] | object | Represent a set of material requirements: Items that either need to be owned or need to be consumed (truncated)
[[Destiny.Definitions.DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]] | object | Many actions relating to items require you to expend materials: (truncated)
[[Destiny.Definitions.DestinyItemGearsetBlockDefinition|Destiny-Definitions-DestinyItemGearsetBlockDefinition]] | object | If an item has a related gearset, this is the list of items in that set, and an unlock expression (truncated)
[[Destiny.Definitions.DestinyItemSackBlockDefinition|Destiny-Definitions-DestinyItemSackBlockDefinition]] | object | Some items are "sacks" - they can be "opened" to produce other items. (truncated)
[[Destiny.Definitions.DestinyItemSocketBlockDefinition|Destiny-Definitions-DestinyItemSocketBlockDefinition]] | object | If defined, the item has at least one socket.
[[Destiny.Definitions.DestinyItemSocketEntryDefinition|Destiny-Definitions-DestinyItemSocketEntryDefinition]] | object | The definition information for a specific socket on an item. (truncated)
[[Destiny.Definitions.DestinyItemSocketEntryPlugItemDefinition|Destiny-Definitions-DestinyItemSocketEntryPlugItemDefinition]] | object | The definition of a known, reusable plug that can be applied to a socket.
[[Destiny.Definitions.Sockets.DestinySocketTypeDefinition|Destiny-Definitions-Sockets-DestinySocketTypeDefinition]] | object | All Sockets have a "Type": a set of common properties that determine when the socket allows (truncated)
[[Destiny.Definitions.Sockets.DestinyInsertPlugActionDefinition|Destiny-Definitions-Sockets-DestinyInsertPlugActionDefinition]] | object | Data related to what happens while a plug is being inserted, mostly for UI purposes.
[[Destiny.Definitions.Sockets.DestinyPlugWhitelistEntryDefinition|Destiny-Definitions-Sockets-DestinyPlugWhitelistEntryDefinition]] | object | Defines a plug "Category" that is allowed to be plugged into a socket of this type. (truncated)
[[Destiny.DestinySocketVisibility|Destiny-DestinySocketVisibility]] | integer:int32 | 
[[Destiny.Definitions.DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]] | object | Sockets are grouped into categories in the UI.  These define which category (truncated)
[[Destiny.Definitions.DestinyItemSummaryBlockDefinition|Destiny-Definitions-DestinyItemSummaryBlockDefinition]] | object | This appears to be information used when rendering rewards.  We don't currently use it on BNet.
[[Destiny.Definitions.DestinyItemTalentGridBlockDefinition|Destiny-Definitions-DestinyItemTalentGridBlockDefinition]] | object | This defines information that can only come from a talent grid on an item. (truncated)
[[Destiny.Definitions.DestinyTalentGridDefinition|Destiny-Definitions-DestinyTalentGridDefinition]] | object | The time has unfortunately come to talk about Talent Grids. (truncated)
[[Destiny.Definitions.DestinyTalentNodeDefinition|Destiny-Definitions-DestinyTalentNodeDefinition]] | object | Talent Grids on items have Nodes.  These nodes have positions in the talent grid's UI, (truncated)
[[Destiny.Definitions.DestinyNodeActivationRequirement|Destiny-Definitions-DestinyNodeActivationRequirement]] | object | Talent nodes have requirements that must be met before they can be activated. (truncated)
[[Destiny.Definitions.DestinyNodeStepDefinition|Destiny-Definitions-DestinyNodeStepDefinition]] | object | This defines the properties of a "Talent Node Step".  When you see a talent node (truncated)
[[Destiny.Definitions.DestinyNodeSocketReplaceResponse|Destiny-Definitions-DestinyNodeSocketReplaceResponse]] | object | This is a bit of an odd duck.  Apparently, if talent nodes steps have this data, the game will go through on (truncated)
[[Destiny.Definitions.DestinyDamageTypeDefinition|Destiny-Definitions-DestinyDamageTypeDefinition]] | object | All damage types that are possible in the game are defined here, along with localized info and icons as needed.
[[Destiny.Definitions.Lore.DestinyLoreDefinition|Destiny-Definitions-Lore-DestinyLoreDefinition]] | object | These are definitions for in-game "Lore," meant to be narrative enhancements of the game experience. (truncated)
[[Destiny.Definitions.DestinyTalentNodeExclusiveSetDefinition|Destiny-Definitions-DestinyTalentNodeExclusiveSetDefinition]] | object | The list of indexes into the Talent Grid's "nodes" property for nodes in this (truncated)
[[Destiny.Definitions.DestinyTalentExclusiveGroup|Destiny-Definitions-DestinyTalentExclusiveGroup]] | object | As of Destiny 2, nodes can exist as part of "Exclusive Groups".  These differ from exclusive sets in that, (truncated)
[[Destiny.Definitions.DestinyTalentNodeCategory|Destiny-Definitions-DestinyTalentNodeCategory]] | object | An artificial construct provided by Bungie.Net, where we attempt to group talent nodes (truncated)
[[Destiny.Definitions.DestinyItemPerkEntryDefinition|Destiny-Definitions-DestinyItemPerkEntryDefinition]] | object | An intrinsic perk on an item, and the requirements for it to be activated.
[[Destiny.Definitions.Animations.DestinyAnimationReference|Destiny-Definitions-Animations-DestinyAnimationReference]] | object | 
[[Links.HyperlinkReference|Links-HyperlinkReference]] | object | 
[[Destiny.SpecialItemType|Destiny-SpecialItemType]] | integer:int32 | As you run into items that need to be classified for Milestone purposes in ways (truncated)
[[Destiny.DestinyItemType|Destiny-DestinyItemType]] | integer:int32 | An enumeration that indicates the high-level "type" of the item, attempting to iron out (truncated)
[[Destiny.DestinyItemSubType|Destiny-DestinyItemSubType]] | integer:int32 | This Enumeration further classifies items by more specific categorizations than (truncated)
[[Destiny.DestinyClass|Destiny-DestinyClass]] | integer:int32 | 
[[Destiny.Definitions.DestinyItemCategoryDefinition|Destiny-Definitions-DestinyItemCategoryDefinition]] | object | In an attempt to categorize items by type, usage, and other interesting properties, we created (truncated)
[[GroupsV2.ClanBanner|GroupsV2-ClanBanner]] | object | 
[[GroupsV2.GroupMember|GroupsV2-GroupMember]] | object | 
[[GroupsV2.GroupAllianceStatus|GroupsV2-GroupAllianceStatus]] | integer:int32 | 
[[GroupsV2.GroupPotentialMember|GroupsV2-GroupPotentialMember]] | object | 
[[GroupsV2.GroupPotentialMemberStatus|GroupsV2-GroupPotentialMemberStatus]] | integer:int32 | 
[[Tags.Models.Contracts.TagResponse|Tags-Models-Contracts-TagResponse]] | object | 
[[Forum.PollResponse|Forum-PollResponse]] | object | 
[[Forum.PollResult|Forum-PollResult]] | object | 
[[Forum.ForumRecruitmentDetail|Forum-ForumRecruitmentDetail]] | object | 
[[Forum.ForumRecruitmentIntensityLabel|Forum-ForumRecruitmentIntensityLabel]] | integer:byte | 
[[Forum.ForumRecruitmentToneLabel|Forum-ForumRecruitmentToneLabel]] | integer:byte | 
[[Queries.PagedQuery|Queries-PagedQuery]] | object | 
[[Forum.ForumPostSortEnum|Forum-ForumPostSortEnum]] | integer:int32 | 
[[Messages.Responses.SaveMessageResult|Messages-Responses-SaveMessageResult]] | object | 
[[Destiny.Config.DestinyManifest|Destiny-Config-DestinyManifest]] | object | DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.
[[Destiny.Config.GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]] | object | 
[[Destiny.Responses.DestinyProfileResponse|Destiny-Responses-DestinyProfileResponse]] | object | The response for GetDestinyProfile, with components for character and item-level data.
[[Destiny.Entities.Profiles.DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]] | object | For now, this isn't used for much: it's a record of the recent refundable purchases (truncated)
[[Destiny.Vendors.DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]] | object | If a character purchased an item that is refundable, a Vendor Receipt will be created on the user's Destiny Profile. (truncated)
[[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyVendorReceiptsComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-]] | object | 
[[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | integer:int32 | A set of flags for reason(s) why the component populated (truncated)
[[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]] | object | A list of minimal information for items in an inventory: be it a character's inventory, or a Profile's inventory. (truncated)
[[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]] | object | The base item component, filled with properties that are generally useful to know in any item request or that (truncated)
[[Destiny.ItemBindStatus|Destiny-ItemBindStatus]] | integer:int32 | 
[[Destiny.TransferStatuses|Destiny-TransferStatuses]] | integer:int32 | Whether you can transfer an item, and why not if you can't.
[[Destiny.ItemState|Destiny-ItemState]] | integer:int32 | 
[[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]] | object | 
[[Destiny.Entities.Profiles.DestinyProfileComponent|Destiny-Entities-Profiles-DestinyProfileComponent]] | object | The most essential summary information about a Profile (in Destiny 1, we called these "Accounts").
[[Destiny.DestinyGameVersions|Destiny-DestinyGameVersions]] | integer:int32 | A flags enumeration indicating the versions of the game that a given user has purchased.
[[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyProfileComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyProfileComponent-]] | object | 
[[Destiny.Components.Kiosks.DestinyKiosksComponent|Destiny-Components-Kiosks-DestinyKiosksComponent]] | object | A Kiosk is a Vendor (DestinyVendorDefinition) that sells items based on whether you have (truncated)
[[Destiny.Components.Kiosks.DestinyKioskItem|Destiny-Components-Kiosks-DestinyKioskItem]] | object | 
[[SingleComponentResponse&lt;Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|SingleComponentResponse-Destiny-Components-Kiosks-DestinyKiosksComponent-]] | object | 
[[Destiny.Entities.Characters.DestinyCharacterComponent|Destiny-Entities-Characters-DestinyCharacterComponent]] | object | This component contains base properties of the character.  You'll probably want to always request this component, (truncated)
[[Destiny.DestinyRace|Destiny-DestinyRace]] | integer:int32 | 
[[Destiny.DestinyGender|Destiny-DestinyGender]] | integer:int32 | 
[[Destiny.Definitions.DestinyRaceDefinition|Destiny-Definitions-DestinyRaceDefinition]] | object | In Destiny, "Races" are really more like "Species".  Sort of.  I mean, are the Awoken a separate species from (truncated)
[[Destiny.Definitions.DestinyGenderDefinition|Destiny-Definitions-DestinyGenderDefinition]] | object | Gender is a social construct, and as such we have definitions for Genders.  Right now there happens (truncated)
[[Destiny.Definitions.DestinyClassDefinition|Destiny-Definitions-DestinyClassDefinition]] | object | Defines a Character Class in Destiny 2.  These are types of characters you can play, like (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterComponent-]] | object | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Inventory-DestinyInventoryComponent-]] | object | 
[[Destiny.Entities.Characters.DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]] | object | This component returns anything that could be considered "Progression" on a user: data (truncated)
[[Destiny.Progression.DestinyFactionProgression|Destiny-Progression-DestinyFactionProgression]] | object | Mostly for historical purposes, we segregate Faction progressions from other progressions. (truncated)
[[Destiny.Milestones.DestinyMilestone|Destiny-Milestones-DestinyMilestone]] | object | Represents a runtime instance of a user's milestone status. (truncated)
[[Destiny.Milestones.DestinyMilestoneQuest|Destiny-Milestones-DestinyMilestoneQuest]] | object | If a Milestone has one or more Quests, this will contain the live information for the character's status with (truncated)
[[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]] | object | Data regarding the progress of a Quest for a specific character. (truncated)
[[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]] | object | Returns data about a character's status with a given Objective. (truncated)
[[Destiny.Milestones.DestinyMilestoneActivity|Destiny-Milestones-DestinyMilestoneActivity]] | object | Sometimes, we know the specific activity that the Milestone wants you to play. (truncated)
[[Destiny.Milestones.DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]] | object | Represents custom data that we know about an individual variant of an activity.
[[Destiny.Milestones.DestinyMilestoneActivityCompletionStatus|Destiny-Milestones-DestinyMilestoneActivityCompletionStatus]] | object | Represents this player's personal completion status for the Activity under a Milestone, if the (truncated)
[[Destiny.Milestones.DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]] | object | Represents whatever information we can return about an explicit phase in an activity. (truncated)
[[Destiny.Challenges.DestinyChallengeStatus|Destiny-Challenges-DestinyChallengeStatus]] | object | Represents the status and other related information for a challenge that is - or was - available (truncated)
[[Destiny.Milestones.DestinyMilestoneRewardCategory|Destiny-Milestones-DestinyMilestoneRewardCategory]] | object | Represents a category of "summary" rewards that can be earned for the Milestone regardless of (truncated)
[[Destiny.Milestones.DestinyMilestoneRewardEntry|Destiny-Milestones-DestinyMilestoneRewardEntry]] | object | The character-specific data for a milestone's reward entry.  See DestinyMilestoneDefinition for (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneDefinition|Destiny-Definitions-Milestones-DestinyMilestoneDefinition]] | object | Milestones are an in-game concept where they're attempting to tell you what you can do next in-game. (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneType|Destiny-Definitions-Milestones-DestinyMilestoneType]] | integer:int32 | The type of milestone.  Milestones can be Tutorials, one-time/triggered/non-repeating but not necessarily tutorials, (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneQuestDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition]] | object | Any data we need to figure out whether this Quest Item is the currently active one for the conceptual Milestone. (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardsDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition]] | object | If rewards are given in a quest - as opposed to overall in the entire Milestone - there's way less (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]] | object | A subclass of DestinyItemQuantity, that provides not just the item and its quantity (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneActivityDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityDefinition]] | object | Milestones can have associated activities which provide additional information about the context, challenges, modifiers, state etc... (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneActivityVariantDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityVariantDefinition]] | object | Represents a variant on an activity for a Milestone: a specific difficulty tier, or a specific activity variant for example. (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneRewardCategoryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition]] | object | The definition of a category of rewards, that contains many individual rewards.
[[Destiny.Definitions.Milestones.DestinyMilestoneRewardEntryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardEntryDefinition]] | object | The definition of a specific reward, which may be contained in a category of rewards and (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneVendorDefinition|Destiny-Definitions-Milestones-DestinyMilestoneVendorDefinition]] | object | If the Milestone or a component has vendors whose inventories could/should be displayed that are relevant to it, (truncated)
[[Destiny.Definitions.Milestones.DestinyMilestoneValueDefinition|Destiny-Definitions-Milestones-DestinyMilestoneValueDefinition]] | object | The definition for information related to a key/value pair that is relevant for a particular Milestone or (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]] | object | 
[[Destiny.Entities.Characters.DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]] | object | Only really useful if you're attempting to render the character's current appearance in 3D, (truncated)
[[Destiny.Character.DestinyCharacterCustomization|Destiny-Character-DestinyCharacterCustomization]] | object | Raw data about the customization options chosen for a character's face and appearance. (truncated)
[[Destiny.Character.DestinyCharacterPeerView|Destiny-Character-DestinyCharacterPeerView]] | object | A minimal view of a character's equipped items, for the purpose of rendering a summary (truncated)
[[Destiny.Character.DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]] | object | Bare minimum summary information for an item, for the sake of 3D rendering the item.
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]] | object | 
[[Destiny.Entities.Characters.DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]] | object | This component holds activity data for a character.  It will tell you about the character's current activity status, (truncated)
[[Destiny.DestinyActivity|Destiny-DestinyActivity]] | object | Represents the "Live" data that we can obtain about a Character's status with a specific Activity. (truncated)
[[Destiny.DestinyActivityDifficultyTier|Destiny-DestinyActivityDifficultyTier]] | integer:int32 | An enumeration representing the potential difficulty levels of an activity. (truncated)
[[Destiny.Definitions.DestinyActivityModeDefinition|Destiny-Definitions-DestinyActivityModeDefinition]] | object | 
[[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]] | integer:int32 | 
[[Destiny.DestinyActivityModeCategory|Destiny-DestinyActivityModeCategory]] | integer:int32 | Activity Modes are grouped into a few possible broad categories.
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]] | object | 
[[DictionaryComponentResponse&lt;int64,Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Components-Kiosks-DestinyKiosksComponent-]] | object | 
[[DestinyItemComponentSet&lt;int64&gt;|DestinyItemComponentSet-int64-]] | object | 
[[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]] | object | If an item is "instanced", this will contain information about the item's instance that doesn't fit easily (truncated)
[[Destiny.DestinyStat|Destiny-DestinyStat]] | object | Represents a stat on an item *or* Character (NOT a Historical Stat, but a physical attribute stat like Attack, Defense etc...)
[[Destiny.EquipFailureReason|Destiny-EquipFailureReason]] | integer:int32 | The reasons why an item cannot be equipped, if any.  Many flags can be set, or "None" if
[[Destiny.Definitions.DestinyUnlockDefinition|Destiny-Definitions-DestinyUnlockDefinition]] | object | Unlock Flags are small bits (literally, a bit, as in a boolean value) that the game server (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]] | object | Items can have objectives and progression.  When you request this block, you will obtain (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]] | object | Instanced items can have perks: benefits that the item bestows. (truncated)
[[Destiny.Perks.DestinyPerkReference|Destiny-Perks-DestinyPerkReference]] | object | The list of perks to display in an item tooltip - and whether or not they have been activated. (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemPerksComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]] | object | Many items can be rendered in 3D.  When you request this block, you will obtain (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemRenderComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]] | object | If you want the stats on an item's instanced data, get this component. (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemStatsComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]] | object | Instanced items can have sockets, which are slots on the item where plugs can be inserted. (truncated)
[[Destiny.Entities.Items.DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]] | object | The status of a given item's socket.  (which plug is inserted, if any: whether it is enabled, what "reusable" (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | object | 
[[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]] | object | Well, we're here in Destiny 2, and Talent Grids are unfortunately still around. (truncated)
[[Destiny.DestinyTalentNode|Destiny-DestinyTalentNode]] | object | I see you've come to find out more about Talent Nodes.  I'm so sorry. (truncated)
[[Destiny.DestinyTalentNodeState|Destiny-DestinyTalentNodeState]] | integer:int32 | 
[[Destiny.DestinyTalentNodeStatBlock|Destiny-DestinyTalentNodeStatBlock]] | object | This property has some history.  A talent grid can provide stats on both the item it's related to and (truncated)
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | object | 
[[Destiny.Components.Items.DestinyItemPlugComponent|Destiny-Components-Items-DestinyItemPlugComponent]] | object | Plugs are non-instanced items that can provide Stat and Perk benefits when socketed into an instanced item. (truncated)
[[DictionaryComponentResponse&lt;uint32,Destiny.Components.Items.DestinyItemPlugComponent&gt;|DictionaryComponentResponse-uint32-Destiny-Components-Items-DestinyItemPlugComponent-]] | object | 
[[Destiny.Responses.DestinyCharacterResponse|Destiny-Responses-DestinyCharacterResponse]] | object | The response contract for GetDestinyCharacter, with components that can be returned for character (truncated)
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]] | object | 
[[Destiny.Responses.DestinyItemResponse|Destiny-Responses-DestinyItemResponse]] | object | The response object for retrieving an individual instanced item.  None of these components are relevant (truncated)
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | object | 
[[Destiny.Responses.DestinyVendorResponse|Destiny-Responses-DestinyVendorResponse]] | object | A response containing all of the components for a vendor.
[[Destiny.Entities.Vendors.DestinyVendorComponent|Destiny-Entities-Vendors-DestinyVendorComponent]] | object | This component contains essential/summary information about the vendor.
[[User.AckState|User-AckState]] | object | 
[[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorComponent-]] | object | 
[[Destiny.Entities.Vendors.DestinyVendorCategoriesComponent|Destiny-Entities-Vendors-DestinyVendorCategoriesComponent]] | object | A vendor can have many categories of items that they sell.  This component will return the category information (truncated)
[[Destiny.Entities.Vendors.DestinyVendorCategory|Destiny-Entities-Vendors-DestinyVendorCategory]] | object | Information about the category and items currently sold in that category.
[[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorCategoriesComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorCategoriesComponent-]] | object | 
[[Destiny.Entities.Vendors.DestinyVendorSaleItemComponent|Destiny-Entities-Vendors-DestinyVendorSaleItemComponent]] | object | Request this component if you want the details about an item being sold in relation to the character (truncated)
[[Destiny.VendorItemStatus|Destiny-VendorItemStatus]] | integer:int32 | 
[[Destiny.DestinyUnlockStatus|Destiny-DestinyUnlockStatus]] | object | Indicates the status of an "Unlock Flag" on a Character or Profile. (truncated)
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Vendors-DestinyVendorSaleItemComponent-]] | object | 
[[DestinyItemComponentSet&lt;int32&gt;|DestinyItemComponentSet-int32-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemPerksComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemRenderComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemStatsComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | object | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | object | 
[[Destiny.Requests.DestinyItemTransferRequest|Destiny-Requests-DestinyItemTransferRequest]] | object | 
[[Destiny.Requests.Actions.DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]] | object | 
[[Destiny.DestinyEquipItemResults|Destiny-DestinyEquipItemResults]] | object | The results of a bulk Equipping operation performed through the Destiny API.
[[Destiny.DestinyEquipItemResult|Destiny-DestinyEquipItemResult]] | object | The results of an Equipping operation performed through the Destiny API.
[[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]] | integer:int32 | 
[[Destiny.Requests.Actions.DestinyItemSetActionRequest|Destiny-Requests-Actions-DestinyItemSetActionRequest]] | object | 
[[Destiny.Requests.Actions.DestinyItemStateRequest|Destiny-Requests-Actions-DestinyItemStateRequest]] | object | 
[[Destiny.HistoricalStats.DestinyPostGameCarnageReportData|Destiny-HistoricalStats-DestinyPostGameCarnageReportData]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]] | object | 
[[Destiny.HistoricalStats.DestinyPostGameCarnageReportEntry|Destiny-HistoricalStats-DestinyPostGameCarnageReportEntry]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsValuePair|Destiny-HistoricalStats-DestinyHistoricalStatsValuePair]] | object | 
[[Destiny.HistoricalStats.DestinyPlayer|Destiny-HistoricalStats-DestinyPlayer]] | object | 
[[Destiny.HistoricalStats.DestinyPostGameCarnageReportExtendedData|Destiny-HistoricalStats-DestinyPostGameCarnageReportExtendedData]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalWeaponStats|Destiny-HistoricalStats-DestinyHistoricalWeaponStats]] | object | 
[[Destiny.HistoricalStats.DestinyPostGameCarnageReportTeamEntry|Destiny-HistoricalStats-DestinyPostGameCarnageReportTeamEntry]] | object | 
[[Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition|Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition]] | object | 
[[Destiny.HistoricalStats.Definitions.DestinyStatsGroupType|Destiny-HistoricalStats-Definitions-DestinyStatsGroupType]] | integer:int32 | 
[[Destiny.HistoricalStats.Definitions.PeriodType&#91;&#93;|Destiny-HistoricalStats-Definitions-PeriodType--]] | [[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]][] | 
[[Destiny.HistoricalStats.Definitions.DestinyActivityModeType&#91;&#93;|Destiny-HistoricalStats-Definitions-DestinyActivityModeType--]] | [[Destiny.HistoricalStats.Definitions.DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]][] | 
[[Destiny.HistoricalStats.Definitions.DestinyStatsCategoryType|Destiny-HistoricalStats-Definitions-DestinyStatsCategoryType]] | integer:int32 | 
[[Destiny.HistoricalStats.Definitions.UnitType|Destiny-HistoricalStats-Definitions-UnitType]] | integer:int32 | 
[[Destiny.HistoricalStats.Definitions.DestinyStatsMergeMethod|Destiny-HistoricalStats-Definitions-DestinyStatsMergeMethod]] | integer:int32 | 
[[Destiny.HistoricalStats.DestinyLeaderboardResults|Destiny-HistoricalStats-DestinyLeaderboardResults]] | Dictionary<string,Dictionary<string,[[Destiny.HistoricalStats.DestinyLeaderboard|Destiny-HistoricalStats-DestinyLeaderboard]]>> | 
[[Destiny.HistoricalStats.DestinyClanAggregateStat|Destiny-HistoricalStats-DestinyClanAggregateStat]] | object | 
[[Destiny.Definitions.DestinyEntitySearchResult|Destiny-Definitions-DestinyEntitySearchResult]] | object | The results of a search for Destiny content.  This will be improved on over time, (truncated)
[[Destiny.Definitions.DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]] | object | An individual Destiny Entity returned from the entity search.
[[SearchResult&lt;Destiny.Definitions.DestinyEntitySearchResultItem&gt;|SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-]] | object | 
[[Destiny.HistoricalStats.Definitions.PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]] | integer:int32 | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsResults|Destiny-HistoricalStats-DestinyHistoricalStatsResults]] | Dictionary<string,[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]]> | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult|Destiny-HistoricalStats-DestinyHistoricalStatsAccountResult]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter|Destiny-HistoricalStats-DestinyHistoricalStatsPerCharacter]] | object | 
[[Destiny.HistoricalStats.DestinyActivityHistoryResults|Destiny-HistoricalStats-DestinyActivityHistoryResults]] | object | 
[[Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData|Destiny-HistoricalStats-DestinyHistoricalWeaponStatsData]] | object | 
[[Destiny.HistoricalStats.DestinyAggregateActivityResults|Destiny-HistoricalStats-DestinyAggregateActivityResults]] | object | 
[[Destiny.HistoricalStats.DestinyAggregateActivityStats|Destiny-HistoricalStats-DestinyAggregateActivityStats]] | object | 
[[Destiny.Milestones.DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]] | object | Represents localized, extended content related to Milestones. (truncated)
[[Destiny.Milestones.DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]] | object | Part of our dynamic, localized Milestone content is arbitrary categories of items. (truncated)
[[Destiny.Milestones.DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]] | object | Information about milestones, presented in a character state-agnostic manner. (truncated)
[[Destiny.Milestones.DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]] | object | 
[[Destiny.Milestones.DestinyPublicMilestoneActivity|Destiny-Milestones-DestinyPublicMilestoneActivity]] | object | A milestone may have one or more conceptual Activities associated with it, and each of those conceptual (truncated)
[[Destiny.Milestones.DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]] | object | Represents a variant of an activity that's relevant to a milestone.
[[Destiny.Milestones.DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]] | object | A Milestone can have many Challenges.  Challenges are just extra Objectives that provide (truncated)
[[Forum.CommunityContentSortMode|Forum-CommunityContentSortMode]] | integer:byte | 
[[Community.CommunityStatusSort|Community-CommunityStatusSort]] | integer:int32 | 
[[Community.CommunityLiveStatus|Community-CommunityLiveStatus]] | object | 
[[SearchResult&lt;Community.CommunityLiveStatus&gt;|SearchResult-Community-CommunityLiveStatus-]] | object | 
[[Trending.TrendingCategories|Trending-TrendingCategories]] | object | 
[[Trending.TrendingCategory|Trending-TrendingCategory]] | object | 
[[Trending.TrendingEntry|Trending-TrendingEntry]] | object | The list entry view for trending items.  Returns just enough to show the item on the trending page.
[[Trending.TrendingEntryType|Trending-TrendingEntryType]] | integer:int32 | The known entity types that you can have returned from Trending.
[[SearchResult&lt;Trending.TrendingEntry&gt;|SearchResult-Trending-TrendingEntry-]] | object | 
[[Trending.TrendingDetail|Trending-TrendingDetail]] | object | 
[[Trending.TrendingEntryNews|Trending-TrendingEntryNews]] | object | 
[[Content.ContentItemPublicContract|Content-ContentItemPublicContract]] | object | 
[[Content.ContentRepresentation|Content-ContentRepresentation]] | object | 
[[Content.CommentSummary|Content-CommentSummary]] | object | 
[[Trending.TrendingEntrySupportArticle|Trending-TrendingEntrySupportArticle]] | object | 
[[Trending.TrendingEntryDestinyItem|Trending-TrendingEntryDestinyItem]] | object | 
[[Trending.TrendingEntryDestinyActivity|Trending-TrendingEntryDestinyActivity]] | object | 
[[Destiny.Activities.DestinyPublicActivityStatus|Destiny-Activities-DestinyPublicActivityStatus]] | object | Represents the public-facing status of an activity: any data about what is currently active in the (truncated)
[[Trending.TrendingEntryDestinyRitual|Trending-TrendingEntryDestinyRitual]] | object | 
[[Trending.TrendingEntryCommunityCreation|Trending-TrendingEntryCommunityCreation]] | object | 
[[Trending.TrendingEntryCommunityStream|Trending-TrendingEntryCommunityStream]] | object | 

## <a name="Responses"></a>Responses
Name | Response Type | Type | Description
---- | ------------- | ---- | -----------
[[User.GeneralUser|User-GeneralUser]] | application/json | object | 
[[List&lt;User.Models.UserAlias&gt;|List-User-Models-UserAlias-]] | application/json | object | 
[[List&lt;User.GeneralUser&gt;|List-User-GeneralUser-]] | application/json | object | 
[[List&lt;Config.UserTheme&gt;|List-Config-UserTheme-]] | application/json | object | 
[[User.UserMembershipData|User-UserMembershipData]] | application/json | object | 
[[CEList&lt;Partnerships.PublicPartnershipDetail&gt;|CEList-Partnerships-PublicPartnershipDetail-]] | application/json | object | 
[[Forum.PostSearchResponse|Forum-PostSearchResponse]] | application/json | object | 
[[int64|int64]] | application/json | object | 
[[List&lt;Tags.Models.Contracts.TagResponse&gt;|List-Tags-Models-Contracts-TagResponse-]] | application/json | object | 
[[Forum.ForumRecruitmentDetail|Forum-ForumRecruitmentDetail]] | application/json | object | 
[[Messages.Responses.SaveMessageResult|Messages-Responses-SaveMessageResult]] | application/json | object | 
[[CEList&lt;Forum.ForumRecruitmentDetail&gt;|CEList-Forum-ForumRecruitmentDetail-]] | application/json | object | 
[[Destiny.Config.DestinyManifest|Destiny-Config-DestinyManifest]] | application/json | object | DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.
[[IEnumerable&lt;User.UserInfoCard&gt;|IEnumerable-User-UserInfoCard-]] | application/json | object | 
[[Destiny.Responses.DestinyProfileResponse|Destiny-Responses-DestinyProfileResponse]] | application/json | object | The response for GetDestinyProfile, with components for character and item-level data.
[[Destiny.Responses.DestinyCharacterResponse|Destiny-Responses-DestinyCharacterResponse]] | application/json | object | The response contract for GetDestinyCharacter, with components that can be returned for character (truncated)
[[Destiny.Milestones.DestinyMilestone|Destiny-Milestones-DestinyMilestone]] | application/json | object | Represents a runtime instance of a user's milestone status. (truncated)
[[Destiny.Responses.DestinyItemResponse|Destiny-Responses-DestinyItemResponse]] | application/json | object | The response object for retrieving an individual instanced item.  None of these components are relevant (truncated)
[[List&lt;Destiny.Responses.DestinyVendorResponse&gt;|List-Destiny-Responses-DestinyVendorResponse-]] | application/json | object | 
[[Destiny.Responses.DestinyVendorResponse|Destiny-Responses-DestinyVendorResponse]] | application/json | object | A response containing all of the components for a vendor.
[[int32|int32]] | application/json | object | 
[[Destiny.DestinyEquipItemResults|Destiny-DestinyEquipItemResults]] | application/json | object | The results of a bulk Equipping operation performed through the Destiny API.
[[Destiny.HistoricalStats.DestinyPostGameCarnageReportData|Destiny-HistoricalStats-DestinyPostGameCarnageReportData]] | application/json | object | 
[[ReadOnlyDictionary&lt;string,Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition&gt;|ReadOnlyDictionary-string-Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition-]] | application/json | object | 
[[Destiny.HistoricalStats.DestinyLeaderboardResults|Destiny-HistoricalStats-DestinyLeaderboardResults]] | application/json | object | 
[[List&lt;Destiny.HistoricalStats.DestinyClanAggregateStat&gt;|List-Destiny-HistoricalStats-DestinyClanAggregateStat-]] | application/json | object | 
[[Destiny.Definitions.DestinyEntitySearchResult|Destiny-Definitions-DestinyEntitySearchResult]] | application/json | object | The results of a search for Destiny content.  This will be improved on over time, (truncated)
[[Destiny.HistoricalStats.DestinyHistoricalStatsResults|Destiny-HistoricalStats-DestinyHistoricalStatsResults]] | application/json | object | 
[[Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult|Destiny-HistoricalStats-DestinyHistoricalStatsAccountResult]] | application/json | object | 
[[Destiny.HistoricalStats.DestinyActivityHistoryResults|Destiny-HistoricalStats-DestinyActivityHistoryResults]] | application/json | object | 
[[Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData|Destiny-HistoricalStats-DestinyHistoricalWeaponStatsData]] | application/json | object | 
[[Destiny.HistoricalStats.DestinyAggregateActivityResults|Destiny-HistoricalStats-DestinyAggregateActivityResults]] | application/json | object | 
[[Destiny.Milestones.DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]] | application/json | object | Represents localized, extended content related to Milestones. (truncated)
[[Dictionary&lt;uint32,Destiny.Milestones.DestinyPublicMilestone&gt;|Dictionary-uint32-Destiny-Milestones-DestinyPublicMilestone-]] | application/json | object | 
[[SearchResult&lt;Community.CommunityLiveStatus&gt;|SearchResult-Community-CommunityLiveStatus-]] | application/json | object | 
[[Community.CommunityLiveStatus|Community-CommunityLiveStatus]] | application/json | object | 
[[Trending.TrendingCategories|Trending-TrendingCategories]] | application/json | object | 
[[SearchResult&lt;Trending.TrendingEntry&gt;|SearchResult-Trending-TrendingEntry-]] | application/json | object | 
[[Trending.TrendingDetail|Trending-TrendingDetail]] | application/json | object | 

## <a name="Headers"></a>Headers
Name | Schema | Required | Description
---- | ------ | -------- | -----------
X-API-Key | string | Yes | When you have registered an Application at https://www.bungie.net/en/Application, you will receive an API key.  You should pass it in via this header with every request.

## <a name="SecuritySchemas"></a>Security Schemas
Name | Type | Description
---- | ---- | -----------
apiKey | apiKey | Every request requires an API key.  To get an API key, register a new application at https://www.bungie.net/en/Application.
oauth2 | oauth2 | For requests that require Authentication, you will need to have your users authenticate via our OAuth mechanisms.
