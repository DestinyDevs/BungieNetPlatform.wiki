<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The results of a search for Destiny content.  This will be improved on over time,
I've been doing some experimenting to see what might be useful.

* **Type:** object

## Example
```javascript
{
    // Type: [[DestinyEntitySearchResult|Destiny-Definitions-DestinyEntitySearchResult]]
    "Response": {
        // Type: string[]
        "suggestedWords": [
           // Type: string
            ""
        ],
        // Type: [[DestinyEntitySearchResultItem&gt;|SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-]]
        "results": {
            // Type: [[DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]][]
            "results": [
               // Type: [[DestinyEntitySearchResultItem|Destiny-Definitions-DestinyEntitySearchResultItem]]
                {
                    // Type: integer:uint32
                    "hash": 0,
                    // Type: string
                    "entityType": "",
                    // Type: [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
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
            // Type: [[PagedQuery|Queries-PagedQuery]]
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
    },
    // Type: [[PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary&lt;string,string&gt;
    "MessageData": {
        "key": ""
    },
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyEntitySearchResult.html#schema_Destiny-Definitions-DestinyEntitySearchResult
