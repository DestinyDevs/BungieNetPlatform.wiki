<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The results of a bulk Equipping operation performed through the Destiny API.

* **Type:** object

## Example
```javascript
{
    // Type: [[DestinyEquipItemResults|Destiny-DestinyEquipItemResults]]
    "Response": {
        // Type: [[DestinyEquipItemResult|Destiny-DestinyEquipItemResult]][]
        "equipResults": [
           // Type: [[DestinyEquipItemResult|Destiny-DestinyEquipItemResult]]
            {
                // Type: integer:int64
                "itemInstanceId": 0,
                // Type: [[PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
                "equipStatus": 0
            }
        ]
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
1. https://bungie-net.github.io/multi/schema_Destiny-DestinyEquipItemResults.html#schema_Destiny-DestinyEquipItemResults
