<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
potentialStatus | [#/components/schemas/GroupsV2.GroupPotentialMemberStatus] | 
groupId | integer:int64 | 
destinyUserInfo | [#/components/schemas/User.UserInfoCard] | 
bungieNetUserInfo | [#/components/schemas/User.UserInfoCard] | 
joinDate | string:date-time | 

## Example
```javascript
{
    // Type: [#/components/schemas/GroupsV2.GroupPotentialMemberStatus]
    "potentialStatus": 0,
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupPotentialMember.html#schema_GroupsV2-GroupPotentialMember
