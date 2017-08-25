<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
potentialStatus | [[GroupsV2.GroupPotentialMemberStatus|GroupsV2-GroupPotentialMemberStatus]] | 
groupId | integer:int64 | 
destinyUserInfo | [[User.UserInfoCard|User-UserInfoCard]] | 
bungieNetUserInfo | [[User.UserInfoCard|User-UserInfoCard]] | 
joinDate | string:date-time | 

## Example
```javascript
{
    // Type: [[GroupsV2.GroupPotentialMemberStatus|GroupsV2-GroupPotentialMemberStatus]]
    "potentialStatus": 0,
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupPotentialMember.html#schema_GroupsV2-GroupPotentialMember
