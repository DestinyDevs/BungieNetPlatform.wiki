<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The response object for retrieving an individual instanced item.  None of these components are relevant
for an item that doesn't have an "itemInstanceId": for those, get your information from the DestinyInventoryDefinition.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
characterId | integer:int64:nullable | If the item is on a character, this will return the ID of the character that is holding the item.
item | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]] | Common data for the item relevant to its non-instanced properties.<br/><br/>COMPONENT TYPE: ItemCommonData
instance | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]] | Basic instance data for the item.<br/><br/>COMPONENT TYPE: ItemInstances
objectives | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]] | Information specifically about the item's objectives.<br/><br/>COMPONENT TYPE: ItemObjectives
perks | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]] | Information specifically about the perks currently active on the item.<br/><br/>COMPONENT TYPE: ItemPerks
renderData | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]] | Information about how to render the item in 3D.<br/><br/>COMPONENT TYPE: ItemRenderData
stats | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]] | Information about the computed stats of the item: power, defense, etc...<br/><br/>COMPONENT TYPE: ItemStats
talentGrid | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]] | Information about the talent grid attached to the item.  Talent nodes can provide a variety of<br/>benefits and abilities, and in Destiny 2 are used almost exclusively for the character's "Builds".<br/><br/>COMPONENT TYPE: ItemTalentGrids
sockets | [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]] | Information about the sockets of the item: which are currently active, what potential sockets<br/>you could have and the stats/abilities/perks you can gain from them.<br/><br/>COMPONENT TYPE: ItemSockets

## Example
```javascript
{
    // Type: integer:int64:nullable
    "characterId": 0,
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemComponent-]]
    "item": {
        // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
        "data": {
            // Type: integer:uint32
            "itemHash": 0,
            // Type: integer:int64:nullable
            "itemInstanceId": 0,
            // Type: integer:int32
            "quantity": 0,
            // Type: [[Destiny.ItemBindStatus|Destiny-ItemBindStatus]]
            "bindStatus": 0,
            // Type: [[Destiny.ItemLocation|Destiny-ItemLocation]]
            "location": 0,
            // Type: integer:uint32
            "bucketHash": 0,
            // Type: [[Destiny.TransferStatuses|Destiny-TransferStatuses]]
            "transferStatus": 0,
            // Type: boolean
            "lockable": false,
            // Type: [[Destiny.ItemState|Destiny-ItemState]]
            "state": 0
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemInstanceComponent-]]
    "instance": {
        // Type: [[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]
        "data": {
            // Type: [[Destiny.DamageType|Destiny-DamageType]]
            "damageType": 0,
            // Type: integer:uint32:nullable
            "damageTypeHash": 0,
            // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
            "primaryStat": {
                // Type: integer:uint32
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
            // Type: integer:uint32[]
            "unlockHashesRequiredToEquip": [
               // Type: integer:uint32
                0
            ],
            // Type: [[Destiny.EquipFailureReason|Destiny-EquipFailureReason]]
            "cannotEquipReason": 0
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemObjectivesComponent-]]
    "objectives": {
        // Type: [[Destiny.Entities.Items.DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]]
        "data": {
            // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]
            "objectives": [
               // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]]
                {
                    // Type: integer:uint32
                    "objectiveHash": 0,
                    // Type: integer:uint32:nullable
                    "destinationHash": 0,
                    // Type: integer:uint32:nullable
                    "activityHash": 0,
                    // Type: integer:int32:nullable
                    "progress": 0,
                    // Type: boolean
                    "complete": false
                }
            ]
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemPerksComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemPerksComponent-]]
    "perks": {
        // Type: [[Destiny.Entities.Items.DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]]
        "data": {
            // Type: [[Destiny.Perks.DestinyPerkReference|Destiny-Perks-DestinyPerkReference]][]
            "perks": [
               // Type: [[Destiny.Perks.DestinyPerkReference|Destiny-Perks-DestinyPerkReference]]
                {
                    // Type: integer:uint32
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
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemRenderComponent-]]
    "renderData": {
        // Type: [[Destiny.Entities.Items.DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]]
        "data": {
            // Type: boolean
            "useCustomDyes": false,
            // Type: Dictionary<integer:int32,integer:int32>
            "artRegions": {}
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemStatsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemStatsComponent-]]
    "stats": {
        // Type: [[Destiny.Entities.Items.DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]]
        "data": {
            // Type: Dictionary<integer:uint32,[[Destiny.DestinyStat|Destiny-DestinyStat]]>
            "stats": {}
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemTalentGridComponent-]]
    "talentGrid": {
        // Type: [[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]
        "data": {
            // Type: integer:uint32
            "talentGridHash": 0,
            // Type: [[Destiny.DestinyTalentNode|Destiny-DestinyTalentNode]][]
            "nodes": [
               // Type: [[Destiny.DestinyTalentNode|Destiny-DestinyTalentNode]]
                {
                    // Type: integer:int32
                    "nodeIndex": 0,
                    // Type: integer:uint32
                    "nodeHash": 0,
                    // Type: [[Destiny.DestinyTalentNodeState|Destiny-DestinyTalentNodeState]]
                    "state": 0,
                    // Type: boolean
                    "isActivated": false,
                    // Type: integer:int32
                    "stepIndex": 0,
                    // Type: [[Destiny.Definitions.DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]][]
                    "materialsToUpgrade": [
                       // Type: [[Destiny.Definitions.DestinyMaterialRequirement|Destiny-Definitions-DestinyMaterialRequirement]]
                        {
                            // Type: integer:uint32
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
                    // Type: [[Destiny.DestinyTalentNodeStatBlock|Destiny-DestinyTalentNodeStatBlock]]
                    "nodeStatsBlock": {
                        // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]][]
                        "currentStepStats": [
                           // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
                            {
                                // Type: integer:uint32
                                "statHash": 0,
                                // Type: integer:int32
                                "value": 0,
                                // Type: integer:int32
                                "maximumValue": 0
                            }
                        ],
                        // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]][]
                        "nextStepStats": [
                           // Type: [[Destiny.DestinyStat|Destiny-DestinyStat]]
                            {
                                // Type: integer:uint32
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
            // Type: [[Destiny.DestinyProgression|Destiny-DestinyProgression]]
            "gridProgression": {
                // Type: integer:uint32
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
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    },
    // Type: [[SingleComponentResponse&lt;Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|SingleComponentResponse-Destiny-Entities-Items-DestinyItemSocketsComponent-]]
    "sockets": {
        // Type: [[Destiny.Entities.Items.DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]]
        "data": {
            // Type: [[Destiny.Entities.Items.DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]][]
            "sockets": [
               // Type: [[Destiny.Entities.Items.DestinyItemSocketState|Destiny-Entities-Items-DestinyItemSocketState]]
                {
                    // Type: integer:uint32:nullable
                    "plugHash": 0,
                    // Type: boolean
                    "isEnabled": false,
                    // Type: integer:int32[]
                    "enableFailIndexes": [
                       // Type: integer:int32
                        0
                    ],
                    // Type: integer:uint32[]
                    "reusablePlugHashes": [
                       // Type: integer:uint32
                        0
                    ]
                }
            ]
        },
        // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
        "privacy": 0
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Responses-DestinyItemResponse.html#schema_Destiny-Responses-DestinyItemResponse
