<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
lastReplyTimestamp | string:date-time | 
IsPinned | boolean | 
urlMediaType | [[Forum.ForumMediaType|Forum-ForumMediaType]] | 
thumbnail | string | 
popularity | [[Forum.ForumPostPopularity|Forum-ForumPostPopularity]] | 
isActive | boolean | 
isAnnouncement | boolean | 
userRating | integer:int32 | 
userHasRated | boolean | 
userHasMutedPost | boolean | 
latestReplyPostId | integer:int64 | 
latestReplyAuthorId | integer:int64 | 
ignoreStatus | [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]] | 
locale | string | 

## Example
```javascript
{
    // Type: string:date-time
    "lastReplyTimestamp": "",
    // Type: boolean
    "IsPinned": false,
    // Type: [[Forum.ForumMediaType|Forum-ForumMediaType]]
    "urlMediaType": 0,
    // Type: string
    "thumbnail": "",
    // Type: [[Forum.ForumPostPopularity|Forum-ForumPostPopularity]]
    "popularity": 0,
    // Type: boolean
    "isActive": false,
    // Type: boolean
    "isAnnouncement": false,
    // Type: integer:int32
    "userRating": 0,
    // Type: boolean
    "userHasRated": false,
    // Type: boolean
    "userHasMutedPost": false,
    // Type: integer:int64
    "latestReplyPostId": 0,
    // Type: integer:int64
    "latestReplyAuthorId": 0,
    // Type: [[Ignores.IgnoreResponse|Ignores-IgnoreResponse]]
    "ignoreStatus": {
        // Type: boolean
        "isIgnored": false,
        // Type: [[Ignores.IgnoreStatus|Ignores-IgnoreStatus]]
        "ignoreFlags": 0
    },
    // Type: string
    "locale": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Forum-PostResponse.html#schema_Forum-PostResponse
