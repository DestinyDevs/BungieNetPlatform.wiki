<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The same as GroupV2ClanInfo, but includes any investment data.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
d2ClanProgressions | Dictionary<integer:uint32,[#/components/schemas/Destiny.DestinyProgression]> | 
clanCallsign | string | 
clanBannerData | [#/components/schemas/GroupsV2.ClanBanner] | 

## Example
```javascript
{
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

```

## References
1. https://bungie-net.github.io/multi/schema_GroupsV2-GroupV2ClanInfoAndInvestment.html#schema_GroupsV2-GroupV2ClanInfoAndInvestment
