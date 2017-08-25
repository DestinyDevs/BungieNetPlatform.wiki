<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Retrieve the details of an instanced Destiny Item.  An instanced Destiny item is one with an ItemInstanceId.  Non-instanced items, such as materials, have no useful instance-specific details and thus are not queryable here.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
destinyMembershipId | integer:int64 | Yes | The membership ID of the destiny profile.
itemInstanceId | integer:int64 | Yes | The Instance ID of the destiny item.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/

### Response
Schema: [[Destiny.Responses.DestinyItemResponse|Destiny-Responses-DestinyItemResponse]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.Responses.DestinyItemResponse|Destiny-Responses-DestinyItemResponse]]
    "Response": {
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
    },
    // Type: [[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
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
