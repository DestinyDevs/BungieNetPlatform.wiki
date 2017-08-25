<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Gets public information about currently available Milestones.

* **URI:** [[/Destiny2/Milestones/|https://bungie.net/Platform/Destiny2/Milestones/]]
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
GET https://bungie.net/Platform/Destiny2/Milestones/

### Response
Schema: [[Dictionary&lt;uint32,Destiny.Milestones.DestinyPublicMilestone&gt;|Dictionary-uint32-Destiny-Milestones-DestinyPublicMilestone-]]
PlatformErrorCode: 200
```javascript
{
    // Type: Dictionary<integer:uint32,[[Destiny.Milestones.DestinyPublicMilestone|Destiny-Milestones-DestinyPublicMilestone]]>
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetPublicMilestones.html#operation_get_Destiny2-GetPublicMilestones
