<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
This represents a stat that's applied to a character or an item (such as a weapon, piece of armor, or a vehicle).<br/><br/>An example of a stat might be Attack Power on a weapon.<br/><br/>Stats go through a complex set of transformations before they end up being shown to the user as a number or a progress bar, and those transformations are fundamentally intertwined with the concept of a &quot;Stat Group&quot; (DestinyStatGroupDefinition).  Items have both Stats and a reference to a Stat Group, and it is the Stat Group that takes the raw stat information and gives it both rendering metadata (such as whether to show it as a number or a progress bar) and the final transformation data (interpolation tables to turn the raw investment stat into a display stat).  Please see DestinyStatGroupDefinition for more information on that transformational process.<br/><br/>Stats are segregated from Stat Groups because different items and types of items can refer to the same stat, but have different &quot;scales&quot; for the stat while still having the same underlying value.  For example, both a Shotgun and an Auto Rifle may have a &quot;raw&quot; impact stat of 50, but the Auto Rifle's Stat Group will scale that 50 down so that, when it is displayed, it is a smaller value relative to the shotgun.  (this is a totally made up example, don't assume shotguns have naturally higher impact than auto rifles because of this)<br/><br/>A final caveat is that some stats, even after this &quot;final&quot; transformation, go through yet another set of transformations directly in the game as a result of dynamic, stateful scripts that get run. BNet has no access to these scripts, nor any way to know which scripts get executed.  As a result, the stats for an item that you see in-game - particularly for stats that are often impacted by Perks, like Magazine Size - can change dramatically from what we return on Bungie.Net.  This is a known issue with no fix coming down the pipeline.  Take these stats with a grain of salt.<br/><br/>Stats actually go through four transformations, for those interested:<br/><br/>1) &quot;Sandbox&quot; stat, the &quot;most raw&quot; form.  These are pretty much useless without transformations applied, and thus are not currently returned in the API.  If you really want these, we can provide them.  Maybe someone could do something cool with it?<br/><br/>2) &quot;Investment&quot; stat (the stat's value after DestinyStatDefinition's interpolation tables and aggregation logic is applied to the &quot;Sandbox&quot; stat value)<br/><br/>3) &quot;Display&quot; stat (the stat's base UI-visible value after DestinyStatGroupDefinition's interpolation tables are applied to the Investment Stat value.  For most stats, this is what is displayed.)<br/><br/>4) Underlying in-game stat (the stat's actual value according to the game, after the game runs dynamic scripts based on the game and character's state.  This is the final transformation that BNet does not have access to.  For most stats, this is not actually displayed to the user, with the exception of Magazine Size which is then piped back to the UI for display in-game, but not to BNet.)

## Schema
* **Type:** Definition
* **Mobile Manifest:** Stats

## Properties
Name | Type | Description
---- | ---- | -----------
displayProperties | [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]:Definition | 
aggregationType | [[DestinyStatAggregationType|Destiny-DestinyStatAggregationType]]:Enum | Stats can exist on a character or an item, and they may potentially be aggregated in different ways.  The DestinyStatAggregationType enum value indicates the way that this stat is being aggregated.
hasComputedBlock | boolean | True if the stat is computed rather than being delivered as a raw value on items.<br/><br/>For instance, the Light stat in Destiny 1 was a computed stat.
hash | integer:uint32 | The unique identifier for this entity.  Guaranteed to be unique for the type of entity, but not globally.<br/><br/>When entities refer to each other in Destiny content, it is this hash that they are referring to.
index | integer:int32 | The index of the entity as it was found in the investment tables.
redacted | boolean | If this is true, then there is an entity with this identifier/type combination, but BNet is not yet allowed to show it.  Sorry!

## Example
```javascript
{
    // Type: [[DestinyDisplayPropertiesDefinition|Destiny-Definitions-Common-DestinyDisplayPropertiesDefinition]]:Definition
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
    // Type: [[DestinyStatAggregationType|Destiny-DestinyStatAggregationType]]:Enum
    "aggregationType": 0,
    // Type: boolean
    "hasComputedBlock": false,
    // Type: integer:uint32
    "hash": 0,
    // Type: integer:int32
    "index": 0,
    // Type: boolean
    "redacted": false
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyStatDefinition.html#schema_Destiny-Definitions-DestinyStatDefinition
