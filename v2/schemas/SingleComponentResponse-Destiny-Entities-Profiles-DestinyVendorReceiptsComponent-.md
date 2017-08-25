<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Profiles.DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Profiles.DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]]
    "data": {
        // Type: [[Destiny.Vendors.DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]][]
        "receipts": [
           // Type: [[Destiny.Vendors.DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]]
            {
                // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]][]
                "currencyPaid": [
                   // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0
                    }
                ],
                // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                "itemReceived": {
                    // Type: integer:uint32
                    "itemHash": 0,
                    // Type: integer:int64:nullable
                    "itemInstanceId": 0,
                    // Type: integer:int32
                    "quantity": 0
                },
                // Type: integer:uint32
                "licenseUnlockHash": 0,
                // Type: integer:int64
                "purchasedByCharacterId": 0,
                // Type: [[Destiny.DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]]
                "refundPolicy": 0,
                // Type: integer:int32
                "sequenceNumber": 0,
                // Type: integer:int64
                "timeToExpiration": 0,
                // Type: string:date-time
                "expiresOn": ""
            }
        ]
    },
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-
