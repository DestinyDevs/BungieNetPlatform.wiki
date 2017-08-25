<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The results of a search for Destiny content.  This will be improved on over time,
I've been doing some experimenting to see what might be useful.

* **Type:** object

## Example
```javascript
{
    // Type: [[Destiny.Definitions.DestinyEntitySearchResult|Destiny-Definitions-DestinyEntitySearchResult]]
    "Response": {
        // Type: string[]
        "suggestedWords": [
           // Type: string
            ""
        ],
        // Type: [[SearchResult&lt;Destiny.Definitions.DestinyEntitySearchResultItem&gt;|SearchResult-Destiny-Definitions-DestinyEntitySearchResultItem-]]
        "results": {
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
    },
    // Type: [[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary<string,string>
    "MessageData": {},
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyEntitySearchResult.html#schema_Destiny-Definitions-DestinyEntitySearchResult
