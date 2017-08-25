<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns the detailed results for a specific trending entry.  Note that trending entries are uniquely identified by a combination of *both* the TrendingEntryType *and* the identifier: the identifier alone is not guaranteed to be globally unique.

* **URI:** [[/Trending/Details/{trendingEntryType}/{identifier}/|https://bungie.net/Platform/Trending/Details/{trendingEntryType}/{identifier}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Trending|v2/Endpoints#Trending]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
identifier | string | Yes | The identifier for the entity to be returned.
trendingEntryType | [#/components/schemas/Trending.TrendingEntryType] | Yes | The type of entity to be returned.

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Trending/Details/{trendingEntryType}/{identifier}/

### Response
Schema: [#/components/responses/Trending.TrendingDetail]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Trending.TrendingDetail]
    "Response": {
        // Type: string
        "identifier": "",
        // Type: [#/components/schemas/Trending.TrendingEntryType]
        "entityType": 0,
        // Type: [#/components/schemas/Trending.TrendingEntryNews]
        "news": {
            // Type: [#/components/schemas/Content.ContentItemPublicContract]
            "article": {
                // Type: integer:int64
                "contentId": 0,
                // Type: string
                "cType": "",
                // Type: string
                "cmsPath": "",
                // Type: string:date-time
                "creationDate": "",
                // Type: string:date-time
                "modifyDate": "",
                // Type: boolean
                "allowComments": false,
                // Type: boolean
                "hasAgeGate": false,
                // Type: integer:int32
                "minimumAge": 0,
                // Type: string
                "ratingImagePath": "",
                // Type: [#/components/schemas/User.GeneralUser]
                "author": {
                    // Type: integer:int64
                    "membershipId": 0,
                    // Type: string
                    "uniqueName": "",
                    // Type: string
                    "normalizedName": "",
                    // Type: string
                    "displayName": "",
                    // Type: integer:int32
                    "profilePicture": 0,
                    // Type: integer:int32
                    "profileTheme": 0,
                    // Type: integer:int32
                    "userTitle": 0,
                    // Type: integer:int64
                    "successMessageFlags": 0,
                    // Type: boolean
                    "isDeleted": false,
                    // Type: string
                    "about": "",
                    // Type: string:date-time:nullable
                    "firstAccess": "",
                    // Type: string:date-time:nullable
                    "lastUpdate": "",
                    // Type: integer:int64:nullable
                    "legacyPortalUID": 0,
                    // Type: [#/components/schemas/User.UserToUserContext]
                    "context": {
                        // Type: boolean
                        "isFollowing": false,
                        // Type: [#/components/schemas/Ignores.IgnoreResponse]
                        "ignoreStatus": {
                            // Type: boolean
                            "isIgnored": false,
                            // Type: [#/components/schemas/Ignores.IgnoreStatus]
                            "ignoreFlags": 0
                        },
                        // Type: string:date-time:nullable
                        "globalIgnoreEndDate": ""
                    },
                    // Type: string
                    "psnDisplayName": "",
                    // Type: string
                    "xboxDisplayName": "",
                    // Type: string
                    "fbDisplayName": "",
                    // Type: boolean:nullable
                    "showActivity": false,
                    // Type: string
                    "locale": "",
                    // Type: boolean
                    "localeInheritDefault": false,
                    // Type: integer:int64:nullable
                    "lastBanReportId": 0,
                    // Type: boolean
                    "showGroupMessaging": false,
                    // Type: string
                    "profilePicturePath": "",
                    // Type: string
                    "profilePictureWidePath": "",
                    // Type: string
                    "profileThemeName": "",
                    // Type: string
                    "userTitleDisplay": "",
                    // Type: string
                    "statusText": "",
                    // Type: string:date-time
                    "statusDate": "",
                    // Type: string:date-time:nullable
                    "profileBanExpire": "",
                    // Type: string
                    "blizzardDisplayName": ""
                },
                // Type: boolean
                "autoEnglishPropertyFallback": false,
                // Type: Dictionary<string,object>
                "properties": {},
                // Type: [#/components/schemas/Content.ContentRepresentation][]
                "representations": [
                   // Type: [#/components/schemas/Content.ContentRepresentation]
                    {
                        // Type: string
                        "name": "",
                        // Type: string
                        "path": "",
                        // Type: string
                        "validationString": ""
                    }
                ],
                // Type: string[]
                "tags": [
                   // Type: string
                    ""
                ],
                // Type: [#/components/schemas/Content.CommentSummary]
                "commentSummary": {
                    // Type: integer:int64
                    "topicId": 0,
                    // Type: integer:int32
                    "commentCount": 0
                }
            }
        },
        // Type: [#/components/schemas/Trending.TrendingEntrySupportArticle]
        "support": {
            // Type: [#/components/schemas/Content.ContentItemPublicContract]
            "article": {
                // Type: integer:int64
                "contentId": 0,
                // Type: string
                "cType": "",
                // Type: string
                "cmsPath": "",
                // Type: string:date-time
                "creationDate": "",
                // Type: string:date-time
                "modifyDate": "",
                // Type: boolean
                "allowComments": false,
                // Type: boolean
                "hasAgeGate": false,
                // Type: integer:int32
                "minimumAge": 0,
                // Type: string
                "ratingImagePath": "",
                // Type: [#/components/schemas/User.GeneralUser]
                "author": {
                    // Type: integer:int64
                    "membershipId": 0,
                    // Type: string
                    "uniqueName": "",
                    // Type: string
                    "normalizedName": "",
                    // Type: string
                    "displayName": "",
                    // Type: integer:int32
                    "profilePicture": 0,
                    // Type: integer:int32
                    "profileTheme": 0,
                    // Type: integer:int32
                    "userTitle": 0,
                    // Type: integer:int64
                    "successMessageFlags": 0,
                    // Type: boolean
                    "isDeleted": false,
                    // Type: string
                    "about": "",
                    // Type: string:date-time:nullable
                    "firstAccess": "",
                    // Type: string:date-time:nullable
                    "lastUpdate": "",
                    // Type: integer:int64:nullable
                    "legacyPortalUID": 0,
                    // Type: [#/components/schemas/User.UserToUserContext]
                    "context": {
                        // Type: boolean
                        "isFollowing": false,
                        // Type: [#/components/schemas/Ignores.IgnoreResponse]
                        "ignoreStatus": {
                            // Type: boolean
                            "isIgnored": false,
                            // Type: [#/components/schemas/Ignores.IgnoreStatus]
                            "ignoreFlags": 0
                        },
                        // Type: string:date-time:nullable
                        "globalIgnoreEndDate": ""
                    },
                    // Type: string
                    "psnDisplayName": "",
                    // Type: string
                    "xboxDisplayName": "",
                    // Type: string
                    "fbDisplayName": "",
                    // Type: boolean:nullable
                    "showActivity": false,
                    // Type: string
                    "locale": "",
                    // Type: boolean
                    "localeInheritDefault": false,
                    // Type: integer:int64:nullable
                    "lastBanReportId": 0,
                    // Type: boolean
                    "showGroupMessaging": false,
                    // Type: string
                    "profilePicturePath": "",
                    // Type: string
                    "profilePictureWidePath": "",
                    // Type: string
                    "profileThemeName": "",
                    // Type: string
                    "userTitleDisplay": "",
                    // Type: string
                    "statusText": "",
                    // Type: string:date-time
                    "statusDate": "",
                    // Type: string:date-time:nullable
                    "profileBanExpire": "",
                    // Type: string
                    "blizzardDisplayName": ""
                },
                // Type: boolean
                "autoEnglishPropertyFallback": false,
                // Type: Dictionary<string,object>
                "properties": {},
                // Type: [#/components/schemas/Content.ContentRepresentation][]
                "representations": [
                   // Type: [#/components/schemas/Content.ContentRepresentation]
                    {
                        // Type: string
                        "name": "",
                        // Type: string
                        "path": "",
                        // Type: string
                        "validationString": ""
                    }
                ],
                // Type: string[]
                "tags": [
                   // Type: string
                    ""
                ],
                // Type: [#/components/schemas/Content.CommentSummary]
                "commentSummary": {
                    // Type: integer:int64
                    "topicId": 0,
                    // Type: integer:int32
                    "commentCount": 0
                }
            }
        },
        // Type: [#/components/schemas/Trending.TrendingEntryDestinyItem]
        "destinyItem": {
            // Type: integer:uint32
            "itemHash": 0
        },
        // Type: [#/components/schemas/Trending.TrendingEntryDestinyActivity]
        "destinyActivity": {
            // Type: integer:uint32
            "activityHash": 0,
            // Type: [#/components/schemas/Destiny.Activities.DestinyPublicActivityStatus]
            "status": {
                // Type: integer:uint32[]
                "challengeObjectiveHashes": [
                   // Type: integer:uint32
                    0
                ],
                // Type: integer:uint32[]
                "modifierHashes": [
                   // Type: integer:uint32
                    0
                ],
                // Type: [#/components/schemas/Destiny.DestinyItemQuantity][]
                "rewardTooltipItems": [
                   // Type: [#/components/schemas/Destiny.DestinyItemQuantity]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0
                    }
                ]
            }
        },
        // Type: [#/components/schemas/Trending.TrendingEntryDestinyRitual]
        "destinyRitual": {
            // Type: string
            "image": "",
            // Type: string
            "icon": "",
            // Type: string
            "title": "",
            // Type: string
            "subtitle": "",
            // Type: string:date-time:nullable
            "dateStart": "",
            // Type: string:date-time:nullable
            "dateEnd": "",
            // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestone]
            "milestoneDetails": {
                // Type: integer:uint32
                "milestoneHash": 0,
                // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneQuest][]
                "availableQuests": [
                   // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneQuest]
                    {
                        // Type: integer:uint32
                        "questItemHash": 0,
                        // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneActivity]
                        "activity": {
                            // Type: integer:uint32
                            "activityHash": 0,
                            // Type: integer:uint32[]
                            "modifierHashes": [
                               // Type: integer:uint32
                                0
                            ],
                            // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneActivityVariant][]
                            "variants": [
                               // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneActivityVariant]
                                {
                                    // Type: integer:uint32
                                    "activityHash": 0
                                }
                            ]
                        },
                        // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneChallenge][]
                        "challenges": [
                           // Type: [#/components/schemas/Destiny.Milestones.DestinyPublicMilestoneChallenge]
                            {
                                // Type: integer:uint32
                                "objectiveHash": 0,
                                // Type: integer:uint32:nullable
                                "activityHash": 0
                            }
                        ]
                    }
                ],
                // Type: integer:uint32[]
                "vendorHashes": [
                   // Type: integer:uint32
                    0
                ],
                // Type: string:date-time:nullable
                "startDate": "",
                // Type: string:date-time:nullable
                "endDate": ""
            },
            // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneContent]
            "eventContent": {
                // Type: string
                "about": "",
                // Type: string
                "status": "",
                // Type: string[]
                "tips": [
                   // Type: string
                    ""
                ],
                // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneContentItemCategory][]
                "itemCategories": [
                   // Type: [#/components/schemas/Destiny.Milestones.DestinyMilestoneContentItemCategory]
                    {
                        // Type: string
                        "title": "",
                        // Type: integer:uint32[]
                        "itemHashes": [
                           // Type: integer:uint32
                            0
                        ]
                    }
                ]
            }
        },
        // Type: [#/components/schemas/Trending.TrendingEntryCommunityCreation]
        "creation": {
            // Type: string
            "media": "",
            // Type: string
            "title": "",
            // Type: string
            "author": "",
            // Type: integer:int64
            "authorMembershipId": 0,
            // Type: integer:uint64
            "postId": 0,
            // Type: string
            "body": "",
            // Type: integer:int32
            "upvotes": 0
        },
        // Type: [#/components/schemas/Trending.TrendingEntryCommunityStream]
        "stream": {
            // Type: string
            "image": "",
            // Type: string
            "title": "",
            // Type: string
            "partnershipIdentifier": "",
            // Type: [#/components/schemas/Partnerships.PartnershipType]
            "partnershipType": 0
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
1. https://bungie-net.github.io/multi/operation_get_Trending-GetTrendingEntryDetail.html#operation_get_Trending-GetTrendingEntryDetail
