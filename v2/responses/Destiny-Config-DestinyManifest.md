<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.

* **Type:** object

## Example
```javascript
{
    // Type: [[DestinyManifest|Destiny-Config-DestinyManifest]]
    "Response": {
        // Type: string
        "version": "",
        // Type: string
        "mobileAssetContentPath": "",
        // Type: [[GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]][]
        "mobileGearAssetDataBases": [
           // Type: [[GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]]
            {
                // Type: integer:int32
                "version": 0,
                // Type: string
                "path": ""
            }
        ],
        // Type: Dictionary&lt;string,string&gt;
        "mobileWorldContentPaths": {
            "key": ""
        },
        // Type: string
        "mobileClanBannerDatabasePath": "",
        // Type: Dictionary&lt;string,string&gt;
        "mobileGearCDN": {
            "key": ""
        }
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
1. https://bungie-net.github.io/multi/schema_Destiny-Config-DestinyManifest.html#schema_Destiny-Config-DestinyManifest
