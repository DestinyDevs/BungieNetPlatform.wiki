<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns character information for the supplied character.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|v2/Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | ID of the character.
destinyMembershipId | integer:int64 | Yes | Destiny membership ID.
membershipType | [#/components/schemas/BungieMembershipType] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/

### Response
Schema: [#/components/responses/Destiny.Responses.DestinyCharacterResponse]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Destiny.Responses.DestinyCharacterResponse]
    "Response": {
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "inventory": {
            // Type: [#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent][]
                "items": [
                   // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent]
                    {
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
                    }
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterComponent>]
        "character": {
            // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterComponent]
            "data": {
                // Type: integer:int64
                "membershipId": 0,
                // Type: [#/components/schemas/BungieMembershipType]
                "membershipType": 0,
                // Type: integer:int64
                "characterId": 0,
                // Type: string:date-time
                "dateLastPlayed": "",
                // Type: integer:int64
                "minutesPlayedThisSession": 0,
                // Type: integer:int64
                "minutesPlayedTotal": 0,
                // Type: integer:int32
                "light": 0,
                // Type: Dictionary<integer:uint32,integer:int32>
                "stats": {},
                // Type: integer:uint32
                "raceHash": 0,
                // Type: integer:uint32
                "genderHash": 0,
                // Type: integer:uint32
                "classHash": 0,
                // Type: [#/components/schemas/Destiny.DestinyRace]
                "raceType": 0,
                // Type: [#/components/schemas/Destiny.DestinyClass]
                "classType": 0,
                // Type: [#/components/schemas/Destiny.DestinyGender]
                "genderType": 0,
                // Type: string
                "emblemPath": "",
                // Type: string
                "emblemBackgroundPath": "",
                // Type: integer:uint32
                "emblemHash": 0,
                // Type: [#/components/schemas/Destiny.DestinyProgression]
                "levelProgression": {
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
                },
                // Type: integer:int32
                "baseCharacterLevel": 0,
                // Type: number:float
                "percentToNextLevel": 0
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterProgressionComponent>]
        "progressions": {
            // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterProgressionComponent]
            "data": {
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyProgression]>
                "progressions": {},
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Progression.DestinyFactionProgression]>
                "factions": {},
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Milestones.DestinyMilestone]>
                "milestones": {},
                // Type: [#/components/schemas/Destiny.Quests.DestinyQuestStatus][]
                "quests": [
                   // Type: [#/components/schemas/Destiny.Quests.DestinyQuestStatus]
                    {
                        // Type: integer:uint32
                        "questHash": 0,
                        // Type: integer:uint32
                        "stepHash": 0,
                        // Type: [#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]
                        "stepObjectives": [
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
                        ],
                        // Type: boolean
                        "tracked": false,
                        // Type: integer:int64
                        "itemInstanceId": 0,
                        // Type: boolean
                        "completed": false,
                        // Type: boolean
                        "redeemed": false,
                        // Type: boolean
                        "started": false,
                        // Type: integer:uint32:nullable
                        "vendorHash": 0
                    }
                ],
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Quests.DestinyObjectiveProgress][]>
                "uninstancedItemObjectives": {}
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterRenderComponent>]
        "renderData": {
            // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterRenderComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.DyeReference][]
                "customDyes": [
                   // Type: [#/components/schemas/Destiny.DyeReference]
                    {
                        // Type: integer:uint32
                        "channelHash": 0,
                        // Type: integer:uint32
                        "dyeHash": 0
                    }
                ],
                // Type: [#/components/schemas/Destiny.Character.DestinyCharacterCustomization]
                "customization": {
                    // Type: integer:uint32
                    "personality": 0,
                    // Type: integer:uint32
                    "face": 0,
                    // Type: integer:uint32
                    "skinColor": 0,
                    // Type: integer:uint32
                    "lipColor": 0,
                    // Type: integer:uint32
                    "eyeColor": 0,
                    // Type: integer:uint32[]
                    "hairColors": [
                       // Type: integer:uint32
                        0
                    ],
                    // Type: integer:uint32[]
                    "featureColors": [
                       // Type: integer:uint32
                        0
                    ],
                    // Type: integer:uint32
                    "decalColor": 0,
                    // Type: boolean
                    "wearHelmet": false,
                    // Type: integer:int32
                    "hairIndex": 0,
                    // Type: integer:int32
                    "featureIndex": 0,
                    // Type: integer:int32
                    "decalIndex": 0
                },
                // Type: [#/components/schemas/Destiny.Character.DestinyCharacterPeerView]
                "peerView": {
                    // Type: [#/components/schemas/Destiny.Character.DestinyItemPeerView][]
                    "equipment": [
                       // Type: [#/components/schemas/Destiny.Character.DestinyItemPeerView]
                        {
                            // Type: integer:uint32
                            "itemHash": 0,
                            // Type: [#/components/schemas/Destiny.DyeReference][]
                            "dyes": [
                               // Type: [#/components/schemas/Destiny.DyeReference]
                                {
                                    // Type: integer:uint32
                                    "channelHash": 0,
                                    // Type: integer:uint32
                                    "dyeHash": 0
                                }
                            ]
                        }
                    ]
                }
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Characters.DestinyCharacterActivitiesComponent>]
        "activities": {
            // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterActivitiesComponent]
            "data": {
                // Type: string:date-time
                "dateActivityStarted": "",
                // Type: [#/components/schemas/Destiny.DestinyActivity][]
                "availableActivities": [
                   // Type: [#/components/schemas/Destiny.DestinyActivity]
                    {
                        // Type: integer:uint32
                        "activityHash": 0,
                        // Type: boolean
                        "isNew": false,
                        // Type: boolean
                        "canLead": false,
                        // Type: boolean
                        "canJoin": false,
                        // Type: boolean
                        "isCompleted": false,
                        // Type: boolean
                        "isVisible": false,
                        // Type: integer:int32:nullable
                        "displayLevel": 0,
                        // Type: integer:int32:nullable
                        "recommendedLight": 0,
                        // Type: [#/components/schemas/Destiny.DestinyActivityDifficultyTier]
                        "difficultyTier": 0
                    }
                ],
                // Type: integer:uint32
                "currentActivityHash": 0,
                // Type: integer:uint32
                "currentActivityModeHash": 0,
                // Type: integer:uint32
                "lastCompletedStoryHash": 0
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Entities.Inventory.DestinyInventoryComponent>]
        "equipment": {
            // Type: [#/components/schemas/Destiny.Entities.Inventory.DestinyInventoryComponent]
            "data": {
                // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent][]
                "items": [
                   // Type: [#/components/schemas/Destiny.Entities.Items.DestinyItemComponent]
                    {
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
                    }
                ]
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/SingleComponentResponse<Destiny.Components.Kiosks.DestinyKiosksComponent>]
        "kiosks": {
            // Type: [#/components/schemas/Destiny.Components.Kiosks.DestinyKiosksComponent]
            "data": {
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Components.Kiosks.DestinyKioskItem][]>
                "kioskItems": {}
            },
            // Type: [#/components/schemas/Components.ComponentPrivacySetting]
            "privacy": 0
        },
        // Type: [#/components/schemas/DestinyItemComponentSet<int64>]
        "itemComponents": {
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemInstanceComponent>]
            "instances": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemObjectivesComponent>]
            "objectives": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemPerksComponent>]
            "perks": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemRenderComponent>]
            "renderData": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemStatsComponent>]
            "stats": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemSocketsComponent>]
            "sockets": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<int64,Destiny.Entities.Items.DestinyItemTalentGridComponent>]
            "talentGrids": {
                // Type: Dictionary<integer:int64,[#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            },
            // Type: [#/components/schemas/DictionaryComponentResponse<uint32,Destiny.Components.Items.DestinyItemPlugComponent>]
            "plugStates": {
                // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Components.Items.DestinyItemPlugComponent]>
                "data": {},
                // Type: [#/components/schemas/Components.ComponentPrivacySetting]
                "privacy": 0
            }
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetCharacter.html#operation_get_Destiny2-GetCharacter
