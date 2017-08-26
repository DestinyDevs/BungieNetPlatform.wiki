<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Talent Grids on items have Nodes.  These nodes have positions in the talent grid's UI,
and contain "Steps" (DestinyTalentNodeStepDefinition), one of whom will be the "Current" step.

The Current Step determines the visual properties of the node, as well as what the node grants
when it is activated.

See DestinyTalentGridDefinition for a more complete overview of how Talent Grids work, and how
they are used in Destiny 2 (and how they were used in Destiny 1).

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
nodeIndex | integer:int32 | The index into the DestinyTalentGridDefinition's "nodes" property where this node<br/>is located.  Used to uniquely identify the node within the Talent Grid.  Note that<br/>this is content version dependent: make sure you have the latest version of content<br/>before trying to use these properties.
nodeHash | integer:uint32 | The hash identifier for the node, which unfortunately is also content version dependent<br/>but can be (and ideally, should be) used instead of the nodeIndex to uniquely identify the node.<br/><br/>The two exist side-by-side for backcompat reasons due to the Great Talent Node Restructuring<br/>of Destiny 1, and I ran out of time to remove one of them and standardize on the other.  Sorry!
row | integer:int32 | The visual "row" where the node should be shown in the UI.  If negative, then the node is hidden.
column | integer:int32 | The visual "column" where the node should be shown in the UI.  If negative, the node is hidden.
prerequisiteNodeIndexes | integer:int32[] | Indexes into the DestinyTalentGridDefinition.nodes property for any nodes<br/>that must be activated before this one is allowed to be activated.<br/><br/>I would have liked to change this to hashes for Destiny 2, but we have run out of time.
binaryPairNodeIndex | integer:int32 | At one point, Talent Nodes supported the idea of "Binary Pairs": nodes that overlapped each<br/>other visually, and where activating one deactivated the other.  They ended up not being used,<br/>mostly because Exclusive Sets are *almost* a superset of this concept, but the potential<br/>for it to be used still exists in theory.<br/><br/>If this is ever used, this will be the index into<br/>the DestinyTalentGridDefinition.nodes property for the node that is the binary pair match<br/>to this node.  Activating one deactivates the other.
autoUnlocks | boolean | If true, this node will automatically unlock when the Talent Grid's level reaches<br/>the required level of the current step of this node.
lastStepRepeats | boolean | At one point, Nodes were going to be able to be activated multiple times, changing<br/>the current step and potentially piling on multiple effects from the previously<br/>activated steps.  This property would indicate if the last step could be activated<br/>multiple times.  <br/><br/>This is not currently used, but it isn't out of the question that<br/>this could end up being used again in a theoretical future.
isRandom | boolean | If this is true, the node's step is determined randomly rather than<br/>the first step being chosen.
randomActivationRequirement | [[DestinyNodeActivationRequirement|Destiny-Definitions-DestinyNodeActivationRequirement]] | At one point, you were going to be able to repurchase talent nodes that had random steps,<br/>to "re-roll" the current step of the node (and thus change the properties of your item).<br/>This was to be the activation requirement for performing that re-roll.<br/><br/>The system still exists to do this, as far as I know, so it may yet come back around!
isRandomRepurchasable | boolean | If this is true, the node can be "re-rolled" to acquire a different random current step.<br/>This is not used, but still exists for a theoretical future of talent grids.
steps | [[DestinyNodeStepDefinition|Destiny-Definitions-DestinyNodeStepDefinition]][] | At this point, "steps" have been obfuscated into conceptual entities, aggregating <br/>the underlying notions of "properties" and "true steps".<br/><br/>If you need to know a step as it truly exists - such as when recreating Node logic when processing<br/>Vendor data - you'll have to use the "realSteps" property below.
exclusiveWithNodeHashes | integer:uint32[] | The nodeHash values for nodes that are in an Exclusive Set with this node.<br/><br/>See DestinyTalentGridDefinition.exclusiveSets for more info about exclusive sets.<br/><br/>Again, note that these are nodeHashes and *not* nodeIndexes.
randomStartProgressionBarAtProgression | integer:int32 | If the node's step is randomly selected, this is the amount of the Talent Grid's progression experience<br/>at which the progression bar for the node should be shown.
layoutIdentifier | string | A string identifier for a custom visual layout to apply to this talent node.  Unfortunately,<br/>we do not have any data for rendering these custom layouts.  It will be up to you to interpret<br/>these strings and change your UI if you want to have custom UI matching these layouts.
groupHash | integer:uint32:nullable | As of Destiny 2, nodes can exist as part of "Exclusive Groups".  These differ from exclusive sets in that,<br/>within the group, many nodes can be activated.  But the act of activating any node in the group will cause "opposing" nodes<br/>(nodes in groups that are not allowed to be activated at the same time as this group) to deactivate.<br/><br/>See DestinyTalentExclusiveGroup for more information on the details.  This is an identifier for this node's group,<br/>if it is part of one.
loreHash | [[DestinyLoreDefinition|Destiny-Definitions-Lore-DestinyLoreDefinition]]:integer:uint32:nullable | Talent nodes can be associated with a piece of Lore, generally rendered in a tooltip.  This is the hash identifier<br/>of the lore element to show, if there is one to be show.
nodeStyleIdentifier | string | Comes from the talent grid node style: this identifier should be used to determine<br/>how to render the node in the UI.
ignoreForCompletion | boolean | Comes from the talent grid node style: if true, then this node should be ignored for determining whether the grid is complete.

## Example
```javascript
{
    // Type: integer:int32
    "nodeIndex": 0,
    // Type: integer:uint32
    "nodeHash": 0,
    // Type: integer:int32
    "row": 0,
    // Type: integer:int32
    "column": 0,
    // Type: integer:int32[]
    "prerequisiteNodeIndexes": [
       // Type: integer:int32
        0
    ],
    // Type: integer:int32
    "binaryPairNodeIndex": 0,
    // Type: boolean
    "autoUnlocks": false,
    // Type: boolean
    "lastStepRepeats": false,
    // Type: boolean
    "isRandom": false,
    // Type: [[DestinyNodeActivationRequirement|Destiny-Definitions-DestinyNodeActivationRequirement]]
    "randomActivationRequirement": {
        // Type: integer:int32
        "gridLevel": 0,
        // Type: [[DestinyMaterialRequirementSetDefinition|Destiny-Definitions-DestinyMaterialRequirementSetDefinition]]:integer:uint32[]
        "materialRequirementHashes": [
           // Type: integer:uint32
            0
        ]
    },
    // Type: boolean
    "isRandomRepurchasable": false,
    // Type: [[DestinyNodeStepDefinition|Destiny-Definitions-DestinyNodeStepDefinition]][]
    "steps": [
       // Type: [[DestinyNodeStepDefinition|Destiny-Definitions-DestinyNodeStepDefinition]]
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
            "stepIndex": 0,
            // Type: integer:uint32
            "nodeStepHash": 0,
            // Type: string
            "interactionDescription": "",
            // Type: [[DamageType|Destiny-DamageType]]
            "damageType": 0,
            // Type: [[DestinyDamageTypeDefinition|Destiny-Definitions-DestinyDamageTypeDefinition]]:integer:uint32:nullable
            "damageTypeHash": 0,
            // Type: [[DestinyNodeActivationRequirement|Destiny-Definitions-DestinyNodeActivationRequirement]]
            "activationRequirement": {
                // Type: integer:int32
                "gridLevel": 0,
                // Type: [[DestinyMaterialRequirementSetDefinition|Destiny-Definitions-DestinyMaterialRequirementSetDefinition]]:integer:uint32[]
                "materialRequirementHashes": [
                   // Type: integer:uint32
                    0
                ]
            },
            // Type: boolean
            "canActivateNextStep": false,
            // Type: integer:int32
            "nextStepIndex": 0,
            // Type: boolean
            "isNextStepRandom": false,
            // Type: [[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]]:integer:uint32[]
            "perkHashes": [
               // Type: integer:uint32
                0
            ],
            // Type: integer:int32
            "startProgressionBarAtProgress": 0,
            // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32[]
            "statHashes": [
               // Type: integer:uint32
                0
            ],
            // Type: boolean
            "affectsQuality": false,
            // Type: [[DestinyTalentNodeStepGroups|Destiny-Definitions-DestinyTalentNodeStepGroups]]
            "stepGroups": {
                // Type: [[DestinyTalentNodeStepWeaponPerformances|Destiny-Definitions-DestinyTalentNodeStepWeaponPerformances]]
                "weaponPerformance": 0,
                // Type: [[DestinyTalentNodeStepImpactEffects|Destiny-Definitions-DestinyTalentNodeStepImpactEffects]]
                "impactEffects": 0,
                // Type: [[DestinyTalentNodeStepGuardianAttributes|Destiny-Definitions-DestinyTalentNodeStepGuardianAttributes]]
                "guardianAttributes": 0,
                // Type: [[DestinyTalentNodeStepLightAbilities|Destiny-Definitions-DestinyTalentNodeStepLightAbilities]]
                "lightAbilities": 0,
                // Type: [[DestinyTalentNodeStepDamageTypes|Destiny-Definitions-DestinyTalentNodeStepDamageTypes]]
                "damageTypes": 0
            },
            // Type: boolean
            "affectsLevel": false,
            // Type: [[DestinyNodeSocketReplaceResponse|Destiny-Definitions-DestinyNodeSocketReplaceResponse]][]
            "socketReplacements": [
               // Type: [[DestinyNodeSocketReplaceResponse|Destiny-Definitions-DestinyNodeSocketReplaceResponse]]
                {
                    // Type: [[DestinySocketTypeDefinition|Destiny-Definitions-Sockets-DestinySocketTypeDefinition]]:integer:uint32
                    "socketTypeHash": 0,
                    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
                    "plugItemHash": 0
                }
            ]
        }
    ],
    // Type: integer:uint32[]
    "exclusiveWithNodeHashes": [
       // Type: integer:uint32
        0
    ],
    // Type: integer:int32
    "randomStartProgressionBarAtProgression": 0,
    // Type: string
    "layoutIdentifier": "",
    // Type: integer:uint32:nullable
    "groupHash": 0,
    // Type: [[DestinyLoreDefinition|Destiny-Definitions-Lore-DestinyLoreDefinition]]:integer:uint32:nullable
    "loreHash": 0,
    // Type: string
    "nodeStyleIdentifier": "",
    // Type: boolean
    "ignoreForCompletion": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyTalentNodeDefinition.html#schema_Destiny-Definitions-DestinyTalentNodeDefinition
