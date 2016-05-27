## About
This page will cover automated updates to the Wiki as well as changes to the [GitHub Pages frontend](http://destinydevs.github.io/BungieNetPlatform).

***

## May 27, 2016
Definitions:
* [[ActivityCategoryDefinition]]: new definition type
* [[HistoricalStatsDefinition]]: 1733 > 1731 entries (-2), Armed and Dangerous (medalsArtifactKillSpree) and The Heist (medalsArtifactHeist) removed.
* [[InventoryItemDefinition]]: 61 > 60 classified
* [[RecordBookDefinition]]: each record now has a "spotlight" property and there's also a "displayStyle" property for each map
* [[SpecialEventDefinitions]]: 7 > 6 entries (-1), new properties; backgroundImageMobile, recruitmentIds, playlistActivityHash

## May 13, 2016

Definitions:
* [[ActivityDefinition]]: added "isMatchmade" property
* [[InventoryItemDefinition]]: 6548 > 6549 entries (+1) | 63 > 61 classified
* [[UnlockFlagDefinition]]: 5990 > 5991 entries (+1)

## April 28, 2016

Endpoints (Added):
* POST [[ForumService/GetRecruitmentThreadSummaries|GetRecruitmentThreadSummaries]]
* POST [[ForumService/LeaveFireteamThread|LeaveFireteamThread]]

Endpoints (Changed):
* POST [[GroupService/Migrate|Migrate]]
* GET [[MessageService/GetConversationThreadV3]]

Enums:
* NotificationType.RECRUIT_THREAD_KICKED = 35
* NotificationType.RECRUIT_THREAD_CANCELED = 36
* RealTimeEventType.RecruitThreadUpdate = 7

Definitions:
* [[InventoryItemDefinition]]: 6548 entries | 64 > 63 classified
* [[RewardSourceDefinition]]: 48 > 49 entries (+1)

## April 21, 2016

Historical Stats:

Added a bunch of unique named enemies found in strikes and other PvE activities that are currently not tracked. If you know of others, please let me know.

Definitions:
* [[UnlockFlagDefinition]]: 5988 > 5990 (+2)

## April 13, 2016
April Update Launched.

Endpoints (Added):
* POST [[ForumService/ApproveFireteamThread|ApproveFireteamThread]]
* POST [[ForumService/JoinFireteamThread|JoinFireteamThread]]
* POST [[ForumService/KickBanFireteamApplicant|KickBanFireteamApplicant]]
* POST [[GroupService/Migrate|Migrate]]
* GET [[DestinyService/GetClanLeaderboards|GetClanLeaderboards]]
* GET [[DestinyService/GetItemReferenceDetail|GetItemReferenceDetail]]

Endpoints (Changed):
* GET [[DestinyService/GetLeaderboards|GetLeaderboards]]
* GET [[DestinyService/GetLeaderboardsForCharacter|GetLeaderboardsForCharacter]]

Enums:
* ForumPostCategory.Recruitment = 1024
* NotificationType.RECRUIT_THREAD_READY = 34
* DestinyActivityModeType.ArenaElderChallenge = 30
* ForumRecruitmentToneLabel.None = 0
* ForumRecruitmentToneLabel.FamilyFriendly = 1
* ForumRecruitmentToneLabel.Rowdy = 2
* ForumRecruitmentIntensityLabel.None = 0
* ForumRecruitmentIntensityLabel.Casual = 1
* ForumRecruitmentIntensityLabel.Professional = 2

Historical Stats:

A handful of stats that previously had no statName now have one. The "Ace" medal has had a description change.

Definitions:
* [[ActivityBundleDefinition]]: 223 > 225 entries (+2)
* [[ActivityDefinition]]: 329 > 337 entries (+8) | 2 > 5 classified
* [[BondDefinition]]: 3 > 4 entries (+1)
* [[CombatantDefinition]] (New): 167 entries (+167)
* [[GrimoireCardDefinition]]: 664 > 675 entries (+11)
* [[InventoryItemDefinition]]: 6271 > 6547 entries (+276) | 50 > 64 classified
* [[LocationDefinition]]: 130 > 133 entries (+3)
* [[ObjectiveDefinition]]: 933 > 971 entries (+38) * new valueStyle property
* [[ProgressionDefinition]]: 243 > 254 entries (+2) | 0 > 1 classified
* [[RewardSourceDefinition]]: 47 > 48 entries (+1)
* [[SandboxPerkDefinition]]: 959 > 973 entries (+14)
* [[SpecialEventDefinition]]: 6 > 7 entries (+1)
* [[TalentGridDefinition]]: 1083 > 1134 entries (+51)
* [[UnlockFlagDefinition]]: 5717 > 5988 entries (+271)
* [[VendorDefinition]]: 33 > 48 entries (+15)

## March 31, 2016
Added [[HistoricalStats]] section.

Endpoints (Added):
* POST [[MessageService/CreateConversationV2|CreateConversationV2]]
* POST [[MessageService/ModerateGroupWall|ModerateGroupWall]]

Endpoints (Removed):
* POST [[ActivityService/FollowGroup|FollowGroup]]
* GET [[ActivityService/GetFollowersOfGroup|GetFollowersOfGroup]]
* GET [[ActivityService/GetGroupActivities|GetGroupActivities]]
* POST [[ActivityService/UnfollowGroup|UnfollowGroup]]

## March 13, 2016
Added 2 new Angular modules to the frontend (see below).

Frontend (Pages):
* Added Search Wiki module.
* Added [[API Test|API-Test]] module.

## March 6, 2016
Initial GitHub Wiki was setup and existing pages were pulled from the old [BungieNetPlatform Wikia](http://bungienetplatform.wikia.com/wiki/Bungienetplatform_Wikia).

Backend (Wiki):
* Endpoints, Enums and most listing pages are generated via a PHP script locally and are then pushed up into the repo. Try not to mess with these too much so automatic updates can be done quickly and easily.
* There will be page errors/missing information for some Endpoints as content was scraped programmatically from the old Wikia.

Frontend (Pages):
* Pages are generated from Wiki Markdown files using [Parsedown](http://parsedown.org/) and some custom regular expressions to keep things tidy.
* Added dark theme using colours sourced from current [Bungie.net](https://www.bungie.net) website.
* Code syntax highlighting supported with [highlight.js](https://highlightjs.org/) library.
* Code examples are collapsed by default to make it easier to skim through a page.
* Added an "Edit Wiki" link at the top of every page to quickly go in and make changes. Note this won't update the frontend until all the static pages have been recompiled and pushed back into the repo.
* Made tables sortable.
* Added JavaScript Table of Contents generator that pulls h2-h6 tags.

Planned Features:
* Add search functionality for looking up pages by name. Will entirely in JavaScript using a lookup table.