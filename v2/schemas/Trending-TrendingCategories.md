<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
categories | [[Trending.TrendingCategory|Trending-TrendingCategory]][] | 

## Example
```javascript
{
    // Type: [[Trending.TrendingCategory|Trending-TrendingCategory]][]
    "categories": [
       // Type: [[Trending.TrendingCategory|Trending-TrendingCategory]]
        {
            // Type: string
            "categoryName": "",
            // Type: [[SearchResult&lt;Trending.TrendingEntry&gt;|SearchResult-Trending-TrendingEntry-]]
            "entries": {
                // Type: [[Trending.TrendingEntry|Trending-TrendingEntry]][]
                "results": [
                   // Type: [[Trending.TrendingEntry|Trending-TrendingEntry]]
                    {
                        // Type: number:double
                        "weight": 0,
                        // Type: boolean
                        "isFeatured": false,
                        // Type: string
                        "identifier": "",
                        // Type: [[Trending.TrendingEntryType|Trending-TrendingEntryType]]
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
            },
            // Type: string
            "categoryId": ""
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Trending-TrendingCategories.html#schema_Trending-TrendingCategories
