<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="ExternalUserInfo">ExternalUserInfo

  The external user info is represented by a struct and contains information about a single external user info. This struct is returned by the following functions:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyExternalUserInfoByAccountId.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyExternalUserInfoByAccountType.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyExternalUserInfoByIndex.htm)

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|DisplayName|string|The display name of the external account. Can be null|
|AccountId|string|The ID of the external account. Can be null|
|AccountType|real|The type of the external account, check constants EpicGames_EAT_*|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Heading">Heading

  The user info is represented by a struct and contains information about a single external user info. This struct is returned by the function [EpicGames_UserInfo_CopyUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyUserInfo.htm).

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|DisplayName|string|The display name. This may be null|
|Country|string|The name of the owner's country. This may be null|
|Nickname|string|A nickname/alias for the target user assigned by the local user. This may be null|
|PreferredLanguage|string|The ISO 639 language code for the user's preferred language. This may be null|
|AccountID|string|The Epic Account ID of the user|


<br><br>

---