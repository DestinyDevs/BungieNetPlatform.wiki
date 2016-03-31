## About
This page will cover automated updates to the Wiki as well as changes to the [GitHub Pages frontend](http://destinydevs.github.io/BungieNetPlatform).

***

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