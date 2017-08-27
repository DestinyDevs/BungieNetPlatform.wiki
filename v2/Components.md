<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## <a name="Headers"></a>Headers
Name | Schema | Required | Description
---- | ------ | -------- | -----------
X-API-Key | string | Yes | When you have registered an Application at https://www.bungie.net/en/Application, you will receive an API key.  You should pass it in via this header with every request.

## <a name="Security"></a>Security
Name | Type | Description
---- | ---- | -----------
[[apiKey|SecuritySchemas#apiKey]] | apiKey | Every request requires an API key.  To get an API key, register a new application at https://www.bungie.net/en/Application.
[[oauth2|SecuritySchemas#oauth2]] | oauth2 | For requests that require Authentication, you will need to have your users authenticate via our OAuth mechanisms.
## <a name="Schemas"></a>Schemas
## <a name="Schemas-Definition"></a>Definition Schemas
Name | Manifest | Description
---- | -------- | -----------
[[DestinyActivityChallengeDefinition|Destiny-Definitions-DestinyActivityChallengeDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Represents a reference to a Challenge, which for now is just an Objective.
[[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]] | Activities | Scope: <i>Destiny.Definitions</i><br/>The static data about Activities in Destiny 2. (truncated)
[[DestinyActivityGraphArtElementDefinition|Destiny-Definitions-Director-DestinyActivityGraphArtElementDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>These Art Elements are meant to represent one-off visual effects overlaid on the map. (truncated)
[[DestinyActivityGraphConnectionDefinition|Destiny-Definitions-Director-DestinyActivityGraphConnectionDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>Nodes on a graph can be visually connected: this appears to be the information about which nodes to link. (truncated)
[[DestinyActivityGraphDefinition|Destiny-Definitions-Director-DestinyActivityGraphDefinition]] | ActivityGraphs | Scope: <i>Destiny.Definitions.Director</i><br/>Represents a Map View in the director: be them overview views, destination views, or other. (truncated)
[[DestinyActivityGraphDisplayObjectiveDefinition|Destiny-Definitions-Director-DestinyActivityGraphDisplayObjectiveDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>When a Graph needs to show active Objectives, this defines those objectives as well as an identifier.
[[DestinyActivityGraphDisplayProgressionDefinition|Destiny-Definitions-Director-DestinyActivityGraphDisplayProgressionDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>When a Graph needs to show active Progressions, this defines those objectives as well as an identifier.
[[DestinyActivityGraphListEntryDefinition|Destiny-Definitions-DestinyActivityGraphListEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Destinations and Activities may have default Activity Graphs that should be shown (truncated)
[[DestinyActivityGraphNodeActivityDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeActivityDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>The actual activity to be redirected to when you click on the node. (truncated)
[[DestinyActivityGraphNodeDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>This is the position and other data related to nodes in the activity graph that you can click (truncated)
[[DestinyActivityGraphNodeFeaturingStateDefinition|Destiny-Definitions-Director-DestinyActivityGraphNodeFeaturingStateDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>Nodes can have different visual states.  This object represents a single visual state (&quot;highlight type&quot;) (truncated)
[[DestinyActivityGuidedBlockDefinition|Destiny-Definitions-DestinyActivityGuidedBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Guided Game information for this activity.
[[DestinyActivityMatchmakingBlockDefinition|Destiny-Definitions-DestinyActivityMatchmakingBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Information about matchmaking and party size for the activity.
[[DestinyActivityModeDefinition|Destiny-Definitions-DestinyActivityModeDefinition]] | ActivityModes | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyActivityModifierDefinition|Destiny-Definitions-ActivityModifiers-DestinyActivityModifierDefinition]] | ActivityModifiers | Scope: <i>Destiny.Definitions.ActivityModifiers</i><br/>Modifiers - in Destiny 1, these were referred to as &quot;Skulls&quot; - are changes that can be applied (truncated)
[[DestinyActivityModifierReferenceDefinition|Destiny-Definitions-DestinyActivityModifierReferenceDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>A reference to an Activity Modifier from another entity, such as an Activity (truncated)
[[DestinyActivityRewardDefinition|Destiny-Definitions-DestinyActivityRewardDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Activities can refer to one or more sets of tooltip-friendly reward data.  These are the definitions (truncated)
[[DestinyActivityTypeDefinition|Destiny-Definitions-DestinyActivityTypeDefinition]] | ActivityTypes | Scope: <i>Destiny.Definitions</i><br/>The definition for an Activity Type. (truncated)
[[DestinyActivityUnlockStringDefinition|Destiny-Definitions-DestinyActivityUnlockStringDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Represents a status string that could be conditionally displayed about an activity. (truncated)
[[DestinyAnimationReference|Destiny-Definitions-Animations-DestinyAnimationReference]] |  | Scope: <i>Destiny.Definitions.Animations</i><br/>
[[DestinyBubbleDefinition|Destiny-Definitions-DestinyBubbleDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Basic identifying data about the bubble.  Combine with DestinyDestinationBubbleSettingDefinition - see (truncated)
[[DestinyClassDefinition|Destiny-Definitions-DestinyClassDefinition]] | Classes | Scope: <i>Destiny.Definitions</i><br/>Defines a Character Class in Destiny 2.  These are types of characters you can play, like (truncated)
[[DestinyDamageTypeDefinition|Destiny-Definitions-DestinyDamageTypeDefinition]] | DamageTypes | Scope: <i>Destiny.Definitions</i><br/>All damage types that are possible in the game are defined here, along with localized info and icons as needed.
[[DestinyDerivedItemCategoryDefinition|Destiny-Definitions-Items-DestinyDerivedItemCategoryDefinition]] |  | Scope: <i>Destiny.Definitions.Items</i><br/>A shortcut for the fact that some items have a &quot;Preview Vendor&quot; (truncated)
[[DestinyDerivedItemDefinition|Destiny-Definitions-Items-DestinyDerivedItemDefinition]] |  | Scope: <i>Destiny.Definitions.Items</i><br/>This is a reference to, and summary data for, a specific item that (truncated)
[[DestinyDestinationBubbleSettingDefinition|Destiny-Definitions-DestinyDestinationBubbleSettingDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Human readable data about the bubble.  Combine with DestinyBubbleDefinition - see (truncated)
[[DestinyDestinationDefinition|Destiny-Definitions-DestinyDestinationDefinition]] | Destinations | Scope: <i>Destiny.Definitions</i><br/>On to one of the more confusing subjects of the API.  What is a Destination, and what (truncated)
[[DestinyDisplayCategoryDefinition|Destiny-Definitions-DestinyDisplayCategoryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Display Categories are different from &quot;categories&quot; in that these are specifically for visual grouping (truncated)
[[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] |  | Scope: <i>Destiny.Definitions.Common</i><br/>Many Destiny*Definition contracts - the &quot;first order&quot; entities of Destiny (truncated)
[[DestinyEntitySearchResult|Destiny-Definitions-DestinyEntitySearchResult]] |  | Scope: <i>Destiny.Definitions</i><br/>The results of a search for Destiny content.  This will be improved on over time, (truncated)
[[DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]] |  | Scope: <i>Destiny.Definitions</i><br/>An individual Destiny Entity returned from the entity search.
[[DestinyEquipmentSlotDefinition|Destiny-Definitions-DestinyEquipmentSlotDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Characters can not only have Inventory buckets (containers of items that are generally matched by their type or (truncated)
[[DestinyEquippingBlockDefinition|Destiny-Definitions-DestinyEquippingBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Items that can be equipped define this block.  It contains information we need to (truncated)
[[DestinyFactionDefinition|Destiny-Definitions-DestinyFactionDefinition]] | Factions | Scope: <i>Destiny.Definitions</i><br/>These definitions represent Factions in the game.  Factions have ended up unilaterally being (truncated)
[[DestinyGearArtArrangementReference|Destiny-Definitions-DestinyGearArtArrangementReference]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyGenderDefinition|Destiny-Definitions-DestinyGenderDefinition]] | Genders | Scope: <i>Destiny.Definitions</i><br/>Gender is a social construct, and as such we have definitions for Genders.  Right now there happens (truncated)
[[DestinyHistoricalStatsDefinition|Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition]] | HistoricalStats | Scope: <i>Destiny.HistoricalStats.Definitions</i><br/>
[[DestinyInsertPlugActionDefinition|Destiny-Definitions-Sockets-DestinyInsertPlugActionDefinition]] |  | Scope: <i>Destiny.Definitions.Sockets</i><br/>Data related to what happens while a plug is being inserted, mostly for UI purposes.
[[DestinyInventoryBucketDefinition|Destiny-Definitions-DestinyInventoryBucketDefinition]] | InventoryBuckets | Scope: <i>Destiny.Definitions</i><br/>An Inventory (be it Character or Profile level) is comprised of many Buckets.  An example of (truncated)
[[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]] | Items | Scope: <i>Destiny.Definitions</i><br/>So much of what you see in Destiny is actually an Item used in a new and creative way. (truncated)
[[DestinyInventoryItemStatDefinition|Destiny-Definitions-DestinyInventoryItemStatDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Defines a specific stat value on an item, and the minimum/maximum range that we could (truncated)
[[DestinyItemActionBlockDefinition|Destiny-Definitions-DestinyItemActionBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If an item can have an action performed on it (like &quot;Dismantle&quot;), it will be defined here (truncated)
[[DestinyItemActionRequiredItemDefinition|Destiny-Definitions-DestinyItemActionRequiredItemDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The definition of an item and quantity required in a character's inventory in order to (truncated)
[[DestinyItemCategoryDefinition|Destiny-Definitions-DestinyItemCategoryDefinition]] | ItemCategories | Scope: <i>Destiny.Definitions</i><br/>In an attempt to categorize items by type, usage, and other interesting properties, we created (truncated)
[[DestinyItemCreationEntryLevelDefinition|Destiny-Definitions-DestinyItemCreationEntryLevelDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>An overly complicated wrapper for the item level at which the item should spawn.
[[DestinyItemGearsetBlockDefinition|Destiny-Definitions-DestinyItemGearsetBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If an item has a related gearset, this is the list of items in that set, and an unlock expression (truncated)
[[DestinyItemInventoryBlockDefinition|Destiny-Definitions-DestinyItemInventoryBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If the item can exist in an inventory - the overwhelming majority of them can and do - (truncated)
[[DestinyItemInvestmentStatDefinition|Destiny-Definitions-DestinyItemInvestmentStatDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Represents a &quot;raw&quot; investment stat, before calculated stats are calculated (truncated)
[[DestinyItemObjectiveBlockDefinition|Destiny-Definitions-DestinyItemObjectiveBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>An item can have objectives on it.  In practice, these are the exclusive purview of (truncated)
[[DestinyItemPerkEntryDefinition|Destiny-Definitions-DestinyItemPerkEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>An intrinsic perk on an item, and the requirements for it to be activated.
[[DestinyItemPlugDefinition|Destiny-Definitions-Items-DestinyItemPlugDefinition]] |  | Scope: <i>Destiny.Definitions.Items</i><br/>If an item is a Plug, its DestinyInventoryItemDefinition.plug property will be populated (truncated)
[[DestinyItemPreviewBlockDefinition|Destiny-Definitions-DestinyItemPreviewBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Items like Sacks or Boxes can have items that it shows in-game when you view details (truncated)
[[DestinyItemQualityBlockDefinition|Destiny-Definitions-DestinyItemQualityBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>An item's &quot;Quality&quot; determines its calculated stats.  The Level at which the item spawns (truncated)
[[DestinyItemSackBlockDefinition|Destiny-Definitions-DestinyItemSackBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Some items are &quot;sacks&quot; - they can be &quot;opened&quot; to produce other items. (truncated)
[[DestinyItemSetBlockDefinition|Destiny-Definitions-DestinyItemSetBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Primarily for Quests, this is the definition of properties related to the item if it is a quest (truncated)
[[DestinyItemSetBlockEntryDefinition|Destiny-Definitions-DestinyItemSetBlockEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Defines a particular entry in an ItemSet (AKA a particular Quest Step in a Quest)
[[DestinyItemSocketBlockDefinition|Destiny-Definitions-DestinyItemSocketBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If defined, the item has at least one socket.
[[DestinyItemSocketCategoryDefinition|Destiny-Definitions-DestinyItemSocketCategoryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Sockets are grouped into categories in the UI.  These define which category (truncated)
[[DestinyItemSocketEntryDefinition|Destiny-Definitions-DestinyItemSocketEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The definition information for a specific socket on an item. (truncated)
[[DestinyItemSocketEntryPlugItemDefinition|Destiny-Definitions-DestinyItemSocketEntryPlugItemDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The definition of a known, reusable plug that can be applied to a socket.
[[DestinyItemSourceBlockDefinition|Destiny-Definitions-DestinyItemSourceBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Data about an item's &quot;sources&quot;: ways that the item can be obtained.
[[DestinyItemSourceDefinition|Destiny-Definitions-Sources-DestinyItemSourceDefinition]] |  | Scope: <i>Destiny.Definitions.Sources</i><br/>Properties of a DestinyInventoryItemDefinition that store all of the information (truncated)
[[DestinyItemStatBlockDefinition|Destiny-Definitions-DestinyItemStatBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Information about the item's calculated stats, with as much data as we can find for the stats (truncated)
[[DestinyItemSummaryBlockDefinition|Destiny-Definitions-DestinyItemSummaryBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This appears to be information used when rendering rewards.  We don't currently use it on BNet.
[[DestinyItemTalentGridBlockDefinition|Destiny-Definitions-DestinyItemTalentGridBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This defines information that can only come from a talent grid on an item. (truncated)
[[DestinyItemTierTypeDefinition|Destiny-Definitions-Items-DestinyItemTierTypeDefinition]] | ItemTierTypes | Scope: <i>Destiny.Definitions.Items</i><br/>Defines the tier type of an item.  Mostly this provides human readable properties for types (truncated)
[[DestinyItemTierTypeInfusionBlock|Destiny-Definitions-Items-DestinyItemTierTypeInfusionBlock]] |  | Scope: <i>Destiny.Definitions.Items</i><br/>
[[DestinyItemTranslationBlockDefinition|Destiny-Definitions-DestinyItemTranslationBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This Block defines the rendering data associated with the item, if any.
[[DestinyItemValueBlockDefinition|Destiny-Definitions-DestinyItemValueBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This defines an item's &quot;Value&quot;. (truncated)
[[DestinyLinkedGraphDefinition|Destiny-Definitions-Director-DestinyLinkedGraphDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>This describes links between the current graph and others, as well as when that link is relevant.
[[DestinyLinkedGraphEntryDefinition|Destiny-Definitions-Director-DestinyLinkedGraphEntryDefinition]] |  | Scope: <i>Destiny.Definitions.Director</i><br/>
[[DestinyLocationDefinition|Destiny-Definitions-DestinyLocationDefinition]] | Locations | Scope: <i>Destiny.Definitions</i><br/>A &quot;Location&quot; is a sort of shortcut for referring to a specific (truncated)
[[DestinyLocationReleaseDefinition|Destiny-Definitions-DestinyLocationReleaseDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>A specific &quot;spot&quot; referred to by a location.  Only one of these can be active at a time for (truncated)
[[DestinyLoreDefinition|Destiny-Definitions-Lore-DestinyLoreDefinition]] | Lore | Scope: <i>Destiny.Definitions.Lore</i><br/>These are definitions for in-game &quot;Lore,&quot; meant to be narrative enhancements of the game experience. (truncated)
[[DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]] |  | Scope: <i>Destiny.Definitions</i><br/>Many actions relating to items require you to expend materials: (truncated)
[[DestinyMaterialRequirementSetDefinition|Destiny-Definitions-DestinyMaterialRequirementSetDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Represent a set of material requirements: Items that either need to be owned or need to be consumed (truncated)
[[DestinyMilestoneActivityDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>Milestones can have associated activities which provide additional information about the context, challenges, modifiers, state etc... (truncated)
[[DestinyMilestoneActivityVariantDefinition|Destiny-Definitions-Milestones-DestinyMilestoneActivityVariantDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>Represents a variant on an activity for a Milestone: a specific difficulty tier, or a specific activity variant for example. (truncated)
[[DestinyMilestoneDefinition|Destiny-Definitions-Milestones-DestinyMilestoneDefinition]] | Milestones | Scope: <i>Destiny.Definitions.Milestones</i><br/>Milestones are an in-game concept where they're attempting to tell you what you can do next in-game. (truncated)
[[DestinyMilestoneQuestDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>Any data we need to figure out whether this Quest Item is the currently active one for the conceptual Milestone. (truncated)
[[DestinyMilestoneQuestRewardItem|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardItem]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>A subclass of DestinyItemQuantity, that provides not just the item and its quantity (truncated)
[[DestinyMilestoneQuestRewardsDefinition|Destiny-Definitions-Milestones-DestinyMilestoneQuestRewardsDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>If rewards are given in a quest - as opposed to overall in the entire Milestone - there's way less (truncated)
[[DestinyMilestoneRewardCategoryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardCategoryDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>The definition of a category of rewards, that contains many individual rewards.
[[DestinyMilestoneRewardEntryDefinition|Destiny-Definitions-Milestones-DestinyMilestoneRewardEntryDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>The definition of a specific reward, which may be contained in a category of rewards and (truncated)
[[DestinyMilestoneValueDefinition|Destiny-Definitions-Milestones-DestinyMilestoneValueDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>The definition for information related to a key/value pair that is relevant for a particular Milestone or (truncated)
[[DestinyMilestoneVendorDefinition|Destiny-Definitions-Milestones-DestinyMilestoneVendorDefinition]] |  | Scope: <i>Destiny.Definitions.Milestones</i><br/>If the Milestone or a component has vendors whose inventories could/should be displayed that are relevant to it, (truncated)
[[DestinyNodeActivationRequirement|Destiny-Definitions-DestinyNodeActivationRequirement]] |  | Scope: <i>Destiny.Definitions</i><br/>Talent nodes have requirements that must be met before they can be activated. (truncated)
[[DestinyNodeSocketReplaceResponse|Destiny-Definitions-DestinyNodeSocketReplaceResponse]] |  | Scope: <i>Destiny.Definitions</i><br/>This is a bit of an odd duck.  Apparently, if talent nodes steps have this data, the game will go through on (truncated)
[[DestinyNodeStepDefinition|Destiny-Definitions-DestinyNodeStepDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This defines the properties of a &quot;Talent Node Step&quot;.  When you see a talent node (truncated)
[[DestinyObjectiveDefinition|Destiny-Definitions-DestinyObjectiveDefinition]] | Objectives | Scope: <i>Destiny.Definitions</i><br/>Defines an &quot;Objective&quot;. (truncated)
[[DestinyObjectivePerkEntryDefinition|Destiny-Definitions-DestinyObjectivePerkEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Defines the conditions under which an intrinsic perk is applied while participating in an Objective. (truncated)
[[DestinyObjectiveStatEntryDefinition|Destiny-Definitions-DestinyObjectiveStatEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Defines the conditions under which stat modifications will be applied to a Character while (truncated)
[[DestinyPlaceDefinition|Destiny-Definitions-DestinyPlaceDefinition]] | Places | Scope: <i>Destiny.Definitions</i><br/>Okay, so Activities (DestinyActivityDefinition) take place in Destinations (truncated)
[[DestinyPlugRuleDefinition|Destiny-Definitions-Items-DestinyPlugRuleDefinition]] |  | Scope: <i>Destiny.Definitions.Items</i><br/>Dictates a rule around whether the plug is enabled or insertable. (truncated)
[[DestinyPlugWhitelistEntryDefinition|Destiny-Definitions-Sockets-DestinyPlugWhitelistEntryDefinition]] |  | Scope: <i>Destiny.Definitions.Sockets</i><br/>Defines a plug &quot;Category&quot; that is allowed to be plugged into a socket of this type. (truncated)
[[DestinyPositionDefinition|Destiny-Definitions-Common-DestinyPositionDefinition]] |  | Scope: <i>Destiny.Definitions.Common</i><br/>
[[DestinyProgressionDefinition|Destiny-Definitions-DestinyProgressionDefinition]] | Progressions | Scope: <i>Destiny.Definitions</i><br/>A &quot;Progression&quot; in Destiny is best explained by an example. (truncated)
[[DestinyProgressionDisplayPropertiesDefinition|Destiny-Definitions-DestinyProgressionDisplayPropertiesDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyProgressionLevelRequirementDefinition|Destiny-Definitions-Progression-DestinyProgressionLevelRequirementDefinition]] | ProgressionLevelRequirements | Scope: <i>Destiny.Definitions.Progression</i><br/>These are pre-constructed collections of data that can be used to determine the Level Requirement (truncated)
[[DestinyProgressionMappingDefinition|Destiny-Definitions-DestinyProgressionMappingDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Aggregations of multiple progressions. (truncated)
[[DestinyProgressionRewardDefinition|Destiny-Definitions-DestinyProgressionRewardDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Inventory Items can reward progression when actions are performed on them.  A common example (truncated)
[[DestinyProgressionStepDefinition|Destiny-Definitions-DestinyProgressionStepDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This defines a single Step in a progression (which roughly equates to a level.  See DestinyProgressionDefinition (truncated)
[[DestinyRaceDefinition|Destiny-Definitions-DestinyRaceDefinition]] | Races | Scope: <i>Destiny.Definitions</i><br/>In Destiny, &quot;Races&quot; are really more like &quot;Species&quot;.  Sort of.  I mean, are the Awoken a separate species from (truncated)
[[DestinyRewardSourceDefinition|Destiny-Definitions-DestinyRewardSourceDefinition]] | RewardSources | Scope: <i>Destiny.Definitions</i><br/>Represents a heuristically-determined &quot;item source&quot; according to Bungie.net. (truncated)
[[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]] | SandboxPerks | Scope: <i>Destiny.Definitions</i><br/>Perks are modifiers to a character or item that can be applied situationally. (truncated)
[[DestinySocketTypeDefinition|Destiny-Definitions-Sockets-DestinySocketTypeDefinition]] | SocketTypes | Scope: <i>Destiny.Definitions.Sockets</i><br/>All Sockets have a &quot;Type&quot;: a set of common properties that determine when the socket allows (truncated)
[[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]] | Stats | Scope: <i>Destiny.Definitions</i><br/>This represents a stat that's applied to a character or an item (such as a weapon, piece of armor, or a vehicle). (truncated)
[[DestinyStatDisplayDefinition|Destiny-Definitions-DestinyStatDisplayDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Describes the way that an Item Stat (see DestinyStatDefinition) is transformed (truncated)
[[DestinyStatGroupDefinition|Destiny-Definitions-DestinyStatGroupDefinition]] | StatGroups | Scope: <i>Destiny.Definitions</i><br/>When an inventory item (DestinyInventoryItemDefinition) has Stats (such as Attack Power), (truncated)
[[DestinyStatOverrideDefinition|Destiny-Definitions-DestinyStatOverrideDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Stat Groups (DestinyStatGroupDefinition) has the ability to override the localized text (truncated)
[[DestinyTalentExclusiveGroup|Destiny-Definitions-DestinyTalentExclusiveGroup]] |  | Scope: <i>Destiny.Definitions</i><br/>As of Destiny 2, nodes can exist as part of &quot;Exclusive Groups&quot;.  These differ from exclusive sets in that, (truncated)
[[DestinyTalentGridDefinition|Destiny-Definitions-DestinyTalentGridDefinition]] | Talents | Scope: <i>Destiny.Definitions</i><br/>The time has unfortunately come to talk about Talent Grids. (truncated)
[[DestinyTalentNodeCategory|Destiny-Definitions-DestinyTalentNodeCategory]] |  | Scope: <i>Destiny.Definitions</i><br/>An artificial construct provided by Bungie.Net, where we attempt to group talent nodes (truncated)
[[DestinyTalentNodeDefinition|Destiny-Definitions-DestinyTalentNodeDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Talent Grids on items have Nodes.  These nodes have positions in the talent grid's UI, (truncated)
[[DestinyTalentNodeExclusiveSetDefinition|Destiny-Definitions-DestinyTalentNodeExclusiveSetDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The list of indexes into the Talent Grid's &quot;nodes&quot; property for nodes in this (truncated)
[[DestinyTalentNodeStepGroups|Destiny-Definitions-DestinyTalentNodeStepGroups]] |  | Scope: <i>Destiny.Definitions</i><br/>These properties are an attempt to categorize talent node steps by certain common properties.  See (truncated)
[[DestinyUnlockDefinition|Destiny-Definitions-DestinyUnlockDefinition]] | Unlocks | Scope: <i>Destiny.Definitions</i><br/>Unlock Flags are small bits (literally, a bit, as in a boolean value) that the game server (truncated)
[[DestinyUnlockExpressionDefinition|Destiny-Definitions-DestinyUnlockExpressionDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Where the sausage gets made.  Unlock Expressions are the foundation of the game's gating (truncated)
[[DestinyVendorAcceptedItemDefinition|Destiny-Definitions-DestinyVendorAcceptedItemDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If you ever wondered how the Vault works, here it is. (truncated)
[[DestinyVendorActionDefinition|Destiny-Definitions-DestinyVendorActionDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>If a vendor can ever end up performing actions, these are the properties that will be related (truncated)
[[DestinyVendorCategoryEntryDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This is the definition for a single Vendor Category, into which Sale Items are grouped.
[[DestinyVendorCategoryEntryDefinition+DestinyVendorCategoryOverlayDefinition|Destiny-Definitions-DestinyVendorCategoryEntryDefinition-DestinyVendorCategoryOverlayDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyVendorDefinition|Destiny-Definitions-DestinyVendorDefinition]] | Vendors | Scope: <i>Destiny.Definitions</i><br/>These are the definitions for Vendors. (truncated)
[[DestinyVendorDisplayPropertiesDefinition|Destiny-Definitions-DestinyVendorDisplayPropertiesDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyVendorInteractionDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>A Vendor Interaction is a dialog shown by the vendor other than sale items or transfer screens. (truncated)
[[DestinyVendorInteractionDefinition+DestinyVendorInteractionReplyDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition-DestinyVendorInteractionReplyDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyVendorInteractionDefinition+DestinyVendorInteractionSackEntryDefinition|Destiny-Definitions-DestinyVendorInteractionDefinition-DestinyVendorInteractionSackEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyVendorInventoryFlyoutBucketDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutBucketDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>Information about a single inventory bucket in a vendor flyout UI and how it is shown.
[[DestinyVendorInventoryFlyoutDefinition|Destiny-Definitions-DestinyVendorInventoryFlyoutDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The definition for an &quot;inventory flyout&quot;: a UI screen where we show you (truncated)
[[DestinyVendorItemDefinition|Destiny-Definitions-DestinyVendorItemDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>This represents an item being sold by the vendor.
[[DestinyVendorItemDefinition+DestinyVendorSaleItemActionBlockDefinition|Destiny-Definitions-DestinyVendorItemDefinition-DestinyVendorSaleItemActionBlockDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>
[[DestinyVendorRequirementDisplayEntryDefinition|Destiny-Definitions-DestinyVendorRequirementDisplayEntryDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>The localized properties of the requirementsDisplay, allowing information about the requirement or (truncated)
[[DestinyVendorServiceDefinition|Destiny-Definitions-DestinyVendorServiceDefinition]] |  | Scope: <i>Destiny.Definitions</i><br/>When a vendor provides services, this is the localized name of those services.

## <a name="Schemas-Enum"></a>Enum Schemas
Name | Description
---- | -----------
[[ActivityGraphNodeHighlightType|Destiny-ActivityGraphNodeHighlightType]] | The various known UI styles in which an item can be highlighted. (truncated)
[[BucketCategory|Destiny-BucketCategory]] | 
[[BucketScope|Destiny-BucketScope]] | 
[[BungieMembershipType|BungieMembershipType]] | The types of membership the Accounts system supports.  This is the external facing enum used in place of the internal-only Bungie.SharedDefinitions.MembershipType.
[[Capabilities|GroupsV2-Capabilities]] | 
[[ChatSecuritySetting|GroupsV2-ChatSecuritySetting]] | 
[[CommunityContentSortMode|Forum-CommunityContentSortMode]] | 
[[CommunityStatusSort|Community-CommunityStatusSort]] | 
[[ComponentPrivacySetting|Components-ComponentPrivacySetting]] | A set of flags for reason(s) why the component populated (truncated)
[[DamageType|Destiny-DamageType]] | 
[[DestinyActivityDifficultyTier|Destiny-DestinyActivityDifficultyTier]] | An enumeration representing the potential difficulty levels of an activity. (truncated)
[[DestinyActivityModeCategory|Destiny-DestinyActivityModeCategory]] | Activity Modes are grouped into a few possible broad categories.
[[DestinyActivityModeType|Destiny-HistoricalStats-Definitions-DestinyActivityModeType]] | 
[[DestinyActivityNavPointType|Destiny-DestinyActivityNavPointType]] | 
[[DestinyClass|Destiny-DestinyClass]] | 
[[DestinyGameVersions|Destiny-DestinyGameVersions]] | A flags enumeration indicating the versions of the game that a given user has purchased.
[[DestinyGatingScope|Destiny-DestinyGatingScope]] | This enumeration represents the most restrictive type of gating that is being performed (truncated)
[[DestinyGender|Destiny-DestinyGender]] | 
[[DestinyItemSortType|Destiny-DestinyItemSortType]] | Determines how items are sorted in an inventory bucket.
[[DestinyItemSubType|Destiny-DestinyItemSubType]] | This Enumeration further classifies items by more specific categorizations than (truncated)
[[DestinyItemType|Destiny-DestinyItemType]] | An enumeration that indicates the high-level &quot;type&quot; of the item, attempting to iron out (truncated)
[[DestinyMilestoneType|Destiny-Definitions-Milestones-DestinyMilestoneType]] | The type of milestone.  Milestones can be Tutorials, one-time/triggered/non-repeating but not necessarily tutorials, (truncated)
[[DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]] | Some Objectives provide perks, generally as part of providing some kind of interesting modifier (truncated)
[[DestinyProgressionScope|Destiny-DestinyProgressionScope]] | There are many Progressions in Destiny (think Character Level, or Reputation). (truncated)
[[DestinyProgressionStepDisplayEffect|Destiny-DestinyProgressionStepDisplayEffect]] | If progression is earned, this determines whether the progression shows visual effects on (truncated)
[[DestinyRace|Destiny-DestinyRace]] | 
[[DestinyRewardSourceCategory|Destiny-Definitions-DestinyRewardSourceCategory]] | BNet's custom categorization of reward sources.  We took a look at the existing (truncated)
[[DestinySocketVisibility|Destiny-DestinySocketVisibility]] | 
[[DestinyStatAggregationType|Destiny-DestinyStatAggregationType]] | When a Stat (DestinyStatDefinition) is aggregated, this is the rules used for determining (truncated)
[[DestinyStatsCategoryType|Destiny-HistoricalStats-Definitions-DestinyStatsCategoryType]] | 
[[DestinyStatsGroupType|Destiny-HistoricalStats-Definitions-DestinyStatsGroupType]] | 
[[DestinyStatsMergeMethod|Destiny-HistoricalStats-Definitions-DestinyStatsMergeMethod]] | 
[[DestinyTalentNodeState|Destiny-DestinyTalentNodeState]] | 
[[DestinyTalentNodeStepDamageTypes|Destiny-Definitions-DestinyTalentNodeStepDamageTypes]] | 
[[DestinyTalentNodeStepGuardianAttributes|Destiny-Definitions-DestinyTalentNodeStepGuardianAttributes]] | 
[[DestinyTalentNodeStepImpactEffects|Destiny-Definitions-DestinyTalentNodeStepImpactEffects]] | 
[[DestinyTalentNodeStepLightAbilities|Destiny-Definitions-DestinyTalentNodeStepLightAbilities]] | 
[[DestinyTalentNodeStepWeaponPerformances|Destiny-Definitions-DestinyTalentNodeStepWeaponPerformances]] | 
[[DestinyUnlockValueUIStyle|Destiny-DestinyUnlockValueUIStyle]] | If you're showing an unlock value in the UI, this is the format (truncated)
[[DestinyVendorInteractionRewardSelection|Destiny-DestinyVendorInteractionRewardSelection]] | When a Vendor Interaction provides rewards, they'll either let you choose one or let you have (truncated)
[[DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]] | The action that happens when the user attempts to refund an item.
[[DestinyVendorReplyType|Destiny-DestinyVendorReplyType]] | This determines the type of reply that a Vendor will have during an Interaction.
[[EquipFailureReason|Destiny-EquipFailureReason]] | The reasons why an item cannot be equipped, if any.  Many flags can be set, or &quot;None&quot; if
[[EquippingItemBlockAttributes|Destiny-EquippingItemBlockAttributes]] | 
[[ForumFlagsEnum|Forum-ForumFlagsEnum]] | 
[[ForumMediaType|Forum-ForumMediaType]] | 
[[ForumPostCategoryEnums|Forum-ForumPostCategoryEnums]] | 
[[ForumPostPopularity|Forum-ForumPostPopularity]] | 
[[ForumPostSortEnum|Forum-ForumPostSortEnum]] | 
[[ForumRecruitmentIntensityLabel|Forum-ForumRecruitmentIntensityLabel]] | 
[[ForumRecruitmentToneLabel|Forum-ForumRecruitmentToneLabel]] | 
[[ForumTopicsCategoryFiltersEnum|Forum-ForumTopicsCategoryFiltersEnum]] | 
[[ForumTopicsQuickDateEnum|Forum-ForumTopicsQuickDateEnum]] | 
[[ForumTopicsSortEnum|Forum-ForumTopicsSortEnum]] | 
[[GroupAllianceStatus|GroupsV2-GroupAllianceStatus]] | 
[[GroupHomepage|GroupsV2-GroupHomepage]] | 
[[GroupPostPublicity|GroupsV2-GroupPostPublicity]] | 
[[GroupPotentialMemberStatus|GroupsV2-GroupPotentialMemberStatus]] | 
[[GroupType|GroupsV2-GroupType]] | 
[[HostGuidedGamesPermissionLevel|GroupsV2-HostGuidedGamesPermissionLevel]] | Used for setting the guided game permission level override (admins and founders can always host guided games).
[[IgnoreStatus|Ignores-IgnoreStatus]] | 
[[ItemBindStatus|Destiny-ItemBindStatus]] | 
[[ItemLocation|Destiny-ItemLocation]] | 
[[ItemState|Destiny-ItemState]] | 
[[MembershipOption|GroupsV2-MembershipOption]] | 
[[PartnershipType|Partnerships-PartnershipType]] | Representing external partners to which BNet users can link accounts, but that (truncated)
[[PeriodType|Destiny-HistoricalStats-Definitions-PeriodType]] | 
[[PlatformErrorCodes|Exceptions-PlatformErrorCodes]] | 
[[RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]] | The member levels used by all V2 Groups API.  Individual group types use their own mappings in their (truncated)
[[SpecialItemType|Destiny-SpecialItemType]] | As you run into items that need to be classified for Milestone purposes in ways (truncated)
[[TierType|Destiny-TierType]] | 
[[TransferStatuses|Destiny-TransferStatuses]] | Whether you can transfer an item, and why not if you can't.
[[TrendingEntryType|Trending-TrendingEntryType]] | The known entity types that you can have returned from Trending.
[[UnitType|Destiny-HistoricalStats-Definitions-UnitType]] | 
[[VendorItemStatus|Destiny-VendorItemStatus]] | 

## <a name="Schemas-Class"></a>Class Schemas
Name | Description
---- | -----------
[[AckState|User-AckState]] | 
[[ClanBanner|GroupsV2-ClanBanner]] | 
[[CommentSummary|Content-CommentSummary]] | 
[[CommunityLiveStatus|Community-CommunityLiveStatus]] | 
[[ContentItemPublicContract|Content-ContentItemPublicContract]] | 
[[ContentRepresentation|Content-ContentRepresentation]] | 
[[DateRange|Dates-DateRange]] | 
[[DestinyActivity|Destiny-DestinyActivity]] | Represents the &quot;Live&quot; data that we can obtain about a Character's status with a specific Activity. (truncated)
[[DestinyActivityHistoryResults|Destiny-HistoricalStats-DestinyActivityHistoryResults]] | 
[[DestinyAggregateActivityResults|Destiny-HistoricalStats-DestinyAggregateActivityResults]] | 
[[DestinyAggregateActivityStats|Destiny-HistoricalStats-DestinyAggregateActivityStats]] | 
[[DestinyChallengeStatus|Destiny-Challenges-DestinyChallengeStatus]] | Represents the status and other related information for a challenge that is - or was - available (truncated)
[[DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]] | This component holds activity data for a character.  It will tell you about the character's current activity status, (truncated)
[[DestinyCharacterComponent|Destiny-Entities-Characters-DestinyCharacterComponent]] | This component contains base properties of the character.  You'll probably want to always request this component, (truncated)
[[DestinyCharacterCustomization|Destiny-Character-DestinyCharacterCustomization]] | Raw data about the customization options chosen for a character's face and appearance. (truncated)
[[DestinyCharacterPeerView|Destiny-Character-DestinyCharacterPeerView]] | A minimal view of a character's equipped items, for the purpose of rendering a summary (truncated)
[[DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]] | This component returns anything that could be considered &quot;Progression&quot; on a user: data (truncated)
[[DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]] | Only really useful if you're attempting to render the character's current appearance in 3D, (truncated)
[[DestinyCharacterResponse|Destiny-Responses-DestinyCharacterResponse]] | The response contract for GetDestinyCharacter, with components that can be returned for character (truncated)
[[DestinyClanAggregateStat|Destiny-HistoricalStats-DestinyClanAggregateStat]] | 
[[DestinyEquipItemResult|Destiny-DestinyEquipItemResult]] | The results of an Equipping operation performed through the Destiny API.
[[DestinyEquipItemResults|Destiny-DestinyEquipItemResults]] | The results of a bulk Equipping operation performed through the Destiny API.
[[DestinyFactionProgression|Destiny-Progression-DestinyFactionProgression]] | Mostly for historical purposes, we segregate Faction progressions from other progressions. (truncated)
[[DestinyHistoricalStatsAccountResult|Destiny-HistoricalStats-DestinyHistoricalStatsAccountResult]] | 
[[DestinyHistoricalStatsActivity|Destiny-HistoricalStats-DestinyHistoricalStatsActivity]] | 
[[DestinyHistoricalStatsByPeriod|Destiny-HistoricalStats-DestinyHistoricalStatsByPeriod]] | 
[[DestinyHistoricalStatsPerCharacter|Destiny-HistoricalStats-DestinyHistoricalStatsPerCharacter]] | 
[[DestinyHistoricalStatsPeriodGroup|Destiny-HistoricalStats-DestinyHistoricalStatsPeriodGroup]] | 
[[DestinyHistoricalStatsResults|Destiny-HistoricalStats-DestinyHistoricalStatsResults]] | 
[[DestinyHistoricalStatsValue|Destiny-HistoricalStats-DestinyHistoricalStatsValue]] | 
[[DestinyHistoricalStatsValuePair|Destiny-HistoricalStats-DestinyHistoricalStatsValuePair]] | 
[[DestinyHistoricalStatsWithMerged|Destiny-HistoricalStats-DestinyHistoricalStatsWithMerged]] | 
[[DestinyHistoricalWeaponStats|Destiny-HistoricalStats-DestinyHistoricalWeaponStats]] | 
[[DestinyHistoricalWeaponStatsData|Destiny-HistoricalStats-DestinyHistoricalWeaponStatsData]] | 
[[DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]] | A list of minimal information for items in an inventory: be it a character's inventory, or a Profile's inventory. (truncated)
[[DestinyItemActionRequest|Destiny-Requests-Actions-DestinyItemActionRequest]] | 
[[DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]] | The base item component, filled with properties that are generally useful to know in any item request or that (truncated)
[[DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]] | If an item is &quot;instanced&quot;, this will contain information about the item's instance that doesn't fit easily (truncated)
[[DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]] | Items can have objectives and progression.  When you request this block, you will obtain (truncated)
[[DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]] | Bare minimum summary information for an item, for the sake of 3D rendering the item.
[[DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]] | Instanced items can have perks: benefits that the item bestows. (truncated)
[[DestinyItemPlugComponent|Destiny-Components-Items-DestinyItemPlugComponent]] | Plugs are non-instanced items that can provide Stat and Perk benefits when socketed into an instanced item. (truncated)
[[DestinyItemQuantity|Destiny-DestinyItemQuantity]] | Used in a number of Destiny contracts to return data about an item stack and its quantity. (truncated)
[[DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]] | Many items can be rendered in 3D.  When you request this block, you will obtain (truncated)
[[DestinyItemResponse|Destiny-Responses-DestinyItemResponse]] | The response object for retrieving an individual instanced item.  None of these components are relevant (truncated)
[[DestinyItemSetActionRequest|Destiny-Requests-Actions-DestinyItemSetActionRequest]] | 
[[DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]] | Instanced items can have sockets, which are slots on the item where plugs can be inserted. (truncated)
[[DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]] | The status of a given item's socket.  (which plug is inserted, if any: whether it is enabled, what &quot;reusable&quot; (truncated)
[[DestinyItemStateRequest|Destiny-Requests-Actions-DestinyItemStateRequest]] | 
[[DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]] | If you want the stats on an item's instanced data, get this component. (truncated)
[[DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]] | Well, we're here in Destiny 2, and Talent Grids are unfortunately still around. (truncated)
[[DestinyItemTransferRequest|Destiny-Requests-DestinyItemTransferRequest]] | 
[[DestinyKioskItem|Destiny-Components-Kiosks-DestinyKioskItem]] | 
[[DestinyKiosksComponent|Destiny-Components-Kiosks-DestinyKiosksComponent]] | A Kiosk is a Vendor (DestinyVendorDefinition) that sells items based on whether you have (truncated)
[[DestinyLeaderboardResults|Destiny-HistoricalStats-DestinyLeaderboardResults]] | 
[[DestinyManifest|Destiny-Config-DestinyManifest]] | DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.
[[DestinyMilestone|Destiny-Milestones-DestinyMilestone]] | Represents a runtime instance of a user's milestone status. (truncated)
[[DestinyMilestoneActivity|Destiny-Milestones-DestinyMilestoneActivity]] | Sometimes, we know the specific activity that the Milestone wants you to play. (truncated)
[[DestinyMilestoneActivityCompletionStatus|Destiny-Milestones-DestinyMilestoneActivityCompletionStatus]] | Represents this player's personal completion status for the Activity under a Milestone, if the (truncated)
[[DestinyMilestoneActivityPhase|Destiny-Milestones-DestinyMilestoneActivityPhase]] | Represents whatever information we can return about an explicit phase in an activity. (truncated)
[[DestinyMilestoneActivityVariant|Destiny-Milestones-DestinyMilestoneActivityVariant]] | Represents custom data that we know about an individual variant of an activity.
[[DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]] | Represents localized, extended content related to Milestones. (truncated)
[[DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]] | Part of our dynamic, localized Milestone content is arbitrary categories of items. (truncated)
[[DestinyMilestoneQuest|Destiny-Milestones-DestinyMilestoneQuest]] | If a Milestone has one or more Quests, this will contain the live information for the character's status with (truncated)
[[DestinyMilestoneRewardCategory|Destiny-Milestones-DestinyMilestoneRewardCategory]] | Represents a category of &quot;summary&quot; rewards that can be earned for the Milestone regardless of (truncated)
[[DestinyMilestoneRewardEntry|Destiny-Milestones-DestinyMilestoneRewardEntry]] | The character-specific data for a milestone's reward entry.  See DestinyMilestoneDefinition for (truncated)
[[DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]] | Returns data about a character's status with a given Objective. (truncated)
[[DestinyPerkReference|Destiny-Perks-DestinyPerkReference]] | The list of perks to display in an item tooltip - and whether or not they have been activated. (truncated)
[[DestinyPlayer|Destiny-HistoricalStats-DestinyPlayer]] | 
[[DestinyPostGameCarnageReportData|Destiny-HistoricalStats-DestinyPostGameCarnageReportData]] | 
[[DestinyPostGameCarnageReportEntry|Destiny-HistoricalStats-DestinyPostGameCarnageReportEntry]] | 
[[DestinyPostGameCarnageReportExtendedData|Destiny-HistoricalStats-DestinyPostGameCarnageReportExtendedData]] | 
[[DestinyPostGameCarnageReportTeamEntry|Destiny-HistoricalStats-DestinyPostGameCarnageReportTeamEntry]] | 
[[DestinyProfileComponent|Destiny-Entities-Profiles-DestinyProfileComponent]] | The most essential summary information about a Profile (in Destiny 1, we called these &quot;Accounts&quot;).
[[DestinyProfileResponse|Destiny-Responses-DestinyProfileResponse]] | The response for GetDestinyProfile, with components for character and item-level data.
[[DestinyProgression|Destiny-DestinyProgression]] | Information about a current character's status with a Progression. (truncated)
[[DestinyPublicActivityStatus|Destiny-Activities-DestinyPublicActivityStatus]] | Represents the public-facing status of an activity: any data about what is currently active in the (truncated)
[[DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]] | Information about milestones, presented in a character state-agnostic manner. (truncated)
[[DestinyPublicMilestoneActivity|Destiny-Milestones-DestinyPublicMilestoneActivity]] | A milestone may have one or more conceptual Activities associated with it, and each of those conceptual (truncated)
[[DestinyPublicMilestoneActivityVariant|Destiny-Milestones-DestinyPublicMilestoneActivityVariant]] | Represents a variant of an activity that's relevant to a milestone.
[[DestinyPublicMilestoneChallenge|Destiny-Milestones-DestinyPublicMilestoneChallenge]] | A Milestone can have many Challenges.  Challenges are just extra Objectives that provide (truncated)
[[DestinyPublicMilestoneQuest|Destiny-Milestones-DestinyPublicMilestoneQuest]] | 
[[DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]] | Data regarding the progress of a Quest for a specific character. (truncated)
[[DestinyStat|Destiny-DestinyStat]] | Represents a stat on an item *or* Character (NOT a Historical Stat, but a physical attribute stat like Attack, Defense etc...)
[[DestinyTalentNode|Destiny-DestinyTalentNode]] | I see you've come to find out more about Talent Nodes.  I'm so sorry. (truncated)
[[DestinyTalentNodeStatBlock|Destiny-DestinyTalentNodeStatBlock]] | This property has some history.  A talent grid can provide stats on both the item it's related to and (truncated)
[[DestinyUnlockStatus|Destiny-DestinyUnlockStatus]] | Indicates the status of an &quot;Unlock Flag&quot; on a Character or Profile. (truncated)
[[DestinyVendorCategoriesComponent|Destiny-Entities-Vendors-DestinyVendorCategoriesComponent]] | A vendor can have many categories of items that they sell.  This component will return the category information (truncated)
[[DestinyVendorCategory|Destiny-Entities-Vendors-DestinyVendorCategory]] | Information about the category and items currently sold in that category.
[[DestinyVendorComponent|Destiny-Entities-Vendors-DestinyVendorComponent]] | This component contains essential/summary information about the vendor.
[[DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]] | If a character purchased an item that is refundable, a Vendor Receipt will be created on the user's Destiny Profile. (truncated)
[[DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]] | For now, this isn't used for much: it's a record of the recent refundable purchases (truncated)
[[DestinyVendorResponse|Destiny-Responses-DestinyVendorResponse]] | A response containing all of the components for a vendor.
[[DestinyVendorSaleItemComponent|Destiny-Entities-Vendors-DestinyVendorSaleItemComponent]] | Request this component if you want the details about an item being sold in relation to the character (truncated)
[[DyeReference|Destiny-DyeReference]] | 
[[ForumRecruitmentDetail|Forum-ForumRecruitmentDetail]] | 
[[GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]] | 
[[GeneralUser|User-GeneralUser]] | 
[[GroupFeatures|GroupsV2-GroupFeatures]] | 
[[GroupMember|GroupsV2-GroupMember]] | 
[[GroupPotentialMember|GroupsV2-GroupPotentialMember]] | 
[[GroupResponse|GroupsV2-GroupResponse]] | 
[[GroupV2|GroupsV2-GroupV2]] | 
[[GroupV2ClanInfoAndInvestment|GroupsV2-GroupV2ClanInfoAndInvestment]] | The same as GroupV2ClanInfo, but includes any investment data.
[[HyperlinkReference|Links-HyperlinkReference]] | 
[[IgnoreResponse|Ignores-IgnoreResponse]] | 
[[InterpolationPoint|Interpolation-InterpolationPoint]] | 
[[InterpolationPointFloat|Interpolation-InterpolationPointFloat]] | 
[[PagedQuery|Queries-PagedQuery]] | 
[[PollResponse|Forum-PollResponse]] | 
[[PollResult|Forum-PollResult]] | 
[[PostResponse|Forum-PostResponse]] | 
[[PostSearchResponse|Forum-PostSearchResponse]] | 
[[PublicPartnershipDetail|Partnerships-PublicPartnershipDetail]] | All the partnership info that's fit to expose externally, if we care to do so.
[[SaveMessageResult|Messages-Responses-SaveMessageResult]] | 
[[TagResponse|Tags-Models-Contracts-TagResponse]] | 
[[TrendingCategories|Trending-TrendingCategories]] | 
[[TrendingCategory|Trending-TrendingCategory]] | 
[[TrendingDetail|Trending-TrendingDetail]] | 
[[TrendingEntry|Trending-TrendingEntry]] | The list entry view for trending items.  Returns just enough to show the item on the trending page.
[[TrendingEntryCommunityCreation|Trending-TrendingEntryCommunityCreation]] | 
[[TrendingEntryCommunityStream|Trending-TrendingEntryCommunityStream]] | 
[[TrendingEntryDestinyActivity|Trending-TrendingEntryDestinyActivity]] | 
[[TrendingEntryDestinyItem|Trending-TrendingEntryDestinyItem]] | 
[[TrendingEntryDestinyRitual|Trending-TrendingEntryDestinyRitual]] | 
[[TrendingEntryNews|Trending-TrendingEntryNews]] | 
[[TrendingEntrySupportArticle|Trending-TrendingEntrySupportArticle]] | 
[[UserAlias|User-Models-UserAlias]] | 
[[UserInfoCard|User-UserInfoCard]] | This contract supplies basic information commonly used to display a minimal amount of information about  (truncated)
[[UserMembershipData|User-UserMembershipData]] | 
[[UserTheme|Config-UserTheme]] | 
[[UserToUserContext|User-UserToUserContext]] | 

## <a name="Schemas-List"></a>List Schemas
Name | Description
---- | -----------
[[BungieMembershipType&#91;&#93;|BungieMembershipType--]] | 
[[Destiny.HistoricalStats.Definitions.DestinyActivityModeType&#91;&#93;|Destiny-HistoricalStats-Definitions-DestinyActivityModeType--]] | 
[[Destiny.HistoricalStats.Definitions.PeriodType&#91;&#93;|Destiny-HistoricalStats-Definitions-PeriodType--]] | 
[[DestinyItemComponentSet&lt;int32&gt;|DestinyItemComponentSet-int32-]] | 
[[DestinyItemComponentSet&lt;int64&gt;|DestinyItemComponentSet-int64-]] | 
[[SearchResult&lt;Community.CommunityLiveStatus&gt;|SearchResult-Community-CommunityLiveStatus-]] | 
[[SearchResult&lt;Destiny.Definitions.DestinyEntitySearchResultItem&gt;|SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-]] | 
[[SearchResult&lt;Trending.TrendingEntry&gt;|SearchResult-Trending-TrendingEntry-]] | 
[[SingleComponentResponse&lt;Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|SingleComponentResponse-Destiny-Components-Kiosks-DestinyKiosksComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyProfileComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyProfileComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Profiles.DestinyVendorReceiptsComponent&gt;|SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorCategoriesComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorCategoriesComponent-]] | 
[[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorComponent-]] | 

## <a name="Schemas-Dictionary"></a>Dictionary Schemas
Name | Description
---- | -----------
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemPerksComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemRenderComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemStatsComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | 
[[DictionaryComponentResponse&lt;int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Vendors-DestinyVendorSaleItemComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Components-Kiosks-DestinyKiosksComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Inventory-DestinyInventoryComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemPerksComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemRenderComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemStatsComponent-]] | 
[[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | 
[[DictionaryComponentResponse&lt;uint32,Destiny.Components.Items.DestinyItemPlugComponent&gt;|DictionaryComponentResponse-uint32-Destiny-Components-Items-DestinyItemPlugComponent-]] | 

