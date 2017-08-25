<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
results | [[Destiny.Definitions.DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]][] | 
totalResults | integer:int32 | 
hasMore | boolean | 
query | [[Queries.PagedQuery|Queries-PagedQuery]] | 
replacementContinuationToken | string | 
useTotalResults | boolean | If useTotalResults is true, then totalResults represents an accurate count.<br/><br/>If False, it does not, and may be estimated/only the size of the current page.<br/><br/>Either way, you should probably always only trust hasMore.<br/><br/>This is a long-held historical throwback to when we used to do paging with known total results.<br/>Those queries toasted our database, and we were left to hastily alter our endpoints and create backward-<br/>compatible shims, of which useTotalResults is one.

## Example
```javascript
{
    // Type: [[Destiny.Definitions.DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]][]
    "results": [
       // Type: [[Destiny.Definitions.DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]]
        {
            // Type: integer:uint32
            "hash": 0,
            // Type: string
            "entityType": "",
            // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
            "displayProperties": {
                // Type: string
                "description": "",
                // Type: string
                "name": "",
                // Type: string
                "icon": "",
                // Type: boolean
                "hasIcon": false
            },
            // Type: number:double
            "weight": 0
        }
    ],
    // Type: integer:int32
    "totalResults": 0,
    // Type: boolean
    "hasMore": false,
    // Type: [[Queries.PagedQuery|Queries-PagedQuery]]
    "query": {
        // Type: integer:int32
        "itemsPerPage": 0,
        // Type: integer:int32
        "currentPage": 0,
        // Type: string
        "requestContinuationToken": ""
    },
    // Type: string
    "replacementContinuationToken": "",
    // Type: boolean
    "useTotalResults": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-.html#schema_SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-
