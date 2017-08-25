<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## <a name="Schemas"></a>Schemas
Name | Type | Description
---- | ---- | -----------
[#/components/schemas/User.GeneralUser] | object |  
[#/components/schemas/User.UserToUserContext] | object |  
[#/components/schemas/Ignores.IgnoreResponse] | object |  
[#/components/schemas/Ignores.IgnoreStatus] | integer:int32 |  
[#/components/schemas/User.Models.UserAlias] | object |  
[#/components/schemas/Config.UserTheme] | object |  
[#/components/schemas/BungieMembershipType] | integer:int32 | The types of membership the Accounts system supports.  This is the external facing enum used in place of the internal-only Bungie.SharedDefinitions.MembershipType.
[#/components/schemas/User.UserMembershipData] | object |  
[#/components/schemas/User.UserInfoCard] | object | This contract supplies basic information commonly used to display a minimal amount of information about  (truncated)
[#/components/schemas/Partnerships.PublicPartnershipDetail] | object | All the partnership info that's fit to expose externally, if we care to do so.
[#/components/schemas/Partnerships.PartnershipType] | integer:int32 | Representing external partners to which BNet users can link accounts, but that (truncated)
[#/components/schemas/Forum.ForumTopicsCategoryFiltersEnum] | integer:int32 |  
[#/components/schemas/Forum.ForumTopicsQuickDateEnum] | integer:int32 |  
[#/components/schemas/Forum.ForumTopicsSortEnum] | integer:byte |  
[#/components/schemas/Forum.PostSearchResponse] | object |  
[#/components/schemas/Forum.PostResponse] | object |  
[#/components/schemas/Forum.ForumMediaType] | integer:int32 |  
[#/components/schemas/Forum.ForumPostPopularity] | integer:int32 |  
[#/components/schemas/Forum.ForumPostCategoryEnums] | integer:int32 |  
[#/components/schemas/Forum.ForumFlagsEnum] | integer:int32 |  
[#/components/schemas/GroupsV2.GroupResponse] | object |  
[#/components/schemas/GroupsV2.GroupV2] | object |  
[#/components/schemas/GroupsV2.GroupType] | integer:int32 |  
[#/components/schemas/GroupsV2.ChatSecuritySetting] | integer:int32 |  
[#/components/schemas/GroupsV2.GroupHomepage] | integer:int32 |  
[#/components/schemas/GroupsV2.MembershipOption] | integer:int32 |  
[#/components/schemas/GroupsV2.GroupPostPublicity] | integer:int32 |  
[#/components/schemas/GroupsV2.GroupFeatures] | object |  
[#/components/schemas/GroupsV2.Capabilities] | integer:int32 |  
[#/components/schemas/BungieMembershipType[]] | [#/components/schemas/BungieMembershipType][] |  
[#/components/schemas/GroupsV2.HostGuidedGamesPermissionLevel] | integer:int32 | Used for setting the guided game permission level override (admins and founders can always host guided games).
[#/components/schemas/GroupsV2.RuntimeGroupMemberType] | integer:int32 | The member levels used by all V2 Groups API.  Individual group types use their own mappings in their (truncated)
[#/components/schemas/GroupsV2.GroupV2ClanInfoAndInvestment] | object | The same as GroupV2ClanInfo, but includes any investment data.
[#/components/schemas/Destiny.DestinyProgression] | object | Information about a current character's status with a Progression. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyProgressionDefinition] | object | A "Progression" in Destiny is best explained by an example. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyProgressionDisplayPropertiesDefinition] | object |  
[#/components/schemas/Destiny.DestinyProgressionScope] | integer:int32 | There are many Progressions in Destiny (think Character Level, or Reputation). (truncated)
[#/components/schemas/Destiny.Definitions.DestinyProgressionStepDefinition] | object | This defines a single Step in a progression (which roughly equates to a level.  See DestinyProgressionDefinition (truncated)
[#/components/schemas/Destiny.DestinyProgressionStepDisplayEffect] | integer:int32 | If progression is earned, this determines whether the progression shows visual effects on (truncated)
[#/components/schemas/Destiny.DestinyItemQuantity] | object | Used in a number of Destiny contracts to return data about an item stack and its quantity. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyInventoryItemDefinition] | object | So much of what you see in Destiny is actually an Item used in a new and creative way. (truncated)
[#/components/schemas/Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition] | object | Many Destiny*Definition contracts - the "first order" entities of Destiny (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemActionBlockDefinition] | object | If an item can have an action performed on it (like "Dismantle"), it will be defined here (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemActionRequiredItemDefinition] | object | The definition of an item and quantity required in a character's inventory in order to (truncated)
[#/components/schemas/Destiny.Definitions.DestinyProgressionRewardDefinition] | object | Inventory Items can reward progression when actions are performed on them.  A common example (truncated)
[#/components/schemas/Destiny.Definitions.DestinyProgressionMappingDefinition] | object | Aggregations of multiple progressions. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemInventoryBlockDefinition] | object | If the item can exist in an inventory - the overwhelming majority of them can and do - (truncated)
[#/components/schemas/Destiny.TierType] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyInventoryBucketDefinition] | object | An Inventory (be it Character or Profile level) is comprised of many Buckets.  An example of (truncated)
[#/components/schemas/Destiny.BucketScope] | integer:int32 |  
[#/components/schemas/Destiny.BucketCategory] | integer:int32 |  
[#/components/schemas/Destiny.ItemLocation] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.Items.DestinyItemTierTypeDefinition] | object | Defines the tier type of an item.  Mostly this provides human readable properties for types (truncated)
[#/components/schemas/Destiny.Definitions.Items.DestinyItemTierTypeInfusionBlock] | object |  
[#/components/schemas/Destiny.Definitions.DestinyItemSetBlockDefinition] | object | Primarily for Quests, this is the definition of properties related to the item if it is a quest (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSetBlockEntryDefinition] | object | Defines a particular entry in an ItemSet (AKA a particular Quest Step in a Quest)
[#/components/schemas/Destiny.Definitions.DestinyItemStatBlockDefinition] | object | Information about the item's calculated stats, with as much data as we can find for the stats (truncated)
[#/components/schemas/Destiny.Definitions.DestinyInventoryItemStatDefinition] | object | Defines a specific stat value on an item, and the minimum/maximum range that we could (truncated)
[#/components/schemas/Destiny.Definitions.DestinyStatDefinition] | object | This represents a stat that's applied to a character or an item (such as a weapon, piece of armor, or a vehicle). (truncated)
[#/components/schemas/Destiny.DestinyStatAggregationType] | integer:int32 | When a Stat (DestinyStatDefinition) is aggregated, this is the rules used for determining (truncated)
[#/components/schemas/Destiny.Definitions.DestinyStatGroupDefinition] | object | When an inventory item (DestinyInventoryItemDefinition) has Stats (such as Attack Power), (truncated)
[#/components/schemas/Destiny.Definitions.DestinyStatDisplayDefinition] | object | Describes the way that an Item Stat (see DestinyStatDefinition) is transformed (truncated)
[#/components/schemas/Interpolation.InterpolationPoint] | object |  
[#/components/schemas/Destiny.Definitions.DestinyStatOverrideDefinition] | object | Stat Groups (DestinyStatGroupDefinition) has the ability to override the localized text (truncated)
[#/components/schemas/Destiny.Definitions.DestinyEquippingBlockDefinition] | object | Items that can be equipped define this block.  It contains information we need to (truncated)
[#/components/schemas/Destiny.EquippingItemBlockAttributes] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyEquipmentSlotDefinition] | object | Characters can not only have Inventory buckets (containers of items that are generally matched by their type or (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemTranslationBlockDefinition] | object | This Block defines the rendering data associated with the item, if any.
[#/components/schemas/Destiny.DyeReference] | object |  
[#/components/schemas/Destiny.Definitions.DestinyGearArtArrangementReference] | object |  
[#/components/schemas/Destiny.Definitions.DestinyItemPreviewBlockDefinition] | object | Items like Sacks or Boxes can have items that it shows in-game when you view details (truncated)
[#/components/schemas/Destiny.Definitions.Items.DestinyDerivedItemCategoryDefinition] | object | A shortcut for the fact that some items have a "Preview Vendor" (truncated)
[#/components/schemas/Destiny.Definitions.Items.DestinyDerivedItemDefinition] | object | This is a reference to, and summary data for, a specific item that (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorDefinition] | object | These are the definitions for Vendors. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorDisplayPropertiesDefinition] | object |  
[#/components/schemas/Destiny.Definitions.DestinyVendorRequirementDisplayEntryDefinition] | object | The localized properties of the requirementsDisplay, allowing information about the requirement or (truncated)
[#/components/schemas/Dates.DateRange] | object |  
[#/components/schemas/Destiny.Definitions.DestinyVendorActionDefinition] | object | If a vendor can ever end up performing actions, these are the properties that will be related (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorCategoryEntryDefinition] | object | This is the definition for a single Vendor Category, into which Sale Items are grouped.
[#/components/schemas/Destiny.Definitions.DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition] | object |  
[#/components/schemas/Destiny.Definitions.DestinyDisplayCategoryDefinition] | object | Display Categories are different from "categories" in that these are specifically for visual grouping (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorInteractionDefinition] | object | A Vendor Interaction is a dialog shown by the vendor other than sale items or transfer screens. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition] | object |  
[#/components/schemas/Destiny.DestinyVendorInteractionRewardSelection] | integer:int32 | When a Vendor Interaction provides rewards, they'll either let you choose one or let you have (truncated)
[#/components/schemas/Destiny.DestinyVendorReplyType] | integer:int32 | This determines the type of reply that a Vendor will have during an Interaction.
[#/components/schemas/Destiny.Definitions.DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition] | object |  
[#/components/schemas/Destiny.Definitions.DestinyVendorInventoryFlyoutDefinition] | object | The definition for an "inventory flyout": a UI screen where we show you (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorInventoryFlyoutBucketDefinition] | object | Information about a single inventory bucket in a vendor flyout UI and how it is shown.
[#/components/schemas/Destiny.DestinyItemSortType] | integer:int32 | Determines how items are sorted in an inventory bucket.
[#/components/schemas/Destiny.Definitions.DestinyVendorItemDefinition] | object | This represents an item being sold by the vendor.
[#/components/schemas/Destiny.DestinyVendorItemRefundPolicy] | integer:int32 | The action that happens when the user attempts to refund an item.
[#/components/schemas/Destiny.Definitions.DestinyItemCreationEntryLevelDefinition] | object | An overly complicated wrapper for the item level at which the item should spawn.
[#/components/schemas/Destiny.Definitions.DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition] | object |  
[#/components/schemas/Destiny.DestinyGatingScope] | integer:int32 | This enumeration represents the most restrictive type of gating that is being performed (truncated)
[#/components/schemas/Destiny.Definitions.DestinyVendorServiceDefinition] | object | When a vendor provides services, this is the localized name of those services.
[#/components/schemas/Destiny.Definitions.DestinyVendorAcceptedItemDefinition] | object | If you ever wondered how the Vault works, here it is. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyFactionDefinition] | object | These definitions represent Factions in the game.  Factions have ended up unilaterally being (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemQualityBlockDefinition] | object | An item's "Quality" determines its calculated stats.  The Level at which the item spawns (truncated)
[#/components/schemas/Destiny.Definitions.Progression.DestinyProgressionLevelRequirementDefinition] | object | These are pre-constructed collections of data that can be used to determine the Level Requirement (truncated)
[#/components/schemas/Interpolation.InterpolationPointFloat] | object |  
[#/components/schemas/Destiny.Definitions.DestinyItemValueBlockDefinition] | object | This defines an item's "Value". (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSourceBlockDefinition] | object | Data about an item's "sources": ways that the item can be obtained.
[#/components/schemas/Destiny.Definitions.Sources.DestinyItemSourceDefinition] | object | Properties of a DestinyInventoryItemDefinition that store all of the information (truncated)
[#/components/schemas/Destiny.Definitions.DestinyRewardSourceDefinition] | object | Represents a heuristically-determined "item source" according to Bungie.net. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyRewardSourceCategory] | integer:int32 | BNet's custom categorization of reward sources.  We took a look at the existing (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemObjectiveBlockDefinition] | object | An item can have objectives on it.  In practice, these are the exclusive purview of (truncated)
[#/components/schemas/Destiny.Definitions.DestinyObjectiveDefinition] | object | Defines an "Objective". (truncated)
[#/components/schemas/Destiny.DestinyUnlockValueUIStyle] | integer:int32 | If you're showing an unlock value in the UI, this is the format (truncated)
[#/components/schemas/Destiny.Definitions.DestinyObjectivePerkEntryDefinition] | object | Defines the conditions under which an intrinsic perk is applied while participating in an Objective. (truncated)
[#/components/schemas/Destiny.DestinyObjectiveGrantStyle] | integer:int32 | Some Objectives provide perks, generally as part of providing some kind of interesting modifier (truncated)
[#/components/schemas/Destiny.Definitions.DestinySandboxPerkDefinition] | object | Perks are modifiers to a character or item that can be applied situationally. (truncated)
[#/components/schemas/Destiny.DamageType] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepGroups] | object | These properties are an attempt to categorize talent node steps by certain common properties.  See (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepWeaponPerformances] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepImpactEffects] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepGuardianAttributes] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepLightAbilities] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeStepDamageTypes] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyObjectiveStatEntryDefinition] | object | Defines the conditions under which stat modifications will be applied to a Character while (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemInvestmentStatDefinition] | object | Represents a "raw" investment stat, before calculated stats are calculated (truncated)
[#/components/schemas/Destiny.Definitions.DestinyLocationDefinition] | object | A "Location" is a sort of shortcut for referring to a specific (truncated)
[#/components/schemas/Destiny.Definitions.DestinyLocationReleaseDefinition] | object | A specific "spot" referred to by a location.  Only one of these can be active at a time for (truncated)
[#/components/schemas/Destiny.DestinyActivityNavPointType] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyDestinationDefinition] | object | On to one of the more confusing subjects of the API.  What is a Destination, and what (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityGraphListEntryDefinition] | object | Destinations and Activities may have default Activity Graphs that should be shown (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphDefinition] | object | Represents a Map View in the director: be them overview views, destination views, or other. (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphNodeDefinition] | object | This is the position and other data related to nodes in the activity graph that you can click (truncated)
[#/components/schemas/Destiny.Definitions.Common.DestinyPositionDefinition] | object |  
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphNodeFeaturingStateDefinition] | object | Nodes can have different visual states.  This object represents a single visual state ("highlight type") (truncated)
[#/components/schemas/Destiny.ActivityGraphNodeHighlightType] | integer:int32 | The various known UI styles in which an item can be highlighted. (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphNodeActivityDefinition] | object | The actual activity to be redirected to when you click on the node. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityDefinition] | object | The static data about Activities in Destiny 2. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityRewardDefinition] | object | Activities can refer to one or more sets of tooltip-friendly reward data.  These are the definitions (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityModifierReferenceDefinition] | object | A reference to an Activity Modifier from another entity, such as an Activity (truncated)
[#/components/schemas/Destiny.Definitions.ActivityModifiers.DestinyActivityModifierDefinition] | object | Modifiers - in Destiny 1, these were referred to as "Skulls" - are changes that can be applied (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityChallengeDefinition] | object | Represents a reference to a Challenge, which for now is just an Objective.
[#/components/schemas/Destiny.Definitions.DestinyActivityUnlockStringDefinition] | object | Represents a status string that could be conditionally displayed about an activity. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityMatchmakingBlockDefinition] | object | Information about matchmaking and party size for the activity.
[#/components/schemas/Destiny.Definitions.DestinyActivityGuidedBlockDefinition] | object | Guided Game information for this activity.
[#/components/schemas/Destiny.Definitions.DestinyPlaceDefinition] | object | Okay, so Activities (DestinyActivityDefinition) take place in Destinations (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityTypeDefinition] | object | The definition for an Activity Type. (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphArtElementDefinition] | object | These Art Elements are meant to represent one-off visual effects overlaid on the map. (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphConnectionDefinition] | object | Nodes on a graph can be visually connected: this appears to be the information about which nodes to link. (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphDisplayObjectiveDefinition] | object | When a Graph needs to show active Objectives, this defines those objectives as well as an identifier.
[#/components/schemas/Destiny.Definitions.Director.DestinyActivityGraphDisplayProgressionDefinition] | object | When a Graph needs to show active Progressions, this defines those objectives as well as an identifier.
[#/components/schemas/Destiny.Definitions.Director.DestinyLinkedGraphDefinition] | object | This describes links between the current graph and others, as well as when that link is relevant.
[#/components/schemas/Destiny.Definitions.DestinyUnlockExpressionDefinition] | object | Where the sausage gets made.  Unlock Expressions are the foundation of the game's gating (truncated)
[#/components/schemas/Destiny.Definitions.Director.DestinyLinkedGraphEntryDefinition] | object |  
[#/components/schemas/Destiny.Definitions.DestinyDestinationBubbleSettingDefinition] | object | Human readable data about the bubble.  Combine with DestinyBubbleDefinition - see (truncated)
[#/components/schemas/Destiny.Definitions.DestinyBubbleDefinition] | object | Basic identifying data about the bubble.  Combine with DestinyDestinationBubbleSettingDefinition - see (truncated)
[#/components/schemas/Destiny.Definitions.Items.DestinyItemPlugDefinition] | object | If an item is a Plug, its DestinyInventoryItemDefinition.plug property will be populated (truncated)
[#/components/schemas/Destiny.Definitions.Items.DestinyPlugRuleDefinition] | object | Dictates a rule around whether the plug is enabled or insertable. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyMaterialRequirementSetDefinition] | object | Represent a set of material requirements: Items that either need to be owned or need to be consumed (truncated)
[#/components/schemas/Destiny.Definitions.DestinyMaterialRequirement] | object | Many actions relating to items require you to expend materials: (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemGearsetBlockDefinition] | object | If an item has a related gearset, this is the list of items in that set, and an unlock expression (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSackBlockDefinition] | object | Some items are "sacks" - they can be "opened" to produce other items. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSocketBlockDefinition] | object | If defined, the item has at least one socket.
[#/components/schemas/Destiny.Definitions.DestinyItemSocketEntryDefinition] | object | The definition information for a specific socket on an item. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSocketEntryPlugItemDefinition] | object | The definition of a known, reusable plug that can be applied to a socket.
[#/components/schemas/Destiny.Definitions.Sockets.DestinySocketTypeDefinition] | object | All Sockets have a "Type": a set of common properties that determine when the socket allows (truncated)
[#/components/schemas/Destiny.Definitions.Sockets.DestinyInsertPlugActionDefinition] | object | Data related to what happens while a plug is being inserted, mostly for UI purposes.
[#/components/schemas/Destiny.Definitions.Sockets.DestinyPlugWhitelistEntryDefinition] | object | Defines a plug "Category" that is allowed to be plugged into a socket of this type. (truncated)
[#/components/schemas/Destiny.DestinySocketVisibility] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyItemSocketCategoryDefinition] | object | Sockets are grouped into categories in the UI.  These define which category (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemSummaryBlockDefinition] | object | This appears to be information used when rendering rewards.  We don't currently use it on BNet.
[#/components/schemas/Destiny.Definitions.DestinyItemTalentGridBlockDefinition] | object | This defines information that can only come from a talent grid on an item. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentGridDefinition] | object | The time has unfortunately come to talk about Talent Grids. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeDefinition] | object | Talent Grids on items have Nodes.  These nodes have positions in the talent grid's UI, (truncated)
[#/components/schemas/Destiny.Definitions.DestinyNodeActivationRequirement] | object | Talent nodes have requirements that must be met before they can be activated. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyNodeStepDefinition] | object | This defines the properties of a "Talent Node Step".  When you see a talent node (truncated)
[#/components/schemas/Destiny.Definitions.DestinyNodeSocketReplaceResponse] | object | This is a bit of an odd duck.  Apparently, if talent nodes steps have this data, the game will go through on (truncated)
[#/components/schemas/Destiny.Definitions.DestinyDamageTypeDefinition] | object | All damage types that are possible in the game are defined here, along with localized info and icons as needed.
[#/components/schemas/Destiny.Definitions.Lore.DestinyLoreDefinition] | object | These are definitions for in-game "Lore," meant to be narrative enhancements of the game experience. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeExclusiveSetDefinition] | object | The list of indexes into the Talent Grid's "nodes" property for nodes in this (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentExclusiveGroup] | object | As of Destiny 2, nodes can exist as part of "Exclusive Groups".  These differ from exclusive sets in that, (truncated)
[#/components/schemas/Destiny.Definitions.DestinyTalentNodeCategory] | object | An artificial construct provided by Bungie.Net, where we attempt to group talent nodes (truncated)
[#/components/schemas/Destiny.Definitions.DestinyItemPerkEntryDefinition] | object | An intrinsic perk on an item, and the requirements for it to be activated.
[#/components/schemas/Destiny.Definitions.Animations.DestinyAnimationReference] | object |  
[#/components/schemas/Links.HyperlinkReference] | object |  
[#/components/schemas/Destiny.SpecialItemType] | integer:int32 | As you run into items that need to be classified for Milestone purposes in ways (truncated)
[#/components/schemas/Destiny.DestinyItemType] | integer:int32 | An enumeration that indicates the high-level "type" of the item, attempting to iron out (truncated)
[#/components/schemas/Destiny.DestinyItemSubType] | integer:int32 | This Enumeration further classifies items by more specific categorizations than (truncated)
[#/components/schemas/Destiny.DestinyClass] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyItemCategoryDefinition] | object | In an attempt to categorize items by type, usage, and other interesting properties, we created (truncated)
[#/components/schemas/GroupsV2.ClanBanner] | object |  
[#/components/schemas/GroupsV2.GroupMember] | object |  
[#/components/schemas/GroupsV2.GroupAllianceStatus] | integer:int32 |  
[#/components/schemas/GroupsV2.GroupPotentialMember] | object |  
[#/components/schemas/GroupsV2.GroupPotentialMemberStatus] | integer:int32 |  
[#/components/schemas/Tags.Models.Contracts.TagResponse] | object |  
[#/components/schemas/Forum.PollResponse] | object |  
[#/components/schemas/Forum.PollResult] | object |  
[#/components/schemas/Forum.ForumRecruitmentDetail] | object |  
[#/components/schemas/Forum.ForumRecruitmentIntensityLabel] | integer:byte |  
[#/components/schemas/Forum.ForumRecruitmentToneLabel] | integer:byte |  
[#/components/schemas/Queries.PagedQuery] | object |  
[#/components/schemas/Forum.ForumPostSortEnum] | integer:int32 |  
[#/components/schemas/Messages.Responses.SaveMessageResult] | object |  
[#/components/schemas/Destiny.Config.DestinyManifest] | object | DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.
[#/components/schemas/Destiny.Config.GearAssetDataBaseDefinition] | object |  
[#/components/schemas/Destiny.Responses.DestinyProfileResponse] | object | The response for GetDestinyProfile, with components for character and item-level data.
[#/components/schemas/Destiny.Entities.Profiles.DestinyVendorReceiptsComponent] | object | For now, this isn't used for much: it's a record of the recent refundable purchases (truncated)
[#/components/schemas/Destiny.Vendors.DestinyVendorReceipt] | object | If a character purchased an item that is refundable, a Vendor Receipt will be created on the user's Destiny Profile. (truncated)
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyVendorReceiptsComponent>] | object |  
[#/components/schemas/Components.ComponentPrivacySetting] | integer:int32 | A set of flags for reason(s) why the component populated (truncated)
[#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent] | object | A list of minimal information for items in an inventory: be it a character's inventory, or a Profile's inventory. (truncated)
[#/components/schemas/Destiny.Entities.Items.DestinyItemComponent] | object | The base item component, filled with properties that are generally useful to know in any item request or that (truncated)
[#/components/schemas/Destiny.ItemBindStatus] | integer:int32 |  
[#/components/schemas/Destiny.TransferStatuses] | integer:int32 | Whether you can transfer an item, and why not if you can't.
[#/components/schemas/Destiny.ItemState] | integer:int32 |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>] | object |  
[#/components/schemas/Destiny.Entities.Profiles.DestinyProfileComponent] | object | The most essential summary information about a Profile (in Destiny 1, we called these "Accounts").
[#/components/schemas/Destiny.DestinyGameVersions] | integer:int32 | A flags enumeration indicating the versions of the game that a given user has purchased.
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Profiles.DestinyProfileComponent>] | object |  
[#/components/schemas/Destiny.Components.Kiosks.DestinyKiosksComponent] | object | A Kiosk is a Vendor (DestinyVendorDefinition) that sells items based on whether you have (truncated)
[#/components/schemas/Destiny.Components.Kiosks.DestinyKioskItem] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Components.Kiosks.DestinyKiosksComponent>] | object |  
[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterComponent] | object | This component contains base properties of the character.  You'll probably want to always request this component, (truncated)
[#/components/schemas/Destiny.DestinyRace] | integer:int32 |  
[#/components/schemas/Destiny.DestinyGender] | integer:int32 |  
[#/components/schemas/Destiny.Definitions.DestinyRaceDefinition] | object | In Destiny, "Races" are really more like "Species".  Sort of.  I mean, are the Awoken a separate species from (truncated)
[#/components/schemas/Destiny.Definitions.DestinyGenderDefinition] | object | Gender is a social construct, and as such we have definitions for Genders.  Right now there happens (truncated)
[#/components/schemas/Destiny.Definitions.DestinyClassDefinition] | object | Defines a Character Class in Destiny 2.  These are types of characters you can play, like (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Inventory.DestinyInventoryComponent>] | object |  
[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterProgressionComponent] | object | This component returns anything that could be considered "Progression" on a user: data (truncated)
[#/components/schemas/Destiny.Progression.DestinyFactionProgression] | object | Mostly for historical purposes, we segregate Faction progressions from other progressions. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestone] | object | Represents a runtime instance of a user's milestone status. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneQuest] | object | If a Milestone has one or more Quests, this will contain the live information for the character's status with (truncated)
[#/components/schemas/Destiny.Quests.DestinyQuestStatus] | object | Data regarding the progress of a Quest for a specific character. (truncated)
[#/components/schemas/Destiny.Quests.DestinyObjectiveProgress] | object | Returns data about a character's status with a given Objective. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneActivity] | object | Sometimes, we know the specific activity that the Milestone wants you to play. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityVariant] | object | Represents custom data that we know about an individual variant of an activity.
[#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityCompletionStatus] | object | Represents this player's personal completion status for the Activity under a Milestone, if the (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneActivityPhase] | object | Represents whatever information we can return about an explicit phase in an activity. (truncated)
[#/components/schemas/Destiny.Challenges.DestinyChallengeStatus] | object | Represents the status and other related information for a challenge that is - or was - available (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardCategory] | object | Represents a category of "summary" rewards that can be earned for the Milestone regardless of (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneRewardEntry] | object | The character-specific data for a milestone's reward entry.  See DestinyMilestoneDefinition for (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneDefinition] | object | Milestones are an in-game concept where they're attempting to tell you what you can do next in-game. (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneType] | integer:int32 | The type of milestone.  Milestones can be Tutorials, one-time/triggered/non-repeating but not necessarily tutorials, (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneQuestDefinition] | object | Any data we need to figure out whether this Quest Item is the currently active one for the conceptual Milestone. (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardsDefinition] | object | If rewards are given in a quest - as opposed to overall in the entire Milestone - there's way less (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneQuestRewardItem] | object | A subclass of DestinyItemQuantity, that provides not just the item and its quantity (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneActivityDefinition] | object | Milestones can have associated activities which provide additional information about the context, challenges, modifiers, state etc... (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneActivityVariantDefinition] | object | Represents a variant on an activity for a Milestone: a specific difficulty tier, or a specific activity variant for example. (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneRewardCategoryDefinition] | object | The definition of a category of rewards, that contains many individual rewards.
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneRewardEntryDefinition] | object | The definition of a specific reward, which may be contained in a category of rewards and (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneVendorDefinition] | object | If the Milestone or a component has vendors whose inventories could/should be displayed that are relevant to it, (truncated)
[#/components/schemas/Destiny.Definitions.Milestones.DestinyMilestoneValueDefinition] | object | The definition for information related to a key/value pair that is relevant for a particular Milestone or (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent>] | object |  
[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterRenderComponent] | object | Only really useful if you're attempting to render the character's current appearance in 3D, (truncated)
[#/components/schemas/Destiny.Character.DestinyCharacterCustomization] | object | Raw data about the customization options chosen for a character's face and appearance. (truncated)
[#/components/schemas/Destiny.Character.DestinyCharacterPeerView] | object | A minimal view of a character's equipped items, for the purpose of rendering a summary (truncated)
[#/components/schemas/Destiny.Character.DestinyItemPeerView] | object | Bare minimum summary information for an item, for the sake of 3D rendering the item.
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent>] | object |  
[#/components/schemas/Destiny.Entities.Characters.DestinyCharacterActivitiesComponent] | object | This component holds activity data for a character.  It will tell you about the character's current activity status, (truncated)
[#/components/schemas/Destiny.DestinyActivity] | object | Represents the "Live" data that we can obtain about a Character's status with a specific Activity. (truncated)
[#/components/schemas/Destiny.DestinyActivityDifficultyTier] | integer:int32 | An enumeration representing the potential difficulty levels of an activity. (truncated)
[#/components/schemas/Destiny.Definitions.DestinyActivityModeDefinition] | object |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType] | integer:int32 |  
[#/components/schemas/Destiny.DestinyActivityModeCategory] | integer:int32 | Activity Modes are grouped into a few possible broad categories.
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Components.Kiosks.DestinyKiosksComponent>] | object |  
[#/components/schemas/DestinyItemComponentSet<int64>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent] | object | If an item is "instanced", this will contain information about the item's instance that doesn't fit easily (truncated)
[#/components/schemas/Destiny.DestinyStat] | object | Represents a stat on an item *or* Character (NOT a Historical Stat, but a physical attribute stat like Attack, Defense etc...)
[#/components/schemas/Destiny.EquipFailureReason] | integer:int32 | The reasons why an item cannot be equipped, if any.  Many flags can be set, or "None" if
[#/components/schemas/Destiny.Definitions.DestinyUnlockDefinition] | object | Unlock Flags are small bits (literally, a bit, as in a boolean value) that the game server (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemInstanceComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent] | object | Items can have objectives and progression.  When you request this block, you will obtain (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemObjectivesComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent] | object | Instanced items can have perks: benefits that the item bestows. (truncated)
[#/components/schemas/Destiny.Perks.DestinyPerkReference] | object | The list of perks to display in an item tooltip - and whether or not they have been activated. (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemPerksComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent] | object | Many items can be rendered in 3D.  When you request this block, you will obtain (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemRenderComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent] | object | If you want the stats on an item's instanced data, get this component. (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemStatsComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent] | object | Instanced items can have sockets, which are slots on the item where plugs can be inserted. (truncated)
[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketState] | object | The status of a given item's socket.  (which plug is inserted, if any: whether it is enabled, what "reusable" (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemSocketsComponent>] | object |  
[#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent] | object | Well, we're here in Destiny 2, and Talent Grids are unfortunately still around. (truncated)
[#/components/schemas/Destiny.DestinyTalentNode] | object | I see you've come to find out more about Talent Nodes.  I'm so sorry. (truncated)
[#/components/schemas/Destiny.DestinyTalentNodeState] | integer:int32 |  
[#/components/schemas/Destiny.DestinyTalentNodeStatBlock] | object | This property has some history.  A talent grid can provide stats on both the item it's related to and (truncated)
[#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemTalentGridComponent>] | object |  
[#/components/schemas/Destiny.Components.Items.DestinyItemPlugComponent] | object | Plugs are non-instanced items that can provide Stat and Perk benefits when socketed into an instanced item. (truncated)
[#/components/schemas/DictionaryComponentResponse<uint32,Destiny.Components.Items.DestinyItemPlugComponent>] | object |  
[#/components/schemas/Destiny.Responses.DestinyCharacterResponse] | object | The response contract for GetDestinyCharacter, with components that can be returned for character (truncated)
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterProgressionComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterRenderComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterActivitiesComponent>] | object |  
[#/components/schemas/Destiny.Responses.DestinyItemResponse] | object | The response object for retrieving an individual instanced item.  None of these components are relevant (truncated)
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemInstanceComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemObjectivesComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemPerksComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemRenderComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemStatsComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemTalentGridComponent>] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemSocketsComponent>] | object |  
[#/components/schemas/Destiny.Responses.DestinyVendorResponse] | object | A response containing all of the components for a vendor.
[#/components/schemas/Destiny.Entities.Vendors.DestinyVendorComponent] | object | This component contains essential/summary information about the vendor.
[#/components/schemas/User.AckState] | object |  
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorComponent>] | object |  
[#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategoriesComponent] | object | A vendor can have many categories of items that they sell.  This component will return the category information (truncated)
[#/components/schemas/Destiny.Entities.Vendors.DestinyVendorCategory] | object | Information about the category and items currently sold in that category.
[#/components/schemas/SingleComponentResponse<Destiny.Entities.Vendors.DestinyVendorCategoriesComponent>] | object |  
[#/components/schemas/Destiny.Entities.Vendors.DestinyVendorSaleItemComponent] | object | Request this component if you want the details about an item being sold in relation to the character (truncated)
[#/components/schemas/Destiny.VendorItemStatus] | integer:int32 |  
[#/components/schemas/Destiny.DestinyUnlockStatus] | object | Indicates the status of an "Unlock Flag" on a Character or Profile. (truncated)
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent>] | object |  
[#/components/schemas/DestinyItemComponentSet<int32>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemInstanceComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemObjectivesComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemPerksComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemRenderComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemStatsComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemSocketsComponent>] | object |  
[#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemTalentGridComponent>] | object |  
[#/components/schemas/Destiny.Requests.DestinyItemTransferRequest] | object |  
[#/components/schemas/Destiny.Requests.Actions.DestinyItemActionRequest] | object |  
[#/components/schemas/Destiny.DestinyEquipItemResults] | object | The results of a bulk Equipping operation performed through the Destiny API.
[#/components/schemas/Destiny.DestinyEquipItemResult] | object | The results of an Equipping operation performed through the Destiny API.
[#/components/schemas/Exceptions.PlatformErrorCodes] | integer:int32 |  
[#/components/schemas/Destiny.Requests.Actions.DestinyItemSetActionRequest] | object |  
[#/components/schemas/Destiny.Requests.Actions.DestinyItemStateRequest] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportData] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsActivity] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportEntry] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValue] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsValuePair] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyPlayer] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportExtendedData] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStats] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyPostGameCarnageReportTeamEntry] | object |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition] | object |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyStatsGroupType] | integer:int32 |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.PeriodType[]] | [#/components/schemas/Destiny.HistoricalStats.Definitions.PeriodType][] |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType[]] | [#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyActivityModeType][] |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyStatsCategoryType] | integer:int32 |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.UnitType] | integer:int32 |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.DestinyStatsMergeMethod] | integer:int32 |  
[#/components/schemas/Destiny.HistoricalStats.DestinyLeaderboardResults] | Dictionary<string,Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyLeaderboard]>> |  
[#/components/schemas/Destiny.HistoricalStats.DestinyClanAggregateStat] | object |  
[#/components/schemas/Destiny.Definitions.DestinyEntitySearchResult] | object | The results of a search for Destiny content.  This will be improved on over time, (truncated)
[#/components/schemas/Destiny.Definitions.DestinyEntitySearchResultItem] | object | An individual Destiny Entity returned from the entity search.
[#/components/schemas/SearchResult<Destiny.Definitions.DestinyEntitySearchResultItem>] | object |  
[#/components/schemas/Destiny.HistoricalStats.Definitions.PeriodType] | integer:int32 |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsResults] | Dictionary<string,[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod]> |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsWithMerged] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsByPeriod] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPeriodGroup] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalStatsPerCharacter] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyActivityHistoryResults] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyAggregateActivityResults] | object |  
[#/components/schemas/Destiny.HistoricalStats.DestinyAggregateActivityStats] | object |  
[#/components/schemas/Destiny.Milestones.DestinyMilestoneContent] | object | Represents localized, extended content related to Milestones. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyMilestoneContentItemCategory] | object | Part of our dynamic, localized Milestone content is arbitrary categories of items. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyPublicMilestone] | object | Information about milestones, presented in a character state-agnostic manner. (truncated)
[#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneQuest] | object |  
[#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneActivity] | object | A milestone may have one or more conceptual Activities associated with it, and each of those conceptual (truncated)
[#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneActivityVariant] | object | Represents a variant of an activity that's relevant to a milestone.
[#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneChallenge] | object | A Milestone can have many Challenges.  Challenges are just extra Objectives that provide (truncated)
[#/components/schemas/Forum.CommunityContentSortMode] | integer:byte |  
[#/components/schemas/Community.CommunityStatusSort] | integer:int32 |  
[#/components/schemas/Community.CommunityLiveStatus] | object |  
[#/components/schemas/SearchResult<Community.CommunityLiveStatus>] | object |  
[#/components/schemas/Trending.TrendingCategories] | object |  
[#/components/schemas/Trending.TrendingCategory] | object |  
[#/components/schemas/Trending.TrendingEntry] | object | The list entry view for trending items.  Returns just enough to show the item on the trending page.
[#/components/schemas/Trending.TrendingEntryType] | integer:int32 | The known entity types that you can have returned from Trending.
[#/components/schemas/SearchResult<Trending.TrendingEntry>] | object |  
[#/components/schemas/Trending.TrendingDetail] | object |  
[#/components/schemas/Trending.TrendingEntryNews] | object |  
[#/components/schemas/Content.ContentItemPublicContract] | object |  
[#/components/schemas/Content.ContentRepresentation] | object |  
[#/components/schemas/Content.CommentSummary] | object |  
[#/components/schemas/Trending.TrendingEntrySupportArticle] | object |  
[#/components/schemas/Trending.TrendingEntryDestinyItem] | object |  
[#/components/schemas/Trending.TrendingEntryDestinyActivity] | object |  
[#/components/schemas/Destiny.Activities.DestinyPublicActivityStatus] | object | Represents the public-facing status of an activity: any data about what is currently active in the (truncated)
[#/components/schemas/Trending.TrendingEntryDestinyRitual] | object |  
[#/components/schemas/Trending.TrendingEntryCommunityCreation] | object |  
[#/components/schemas/Trending.TrendingEntryCommunityStream] | object |  

## <a name="Responses"></a>Responses
Name | Response Type | Type | Description
---- | -------- ---- | ---- | -----------
[#/components/responses/User.GeneralUser] | application/json | object | 
[#/components/responses/List<User.Models.UserAlias>] | application/json | object | 
[#/components/responses/List<User.GeneralUser>] | application/json | object | 
[#/components/responses/List<Config.UserTheme>] | application/json | object | 
[#/components/responses/User.UserMembershipData] | application/json | object | 
[#/components/responses/CEList<Partnerships.PublicPartnershipDetail>] | application/json | object | 
[#/components/responses/Forum.PostSearchResponse] | application/json | object | 
[#/components/responses/int64] | application/json | object | 
[#/components/responses/List<Tags.Models.Contracts.TagResponse>] | application/json | object | 
[#/components/responses/Forum.ForumRecruitmentDetail] | application/json | object | 
[#/components/responses/Messages.Responses.SaveMessageResult] | application/json | object | 
[#/components/responses/CEList<Forum.ForumRecruitmentDetail>] | application/json | object | 
[#/components/responses/Destiny.Config.DestinyManifest] | application/json | object | DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.
[#/components/responses/IEnumerable<User.UserInfoCard>] | application/json | object | 
[#/components/responses/Destiny.Responses.DestinyProfileResponse] | application/json | object | The response for GetDestinyProfile, with components for character and item-level data.
[#/components/responses/Destiny.Responses.DestinyCharacterResponse] | application/json | object | The response contract for GetDestinyCharacter, with components that can be returned for character (truncated)
[#/components/responses/Destiny.Milestones.DestinyMilestone] | application/json | object | Represents a runtime instance of a user's milestone status. (truncated)
[#/components/responses/Destiny.Responses.DestinyItemResponse] | application/json | object | The response object for retrieving an individual instanced item.  None of these components are relevant (truncated)
[#/components/responses/List<Destiny.Responses.DestinyVendorResponse>] | application/json | object | 
[#/components/responses/Destiny.Responses.DestinyVendorResponse] | application/json | object | A response containing all of the components for a vendor.
[#/components/responses/int32] | application/json | object | 
[#/components/responses/Destiny.DestinyEquipItemResults] | application/json | object | The results of a bulk Equipping operation performed through the Destiny API.
[#/components/responses/Destiny.HistoricalStats.DestinyPostGameCarnageReportData] | application/json | object | 
[#/components/responses/ReadOnlyDictionary<string,Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition>] | application/json | object | 
[#/components/responses/Destiny.HistoricalStats.DestinyLeaderboardResults] | application/json | object | 
[#/components/responses/List<Destiny.HistoricalStats.DestinyClanAggregateStat>] | application/json | object | 
[#/components/responses/Destiny.Definitions.DestinyEntitySearchResult] | application/json | object | The results of a search for Destiny content.  This will be improved on over time, (truncated)
[#/components/responses/Destiny.HistoricalStats.DestinyHistoricalStatsResults] | application/json | object | 
[#/components/responses/Destiny.HistoricalStats.DestinyHistoricalStatsAccountResult] | application/json | object | 
[#/components/responses/Destiny.HistoricalStats.DestinyActivityHistoryResults] | application/json | object | 
[#/components/responses/Destiny.HistoricalStats.DestinyHistoricalWeaponStatsData] | application/json | object | 
[#/components/responses/Destiny.HistoricalStats.DestinyAggregateActivityResults] | application/json | object | 
[#/components/responses/Destiny.Milestones.DestinyMilestoneContent] | application/json | object | Represents localized, extended content related to Milestones. (truncated)
[#/components/responses/Dictionary<uint32,Destiny.Milestones.DestinyPublicMilestone>] | application/json | object | 
[#/components/responses/SearchResult<Community.CommunityLiveStatus>] | application/json | object | 
[#/components/responses/Community.CommunityLiveStatus] | application/json | object | 
[#/components/responses/Trending.TrendingCategories] | application/json | object | 
[#/components/responses/SearchResult<Trending.TrendingEntry>] | application/json | object | 
[#/components/responses/Trending.TrendingDetail] | application/json | object | 

## <a name="Headers"></a>Headers
Name | Schema | Required | Description
---- | ------ | -------- | -----------
X-API-Key | string | Yes | When you have registered an Application at https://www.bungie.net/en/Application, you will receive an API key.  You should pass it in via this header with every request.

## <a name="SecuritySchemas"></a>Security Schemas
Name | Type | Description
---- | ---- | -----------
apiKey | apiKey | Every request requires an API key.  To get an API key, register a new application at https://www.bungie.net/en/Application.
oauth2 | oauth2 | For requests that require Authentication, you will need to have your users authenticate via our OAuth mechanisms.
