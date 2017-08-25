<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
groupId | integer:int64 | 
name | string | 
groupType | [#/components/schemas/GroupsV2.GroupType] | 
membershipIdCreated | integer:int64 | 
creationDate | string:date-time | 
modificationDate | string:date-time | 
about | string | 
tags | string[] | 
memberCount | integer:int32 | 
isPublic | boolean | 
isPublicTopicAdminOnly | boolean | 
primaryAlliedGroupId | integer:int64 | 
motto | string | 
allowChat | boolean | 
isDefaultPostPublic | boolean | 
chatSecurity | [#/components/schemas/GroupsV2.ChatSecuritySetting] | 
locale | string | 
avatarImageIndex | integer:int32 | 
homepage | [#/components/schemas/GroupsV2.GroupHomepage] | 
membershipOption | [#/components/schemas/GroupsV2.MembershipOption] | 
defaultPublicity | [#/components/schemas/GroupsV2.GroupPostPublicity] | 
theme | string | 
bannerPath | string | 
avatarPath | string | 
isAllianceOwner | boolean | 
conversationId | integer:int64 | 
enableInvitationMessagingForAdmins | boolean | 
banExpireDate | string:date-time:nullable | 
features | [#/components/schemas/GroupsV2.GroupFeatures] | 
clanInfo | [#/components/schemas/GroupsV2.GroupV2ClanInfoAndInvestment] | 

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupV2.html#schema_GroupsV2-GroupV2
