<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Profiles.DestinyVendorReceiptsComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Profiles.DestinyVendorReceiptsComponent]
    "data": {
        // Type: [#/components/schemas/Destiny.Vendors.DestinyVendorReceipt][]
        "receipts": [
           // Type: [#/components/schemas/Destiny.Vendors.DestinyVendorReceipt]
            {
                // Type: [#/components/schemas/Destiny.DestinyItemQuantity][]
                "currencyPaid": [
                   // Type: [#/components/schemas/Destiny.DestinyItemQuantity]
                    {
                        // Type: integer:uint32
                        "itemHash": 0,
                        // Type: integer:int64:nullable
                        "itemInstanceId": 0,
                        // Type: integer:int32
                        "quantity": 0
                    }
                ],
                // Type: [#/components/schemas/Destiny.DestinyItemQuantity]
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
                // Type: [#/components/schemas/Destiny.DestinyVendorItemRefundPolicy]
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
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Profiles-DestinyVendorReceiptsComponent-
