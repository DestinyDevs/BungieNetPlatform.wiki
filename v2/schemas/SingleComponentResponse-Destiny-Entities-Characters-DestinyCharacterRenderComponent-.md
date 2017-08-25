<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
data | [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterRenderComponent] | 
privacy | [#/components/schemas/Components.ComponentPrivacySetting] | 

## Example
```javascript
{
    // Type: [#/components/schemas/Destiny.Entities.Characters.DestinyCharacterRenderComponent]
    "data": {
        // Type: [#/components/schemas/Destiny.DyeReference][]
        "customDyes": [
           // Type: [#/components/schemas/Destiny.DyeReference]
            {
                // Type: integer:uint32
                "channelHash": 0,
                // Type: integer:uint32
                "dyeHash": 0
            }
        ],
        // Type: [#/components/schemas/Destiny.Character.DestinyCharacterCustomization]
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
        // Type: [#/components/schemas/Destiny.Character.DestinyCharacterPeerView]
        "peerView": {
            // Type: [#/components/schemas/Destiny.Character.DestinyItemPeerView][]
            "equipment": [
               // Type: [#/components/schemas/Destiny.Character.DestinyItemPeerView]
                {
                    // Type: integer:uint32
                    "itemHash": 0,
                    // Type: [#/components/schemas/Destiny.DyeReference][]
                    "dyes": [
                       // Type: [#/components/schemas/Destiny.DyeReference]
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
    // Type: [#/components/schemas/Components.ComponentPrivacySetting]
    "privacy": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-.html#schema_SingleComponentResponse-Destiny-Entities-Characters-DestinyCharacterRenderComponent-
