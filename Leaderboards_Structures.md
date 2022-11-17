<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="LeaderboardUserScore">LeaderboardUserScore

  An leaderboard definition is represented by a struct and contains information about a single leaderboard user score. This struct is returned by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId.htm)

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|UserId|string|The Product User ID of the user who got this score|
|Score|real|Leaderboard score|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="LeaderboardRecord">LeaderboardRecord

  An leaderboard definition is represented by a struct and contains information about a single leaderboard record. This struct is returned by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardRecordByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardRecordByUserId.htm)

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|UserId|string|The Product User ID associated with this record|
|Rank|real|Sorted position on leaderboard|
|Score|real|Leaderboard score|
|UserDisplayName|string|The latest display name seen for the user since they last time logged in. This is empty if the user does not have a display name set|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="LeaderboardDefinition">LeaderboardDefinition

  An leaderboard definition is represented by a struct and contains information about a single leaderboard definition. This struct is returned by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId.htm)

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|LeaderboardId|string|Unique ID to identify leaderboard.|
|StatName|string|Name of stat used to rank leaderboard.|
|StartTime|real|The POSIX timestamp for the start time, or EpicGames_LEADERBOARDS_TIME_UNDEFINED.|
|EndTime|real|The POSIX timestamp for the end time, or EpicGames_LEADERBOARDS_TIME_UNDEFINED.|
|Aggregation|real|Used to sort leaderboard. EpicGames_LA_Min, EpicGames_LA_Max, EpicGames_LA_Sum or EpicGames_LA_Latest|


<br><br>

---