<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The response object for retrieving an individual instanced item.  None of these components are relevant
for an item that doesn't have an "itemInstanceId": for those, get your information from the DestinyInventoryDefinition.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
characterId | integer:int64:nullable | If the item is on a character, this will return the ID of the character that is holding the item.
item | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemComponent>] | Common data for the item relevant to its non-instanced properties.<br/><br/>COMPONENT TYPE: ItemCommonData
instance | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemInstanceComponent>] | Basic instance data for the item.<br/><br/>COMPONENT TYPE: ItemInstances
objectives | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemObjectivesComponent>] | Information specifically about the item's objectives.<br/><br/>COMPONENT TYPE: ItemObjectives
perks | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemPerksComponent>] | Information specifically about the perks currently active on the item.<br/><br/>COMPONENT TYPE: ItemPerks
renderData | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemRenderComponent>] | Information about how to render the item in 3D.<br/><br/>COMPONENT TYPE: ItemRenderData
stats | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemStatsComponent>] | Information about the computed stats of the item: power, defense, etc...<br/><br/>COMPONENT TYPE: ItemStats
talentGrid | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemTalentGridComponent>] | Information about the talent grid attached to the item.  Talent nodes can provide a variety of<br/>benefits and abilities, and in Destiny 2 are used almost exclusively for the character's "Builds".<br/><br/>COMPONENT TYPE: ItemTalentGrids
sockets | [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemSocketsComponent>] | Information about the sockets of the item: which are currently active, what potential sockets<br/>you could have and the stats/abilities/perks you can gain from them.<br/><br/>COMPONENT TYPE: ItemSockets

## Example
```javascript
{
    // Type: integer:int64:nullable
    "characterId": 0,
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemComponent>]
    "item": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent]
        "data": {
            // Type: integer:uint32
            "itemHash": 0,
            // Type: integer:int64:nullable
            "itemInstanceId": 0,
            // Type: integer:int32
            "quantity": 0,
            // Type: [#/components/schemas/Destiny.ItemBindStatus]
            "bindStatus": 0,
            // Type: [#/components/schemas/Destiny.ItemLocation]
            "location": 0,
            // Type: integer:uint32
            "bucketHash": 0,
            // Type: [#/components/schemas/Destiny.TransferStatuses]
            "transferStatus": 0,
            // Type: boolean
            "lockable": false,
            // Type: [#/components/schemas/Destiny.ItemState]
            "state": 0
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemInstanceComponent>]
    "instance": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent]
        "data": {
            // Type: [#/components/schemas/Destiny.DamageType]
            "damageType": 0,
            // Type: integer:uint32:nullable
            "damageTypeHash": 0,
            // Type: [#/components/schemas/Destiny.DestinyStat]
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
            // Type: [#/components/schemas/Destiny.EquipFailureReason]
            "cannotEquipReason": 0
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemObjectivesComponent>]
    "objectives": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]
        "data": {
            // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]
            "objectives": [
               // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress]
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
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemPerksComponent>]
    "perks": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]
        "data": {
            // Type: [#/components/schemas/Destiny.Perks.DestinyPerkReference][]
            "perks": [
               // Type: [#/components/schemas/Destiny.Perks.DestinyPerkReference]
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
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemRenderComponent>]
    "renderData": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent]
        "data": {
            // Type: boolean
            "useCustomDyes": false,
            // Type: Dictionary<integer:int32,integer:int32>
            "artRegions": {}
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemStatsComponent>]
    "stats": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent]
        "data": {
            // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyStat]>
            "stats": {}
        },
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemTalentGridComponent>]
    "talentGrid": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]
        "data": {
            // Type: integer:uint32
            "talentGridHash": 0,
            // Type: [#/components/schemas/Destiny.DestinyTalentNode][]
            "nodes": [
               // Type: [#/components/schemas/Destiny.DestinyTalentNode]
                {
                    // Type: integer:int32
                    "nodeIndex": 0,
                    // Type: integer:uint32
                    "nodeHash": 0,
                    // Type: [#/components/schemas/Destiny.DestinyTalentNodeState]
                    "state": 0,
                    // Type: boolean
                    "isActivated": false,
                    // Type: integer:int32
                    "stepIndex": 0,
                    // Type: [#/components/schemas/Destiny.Definitions.DestinyMaterialRequirement][]
                    "materialsToUpgrade": [
                       // Type: [#/components/schemas/Destiny.Definitions.DestinyMaterialRequirement]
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
                    // Type: [#/components/schemas/Destiny.DestinyTalentNodeStatBlock]
                    "nodeStatsBlock": {
                        // Type: [#/components/schemas/Destiny.DestinyStat][]
                        "currentStepStats": [
                           // Type: [#/components/schemas/Destiny.DestinyStat]
                            {
                                // Type: integer:uint32
                                "statHash": 0,
                                // Type: integer:int32
                                "value": 0,
                                // Type: integer:int32
                                "maximumValue": 0
                            }
                        ],
                        // Type: [#/components/schemas/Destiny.DestinyStat][]
                        "nextStepStats": [
                           // Type: [#/components/schemas/Destiny.DestinyStat]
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
            // Type: [#/components/schemas/Destiny.DestinyProgression]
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
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Items.DestinyItemSocketsComponent>]
    "sockets": {
        // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]
        "data": {
            // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketState][]
            "sockets": [
               // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemSocketState]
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
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Responses-DestinyItemResponse.html#schema_Destiny-Responses-DestinyItemResponse
