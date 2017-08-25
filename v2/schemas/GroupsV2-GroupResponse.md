<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
detail | [#/components/schemas/GroupsV2.GroupV2] | 
founder | [#/components/schemas/GroupsV2.GroupMember] | 
alliedIds | integer:int64[] | 
parentGroup | [#/components/schemas/GroupsV2.GroupV2] | 
allianceStatus | [#/components/schemas/GroupsV2.GroupAllianceStatus] | 
groupJoinInviteCount | integer:int32 | 
currentUserMemberMap | Dictionary<[#/components/schemas/BungieMembershipType],[#/components/schemas/GroupsV2.GroupMember]> | This property will be populated if the authenticated user is a member of the group. Note that because of<br/>account linking, a user can sometimes be part of a clan more than once.  As such, this returns the<br/>highest member type available.
currentUserPotentialMemberMap | Dictionary<[#/components/schemas/BungieMembershipType],[#/components/schemas/GroupsV2.GroupPotentialMember]> | This property will be populated if the authenticated user is an applicant or has an outstanding invitation to join.<br/>Note that because of account linking, a user can sometimes be part of a clan more than once.

## Example
```javascript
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

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupResponse.html#schema_GroupsV2-GroupResponse
