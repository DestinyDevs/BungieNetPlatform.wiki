<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Only really useful if you're attempting to render the character's current appearance in 3D,
this returns a bare minimum of information, pre-aggregated, that you'll need to perform that rendering.
Note that you need to combine this with other 3D assets and data from our servers.

Examine the Javascript returned by https://bungie.net/sharedbundle/spasm to see how we use this data, but
be warned: the rabbit hole goes pretty deep.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
customDyes | [[Destiny.DyeReference|Destiny-DyeReference]][] | Custom dyes, calculated by iterating over the character's equipped items.<br/>Useful for pre-fetching all of the dye data needed from our server.
customization | [[Destiny.Character.DestinyCharacterCustomization|Destiny-Character-DestinyCharacterCustomization]] | This is actually something that Spasm.js *doesn't* do right now, and that we don't return assets for yet.<br/>This is the data about what character customization options you picked.  You can combine this with<br/>DestinyCharacterCustomizationOptionDefinition to show some cool info, and hopefully someday to actually<br/>render a user's face in 3D.  We'll see if we ever end up with time for that.
peerView | [[Destiny.Character.DestinyCharacterPeerView|Destiny-Character-DestinyCharacterPeerView]] | A minimal view of:<br/><br/>- Equipped items<br/><br/>- The rendering-related custom options on those equipped items<br/><br/>Combined, that should be enough to render all of the items on the equipped character.

## Example
```javascript
{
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
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Entities-Characters-DestinyCharacterRenderComponent.html#schema_Destiny-Entities-Characters-DestinyCharacterRenderComponent
