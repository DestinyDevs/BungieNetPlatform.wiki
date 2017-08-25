<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
activityHash | integer:uint32 | 
status | [[Destiny.Activities.DestinyPublicActivityStatus|Destiny-Activities-DestinyPublicActivityStatus]] | 

## Example
```javascript
{
    // Type: integer:uint32
    "activityHash": 0,
    // Type: [[Destiny.Activities.DestinyPublicActivityStatus|Destiny-Activities-DestinyPublicActivityStatus]]
    "status": {
        // Type: integer:uint32[]
        "challengeObjectiveHashes": [
           // Type: integer:uint32
            0
        ],
        // Type: integer:uint32[]
        "modifierHashes": [
           // Type: integer:uint32
            0
        ],
        // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]][]
        "rewardTooltipItems": [
           // Type: [[Destiny.DestinyItemQuantity|Destiny-DestinyItemQuantity]]
            {
                // Type: integer:uint32
                "itemHash": 0,
                // Type: integer:int64:nullable
                "itemInstanceId": 0,
                // Type: integer:int32
                "quantity": 0
            }
        ]
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_Trending-TrendingEntryDestinyActivity.html#schema_Trending-TrendingEntryDestinyActivity
