<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
maximumMembers | integer:int32 | 
maximumMembershipsOfGroupType | integer:int32 | Maximum number of groups of this type a typical membership may join. For example,<br/>a user may join about 50 General groups with their Bungie.net account.  They may<br/>join one clan per Destiny membership.
capabilities | [[GroupsV2.Capabilities|GroupsV2-Capabilities]] | 
membershipTypes | [[BungieMembershipType|BungieMembershipType]][] | 
invitePermissionOverride | boolean | Minimum Member Level allowed to invite new members to group<br/><br/>Always Allowed: Founder, Acting Founder<br/><br/>True means admins have this power, false means they don't<br/><br/>Default is false for clans, true for groups.
updateCulturePermissionOverride | boolean | Minimum Member Level allowed to update group culture<br/><br/>Always Allowed: Founder, Acting Founder<br/><br/>True means admins have this power, false means they don't<br/><br/>Default is false for clans, true for groups.
hostGuidedGamePermissionOverride | [[GroupsV2.HostGuidedGamesPermissionLevel|GroupsV2-HostGuidedGamesPermissionLevel]] | Minimum Member Level allowed to host guided games<br/><br/>Always Allowed: Founder, Acting Founder, Admin<br/><br/>Allowed Overrides: None, Member, Beginner<br/><br/>Default is Member for clans, None for groups, although this means nothing for groups.
updateBannerPermissionOverride | boolean | Minimum Member Level allowed to update banner<br/><br/>Always Allowed: Founder, Acting Founder<br/><br/>True means admins have this power, false means they don't<br/><br/>Default is false for clans, true for groups.
joinLevel | [[GroupsV2.RuntimeGroupMemberType|GroupsV2-RuntimeGroupMemberType]] | Level to join a member at when accepting an invite, application, or joining an open clan<br/><br/>Default is Beginner.

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupFeatures.html#schema_GroupsV2-GroupFeatures
