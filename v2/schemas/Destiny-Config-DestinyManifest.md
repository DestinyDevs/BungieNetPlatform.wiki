<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
DestinyManifest is the external-facing contract for just the properties needed by those calling the Destiny Platform.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
version | string | 
mobileAssetContentPath | string | 
mobileGearAssetDataBases | [[Destiny.Config.GearAssetDataBaseDefinition|Destiny-Config-GearAssetDataBaseDefinition]][] | 
mobileWorldContentPaths | Dictionary<string,string> | 
mobileClanBannerDatabasePath | string | 
mobileGearCDN | Dictionary<string,string> | 

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Config-DestinyManifest.html#schema_Destiny-Config-DestinyManifest
