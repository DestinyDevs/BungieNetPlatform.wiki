<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Vendors.DestinyVendorComponent|Destiny-Entities-Vendors-DestinyVendorComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Vendors.DestinyVendorComponent|Destiny-Entities-Vendors-DestinyVendorComponent]]
    "data": {
        // Type: integer:uint32
        "vendorHash": 0,
        // Type: [[User.AckState|User-AckState]]
        "ackState": {
            // Type: boolean
            "needsAck": false,
            // Type: string
            "ackId": ""
        },
        // Type: string:date-time
        "nextRefreshDate": "",
        // Type: boolean
        "enabled": false,
        // Type: boolean
        "canPurchase": false,
        // Type: [[Destiny.DestinyProgression|Destiny-DestinyProgression]]
        "progression": {
            // Type: integer:uint32
            "progressionHash": 0,
            // Type: integer:int32
            "dailyProgress": 0,
            // Type: integer:int32
            "dailyLimit": 0,
            // Type: integer:int32
            "weeklyProgress": 0,
            // Type: integer:int32
            "weeklyLimit": 0,
            // Type: integer:int32
            "currentProgress": 0,
            // Type: integer:int32
            "level": 0,
            // Type: integer:int32
            "levelCap": 0,
            // Type: integer:int32
            "stepIndex": 0,
            // Type: integer:int32
            "progressToNextLevel": 0,
            // Type: integer:int32
            "nextLevelAt": 0
        }
    },
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorComponent-
