<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Represents localized, extended content related to Milestones.
This is intentionally returned by a separate endpoint and not with Character-level Milestone data
because we do not put localized data into standard Destiny responses, both for brevity of response
and for caching purposes.  If you really need this data, hit the Milestone Content endpoint.

* **Type:** object

## Example
```javascript
{
    // Type: [[Destiny.Milestones.DestinyMilestoneContent|Destiny-Milestones-DestinyMilestoneContent]]
    "Response": {
        // Type: string
        "about": "",
        // Type: string
        "status": "",
        // Type: string[]
        "tips": [
           // Type: string
            ""
        ],
        // Type: [[Destiny.Milestones.DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]][]
        "itemCategories": [
           // Type: [[Destiny.Milestones.DestinyMilestoneContentItemCategory|Destiny-Milestones-DestinyMilestoneContentItemCategory]]
            {
                // Type: string
                "title": "",
                // Type: integer:uint32[]
                "itemHashes": [
                   // Type: integer:uint32
                    0
                ]
            }
        ]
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
1. https://bungie-net.github.io/multi/schema_Destiny-Milestones-DestinyMilestoneContent.html#schema_Destiny-Milestones-DestinyMilestoneContent
