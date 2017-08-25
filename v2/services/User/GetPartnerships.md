<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns a user's linked Partnerships.

* **URI:** [[/User/{membershipId}/Partnerships/|https://bungie.net/Platform/User/{membershipId}/Partnerships/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[User|Endpoints#User]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
membershipId | integer:int64 | Yes | The ID of the member for whom partnerships should be returned.

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/User/{membershipId}/Partnerships/

### Response
Schema: [[CEList&lt;Partnerships.PublicPartnershipDetail&gt;|CEList-Partnerships-PublicPartnershipDetail-]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Partnerships.PublicPartnershipDetail|Partnerships-PublicPartnershipDetail]][]
    "Response": [
       // Type: [[Partnerships.PublicPartnershipDetail|Partnerships-PublicPartnershipDetail]]
        {
            // Type: [[Partnerships.PartnershipType|Partnerships-PartnershipType]]
            "partnerType": 0,
            // Type: string
            "identifier": "",
            // Type: string
            "name": "",
            // Type: string
            "icon": ""
        }
    ],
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
1. https://bungie-net.github.io/multi/operation_get_User-GetPartnerships.html#operation_get_User-GetPartnerships
