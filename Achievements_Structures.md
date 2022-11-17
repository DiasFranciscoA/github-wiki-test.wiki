<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="PlayerAchievement">PlayerAchievement

  A player achievement is represented by a struct and contains information about a single player achievement. This struct is returned by the following functions:

* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EpicGames_Achievements_CopyPlayerAchievementByAchievementId.htm)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EpicGames_Achievements_CopyPlayerAchievementByIndex.htm)

  The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if you pass an invalid user ID;

|Member|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The result value of the task|
|status_message|string|Text representation of the status code|
|AchievementId|string|This achievement's unique identifier|
|Progress|real|Progress towards completing this achievement (as a percentage)|
|UnlockTime|string|The POSIX timestamp when the achievement was unlocked. If the achievement has not been unlocked, this value will be EpicGames_ACHIEVEMENTS_ACHIEVEMENT_UNLOCKTIME_UNDEFINED|
|StatInfoCount|string|The number of player stat info entries associated with this achievement|
|StatInfo :eight_pointed_black_star: TODO|array|Array of EpicGames_Achievements_PlayerStatInfo structures containing information about stat thresholds used to unlock the achievement and the player's current values for those stats|
|DisplayName|string|Localized display name for the achievement based on this specific player's current progress on the achievement|
|Description|string|Localized description for the achievement based on this specific player's current progress on the achievement|
|IconURL|string|URL of an icon to display for the achievement based on this specific player's current progress on the achievement. This may be null if there is no data configured in the developer portal|
|FlavorText|string|Localized flavor text that can be used by the game in an arbitrary manner. This may be null if there is no data configured in the developer portal|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="AchievementDefinition">AchievementDefinition

  An achievement definition is represented by a struct and contains information about a single achievement definition with localized text. This struct is returned by the following functions:

* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId.htm)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex.htm)

  The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if any of the userid options are incorrect;

|Member|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The result value of the task|
|status_message|string|Text representation of the status code|
|AchievementId|string|Achievement ID that can be used to uniquely identify the achievement|
|UnlockedDisplayName|string|Localized display name for the achievement when it has been unlocked|
|UnlockedDescription|string|Localized description for the achievement when it has been unlocked|
|LockedDisplayName|string|Localized display name for the achievement when it is locked or hidden|
|LockedDescription|string|Localized description for the achievement when it is locked or hidden|
|FlavorText|string|Localized flavor text that can be used by the game in an arbitrary manner. This may be null if there is no data configured in the development portal|
|UnlockedIconURL|string|URL of an icon to display for the achievement when it is unlocked. This may be null if there is no data configured in the development portal|
|LockedIconURL|string|URL of an icon to display for the achievement when it is locked or hidden. This may be null if there is no data configured in the development portal|
|bIsHidden|bool|true if the achievement is hidden; false otherwise|


<br><br>

---