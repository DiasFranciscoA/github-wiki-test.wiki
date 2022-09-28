<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC File Type

  These constants specify the way that a shared file will be shared with the community and should be used while creating a new item with [steam_ugc_create_item](../wiki#steam_ugc_create_item).

> **:information_source: NOTE**
>
> See [Steam Docs](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#EWorkshopFileType) for more details.

|UGC File Type Constant|Description|
|----|----|
|`ugc_filetype_community`|This is used to create files that will be uploaded and made available to anyone in the community|
|`ugc_filetype_microtrans`|This is used to describe files that are uploaded but intended only for the game to consider adding as official content|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC File Visibility

  These constants specify possible visibility states that a Workshop item can be in. They are used with the function [steam_ugc_set_item_visibility](../wiki#steam_ugc_set_item_visibility) and are an async callback parameter for the functions [steam_ugc_request_item_details](../wiki#steam_ugc_request_item_details) and [steam_ugc_send_query](../wiki#steam_ugc_send_query).

> **:information_source: NOTE**
>
> See [Steam Docs](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePublishedFileVisibility) for more details.

|UGC File Visibility Constant|Description|
|----|----|
|`ugc_visibility_public`|Set the item to be publicly visible|
|`ugc_visibility_friends_only`|Set the item to be visible to only people on the users friends list|
|`ugc_visibility_private`|Set the item to be private|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC List Sort Order

  These constants specify the sorting order of user published UGC lists from queries created using one of the following functions:

* [steam_ugc_create_query_user](../wiki#steam_ugc_create_query_user)
* [steam_ugc_create_query_user_ex](../wiki#steam_ugc_create_query_user_ex)

> **:information_source: NOTE**
>
> See [Steam UGC Docs](https://partner.steamgames.com/doc/api/ISteamUGC#EUserUGCListSortOrder) for more details.

|UGC List Sort Order Constant|Description|
|----|----|
|`ugc_sortorder_CreationOrderDesc`|Returns items by creation date. Descending - the newest items are first|
|`ugc_sortorder_CreationOrderAsc`|Returns items by creation date. Ascending - the oldest items are first|
|`ugc_sortorder_TitleAsc`|Returns items by name|
|`ugc_sortorder_LastUpdatedDesc`|Returns the most recently updated items first|
|`ugc_sortorder_SubscriptionDateDesc`|Returns the most recently subscribed items first|
|`ugc_sortorder_VoteScoreDesc`|Returns the items with the more recent score updates first|
|`ugc_sortorder_ForModeration`|Returns the items that have been reported for moderation|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC List Type

  These constants specify the type of published UGC list to obtain from queries created using one of the following functions:

* [steam_ugc_create_query_user](../wiki#steam_ugc_create_query_user)
* [steam_ugc_create_query_user_ex](../wiki#steam_ugc_create_query_user_ex) 

> **:information_source: NOTE**
>
> See [Steam UGC Docs](https://partner.steamgames.com/doc/api/ISteamUGC#EUserUGCList) for more details.

|UGC List Type Constant|Description|
|----|----|
|`ugc_list_Published`|List of files the user has published|
|`ugc_list_VotedOn`|List of files the user has voted on. Includes both VotedUp and VotedDown|
|`ugc_list_VotedUp`|List of files the user has voted up (restricted to the current user only)|
|`ugc_list_VotedDown`|List of files the user has voted down (restricted to the current user only)|
|`ugc_list_WillVoteLater`|:warning: DEPRECATED|
|`ugc_list_Favorited`|List of files the user has favorited|
|`ugc_list_Subscribed`|List of files the user has subscribed to (restricted to the current user only)|
|`ugc_list_UsedOrPlayed`|List of files the user has spent time in game with|
|`ugc_list_Followed`|List of files the user is following updates for|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC Match Type

  These constants specify the types of UGC to obtain from queries created using one of the following function:

* [steam_ugc_create_query_all](../wiki#steam_ugc_create_query_all)
* [steam_ugc_create_query_all_ex](../wiki#steam_ugc_create_query_all_ex)
* [steam_ugc_create_query_user](../wiki#steam_ugc_create_query_user)
* [steam_ugc_create_query_user_ex](../wiki#steam_ugc_create_query_user_ex)

> **:information_source: NOTE**
>
> See [Steam UGC Docs](https://partner.steamgames.com/doc/api/ISteamUGC#EUGCMatchingUGCType) for more details.

|UGC Match Type Constant|Description|
|----|----|
|`ugc_match_Items`|Both microtransaction items and Ready-to-use items|
|`ugc_match_Items_Mtx`|Microtransaction items|
|`ugc_match_Items_ReadyToUse`|Regular in game items that players have uploaded|
|`ugc_match_Collections`|Shared collections of UGC|
|`ugc_match_Artwork`|Artwork which has been shared|
|`ugc_match_Videos`|Videos which have been shared|
|`ugc_match_Screenshots`|Screenshots which have been shared|
|`ugc_match_AllGuides`|Both web guides and integrated guides|
|`ugc_match_WebGuides`|Guides that are only available on the steam community|
|`ugc_match_IntegratedGuides`|Guides that you can use within your game (like Dota 2's in game character guides)|
|`ugc_match_UsableInGame`|Ready-to-use items and integrated guides|
|`ugc_match_ControllerBindings`|Controller Bindings which have been shared|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# UGC Query Type (Sorting &amp; Filtering)

  These constants specify the sorting and filtering for queries across all available UGC, and are to be used with the following functions:

* [steam_ugc_create_query_all](../wiki#steam_ugc_create_query_all)
* [steam_ugc_create_query_all_ex](../wiki#steam_ugc_create_query_all_ex)

> **:information_source: NOTE**
>
> See [Steam UGC Docs](https://partner.steamgames.com/doc/api/ISteamUGC#EUGCQuery) for more details.

|UGC Query Type Constant|Description|
|----|----|
|`ugc_query_RankedByVote`|Sort by vote popularity all-time|
|`ugc_query_RankedByPublicationDate`|Sort by publication date descending|
|`ugc_query_AcceptedForGameRankedByAcceptanceDate`|Sort by date accepted (for mtx items)|
|`ugc_query_RankedByTrend`|Sort by vote popularity within the given "trend" period (set in [steam_ugc_query_set_ranked_by_trend_days](../wiki#steam_ugc_query_set_ranked_by_trend_days))|
|`ugc_query_FavoritedByFriendsRankedByPublicationDate`|Filter to items the user's friends have favorited, sorted by publication date descending|
|`ugc_query_CreatedByFriendsRankedByPublicationDate`|Filter to items created by friends, sorted by publication date descending|
|`ugc_query_RankedByNumTimesReported`|Sort by report weight descending|
|`ugc_query_CreatedByFollowedUsersRankedByPublicationDate`|Filter to items created by users that the current user has followed, sorted by publication date descending|
|`ugc_query_NotYetRated`|Filtered to the user's voting queue|
|`ugc_query_RankedByTotalVotesAsc`|Sort by total # of votes ascending (used internally for building the user's voting queue)|
|`ugc_query_RankedByVotesUp`|Sort by number of votes up descending. Will use the "trend" period if specified (set in [steam_ugc_query_set_ranked_by_trend_days](../wiki#steam_ugc_query_set_ranked_by_trend_days))|
|`ugc_query_RankedByTextSearch`|Sort by keyword text search relevancy|


<br><br>

---