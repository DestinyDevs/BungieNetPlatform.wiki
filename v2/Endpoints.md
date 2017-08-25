<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## <a name="User"></a>User (7 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetBungieNetUserById|GetBungieNetUserById]] | /User/GetBungieNetUserById/{id}/
GET | [[GetUserAliases|GetUserAliases]] | /User/GetUserAliases/{id}/
GET | [[SearchUsers|SearchUsers]] | /User/SearchUsers/
GET | [[GetAvailableThemes|GetAvailableThemes]] | /User/GetAvailableThemes/
GET | [[GetMembershipDataById|GetMembershipDataById]] | /User/GetMembershipsById/{membershipId}/{membershipType}/
GET | [[GetMembershipDataForCurrentUser|GetMembershipDataForCurrentUser]] | /User/GetMembershipsForCurrentUser/
GET | [[GetPartnerships|GetPartnerships]] | /User/{membershipId}/Partnerships/


## <a name="Forum"></a>Forum (14 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetTopicsPaged|GetTopicsPaged]] | /Forum/GetTopicsPaged/{page}/{pageSize}/{group}/{sort}/{quickDate}/{categoryFilter}/
GET | [[GetCoreTopicsPaged|GetCoreTopicsPaged]] | /Forum/GetCoreTopicsPaged/{page}/{sort}/{quickDate}/{categoryFilter}/
GET | [[GetPostsThreadedPaged|GetPostsThreadedPaged]] | /Forum/GetPostsThreadedPaged/{parentPostId}/{page}/{pageSize}/{replySize}/{getParentPost}/{rootThreadMode}/{sortMode}/
GET | [[GetPostsThreadedPagedFromChild|GetPostsThreadedPagedFromChild]] | /Forum/GetPostsThreadedPagedFromChild/{childPostId}/{page}/{pageSize}/{replySize}/{rootThreadMode}/{sortMode}/
GET | [[GetPostAndParent|GetPostAndParent]] | /Forum/GetPostAndParent/{childPostId}/
GET | [[GetPostAndParentAwaitingApproval|GetPostAndParentAwaitingApproval]] | /Forum/GetPostAndParentAwaitingApproval/{childPostId}/
GET | [[GetTopicForContent|GetTopicForContent]] | /Forum/GetTopicForContent/{contentId}/
GET | [[GetForumTagSuggestions|GetForumTagSuggestions]] | /Forum/GetForumTagSuggestions/
GET | [[GetPoll|GetPoll]] | /Forum/Poll/{topicId}/
POST | [[JoinFireteamThread|JoinFireteamThread]] | /Forum/Recruit/Join/{topicId}/
POST | [[LeaveFireteamThread|LeaveFireteamThread]] | /Forum/Recruit/Leave/{topicId}/
POST | [[KickBanFireteamApplicant|KickBanFireteamApplicant]] | /Forum/Recruit/KickBan/{topicId}/{targetMembershipId}/
POST | [[ApproveFireteamThread|ApproveFireteamThread]] | /Forum/Recruit/Approve/{topicId}/
POST | [[GetRecruitmentThreadSummaries|GetRecruitmentThreadSummaries]] | /Forum/Recruit/Summaries/


## <a name="Destiny2"></a>Destiny2 (28 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetDestinyManifest|GetDestinyManifest]] | /Destiny2/Manifest/
GET | [[SearchDestinyPlayer|SearchDestinyPlayer]] | /Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/
GET | [[GetProfile|GetProfile]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/
GET | [[GetCharacter|GetCharacter]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/
GET | [[GetClanWeeklyRewardState|GetClanWeeklyRewardState]] | /Destiny2/Clan/{groupId}/WeeklyRewardState/
GET | [[GetItem|GetItem]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/
GET | [[GetVendors|GetVendors]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/
GET | [[GetVendor|GetVendor]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/{vendorHash}/
POST | [[TransferItem|TransferItem]] | /Destiny2/Actions/Items/TransferItem/
POST | [[EquipItem|EquipItem]] | /Destiny2/Actions/Items/EquipItem/
POST | [[EquipItems|EquipItems]] | /Destiny2/Actions/Items/EquipItems/
POST | [[SetItemLockState|SetItemLockState]] | /Destiny2/Actions/Items/SetLockState/
POST | [[InsertSocketPlug|InsertSocketPlug]] | /Destiny2/Actions/Items/InsertSocketPlug/
POST | [[ActivateTalentNode|ActivateTalentNode]] | /Destiny2/Actions/Items/ActivateTalentNode/
GET | [[GetPostGameCarnageReport|GetPostGameCarnageReport]] | /Destiny2/Stats/PostGameCarnageReport/{activityId}/
GET | [[GetHistoricalStatsDefinition|GetHistoricalStatsDefinition]] | /Destiny2/Stats/Definition/
GET | [[GetClanLeaderboards|GetClanLeaderboards]] | /Destiny2/Stats/Leaderboards/Clans/{groupId}/
GET | [[GetClanAggregateStats|GetClanAggregateStats]] | /Destiny2/Stats/AggregateClanStats/{groupId}/
GET | [[GetLeaderboards|GetLeaderboards]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/Leaderboards/
GET | [[GetLeaderboardsForCharacter|GetLeaderboardsForCharacter]] | /Destiny2/Stats/Leaderboards/{membershipType}/{destinyMembershipId}/{characterId}/
GET | [[SearchDestinyEntities|SearchDestinyEntities]] | /Destiny2/Armory/Search/{type}/{searchTerm}/
GET | [[GetHistoricalStats|GetHistoricalStats]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/
GET | [[GetHistoricalStatsForAccount|GetHistoricalStatsForAccount]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/
GET | [[GetActivityHistory|GetActivityHistory]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/Activities/
GET | [[GetUniqueWeaponHistory|GetUniqueWeaponHistory]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/UniqueWeapons/
GET | [[GetDestinyAggregateActivityStats|GetDestinyAggregateActivityStats]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/AggregateActivityStats/
GET | [[GetPublicMilestoneContent|GetPublicMilestoneContent]] | /Destiny2/Milestones/{milestoneHash}/Content/
GET | [[GetPublicMilestones|GetPublicMilestones]] | /Destiny2/Milestones/


## <a name="CommunityContent"></a>CommunityContent (6 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetCommunityContent|GetCommunityContent]] | /CommunityContent/Get/{sort}/{mediaFilter}/{page}/
GET | [[GetCommunityLiveStatuses|GetCommunityLiveStatuses]] | /CommunityContent/Live/All/{partnershipType}/{sort}/{page}/
GET | [[GetCommunityLiveStatusesForClanmates|GetCommunityLiveStatusesForClanmates]] | /CommunityContent/Live/Clan/{partnershipType}/{sort}/{page}/
GET | [[GetCommunityLiveStatusesForFriends|GetCommunityLiveStatusesForFriends]] | /CommunityContent/Live/Friends/{partnershipType}/{sort}/{page}/
GET | [[GetFeaturedCommunityLiveStatuses|GetFeaturedCommunityLiveStatuses]] | /CommunityContent/Live/Featured/{partnershipType}/{sort}/{page}/
GET | [[GetStreamingStatusForMember|GetStreamingStatusForMember]] | /CommunityContent/Live/Users/{partnershipType}/{membershipType}/{membershipId}/


## <a name="Trending"></a>Trending (3 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetTrendingCategories|GetTrendingCategories]] | /Trending/Categories/
GET | [[GetTrendingCategory|GetTrendingCategory]] | /Trending/Categories/{categoryId}/{pageNumber}/
GET | [[GetTrendingEntryDetail|GetTrendingEntryDetail]] | /Trending/Details/{trendingEntryType}/{identifier}/


