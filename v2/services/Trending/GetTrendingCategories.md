<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns trending items for Bungie.net, collapsed into the first page of items per category.  For pagination within a category, call GetTrendingCategory.

* **URI:** [[/Trending/Categories/|https://bungie.net/Platform/Trending/Categories/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Trending|v2/Endpoints#Trending]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
None

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Trending/Categories/

### Response
Schema: [#/components/responses/Trending.TrendingCategories]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/Trending.TrendingCategories]
    "Response": {
        // Type: [#/components/schemas/Trending.TrendingCategory][]
        "categories": [
           // Type: [#/components/schemas/Trending.TrendingCategory]
            {
                // Type: string
                "categoryName": "",
                // Type: [#/components/schemas/SearchResult<Trending.TrendingEntry>]
                "entries": {
                    // Type: [#/components/schemas/Trending.TrendingEntry][]
                    "results": [
                       // Type: [#/components/schemas/Trending.TrendingEntry]
                        {
                            // Type: number:double
                            "weight": 0,
                            // Type: boolean
                            "isFeatured": false,
                            // Type: string
                            "identifier": "",
                            // Type: [#/components/schemas/Trending.TrendingEntryType]
                            "entityType": 0,
                            // Type: string
                            "displayName": "",
                            // Type: string
                            "tagline": "",
                            // Type: string
                            "image": "",
                            // Type: string:date-time:nullable
                            "startDate": "",
                            // Type: string:date-time:nullable
                            "endDate": "",
                            // Type: string
                            "link": "",
                            // Type: string
                            "webmVideo": "",
                            // Type: string
                            "mp4Video": "",
                            // Type: string
                            "featureImage": ""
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
                },
                // Type: string
                "categoryId": ""
            }
        ]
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
1. https://bungie-net.github.io/multi/operation_get_Trending-GetTrendingCategories.html#operation_get_Trending-GetTrendingCategories
