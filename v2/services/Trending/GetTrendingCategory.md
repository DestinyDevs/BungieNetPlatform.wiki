<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns paginated lists of trending items for a category.

* **URI:** [[/Trending/Categories/{categoryId}/{pageNumber}/|https://bungie.net/Platform/Trending/Categories/{categoryId}/{pageNumber}/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Trending|v2/Endpoints#Trending]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
categoryId | string | Yes | The ID of the category for whom you want additional results.
pageNumber | integer:int32 | Yes | The page # of results to return.

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Trending/Categories/{categoryId}/{pageNumber}/

### Response
Schema: [#/components/responses/SearchResult<Trending.TrendingEntry>]
PlatformErrorCode: 200
```javascript
{
    // Type: [#/components/schemas/SearchResult<Trending.TrendingEntry>]
    "Response": {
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
1. https://bungie-net.github.io/multi/operation_get_Trending-GetTrendingCategory.html#operation_get_Trending-GetTrendingCategory
