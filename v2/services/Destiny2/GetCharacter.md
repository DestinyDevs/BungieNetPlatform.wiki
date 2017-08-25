<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns character information for the supplied character.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | ID of the character.
destinyMembershipId | integer:int64 | Yes | Destiny membership ID.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/

### Response
Schema: [[Destiny.Responses.DestinyCharacterResponse|Destiny-Responses-DestinyCharacterResponse]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.Responses.DestinyCharacterResponse|Destiny-Responses-DestinyCharacterResponse]]
    "Response": {
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "inventory": {
            // Type: [[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]
            "data": {
                // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]][]
                "items": [
                   // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
                    {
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
                    }
                ]
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterComponent-]]
        "character": {
            // Type: [[Destiny.Entities.Characters.DestinyCharacterComponent|Destiny-Entities-Characters-DestinyCharacterComponent]]
            "data": {
                // Type: integer:int64
                "membershipId": 0,
                // Type: [[BungieMembershipType|BungieMembershipType]]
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
                // Type: [[Destiny.DestinyRace|Destiny-DestinyRace]]
                "raceType": 0,
                // Type: [[Destiny.DestinyClass|Destiny-DestinyClass]]
                "classType": 0,
                // Type: [[Destiny.DestinyGender|Destiny-DestinyGender]]
                "genderType": 0,
                // Type: string
                "emblemPath": "",
                // Type: string
                "emblemBackgroundPath": "",
                // Type: integer:uint32
                "emblemHash": 0,
                // Type: [[Destiny.DestinyProgression|Destiny-DestinyProgression]]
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
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterProgressionComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterProgressionComponent-]]
        "progressions": {
            // Type: [[Destiny.Entities.Characters.DestinyCharacterProgressionComponent|Destiny-Entities-Characters-DestinyCharacterProgressionComponent]]
            "data": {
                // Type: Dictionary<integer:uint32,[[Destiny.DestinyProgression|Destiny-DestinyProgression]]>
                "progressions": {},
                // Type: Dictionary<integer:uint32,[[Destiny.Progression.DestinyFactionProgression|Destiny-Progression-DestinyFactionProgression]]>
                "factions": {},
                // Type: Dictionary<integer:uint32,[[Destiny.Milestones.DestinyMilestone|Destiny-Milestones-DestinyMilestone]]>
                "milestones": {},
                // Type: [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]][]
                "quests": [
                   // Type: [[Destiny.Quests.DestinyQuestStatus|Destiny-Quests-DestinyQuestStatus]]
                    {
                        // Type: integer:uint32
                        "questHash": 0,
                        // Type: integer:uint32
                        "stepHash": 0,
                        // Type: [[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]
                        "stepObjectives": [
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
                // Type: Dictionary<integer:uint32,[[Destiny.Quests.DestinyObjectiveProgress|Destiny-Quests-DestinyObjectiveProgress]][]>
                "uninstancedItemObjectives": {}
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterRenderComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-]]
        "renderData": {
            // Type: [[Destiny.Entities.Characters.DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]]
            "data": {
                // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
                "customDyes": [
                   // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
                    {
                        // Type: integer:uint32
                        "channelHash": 0,
                        // Type: integer:uint32
                        "dyeHash": 0
                    }
                ],
                // Type: [[Destiny.Character.DestinyCharacterCustomization|Destiny-Character-DestinyCharacterCustomization]]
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
                // Type: [[Destiny.Character.DestinyCharacterPeerView|Destiny-Character-DestinyCharacterPeerView]]
                "peerView": {
                    // Type: [[Destiny.Character.DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]][]
                    "equipment": [
                       // Type: [[Destiny.Character.DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]]
                        {
                            // Type: integer:uint32
                            "itemHash": 0,
                            // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
                            "dyes": [
                               // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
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
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Characters.DestinyCharacterActivitiesComponent&gt;|SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterActivitiesComponent-]]
        "activities": {
            // Type: [[Destiny.Entities.Characters.DestinyCharacterActivitiesComponent|Destiny-Entities-Characters-DestinyCharacterActivitiesComponent]]
            "data": {
                // Type: string:date-time
                "dateActivityStarted": "",
                // Type: [[Destiny.DestinyActivity|Destiny-DestinyActivity]][]
                "availableActivities": [
                   // Type: [[Destiny.DestinyActivity|Destiny-DestinyActivity]]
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
                        // Type: [[Destiny.DestinyActivityDifficultyTier|Destiny-DestinyActivityDifficultyTier]]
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
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Entities.Inventory.DestinyInventoryComponent&gt;|SingleComponentResponse-Destiny-Entities-Inventory-DestinyInventoryComponent-]]
        "equipment": {
            // Type: [[Destiny.Entities.Inventory.DestinyInventoryComponent|Destiny-Entities-Inventory-DestinyInventoryComponent]]
            "data": {
                // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]][]
                "items": [
                   // Type: [[Destiny.Entities.Items.DestinyItemComponent|Destiny-Entities-Items-DestinyItemComponent]]
                    {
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
                    }
                ]
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[SingleComponentResponse&lt;Destiny.Components.Kiosks.DestinyKiosksComponent&gt;|SingleComponentResponse-Destiny-Components-Kiosks-DestinyKiosksComponent-]]
        "kiosks": {
            // Type: [[Destiny.Components.Kiosks.DestinyKiosksComponent|Destiny-Components-Kiosks-DestinyKiosksComponent]]
            "data": {
                // Type: Dictionary<integer:uint32,[[Destiny.Components.Kiosks.DestinyKioskItem|Destiny-Components-Kiosks-DestinyKioskItem]][]>
                "kioskItems": {}
            },
            // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
            "privacy": 0
        },
        // Type: [[DestinyItemComponentSet&lt;int64&gt;|DestinyItemComponentSet-int64-]]
        "itemComponents": {
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemInstanceComponent-]]
            "instances": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemObjectivesComponent-]]
            "objectives": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemPerksComponent-]]
            "perks": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemRenderComponent-]]
            "renderData": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemStatsComponent-]]
            "stats": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemSocketsComponent-]]
            "sockets": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int64,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int64-Destiny-Entities-Items-DestinyItemTalentGridComponent-]]
            "talentGrids": {
                // Type: Dictionary<integer:int64,[[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;uint32,Destiny.Components.Items.DestinyItemPlugComponent&gt;|DictionaryComponentResponse-uint32-Destiny-Components-Items-DestinyItemPlugComponent-]]
            "plugStates": {
                // Type: Dictionary<integer:uint32,[[Destiny.Components.Items.DestinyItemPlugComponent|Destiny-Components-Items-DestinyItemPlugComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            }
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetCharacter.html#operation_get_Destiny2-GetCharacter
