<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Acknowledges that the user has viewed a given notification, (ie new Grimoire Card)
* **URI:** [[/User/Acknowledged/{f}/|https://www.bungie.net/Platform/User/Acknowledged/{f}/]]
* **Method:** POST
* **Accessibility:** Private
* **Service:** [[UserService|Endpoints#UserService]]

## Parameters
### Path Parameters
Name | Description
---- | -----------
f | 

### Query String Parameters
None

### JSON POST Parameters
None

## Example
POST https://www.bungie.net/Platform/User/Acknowledged/1_68803000/
 This will acknowledge that the "Wanted: Skoriks, Archon-Slayer" Grimoire Card has been viewed.
```javascript
{
    "Response": true,
    "ErrorCode": 1,
    "ThrottleSeconds": 0,
    "ErrorStatus": "Success",
    "Message": "Ok",
    "MessageData": {

    }
}
```

## References
