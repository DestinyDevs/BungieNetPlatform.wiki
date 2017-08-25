<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns the current version of the manifest as a json object.

* **URI:** [[/Destiny2/Manifest/|https://bungie.net/Platform/Destiny2/Manifest/]]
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
GET https://bungie.net/Platform/Destiny2/Manifest/

### Response
Schema: [[Destiny.Config.DestinyManifest|Destiny-Config-DestinyManifest]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.Config.DestinyManifest|Destiny-Config-DestinyManifest]]
    "Response": {
        // Type: string
        "version": "",
        // Type: string
        "mobileAssetContentPath": "",
        // Type: [[Destiny.Config.GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]][]
        "mobileGearAssetDataBases": [
           // Type: [[Destiny.Config.GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]]
            {
                // Type: integer:int32
                "version": 0,
                // Type: string
                "path": ""
            }
        ],
        // Type: Dictionary<string,string>
        "mobileWorldContentPaths": {},
        // Type: string
        "mobileClanBannerDatabasePath": "",
        // Type: Dictionary<string,string>
        "mobileGearCDN": {}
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetDestinyManifest.html#operation_get_Destiny2-GetDestinyManifest
