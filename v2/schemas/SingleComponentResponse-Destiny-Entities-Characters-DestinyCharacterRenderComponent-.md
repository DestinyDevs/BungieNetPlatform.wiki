<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [[Destiny.Entities.Characters.DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]] | 
privacy | [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]] | 

## Example
```javascript
{
    // Type: [[Destiny.Entities.Characters.DestinyCharacterRenderComponent|Destiny-Entities-Characters-DestinyCharacterRenderComponent]]
    "data": {
        // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
        "customDyes": [
           // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
            {
                // Type: integer:uint32
                "channelHash": 0,
                // Type: integer:uint32
                "dyeHash": 0
            }
        ],
        // Type: [[Destiny.Character.DestinyCharacterCustomization|Destiny-Character-DestinyCharacterCustomization]]
        "customization": {
            // Type: integer:uint32
            "personality": 0,
            // Type: integer:uint32
            "face": 0,
            // Type: integer:uint32
            "skinColor": 0,
            // Type: integer:uint32
            "lipColor": 0,
            // Type: integer:uint32
            "eyeColor": 0,
            // Type: integer:uint32[]
            "hairColors": [
               // Type: integer:uint32
                0
            ],
            // Type: integer:uint32[]
            "featureColors": [
               // Type: integer:uint32
                0
            ],
            // Type: integer:uint32
            "decalColor": 0,
            // Type: boolean
            "wearHelmet": false,
            // Type: integer:int32
            "hairIndex": 0,
            // Type: integer:int32
            "featureIndex": 0,
            // Type: integer:int32
            "decalIndex": 0
        },
        // Type: [[Destiny.Character.DestinyCharacterPeerView|Destiny-Character-DestinyCharacterPeerView]]
        "peerView": {
            // Type: [[Destiny.Character.DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]][]
            "equipment": [
               // Type: [[Destiny.Character.DestinyItemPeerView|Destiny-Character-DestinyItemPeerView]]
                {
                    // Type: integer:uint32
                    "itemHash": 0,
                    // Type: [[Destiny.DyeReference|Destiny-DyeReference]][]
                    "dyes": [
                       // Type: [[Destiny.DyeReference|Destiny-DyeReference]]
                        {
                            // Type: integer:uint32
                            "channelHash": 0,
                            // Type: integer:uint32
                            "dyeHash": 0
                        }
                    ]
                }
            ]
        }
    },
    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-
