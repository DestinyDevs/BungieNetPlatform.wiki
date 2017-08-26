<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]] | 
privacy | [[ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[DestinyVendorReceiptsComponent|Destiny-Entities-Profiles-DestinyVendorReceiptsComponent]]
    "data": {
        // Type: [[DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]][]
        "receipts": [
           // Type: [[DestinyVendorReceipt|Destiny-Vendors-DestinyVendorReceipt]]
            {
                // Type: [[DestinyItemQuantity|Destiny-DestinyItemQuantity]][]
                "currencyPaid": [
                   // Type: [[DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                    {
                        // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0
                    }
                ],
                // Type: [[DestinyItemQuantity|Destiny-DestinyItemQuantity]]
                "itemReceived": {
                    // Type: [[DestinyInventoryItemDefinition|Destiny-Definitions-DestinyInventoryItemDefinition]]:integer:uint32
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
                // Type: [[DestinyVendorItemRefundPolicy|Destiny-DestinyVendorItemRefundPolicy]]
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
    // Type: [[ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-
