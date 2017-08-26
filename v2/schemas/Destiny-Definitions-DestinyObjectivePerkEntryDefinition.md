<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Defines the conditions under which an intrinsic perk is applied while participating in an Objective.

These perks will generally not be benefit-granting perks, but rather a perk that modifies gameplay
in some interesting way.

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
perkHash | [[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]]:integer:uint32 | The hash identifier of the DestinySandboxPerkDefinition that will be applied to the character.
style | [[DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]] | An enumeration indicating whether it will be applied as long as the Objective is active, when it's completed,<br/>or until it's completed.

## Example
```javascript
{
    // Type: [[DestinySandboxPerkDefinition|Destiny-Definitions-DestinySandboxPerkDefinition]]:integer:uint32
    "perkHash": 0,
    // Type: [[DestinyObjectiveGrantStyle|Destiny-DestinyObjectiveGrantStyle]]
    "style": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyObjectivePerkEntryDefinition.html#schema_Destiny-Definitions-DestinyObjectivePerkEntryDefinition
