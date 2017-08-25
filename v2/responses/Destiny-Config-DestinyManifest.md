<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Config.DestinyManifest]
    "Response": {
        // Type: string
        "version": "",
        // Type: string
        "mobileAssetContentPath": "",
        // Type: [#/components/schemas/Destiny.Config.GearAssetDataBaseDefinition][]
        "mobileGearAssetDataBases": [
           // Type: [#/components/schemas/Destiny.Config.GearAssetDataBaseDefinition]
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
1. https://bungie-net.github.io/multi/schema_Destiny-Config-DestinyManifest.html#schema_Destiny-Config-DestinyManifest
