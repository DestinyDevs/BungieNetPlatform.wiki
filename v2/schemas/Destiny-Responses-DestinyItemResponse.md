<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The response object for retrieving an individual instanced item.  None of these components are relevant
for an item that doesn't have an "itemInstanceId": for those, get your information from the DestinyInventoryDefinition.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
characterId | integer:int64:nullable | If the item is on a character, this will return the ID of the character that is holding the item.
item | [[DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]] | Common data for the item relevant to its non-instanced properties.<br/><br/>COMPONENT TYPE: ItemCommonData
instance | [[DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | Basic instance data for the item.<br/><br/>COMPONENT TYPE: ItemInstances
objectives | [[DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | Information specifically about the item's objectives.<br/><br/>COMPONENT TYPE: ItemObjectives
perks | [[DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]] | Information specifically about the perks currently active on the item.<br/><br/>COMPONENT TYPE: ItemPerks
renderData | [[DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]] | Information about how to render the item in 3D.<br/><br/>COMPONENT TYPE: ItemRenderData
stats | [[DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]] | Information about the computed stats of the item: power, defense, etc...<br/><br/>COMPONENT TYPE: ItemStats
talentGrid | [[DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | Information about the talent grid attached to the item.  Talent nodes can provide a variety of<br/>benefits and abilities, and in Destiny 2 are used almost exclusively for the character's "Builds".<br/><br/>COMPONENT TYPE: ItemTalentGrids
sockets | [[DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | Information about the sockets of the item: which are currently active, what potential sockets<br/>you could have and the stats/abilities/perks you can gain from them.<br/><br/>COMPONENT TYPE: ItemSockets

## Example
```javascript
{
    // Type: integer:int64:nullable
    "characterId": 0,
    // Type: [[DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]]
    "item": {
        // Type: [[DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
        "data": {
            // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
            "itemHash": 0,
            // Type: integer:int64:nullable
            "itemInstanceId": 0,
            // Type: integer:int32
            "quantity": 0,
            // Type: [[ItemBindStatus|Destiny-ItemBindStatus]]
            "bindStatus": 0,
            // Type: [[ItemLocation|Destiny-ItemLocation]]
            "location": 0,
            // Type: [[DestinyInventoryBucketDefinition|Destiny-Definitions-DestinyInventoryBucketDefinition]]:integer:uint32
            "bucketHash": 0,
            // Type: [[TransferStatuses|Destiny-TransferStatuses]]
            "transferStatus": 0,
            // Type: boolean
            "lockable": false,
            // Type: [[ItemState|Destiny-ItemState]]
            "state": 0
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]]
    "instance": {
        // Type: [[DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]
        "data": {
            // Type: [[DamageType|Destiny-DamageType]]
            "damageType": 0,
            // Type: [[DestinyDamageTypeDefinition|Destiny-Definitions-DestinyDamageTypeDefinition]]:integer:uint32:nullable
            "damageTypeHash": 0,
            // Type: [[DestinyStat|Destiny-DestinyStat]]
            "primaryStat": {
                // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
                "statHash": 0,
                // Type: integer:int32
                "value": 0,
                // Type: integer:int32
                "maximumValue": 0
            },
            // Type: integer:int32
            "itemLevel": 0,
            // Type: integer:int32
            "quality": 0,
            // Type: boolean
            "isEquipped": false,
            // Type: boolean
            "canEquip": false,
            // Type: integer:int32
            "equipRequiredLevel": 0,
            // Type: [[DestinyUnlockDefinition|Destiny-Definitions-DestinyUnlockDefinition]]:integer:uint32[]
            "unlockHashesRequiredToEquip": [
               // Type: integer:uint32
                0
            ],
            // Type: [[EquipFailureReason|Destiny-EquipFailureReason]]
            "cannotEquipReason": 0
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]]
    "objectives": {
        // Type: [[DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]]
        "data": {
            // Type: [[DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]
            "objectives": [
               // Type: [[DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
                {
                    // Type: [[DestinyObjectiveDefinition|Destiny-Definitions-DestinyObjectiveDefinition]]:integer:uint32
                    "objectiveHash": 0,
                    // Type: [[DestinyDestinationDefinition|Destiny-Definitions-DestinyDestinationDefinition]]:integer:uint32:nullable
                    "destinationHash": 0,
                    // Type: [[DestinyActivityDefinition|Destiny-Definitions-DestinyActivityDefinition]]:integer:uint32:nullable
                    "activityHash": 0,
                    // Type: integer:int32:nullable
                    "progress": 0,
                    // Type: boolean
                    "complete": false
                }
            ]
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]]
    "perks": {
        // Type: [[DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]]
        "data": {
            // Type: [[DestinyPerkReference|Destiny-Perks-DestinyPerkReference]][]
            "perks": [
               // Type: [[DestinyPerkReference|Destiny-Perks-DestinyPerkReference]]
                {
                    // Type: [[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]]:integer:uint32
                    "perkHash": 0,
                    // Type: string
                    "iconPath": "",
                    // Type: boolean
                    "isActive": false,
                    // Type: boolean
                    "visible": false
                }
            ]
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]]
    "renderData": {
        // Type: [[DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]]
        "data": {
            // Type: boolean
            "useCustomDyes": false,
            // Type: Dictionary&lt;integer:int32,integer:int32&gt;
            "artRegions": {
                "0": 0
            }
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]]
    "stats": {
        // Type: [[DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]]
        "data": {
            // Type: Dictionary&lt;[[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32,[[DestinyStat|Destiny-DestinyStat]]&gt;
            "stats": {
                "0": {
                    // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
                    "statHash": 0,
                    // Type: integer:int32
                    "value": 0,
                    // Type: integer:int32
                    "maximumValue": 0
                }
            }
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]]
    "talentGrid": {
        // Type: [[DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]
        "data": {
            // Type: [[DestinyTalentGridDefinition|Destiny-Definitions-DestinyTalentGridDefinition]]:integer:uint32
            "talentGridHash": 0,
            // Type: [[DestinyTalentNode|Destiny-DestinyTalentNode]][]
            "nodes": [
               // Type: [[DestinyTalentNode|Destiny-DestinyTalentNode]]
                {
                    // Type: integer:int32
                    "nodeIndex": 0,
                    // Type: integer:uint32
                    "nodeHash": 0,
                    // Type: [[DestinyTalentNodeState|Destiny-DestinyTalentNodeState]]
                    "state": 0,
                    // Type: boolean
                    "isActivated": false,
                    // Type: integer:int32
                    "stepIndex": 0,
                    // Type: [[DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]][]
                    "materialsToUpgrade": [
                       // Type: [[DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]]
                        {
                            // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
                            "itemHash": 0,
                            // Type: boolean
                            "deleteOnAction": false,
                            // Type: integer:int32
                            "count": 0,
                            // Type: boolean
                            "omitFromRequirements": false
                        }
                    ],
                    // Type: integer:int32
                    "activationGridLevel": 0,
                    // Type: number:float
                    "progressPercent": 0,
                    // Type: boolean
                    "hidden": false,
                    // Type: [[DestinyTalentNodeStatBlock|Destiny-DestinyTalentNodeStatBlock]]
                    "nodeStatsBlock": {
                        // Type: [[DestinyStat|Destiny-DestinyStat]][]
                        "currentStepStats": [
                           // Type: [[DestinyStat|Destiny-DestinyStat]]
                            {
                                // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
                                "statHash": 0,
                                // Type: integer:int32
                                "value": 0,
                                // Type: integer:int32
                                "maximumValue": 0
                            }
                        ],
                        // Type: [[DestinyStat|Destiny-DestinyStat]][]
                        "nextStepStats": [
                           // Type: [[DestinyStat|Destiny-DestinyStat]]
                            {
                                // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
                                "statHash": 0,
                                // Type: integer:int32
                                "value": 0,
                                // Type: integer:int32
                                "maximumValue": 0
                            }
                        ]
                    }
                }
            ],
            // Type: boolean
            "isGridComplete": false,
            // Type: [[DestinyProgression|Destiny-DestinyProgression]]
            "gridProgression": {
                // Type: [[DestinyProgressionDefinition|Destiny-Definitions-DestinyProgressionDefinition]]:integer:uint32
                "progressionHash": 0,
                // Type: integer:int32
                "dailyProgress": 0,
                // Type: integer:int32
                "dailyLimit": 0,
                // Type: integer:int32
                "weeklyProgress": 0,
                // Type: integer:int32
                "weeklyLimit": 0,
                // Type: integer:int32
                "currentProgress": 0,
                // Type: integer:int32
                "level": 0,
                // Type: integer:int32
                "levelCap": 0,
                // Type: integer:int32
                "stepIndex": 0,
                // Type: integer:int32
                "progressToNextLevel": 0,
                // Type: integer:int32
                "nextLevelAt": 0
            }
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]]
    "sockets": {
        // Type: [[DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]]
        "data": {
            // Type: [[DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]][]
            "sockets": [
               // Type: [[DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]]
                {
                    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32:nullable
                    "plugHash": 0,
                    // Type: boolean
                    "isEnabled": false,
                    // Type: integer:int32[]
                    "enableFailIndexes": [
                       // Type: integer:int32
                        0
                    ],
                    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32[]
                    "reusablePlugHashes": [
                       // Type: integer:uint32
                        0
                    ]
                }
            ]
        },
        // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Responses-DestinyItemResponse.html#schema_Destiny-Responses-DestinyItemResponse
