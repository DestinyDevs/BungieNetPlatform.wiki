<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Retrieve the details of an instanced Destiny Item.  An instanced Destiny item is one with an ItemInstanceId.  Non-instanced items, such as materials, have no useful instance-specific details and thus are not queryable here.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
destinyMembershipId | integer:int64 | Yes | The membership ID of the destiny profile.
itemInstanceId | integer:int64 | Yes | The Instance ID of the destiny item.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/

### Response
Schema: [#/components/responses/Destiny.Responses.DestinyItemResponse]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.Responses.DestinyItemResponse]
    "Response": {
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
    },
    // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary<string,string>
    "MessageData": {},
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetItem.html#operation_get_Destiny2-GetItem
