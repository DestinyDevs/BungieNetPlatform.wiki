<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Get topics from any forum.

* **URI:** [[/Forum/GetTopicsPaged/{page}/{pageSize}/{group}/{sort}/{quickDate}/{categoryFilter}/|https://bungie.net/Platform/Forum/GetTopicsPaged/{page}/{pageSize}/{group}/{sort}/{quickDate}/{categoryFilter}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Forum|Endpoints#Forum]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
categoryFilter | [[Forum.ForumTopicsCategoryFiltersEnum|Forum-ForumTopicsCategoryFiltersEnum]] | Yes | A category filter
group | integer:int64 | Yes | The group, if any.
page | integer:int32 | Yes | Zero paged page number
pageSize | integer:int32 | Yes | Unused
quickDate | [[Forum.ForumTopicsQuickDateEnum|Forum-ForumTopicsQuickDateEnum]] | Yes | A date filter.
sort | [[Forum.ForumTopicsSortEnum|Forum-ForumTopicsSortEnum]] | Yes | The sort mode.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
locales | string | No | Comma seperated list of locales posts must match to return in the result list. Default 'en'
tagstring | string | No | The tags to search, if any.

## Example
### Request
GET https://bungie.net/Platform/Forum/GetTopicsPaged/{page}/{pageSize}/{group}/{sort}/{quickDate}/{categoryFilter}/

### Response
Schema: [[Forum.PostSearchResponse|Forum-PostSearchResponse]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Forum.PostSearchResponse|Forum-PostSearchResponse]]
    "Response": {
        // Type: [[Forum.PostResponse|Forum-PostResponse]][]
        "relatedPosts": [
           // Type: [[Forum.PostResponse|Forum-PostResponse]]
            {
                // Type: string:date-time
                "lastReplyTimestamp": "",
                // Type: boolean
                "IsPinned": false,
                // Type: [[Forum.ForumMediaType|Forum-ForumMediaType]]
                "urlMediaType": 0,
                // Type: string
                "thumbnail": "",
                // Type: [[Forum.ForumPostPopularity|Forum-ForumPostPopularity]]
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
                // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
                    "ignoreFlags": 0
                },
                // Type: string
                "locale": ""
            }
        ],
        // Type: [[User.GeneralUser|User-GeneralUser]][]
        "authors": [
           // Type: [[User.GeneralUser|User-GeneralUser]]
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
                // Type: [[User.UserToUserContext|User-UserToUserContext]]
                "context": {
                    // Type: boolean
                    "isFollowing": false,
                    // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
                    "ignoreStatus": {
                        // Type: boolean
                        "isIgnored": false,
                        // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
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
        // Type: [[GroupsV2.GroupResponse|GroupsV2-GroupResponse]][]
        "groups": [
           // Type: [[GroupsV2.GroupResponse|GroupsV2-GroupResponse]]
            {
                // Type: [[GroupsV2.GroupV2|GroupsV2-GroupV2]]
                "detail": {
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: string
                    "name": "",
                    // Type: [[GroupsV2.GroupType|GroupsV2-GroupType]]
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
                    // Type: [[GroupsV2.ChatSecuritySetting|GroupsV2-ChatSecuritySetting]]
                    "chatSecurity": 0,
                    // Type: string
                    "locale": "",
                    // Type: integer:int32
                    "avatarImageIndex": 0,
                    // Type: [[GroupsV2.GroupHomepage|GroupsV2-GroupHomepage]]
                    "homepage": 0,
                    // Type: [[GroupsV2.MembershipOption|GroupsV2-MembershipOption]]
                    "membershipOption": 0,
                    // Type: [[GroupsV2.GroupPostPublicity|GroupsV2-GroupPostPublicity]]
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
                    // Type: [[GroupsV2.GroupFeatures|GroupsV2-GroupFeatures]]
                    "features": {
                        // Type: integer:int32
                        "maximumMembers": 0,
                        // Type: integer:int32
                        "maximumMembershipsOfGroupType": 0,
                        // Type: [[GroupsV2.Capabilities|GroupsV2-Capabilities]]
                        "capabilities": 0,
                        // Type: [[BungieMembershipType|BungieMembershipType]][]
                        "membershipTypes": [
                           // Type: [[BungieMembershipType|BungieMembershipType]]
                            0
                        ],
                        // Type: boolean
                        "invitePermissionOverride": false,
                        // Type: boolean
                        "updateCulturePermissionOverride": false,
                        // Type: [[GroupsV2.HostGuidedGamesPermissionLevel|GroupsV2-HostGuidedGamesPermissionLevel]]
                        "hostGuidedGamePermissionOverride": 0,
                        // Type: boolean
                        "updateBannerPermissionOverride": false,
                        // Type: [[GroupsV2.RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]]
                        "joinLevel": 0
                    },
                    // Type: [[GroupsV2.GroupV2ClanInfoAndInvestment|GroupsV2-GroupV2ClanInfoAndInvestment]]
                    "clanInfo": {
                        // Type: Dictionary<integer:uint32,[[Destiny.DestinyProgression|Destiny-DestinyProgression]]>
                        "d2ClanProgressions": {},
                        // Type: string
                        "clanCallsign": "",
                        // Type: [[GroupsV2.ClanBanner|GroupsV2-ClanBanner]]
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
                // Type: [[GroupsV2.GroupMember|GroupsV2-GroupMember]]
                "founder": {
                    // Type: [[GroupsV2.RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]]
                    "memberType": 0,
                    // Type: boolean
                    "isOnline": false,
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: [[User.UserInfoCard|User-UserInfoCard]]
                    "destinyUserInfo": {
                        // Type: string
                        "supplementalDisplayName": "",
                        // Type: string
                        "iconPath": "",
                        // Type: [[BungieMembershipType|BungieMembershipType]]
                        "membershipType": 0,
                        // Type: integer:int64
                        "membershipId": 0,
                        // Type: string
                        "displayName": ""
                    },
                    // Type: [[User.UserInfoCard|User-UserInfoCard]]
                    "bungieNetUserInfo": {
                        // Type: string
                        "supplementalDisplayName": "",
                        // Type: string
                        "iconPath": "",
                        // Type: [[BungieMembershipType|BungieMembershipType]]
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
                // Type: [[GroupsV2.GroupV2|GroupsV2-GroupV2]]
                "parentGroup": {
                    // Type: integer:int64
                    "groupId": 0,
                    // Type: string
                    "name": "",
                    // Type: [[GroupsV2.GroupType|GroupsV2-GroupType]]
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
                    // Type: [[GroupsV2.ChatSecuritySetting|GroupsV2-ChatSecuritySetting]]
                    "chatSecurity": 0,
                    // Type: string
                    "locale": "",
                    // Type: integer:int32
                    "avatarImageIndex": 0,
                    // Type: [[GroupsV2.GroupHomepage|GroupsV2-GroupHomepage]]
                    "homepage": 0,
                    // Type: [[GroupsV2.MembershipOption|GroupsV2-MembershipOption]]
                    "membershipOption": 0,
                    // Type: [[GroupsV2.GroupPostPublicity|GroupsV2-GroupPostPublicity]]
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
                    // Type: [[GroupsV2.GroupFeatures|GroupsV2-GroupFeatures]]
                    "features": {
                        // Type: integer:int32
                        "maximumMembers": 0,
                        // Type: integer:int32
                        "maximumMembershipsOfGroupType": 0,
                        // Type: [[GroupsV2.Capabilities|GroupsV2-Capabilities]]
                        "capabilities": 0,
                        // Type: [[BungieMembershipType|BungieMembershipType]][]
                        "membershipTypes": [
                           // Type: [[BungieMembershipType|BungieMembershipType]]
                            0
                        ],
                        // Type: boolean
                        "invitePermissionOverride": false,
                        // Type: boolean
                        "updateCulturePermissionOverride": false,
                        // Type: [[GroupsV2.HostGuidedGamesPermissionLevel|GroupsV2-HostGuidedGamesPermissionLevel]]
                        "hostGuidedGamePermissionOverride": 0,
                        // Type: boolean
                        "updateBannerPermissionOverride": false,
                        // Type: [[GroupsV2.RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]]
                        "joinLevel": 0
                    },
                    // Type: [[GroupsV2.GroupV2ClanInfoAndInvestment|GroupsV2-GroupV2ClanInfoAndInvestment]]
                    "clanInfo": {
                        // Type: Dictionary<integer:uint32,[[Destiny.DestinyProgression|Destiny-DestinyProgression]]>
                        "d2ClanProgressions": {},
                        // Type: string
                        "clanCallsign": "",
                        // Type: [[GroupsV2.ClanBanner|GroupsV2-ClanBanner]]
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
                // Type: [[GroupsV2.GroupAllianceStatus|GroupsV2-GroupAllianceStatus]]
                "allianceStatus": 0,
                // Type: integer:int32
                "groupJoinInviteCount": 0,
                // Type: Dictionary<[[BungieMembershipType|BungieMembershipType]],[[GroupsV2.GroupMember|GroupsV2-GroupMember]]>
                "currentUserMemberMap": {},
                // Type: Dictionary<[[BungieMembershipType|BungieMembershipType]],[[GroupsV2.GroupPotentialMember|GroupsV2-GroupPotentialMember]]>
                "currentUserPotentialMemberMap": {}
            }
        ],
        // Type: [[Tags.Models.Contracts.TagResponse|Tags-Models-Contracts-TagResponse]][]
        "searchedTags": [
           // Type: [[Tags.Models.Contracts.TagResponse|Tags-Models-Contracts-TagResponse]]
            {
                // Type: string
                "tagText": "",
                // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
                    "ignoreFlags": 0
                }
            }
        ],
        // Type: [[Forum.PollResponse|Forum-PollResponse]][]
        "polls": [
           // Type: [[Forum.PollResponse|Forum-PollResponse]]
            {
                // Type: integer:int64
                "topicId": 0,
                // Type: [[Forum.PollResult|Forum-PollResult]][]
                "results": [
                   // Type: [[Forum.PollResult|Forum-PollResult]]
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
        // Type: [[Forum.ForumRecruitmentDetail|Forum-ForumRecruitmentDetail]][]
        "recruitmentDetails": [
           // Type: [[Forum.ForumRecruitmentDetail|Forum-ForumRecruitmentDetail]]
            {
                // Type: integer:int64
                "topicId": 0,
                // Type: boolean
                "microphoneRequired": false,
                // Type: [[Forum.ForumRecruitmentIntensityLabel|Forum-ForumRecruitmentIntensityLabel]]
                "intensity": 0,
                // Type: [[Forum.ForumRecruitmentToneLabel|Forum-ForumRecruitmentToneLabel]]
                "tone": 0,
                // Type: boolean
                "approved": false,
                // Type: integer:int64:nullable
                "conversationId": 0,
                // Type: integer:int32
                "playerSlotsTotal": 0,
                // Type: integer:int32
                "playerSlotsRemaining": 0,
                // Type: [[User.GeneralUser|User-GeneralUser]][]
                "Fireteam": [
                   // Type: [[User.GeneralUser|User-GeneralUser]]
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
                        // Type: [[User.UserToUserContext|User-UserToUserContext]]
                        "context": {
                            // Type: boolean
                            "isFollowing": false,
                            // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
                            "ignoreStatus": {
                                // Type: boolean
                                "isIgnored": false,
                                // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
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
        // Type: [[Forum.PostResponse|Forum-PostResponse]][]
        "results": [
           // Type: [[Forum.PostResponse|Forum-PostResponse]]
            {
                // Type: string:date-time
                "lastReplyTimestamp": "",
                // Type: boolean
                "IsPinned": false,
                // Type: [[Forum.ForumMediaType|Forum-ForumMediaType]]
                "urlMediaType": 0,
                // Type: string
                "thumbnail": "",
                // Type: [[Forum.ForumPostPopularity|Forum-ForumPostPopularity]]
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
                // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
                "ignoreStatus": {
                    // Type: boolean
                    "isIgnored": false,
                    // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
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
        // Type: [[Queries.PagedQuery|Queries-PagedQuery]]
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
1. https://bungie-net.github.io/multi/operation_get_Forum-GetTopicsPaged.html#operation_get_Forum-GetTopicsPaged
