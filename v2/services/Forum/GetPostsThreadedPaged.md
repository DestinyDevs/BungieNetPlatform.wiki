<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns a thread of posts at the given parent, optionally returning replies to those posts as well as the original parent.

* **URI:** [[/Forum/GetPostsThreadedPaged/{parentPostId}/{page}/{pageSize}/{replySize}/{getParentPost}/{rootThreadMode}/{sortMode}/|https://bungie.net/Platform/Forum/GetPostsThreadedPaged/{parentPostId}/{page}/{pageSize}/{replySize}/{getParentPost}/{rootThreadMode}/{sortMode}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Forum|v2/Endpoints#Forum]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
getParentPost | boolean | Yes | 
page | integer:int32 | Yes | 
pageSize | integer:int32 | Yes | 
parentPostId | integer:uint64 | Yes | 
replySize | integer:int32 | Yes | 
rootThreadMode | boolean | Yes | 
sortMode | [#/components/schemas/Forum.ForumPostSortEnum] | Yes | 

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
showbanned | string | No | If this value is not null or empty, banned posts are requested to be returned

## Example
### Request
GET https://bungie.net/Platform/Forum/GetPostsThreadedPaged/{parentPostId}/{page}/{pageSize}/{replySize}/{getParentPost}/{rootThreadMode}/{sortMode}/

### Response
Schema: [#/components/responses/Forum.PostSearchResponse]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Forum.PostSearchResponse]
    "Response": {
        // Type: [#/components/schemas/Forum.PostResponse][]
        "relatedPosts": [
           // Type: [#/components/schemas/Forum.PostResponse]
            {
                // Type: string:date-time
                "lastReplyTimestamp": "",
                // Type: boolean
                "IsPinned": false,
                // Type: [#/components/schemas/Forum.ForumMediaType]
                "urlMediaType": 0,
                // Type: string
                "thumbnail": "",
                // Type: [#/components/schemas/Forum.ForumPostPopularity]
                "popularity": 0,
                // Type: boolean
                "isActive": false,
                // Type: boolean
                "isAnnouncement": false,
                // Type: integer:int32
                "userRating": 0,
                // Type: boolean
                "userHasRated": false,
                // Type: boolean
                "userHasMutedPost": false,
                // Type: integer:int64
                "latestReplyPostId": 0,
                // Type: integer:int64
                "latestReplyAuthorId": 0,
                // Type: [#/components/schemas/Ignores.IgnoreResponse]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [#/components/schemas/Ignores.IgnoreStatus]
                    "ignoreFlags": 0
                },
                // Type: string
                "locale": ""
            }
        ],
        // Type: [#/components/schemas/User.GeneralUser][]
        "authors": [
           // Type: [#/components/schemas/User.GeneralUser]
            {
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
            }
        ],
        // Type: [#/components/schemas/GroupsV2.GroupResponse][]
        "groups": [
           // Type: [#/components/schemas/GroupsV2.GroupResponse]
            {
                // Type: [#/components/schemas/GroupsV2.GroupV2]
                "detail": {
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: string
                    "name": "",
                    // Type: [#/components/schemas/GroupsV2.GroupType]
                    "groupType": 0,
                    // Type: integer:int64
                    "membershipIdCreated": 0,
                    // Type: string:date-time
                    "creationDate": "",
                    // Type: string:date-time
                    "modificationDate": "",
                    // Type: string
                    "about": "",
                    // Type: string[]
                    "tags": [
                       // Type: string
                        ""
                    ],
                    // Type: integer:int32
                    "memberCount": 0,
                    // Type: boolean
                    "isPublic": false,
                    // Type: boolean
                    "isPublicTopicAdminOnly": false,
                    // Type: integer:int64
                    "primaryAlliedGroupId": 0,
                    // Type: string
                    "motto": "",
                    // Type: boolean
                    "allowChat": false,
                    // Type: boolean
                    "isDefaultPostPublic": false,
                    // Type: [#/components/schemas/GroupsV2.ChatSecuritySetting]
                    "chatSecurity": 0,
                    // Type: string
                    "locale": "",
                    // Type: integer:int32
                    "avatarImageIndex": 0,
                    // Type: [#/components/schemas/GroupsV2.GroupHomepage]
                    "homepage": 0,
                    // Type: [#/components/schemas/GroupsV2.MembershipOption]
                    "membershipOption": 0,
                    // Type: [#/components/schemas/GroupsV2.GroupPostPublicity]
                    "defaultPublicity": 0,
                    // Type: string
                    "theme": "",
                    // Type: string
                    "bannerPath": "",
                    // Type: string
                    "avatarPath": "",
                    // Type: boolean
                    "isAllianceOwner": false,
                    // Type: integer:int64
                    "conversationId": 0,
                    // Type: boolean
                    "enableInvitationMessagingForAdmins": false,
                    // Type: string:date-time:nullable
                    "banExpireDate": "",
                    // Type: [#/components/schemas/GroupsV2.GroupFeatures]
                    "features": {
                        // Type: integer:int32
                        "maximumMembers": 0,
                        // Type: integer:int32
                        "maximumMembershipsOfGroupType": 0,
                        // Type: [#/components/schemas/GroupsV2.Capabilities]
                        "capabilities": 0,
                        // Type: [#/components/schemas/BungieMembershipType][]
                        "membershipTypes": [
                           // Type: [#/components/schemas/BungieMembershipType]
                            0
                        ],
                        // Type: boolean
                        "invitePermissionOverride": false,
                        // Type: boolean
                        "updateCulturePermissionOverride": false,
                        // Type: [#/components/schemas/GroupsV2.HostGuidedGamesPermissionLevel]
                        "hostGuidedGamePermissionOverride": 0,
                        // Type: boolean
                        "updateBannerPermissionOverride": false,
                        // Type: [#/components/schemas/GroupsV2.RuntimeGroupMemberType]
                        "joinLevel": 0
                    },
                    // Type: [#/components/schemas/GroupsV2.GroupV2ClanInfoAndInvestment]
                    "clanInfo": {
                        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyProgression]>
                        "d2ClanProgressions": {},
                        // Type: string
                        "clanCallsign": "",
                        // Type: [#/components/schemas/GroupsV2.ClanBanner]
                        "clanBannerData": {
                            // Type: integer:uint32
                            "decalId": 0,
                            // Type: integer:uint32
                            "decalColorId": 0,
                            // Type: integer:uint32
                            "decalBackgroundColorId": 0,
                            // Type: integer:uint32
                            "gonfalonId": 0,
                            // Type: integer:uint32
                            "gonfalonColorId": 0,
                            // Type: integer:uint32
                            "gonfalonDetailId": 0,
                            // Type: integer:uint32
                            "gonfalonDetailColorId": 0
                        }
                    }
                },
                // Type: [#/components/schemas/GroupsV2.GroupMember]
                "founder": {
                    // Type: [#/components/schemas/GroupsV2.RuntimeGroupMemberType]
                    "memberType": 0,
                    // Type: boolean
                    "isOnline": false,
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: [#/components/schemas/User.UserInfoCard]
                    "destinyUserInfo": {
                        // Type: string
                        "supplementalDisplayName": "",
                        // Type: string
                        "iconPath": "",
                        // Type: [#/components/schemas/BungieMembershipType]
                        "membershipType": 0,
                        // Type: integer:int64
                        "membershipId": 0,
                        // Type: string
                        "displayName": ""
                    },
                    // Type: [#/components/schemas/User.UserInfoCard]
                    "bungieNetUserInfo": {
                        // Type: string
                        "supplementalDisplayName": "",
                        // Type: string
                        "iconPath": "",
                        // Type: [#/components/schemas/BungieMembershipType]
                        "membershipType": 0,
                        // Type: integer:int64
                        "membershipId": 0,
                        // Type: string
                        "displayName": ""
                    },
                    // Type: string:date-time
                    "joinDate": ""
                },
                // Type: integer:int64[]
                "alliedIds": [
                   // Type: integer:int64
                    0
                ],
                // Type: [#/components/schemas/GroupsV2.GroupV2]
                "parentGroup": {
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: string
                    "name": "",
                    // Type: [#/components/schemas/GroupsV2.GroupType]
                    "groupType": 0,
                    // Type: integer:int64
                    "membershipIdCreated": 0,
                    // Type: string:date-time
                    "creationDate": "",
                    // Type: string:date-time
                    "modificationDate": "",
                    // Type: string
                    "about": "",
                    // Type: string[]
                    "tags": [
                       // Type: string
                        ""
                    ],
                    // Type: integer:int32
                    "memberCount": 0,
                    // Type: boolean
                    "isPublic": false,
                    // Type: boolean
                    "isPublicTopicAdminOnly": false,
                    // Type: integer:int64
                    "primaryAlliedGroupId": 0,
                    // Type: string
                    "motto": "",
                    // Type: boolean
                    "allowChat": false,
                    // Type: boolean
                    "isDefaultPostPublic": false,
                    // Type: [#/components/schemas/GroupsV2.ChatSecuritySetting]
                    "chatSecurity": 0,
                    // Type: string
                    "locale": "",
                    // Type: integer:int32
                    "avatarImageIndex": 0,
                    // Type: [#/components/schemas/GroupsV2.GroupHomepage]
                    "homepage": 0,
                    // Type: [#/components/schemas/GroupsV2.MembershipOption]
                    "membershipOption": 0,
                    // Type: [#/components/schemas/GroupsV2.GroupPostPublicity]
                    "defaultPublicity": 0,
                    // Type: string
                    "theme": "",
                    // Type: string
                    "bannerPath": "",
                    // Type: string
                    "avatarPath": "",
                    // Type: boolean
                    "isAllianceOwner": false,
                    // Type: integer:int64
                    "conversationId": 0,
                    // Type: boolean
                    "enableInvitationMessagingForAdmins": false,
                    // Type: string:date-time:nullable
                    "banExpireDate": "",
                    // Type: [#/components/schemas/GroupsV2.GroupFeatures]
                    "features": {
                        // Type: integer:int32
                        "maximumMembers": 0,
                        // Type: integer:int32
                        "maximumMembershipsOfGroupType": 0,
                        // Type: [#/components/schemas/GroupsV2.Capabilities]
                        "capabilities": 0,
                        // Type: [#/components/schemas/BungieMembershipType][]
                        "membershipTypes": [
                           // Type: [#/components/schemas/BungieMembershipType]
                            0
                        ],
                        // Type: boolean
                        "invitePermissionOverride": false,
                        // Type: boolean
                        "updateCulturePermissionOverride": false,
                        // Type: [#/components/schemas/GroupsV2.HostGuidedGamesPermissionLevel]
                        "hostGuidedGamePermissionOverride": 0,
                        // Type: boolean
                        "updateBannerPermissionOverride": false,
                        // Type: [#/components/schemas/GroupsV2.RuntimeGroupMemberType]
                        "joinLevel": 0
                    },
                    // Type: [#/components/schemas/GroupsV2.GroupV2ClanInfoAndInvestment]
                    "clanInfo": {
                        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyProgression]>
                        "d2ClanProgressions": {},
                        // Type: string
                        "clanCallsign": "",
                        // Type: [#/components/schemas/GroupsV2.ClanBanner]
                        "clanBannerData": {
                            // Type: integer:uint32
                            "decalId": 0,
                            // Type: integer:uint32
                            "decalColorId": 0,
                            // Type: integer:uint32
                            "decalBackgroundColorId": 0,
                            // Type: integer:uint32
                            "gonfalonId": 0,
                            // Type: integer:uint32
                            "gonfalonColorId": 0,
                            // Type: integer:uint32
                            "gonfalonDetailId": 0,
                            // Type: integer:uint32
                            "gonfalonDetailColorId": 0
                        }
                    }
                },
                // Type: [#/components/schemas/GroupsV2.GroupAllianceStatus]
                "allianceStatus": 0,
                // Type: integer:int32
                "groupJoinInviteCount": 0,
                // Type: Dictionary<[#/components/schemas/BungieMembershipType],[#/components/schemas/GroupsV2.GroupMember]>
                "currentUserMemberMap": {},
                // Type: Dictionary<[#/components/schemas/BungieMembershipType],[#/components/schemas/GroupsV2.GroupPotentialMember]>
                "currentUserPotentialMemberMap": {}
            }
        ],
        // Type: [#/components/schemas/Tags.Models.Contracts.TagResponse][]
        "searchedTags": [
           // Type: [#/components/schemas/Tags.Models.Contracts.TagResponse]
            {
                // Type: string
                "tagText": "",
                // Type: [#/components/schemas/Ignores.IgnoreResponse]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [#/components/schemas/Ignores.IgnoreStatus]
                    "ignoreFlags": 0
                }
            }
        ],
        // Type: [#/components/schemas/Forum.PollResponse][]
        "polls": [
           // Type: [#/components/schemas/Forum.PollResponse]
            {
                // Type: integer:int64
                "topicId": 0,
                // Type: [#/components/schemas/Forum.PollResult][]
                "results": [
                   // Type: [#/components/schemas/Forum.PollResult]
                    {
                        // Type: string
                        "answerText": "",
                        // Type: integer:int32
                        "answerSlot": 0,
                        // Type: string:date-time
                        "lastVoteDate": "",
                        // Type: integer:int32
                        "votes": 0,
                        // Type: boolean
                        "requestingUserVoted": false
                    }
                ],
                // Type: integer:int32
                "totalVotes": 0
            }
        ],
        // Type: [#/components/schemas/Forum.ForumRecruitmentDetail][]
        "recruitmentDetails": [
           // Type: [#/components/schemas/Forum.ForumRecruitmentDetail]
            {
                // Type: integer:int64
                "topicId": 0,
                // Type: boolean
                "microphoneRequired": false,
                // Type: [#/components/schemas/Forum.ForumRecruitmentIntensityLabel]
                "intensity": 0,
                // Type: [#/components/schemas/Forum.ForumRecruitmentToneLabel]
                "tone": 0,
                // Type: boolean
                "approved": false,
                // Type: integer:int64:nullable
                "conversationId": 0,
                // Type: integer:int32
                "playerSlotsTotal": 0,
                // Type: integer:int32
                "playerSlotsRemaining": 0,
                // Type: [#/components/schemas/User.GeneralUser][]
                "Fireteam": [
                   // Type: [#/components/schemas/User.GeneralUser]
                    {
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
                    }
                ],
                // Type: integer:int64[]
                "kickedPlayerIds": [
                   // Type: integer:int64
                    0
                ]
            }
        ],
        // Type: integer:int32:nullable
        "availablePages": 0,
        // Type: [#/components/schemas/Forum.PostResponse][]
        "results": [
           // Type: [#/components/schemas/Forum.PostResponse]
            {
                // Type: string:date-time
                "lastReplyTimestamp": "",
                // Type: boolean
                "IsPinned": false,
                // Type: [#/components/schemas/Forum.ForumMediaType]
                "urlMediaType": 0,
                // Type: string
                "thumbnail": "",
                // Type: [#/components/schemas/Forum.ForumPostPopularity]
                "popularity": 0,
                // Type: boolean
                "isActive": false,
                // Type: boolean
                "isAnnouncement": false,
                // Type: integer:int32
                "userRating": 0,
                // Type: boolean
                "userHasRated": false,
                // Type: boolean
                "userHasMutedPost": false,
                // Type: integer:int64
                "latestReplyPostId": 0,
                // Type: integer:int64
                "latestReplyAuthorId": 0,
                // Type: [#/components/schemas/Ignores.IgnoreResponse]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [#/components/schemas/Ignores.IgnoreStatus]
                    "ignoreFlags": 0
                },
                // Type: string
                "locale": ""
            }
        ],
        // Type: integer:int32
        "totalResults": 0,
        // Type: boolean
        "hasMore": false,
        // Type: [#/components/schemas/Queries.PagedQuery]
        "query": {
            // Type: integer:int32
            "itemsPerPage": 0,
            // Type: integer:int32
            "currentPage": 0,
            // Type: string
            "requestContinuationToken": ""
        },
        // Type: string
        "replacementContinuationToken": "",
        // Type: boolean
        "useTotalResults": false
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
1. https://bungie-net.github.io/multi/operation_get_Forum-GetPostsThreadedPaged.html#operation_get_Forum-GetPostsThreadedPaged
