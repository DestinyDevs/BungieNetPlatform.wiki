<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This defines information that can only come from a talent grid on an item.
Items mostly have negligible talent grid data these days, but instanced items still retain
grids as a source for some of this common information.

Builds/Subclasses are the only items left that still have talent grids with meaningful
Nodes.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
talentGridHash | [[DestinyTalentGridDefinition|Destiny-Definitions-DestinyTalentGridDefinition]]:integer:uint32 | The hash identifier of the DestinyTalentGridDefinition attached to this item.
itemDetailString | string | This is meant to be a subtitle for looking at the talent grid.<br/>In practice, somewhat frustratingly, this always merely says the localized word<br/>for "Details".  Great.  Maybe it'll have more if talent grids ever get used<br/>for more than builds and subclasses again.
buildName | string | A shortcut string identifier for the "build" in question, if this talent grid<br/>has an associated build.  Doesn't map to anything we can expose at the moment.
hudDamageType | [[DamageType|Destiny-DamageType]] | If the talent grid implies a damage type, this is the enum value for that damage type.
hudIcon | string | If the talent grid has a special icon that's shown in the game UI (like builds, funny that),<br/>this is the identifier for that icon.<br/>Sadly, we don't actually get that icon right now.  I'll be looking to replace this<br/>with a path to the actual icon itself.

## Example
```javascript
{
    // Type: [[DestinyTalentGridDefinition|Destiny-Definitions-DestinyTalentGridDefinition]]:integer:uint32
    "talentGridHash": 0,
    // Type: string
    "itemDetailString": "",
    // Type: string
    "buildName": "",
    // Type: [[DamageType|Destiny-DamageType]]
    "hudDamageType": 0,
    // Type: string
    "hudIcon": ""
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemTalentGridBlockDefinition.html#schema_Destiny-Definitions-DestinyItemTalentGridBlockDefinition
