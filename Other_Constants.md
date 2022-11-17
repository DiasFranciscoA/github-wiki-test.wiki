<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Logging_Category">EpicGames Logging Category

  These constants represent the available logging categories, and are to be used with the function:

* [EpicGames_Logging_SetLogLevel](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\New_Topic-copy.htm)

|EpicGames Logging Category Constant|Description|
|----|----|
|`EpicGames_LC_Core`|Low level logs unrelated to specific services|
|`EpicGames_LC_Auth`|Logs related to the Auth service|
|`EpicGames_LC_Friends`|Logs related to the Friends service|
|`EpicGames_LC_Presence`|Logs related to the Presence service|
|`EpicGames_LC_UserInfo`|Logs related to the UserInfo service|
|`EpicGames_LC_HttpSerialization`|Logs related to HTTP serialization|
|`EpicGames_LC_Ecom`|Logs related to the Ecommerce service|
|`EpicGames_LC_P2P`|Logs related to the P2P service|
|`EpicGames_LC_Sessions`|Logs related to the Sessions service|
|`EpicGames_LC_RateLimiter`|Logs related to rate limiting|
|`EpicGames_LC_PlayerDataStorage`|Logs related to the PlayerDataStorage service|
|`EpicGames_LC_Analytics`|Logs related to sdk analytics|
|`EpicGames_LC_Messaging`|Logs related to the messaging service|
|`EpicGames_LC_Connect`|Logs related to the Connect service|
|`EpicGames_LC_Overlay`|Logs related to the Overlay|
|`EpicGames_LC_Achievements`|Logs related to the Achievements service|
|`EpicGames_LC_Stats`|Logs related to the Stats service|
|`EpicGames_LC_UI`|Logs related to the UI service|
|`EpicGames_LC_Lobby`|Logs related to the lobby service|
|`EpicGames_LC_Leaderboards`|Logs related to the Leaderboards service|
|`EpicGames_LC_Keychain`|Logs related to an internal Keychain feature that the authentication interfaces use|
|`EpicGames_LC_IdentityProvider`|Logs related to external identity providers|
|`EpicGames_LC_TitleStorage`|Logs related to Title Storage|
|`EpicGames_LC_Mods`|Logs related to the Mods service|
|`EpicGames_LC_AntiCheat`|Logs related to the Anti-Cheat service|
|`EpicGames_LC_Reports`|Logs related to reports client|
|`EpicGames_LC_Sanctions`|Logs related to the Sanctions service|
|`EpicGames_LC_ProgressionSnapshots`|Logs related to the Progression Snapshot service|
|`EpicGames_LC_KWS`|Logs related to the Kids Web Services integration|
|`EpicGames_LC_RTC`|Logs related to the RTC API|
|`EpicGames_LC_RTCAdmin`|Logs related to the RTC Admin API|
|`EpicGames_LC_Inventory`|Logs related to the Inventory service|
|`EpicGames_LC_ReceiptValidator`|Logs related to the Receipt Validator API|
|`EpicGames_LC_CustomInvites`|Logs related to the Custom Invites API|
|`EpicGames_LC_ALL_CATEGORIES`|Not a real log category. Used by EOS_Logging_SetLogLevel to set the log level for all categories at the same time|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Logging_Level">EpicGames Logging Level

  These constants represent the available logging levels. When a log message is output, it has an associated log level. Messages will only be sent to the callback function if the message&#39;s associated log level is less than or equal to the configured log level for that category. Use these constants with:

* [EpicGames_Logging_SetLogLevel](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\New_Topic-copy.htm)

|EpicGames Logging Level Constant|Description|
|----|----|
|`EpicGames_LOG_Off`|---|
|`EpicGames_LOG_Fatal`|---|
|`EpicGames_LOG_Error`|---|
|`EpicGames_LOG_Warning`|---|
|`EpicGames_LOG_Info`|---|
|`EpicGames_LOG_Verbose`|---|
|`EpicGames_LOG_VeryVerbose`|---|


<br><br>

---