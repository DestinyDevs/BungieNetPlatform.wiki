<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Perks are modifiers to a character or item that can be applied situationally.

- Perks determine a weapons' damage type.

- Perks put the Mods in Modifiers (they are literally the entity that bestows the Sandbox
benefit for whatever fluff text about the modifier in the Socket, Plug or Talent Node)

- Perks are applied for unique alterations of state in Objectives

Anyways, I'm sure you can see why perks are so interesting.

What Perks often don't have is human readable information, so we attempt to reverse engineer
that by pulling that data from places that uniquely refer to these perks: namely, Talent Nodes
and Plugs.  That only gives us a subset of perks that are human readable, but those perks are
the ones people generally care about anyways.  The others are left as a mystery, their true
purpose mostly unknown and undocumented.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]] | These display properties are by no means guaranteed to be populated.  Usually when it is,<br/>it's only because we back-filled them with the displayProperties of some Talent Node or<br/>Plug item that happened to be uniquely providing that perk.
perkIdentifier | string | The string identifier for the perk.
isDisplayable | boolean | If true, you can actually show the perk in the UI.  Otherwise, it doesn't<br/>have useful player-facing information.
damageType | [[Destiny.DamageType|Destiny-DamageType]] | If this perk grants a damage type to a weapon, the damage type will be defined here.<br/><br/>Unless you have a compelling reason to use this enum value, use the damageTypeHash instead<br/>to look up the actual DestinyDamageTypeDefinition.
damageTypeHash | integer:uint32:nullable | The hash identifier for looking up the DestinyDamageTypeDefinition, if this perk has a damage type.<br/><br/>This is preferred over using the damageType enumeration value, which has been left purely because it is<br/>occasionally convenient.
perkGroups | [[Destiny.Definitions.DestinyTalentNodeStepGroups|Destiny-Definitions-DestinyTalentNodeStepGroups]] | An old holdover from the original Armory, this was an attempt to group perks by functionality.<br/><br/>It is as yet unpopulated, and there will be quite a bit of work needed to restore it to its former<br/>working order.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is<br/>not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[Destiny.Definitions.Common.DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]
    "displayProperties": {
        // Type: string
        "description": "",
        // Type: string
        "name": "",
        // Type: string
        "icon": "",
        // Type: boolean
        "hasIcon": false
    },
    // Type: string
    "perkIdentifier": "",
    // Type: boolean
    "isDisplayable": false,
    // Type: [[Destiny.DamageType|Destiny-DamageType]]
    "damageType": 0,
    // Type: integer:uint32:nullable
    "damageTypeHash": 0,
    // Type: [[Destiny.Definitions.DestinyTalentNodeStepGroups|Destiny-Definitions-DestinyTalentNodeStepGroups]]
    "perkGroups": {
        // Type: [[Destiny.Definitions.DestinyTalentNodeStepWeaponPerformances|Destiny-Definitions-DestinyTalentNodeStepWeaponPerformances]]
        "weaponPerformance": 0,
        // Type: [[Destiny.Definitions.DestinyTalentNodeStepImpactEffects|Destiny-Definitions-DestinyTalentNodeStepImpactEffects]]
        "impactEffects": 0,
        // Type: [[Destiny.Definitions.DestinyTalentNodeStepGuardianAttributes|Destiny-Definitions-DestinyTalentNodeStepGuardianAttributes]]
        "guardianAttributes": 0,
        // Type: [[Destiny.Definitions.DestinyTalentNodeStepLightAbilities|Destiny-Definitions-DestinyTalentNodeStepLightAbilities]]
        "lightAbilities": 0,
        // Type: [[Destiny.Definitions.DestinyTalentNodeStepDamageTypes|Destiny-Definitions-DestinyTalentNodeStepDamageTypes]]
        "damageTypes": 0
    },
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinySandboxPerkDefinition.html#schema_Destiny-Definitions-DestinySandboxPerkDefinition
