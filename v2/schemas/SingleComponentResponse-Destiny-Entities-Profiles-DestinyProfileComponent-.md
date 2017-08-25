<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Profiles.DestinyProfileComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Profiles.DestinyProfileComponent]
    "data": {
        // Type: [#/components/schemas/User.UserInfoCard]
        "userInfo": {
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
        "dateLastPlayed": "",
        // Type: [#/components/schemas/Destiny.DestinyGameVersions]
        "versionsOwned": 0,
        // Type: integer:int64[]
        "characterIds": [
           // Type: integer:int64
            0
        ]
    },
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyProfileComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyProfileComponent-
