<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
The results of a bulk Equipping operation performed through the Destiny API.

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.DestinyEquipItemResults]
    "Response": {
        // Type: [#/components/schemas/Destiny.DestinyEquipItemResult][]
        "equipResults": [
           // Type: [#/components/schemas/Destiny.DestinyEquipItemResult]
            {
                // Type: integer:int64
                "itemInstanceId": 0,
                // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
                "equipStatus": 0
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
1. https://bungie-net.github.io/multi/schema_Destiny-DestinyEquipItemResults.html#schema_Destiny-DestinyEquipItemResults
