<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
If you ever wondered how the Vault works, here it is.

The Vault is merely a set of inventory buckets that exist on your Profile/Account level.
When you transfer items in the Vault, the game is using the Vault Vendor's DestinyVendorAcceptedItemDefinitions
to see where the appropriate destination bucket is for the source bucket from whence your item is moving.
If it finds such an entry, it transfers the item to the other bucket.

The mechanics for Postmaster works similarly, which is also a vendor.  All driven by Accepted Items.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
acceptedInventoryBucketHash | integer:uint32 | The "source" bucket for a transfer.  When a user wants to transfer an item, the appropriate DestinyVendorDefinition's<br/>acceptedItems property is evaluated, looking for an entry where acceptedInventoryBucketHash matches<br/>the bucket that the item being transferred is currently located.  If it exists, the item will be<br/>transferred into whatever bucket is defined by destinationInventoryBucketHash.
destinationInventoryBucketHash | integer:uint32 | This is the bucket where the item being transferred will be put, given that it was being<br/>transferred *from* the bucket defined in acceptedInventoryBucketHash.

## Example
```javascript
{
    // Type: integer:uint32
    "acceptedInventoryBucketHash": 0,
    // Type: integer:uint32
    "destinationInventoryBucketHash": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyVendorAcceptedItemDefinition.html#schema_Destiny-Definitions-DestinyVendorAcceptedItemDefinition
