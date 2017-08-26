<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Describes the way that an Item Stat (see DestinyStatDefinition) is transformed
using the DestinyStatGroupDefinition related to that item.  See both of the aforementioned
definitions for more information about the stages of stat transformation.

This represents the transformation of a stat into a "Display" stat (the closest value
that BNet can get to the in-game display value of the stat)

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
statHash | [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32 | The hash identifier for the stat being transformed into a Display stat.<br/><br/>Use it to look up the DestinyStatDefinition, or key into a DestinyInventoryItemDefinition's<br/>stats property.
maximumValue | integer:int32 | Regardless of the output of interpolation, this is the maximum possible value<br/>that the stat can be.  It should also be used as the upper bound<br/>for displaying the stat as a progress bar (the minimum always being 0)
displayAsNumeric | boolean | If this is true, the stat should be displayed as a number.  Otherwise, display it as<br/>a progress bar.  Or, you know, do whatever you want.  There's no displayAsNumeric<br/>police.
displayInterpolation | [[InterpolationPoint|Interpolation-InterpolationPoint]][] | The interpolation table representing how the Investment Stat is transformed into<br/>a Display Stat.  <br/><br/>See DestinyStatDefinition for a description of the stages of<br/>stat transformation.

## Example
```javascript
{
    // Type: [[DestinyStatDefinition|Destiny-Definitions-DestinyStatDefinition]]:integer:uint32
    "statHash": 0,
    // Type: integer:int32
    "maximumValue": 0,
    // Type: boolean
    "displayAsNumeric": false,
    // Type: [[InterpolationPoint|Interpolation-InterpolationPoint]][]
    "displayInterpolation": [
       // Type: [[InterpolationPoint|Interpolation-InterpolationPoint]]
        {
            // Type: integer:int32
            "value": 0,
            // Type: integer:int32
            "weight": 0
        }
    ]
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyStatDisplayDefinition.html#schema_Destiny-Definitions-DestinyStatDisplayDefinition
