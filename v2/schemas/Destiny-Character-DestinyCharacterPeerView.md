<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
A minimal view of a character's equipped items, for the purpose of rendering a summary
screen or showing the character in 3D.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
equipment | [#/components/schemas/Destiny.Character.DestinyItemPeerView][] | 

## Example
```javascript
{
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

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Character-DestinyCharacterPeerView.html#schema_Destiny-Character-DestinyCharacterPeerView
