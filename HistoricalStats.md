Whether a player is shooting enemies, racing around a track or getting headshots from the other side of a PvP map, information is constantly being tracked and sent to Bungie. Some of this information is kept in the form of historical stats. These can be retrieved via HistoricalStat Endpoints, Leaderboards or Activity instances.

Note: The the time of writing, these are the only stat groups currently in use.

## General
General stats not tied to a specific definition. [[GeneralHistoricalStats|View List]]

## Enemies
There are up to 5 individual stats tracked for each enemy encountered in Destiny. They are named as `{statType}{enemyId}`, where statType is one of the below. Note that naming conventions are not always consistent and will require an expression to catch all variations. [[EnemyHistoricalStats|View List]]

* assistsAgainst
* precisionKillsOf/precisionKillOf
* deathsFrom
* killsOf
* killsDeathsRatio

## Activity
These stats are tied to a specific activity instance such as how many times a player has died. [[ActivityHistoricalStats|View List]]

## Leaderboard
These are special stats for leaderboards. [[LeaderboardHistoricalStats|View List]]

## Medals
Medals are earned by doing certain achievements in PvP. [[MedalHistoricalStats|View List]]

## Weapons
Each weapon type tracks 3 stats, kills (weaponKills), precisionKills (weaponPrecisionKills) and kills/precisionKills (weaponKillsPrecisionKills). [[WeaponHistoricalStats|View List]]

## UniqueWeapons
Same as Weapon stats except for unique weapon instances. [[UniqueWeaponHistoricalStats|View List]]