<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## <a name="User"></a>User (7 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetBungieNetUserById|v2/GetBungieNetUserById]] | /User/GetBungieNetUserById/{id}/
GET | [[GetUserAliases|v2/GetUserAliases]] | /User/GetUserAliases/{id}/
GET | [[SearchUsers|v2/SearchUsers]] | /User/SearchUsers/
GET | [[GetAvailableThemes|v2/GetAvailableThemes]] | /User/GetAvailableThemes/
GET | [[GetMembershipDataById|v2/GetMembershipDataById]] | /User/GetMembershipsById/{membershipId}/{membershipType}/
GET | [[GetMembershipDataForCurrentUser|v2/GetMembershipDataForCurrentUser]] | /User/GetMembershipsForCurrentUser/
GET | [[GetPartnerships|v2/GetPartnerships]] | /User/{membershipId}/Partnerships/


## <a name="Forum"></a>Forum (14 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetTopicsPaged|v2/GetTopicsPaged]] | /Forum/GetTopicsPaged/{page}/{pageSize}/{group}/{sort}/{quickDate}/{categoryFilter}/
GET | [[GetCoreTopicsPaged|v2/GetCoreTopicsPaged]] | /Forum/GetCoreTopicsPaged/{page}/{sort}/{quickDate}/{categoryFilter}/
GET | [[GetPostsThreadedPaged|v2/GetPostsThreadedPaged]] | /Forum/GetPostsThreadedPaged/{parentPostId}/{page}/{pageSize}/{replySize}/{getParentPost}/{rootThreadMode}/{sortMode}/
GET | [[GetPostsThreadedPagedFromChild|v2/GetPostsThreadedPagedFromChild]] | /Forum/GetPostsThreadedPagedFromChild/{childPostId}/{page}/{pageSize}/{replySize}/{rootThreadMode}/{sortMode}/
GET | [[GetPostAndParent|v2/GetPostAndParent]] | /Forum/GetPostAndParent/{childPostId}/
GET | [[GetPostAndParentAwaitingApproval|v2/GetPostAndParentAwaitingApproval]] | /Forum/GetPostAndParentAwaitingApproval/{childPostId}/
GET | [[GetTopicForContent|v2/GetTopicForContent]] | /Forum/GetTopicForContent/{contentId}/
GET | [[GetForumTagSuggestions|v2/GetForumTagSuggestions]] | /Forum/GetForumTagSuggestions/
GET | [[GetPoll|v2/GetPoll]] | /Forum/Poll/{topicId}/
POST | [[JoinFireteamThread|v2/JoinFireteamThread]] | /Forum/Recruit/Join/{topicId}/
POST | [[LeaveFireteamThread|v2/LeaveFireteamThread]] | /Forum/Recruit/Leave/{topicId}/
POST | [[KickBanFireteamApplicant|v2/KickBanFireteamApplicant]] | /Forum/Recruit/KickBan/{topicId}/{targetMembershipId}/
POST | [[ApproveFireteamThread|v2/ApproveFireteamThread]] | /Forum/Recruit/Approve/{topicId}/
POST | [[GetRecruitmentThreadSummaries|v2/GetRecruitmentThreadSummaries]] | /Forum/Recruit/Summaries/


## <a name="Destiny2"></a>Destiny2 (28 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetDestinyManifest|v2/GetDestinyManifest]] | /Destiny2/Manifest/
GET | [[SearchDestinyPlayer|v2/SearchDestinyPlayer]] | /Destiny2/SearchDestinyPlayer/{membershipType}/{displayName}/
GET | [[GetProfile|v2/GetProfile]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/
GET | [[GetCharacter|v2/GetCharacter]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/
GET | [[GetClanWeeklyRewardState|v2/GetClanWeeklyRewardState]] | /Destiny2/Clan/{groupId}/WeeklyRewardState/
GET | [[GetItem|v2/GetItem]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Item/{itemInstanceId}/
GET | [[GetVendors|v2/GetVendors]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/
GET | [[GetVendor|v2/GetVendor]] | /Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/{vendorHash}/
POST | [[TransferItem|v2/TransferItem]] | /Destiny2/Actions/Items/TransferItem/
POST | [[EquipItem|v2/EquipItem]] | /Destiny2/Actions/Items/EquipItem/
POST | [[EquipItems|v2/EquipItems]] | /Destiny2/Actions/Items/EquipItems/
POST | [[SetItemLockState|v2/SetItemLockState]] | /Destiny2/Actions/Items/SetLockState/
POST | [[InsertSocketPlug|v2/InsertSocketPlug]] | /Destiny2/Actions/Items/InsertSocketPlug/
POST | [[ActivateTalentNode|v2/ActivateTalentNode]] | /Destiny2/Actions/Items/ActivateTalentNode/
GET | [[GetPostGameCarnageReport|v2/GetPostGameCarnageReport]] | /Destiny2/Stats/PostGameCarnageReport/{activityId}/
GET | [[GetHistoricalStatsDefinition|v2/GetHistoricalStatsDefinition]] | /Destiny2/Stats/Definition/
GET | [[GetClanLeaderboards|v2/GetClanLeaderboards]] | /Destiny2/Stats/Leaderboards/Clans/{groupId}/
GET | [[GetClanAggregateStats|v2/GetClanAggregateStats]] | /Destiny2/Stats/AggregateClanStats/{groupId}/
GET | [[GetLeaderboards|v2/GetLeaderboards]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/Leaderboards/
GET | [[GetLeaderboardsForCharacter|v2/GetLeaderboardsForCharacter]] | /Destiny2/Stats/Leaderboards/{membershipType}/{destinyMembershipId}/{characterId}/
GET | [[SearchDestinyEntities|v2/SearchDestinyEntities]] | /Destiny2/Armory/Search/{type}/{searchTerm}/
GET | [[GetHistoricalStats|v2/GetHistoricalStats]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/
GET | [[GetHistoricalStatsForAccount|v2/GetHistoricalStatsForAccount]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Stats/
GET | [[GetActivityHistory|v2/GetActivityHistory]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/Activities/
GET | [[GetUniqueWeaponHistory|v2/GetUniqueWeaponHistory]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/UniqueWeapons/
GET | [[GetDestinyAggregateActivityStats|v2/GetDestinyAggregateActivityStats]] | /Destiny2/{membershipType}/Account/{destinyMembershipId}/Character/{characterId}/Stats/AggregateActivityStats/
GET | [[GetPublicMilestoneContent|v2/GetPublicMilestoneContent]] | /Destiny2/Milestones/{milestoneHash}/Content/
GET | [[GetPublicMilestones|v2/GetPublicMilestones]] | /Destiny2/Milestones/


## <a name="CommunityContent"></a>CommunityContent (6 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetCommunityContent|v2/GetCommunityContent]] | /CommunityContent/Get/{sort}/{mediaFilter}/{page}/
GET | [[GetCommunityLiveStatuses|v2/GetCommunityLiveStatuses]] | /CommunityContent/Live/All/{partnershipType}/{sort}/{page}/
GET | [[GetCommunityLiveStatusesForClanmates|v2/GetCommunityLiveStatusesForClanmates]] | /CommunityContent/Live/Clan/{partnershipType}/{sort}/{page}/
GET | [[GetCommunityLiveStatusesForFriends|v2/GetCommunityLiveStatusesForFriends]] | /CommunityContent/Live/Friends/{partnershipType}/{sort}/{page}/
GET | [[GetFeaturedCommunityLiveStatuses|v2/GetFeaturedCommunityLiveStatuses]] | /CommunityContent/Live/Featured/{partnershipType}/{sort}/{page}/
GET | [[GetStreamingStatusForMember|v2/GetStreamingStatusForMember]] | /CommunityContent/Live/Users/{partnershipType}/{membershipType}/{membershipId}/


## <a name="Trending"></a>Trending (3 Endpoints)
Method | Name | Endpoint
------ | ---- | --------
GET | [[GetTrendingCategories|v2/GetTrendingCategories]] | /Trending/Categories/
GET | [[GetTrendingCategory|v2/GetTrendingCategory]] | /Trending/Categories/{categoryId}/{pageNumber}/
GET | [[GetTrendingEntryDetail|v2/GetTrendingEntryDetail]] | /Trending/Details/{trendingEntryType}/{identifier}/


