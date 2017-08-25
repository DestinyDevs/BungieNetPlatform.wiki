<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The results of a search for Destiny content.  This will be improved on over time,
I've been doing some experimenting to see what might be useful.

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Definitions.DestinyEntitySearchResult]
    "Response": {
        // Type: string[]
        "suggestedWords": [
           // Type: string
            ""
        ],
        // Type: [#/components/schemas/SearchResult<Destiny.Definitions.DestinyEntitySearchResultItem>]
        "results": {
            // Type: [#/components/schemas/Destiny.Definitions.DestinyEntitySearchResultItem][]
            "results": [
               // Type: [#/components/schemas/Destiny.Definitions.DestinyEntitySearchResultItem]
                {
                    // Type: integer:uint32
                    "hash": 0,
                    // Type: string
                    "entityType": "",
                    // Type: [#/components/schemas/Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition]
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
            // Type: [#/components/schemas/Queries.PagedQuery]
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
    // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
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
