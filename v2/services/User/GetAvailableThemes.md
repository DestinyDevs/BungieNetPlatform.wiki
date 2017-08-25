<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns a list of all available user themes.

* **URI:** [[/User/GetAvailableThemes/|https://bungie.net/Platform/User/GetAvailableThemes/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[User|Endpoints#User]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
None

### Query String Parameters
None

## Example
### Request
GET https://bungie.net/Platform/User/GetAvailableThemes/

### Response
Schema: [[List&lt;Config.UserTheme&gt;|List-Config-UserTheme-]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Config.UserTheme|Config-UserTheme]][]
    "Response": [
       // Type: [[Config.UserTheme|Config-UserTheme]]
        {
            // Type: integer:int32
            "userThemeId": 0,
            // Type: string
            "userThemeName": "",
            // Type: string
            "userThemeDescription": ""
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
1. https://bungie-net.github.io/multi/operation_get_User-GetAvailableThemes.html#operation_get_User-GetAvailableThemes
