<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** Dictionary<string,Dictionary<string,[[Destiny.HistoricalStats.DestinyLeaderboard|Destiny-HistoricalStats-DestinyLeaderboard]]>>

## Properties
Name | Type | Description
---- | ---- | -----------
focusMembershipId | integer:int64:nullable | Indicate the membership ID of the account that is the focal point of<br/>the provided leaderboards.
focusCharacterId | integer:int64:nullable | Indicate the character ID of the character that is the focal point of<br/>the provided leaderboards. May be null, in which case any character<br/>from the focus membership can appear in the provided leaderboards.

## Example
```javascript
{
    // Type: integer:int64:nullable
    "focusMembershipId": 0,
    // Type: integer:int64:nullable
    "focusCharacterId": 0
}

```

## References
1. https://bungie-net.github.io/multi/schema_Destiny-HistoricalStats-DestinyLeaderboardResults.html#schema_Destiny-HistoricalStats-DestinyLeaderboardResults
