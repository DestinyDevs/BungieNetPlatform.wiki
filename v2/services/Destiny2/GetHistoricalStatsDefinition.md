<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets historical stats definitions.

* **URI:** [[/Destiny2/Stats/Definition/|https://bungie.net/Platform/Destiny2/Stats/Definition/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
None

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/Destiny2/Stats/Definition/

### Response
Schema: [[ReadOnlyDictionary&lt;string,Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition&gt;|ReadOnlyDictionary-string-Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition-]]
PlatformErrorCode: 200
```javascript
{
    // Type: Dictionary<string,[[Destiny.HistoricalStats.Definitions.DestinyHistoricalStatsDefinition|Destiny-HistoricalStats-Definitions-DestinyHistoricalStatsDefinition]]>
    "Response": {},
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetHistoricalStatsDefinition.html#operation_get_Destiny2-GetHistoricalStatsDefinition
