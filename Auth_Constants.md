<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Login_Status">Login Status

  These constants are used to describe the Login status of a given account or connection and are returned by the following functions:

* [EpicGames_Auth_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_AddNotifyLoginStatusChanged.htm) :information_source: CALLBACK
* [EpicGames_Auth_GetLoginStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_GetLoginStatus.htm)
* [EpicGames_Connect_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyLoginStatusChanged.htm) :information_source: CALLBACK
* [EpicGames_Connect_GetLoginStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_GetLoginStatus.htm)

|Login Status Constant|Description|
|----|----|
|`EpicGames_LS_NotLoggedIn`|Player has not logged in or chosen a local profile|
|`EpicGames_LS_UsingLocal`|Player is using a local profile but is not logged in|
|`EpicGames_LS_LoggedIn`|Player has been validated by the platform specific authentication service|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="External_Credential_Type">External Credential Type

  List of the supported identity providers to authenticate a user. The type of authentication token is specific to each provider. Tokens in string format should be passed as-is to the function.

|Argument|Description|
|----|----|
|`EpicGames_ECT_EPIC`|Epic Account Services Token Using ID Token is preferred, retrieved with [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyIdToken.htm) that returns **JsonWebToken** . Using Auth Token is supported for backwards compatibility, retrieved with [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm) that returns **AccessToken** . Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_STEAM_APP_TICKET`|Steam Encrypted App Ticket Generated using the **RequestEncryptedAppTicket** API of Steamworks SDK. The retrieved App is then passed into the [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) or [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm) APIs.|
|`EpicGames_ECT_PSN_ID_TOKEN`|PlayStation(TM)Network ID Token Retrieved from the PlayStation(R) SDK. Please see first-party documentation for additional information. Supported with [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm), [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_XBL_XSTS_TOKEN`|Xbox Live XSTS Token Retrieved from the GDK and XDK. Please see first-party documentation for additional information. Supported with [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm), [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_DISCORD_ACCESS_TOKEN`|Discord Access Token Retrieved using the **GetOAuth2Token** API of Discord SDK. Supported with [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm).|
|`EpicGames_ECT_GOG_SESSION_TICKET`|GOG Galaxy Encrypted App Ticket Generated using the **RequestEncryptedAppTicket** API of GOG Galaxy SDK. The retrieved App is then passed into the [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) API.|
|`EpicGames_ECT_NINTENDO_ID_TOKEN`|Nintendo Account ID Token Identifies a Nintendo user account and is acquired through web flow authentication where the local user logs in using their email address/sign-in ID and password. This is the common Nintendo account that users login with outside the Nintendo Switch device. Supported with [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm), [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_NINTENDO_NSA_ID_TOKEN`|Nintendo Service Account ID Token (NSA ID) The NSA ID identifies uniquely the local Nintendo Switch device. The authentication token is acquired locally without explicit user credentials. As such, it is the primary authentication method for seamless login on Nintendo Switch. The NSA ID is not exposed directly to the user and does not provide any means for login outside the local device. Because of this, Nintendo Switch users will need to link their Nintendo Account or another external user account to their Product User ID in order to share their game progression across other platforms. Otherwise, the user will not be able to login to their existing Product User ID on another platform due to missing login credentials to use. It is recommended that the game explicitly communicates this restriction to the user so that they will know to add the first linked external account on the Nintendo Switch device and then proceed with login on another platform. In addition to sharing cross-platform game progression, linking the Nintendo Account or another external account will allow preserving the game progression permanently. Otherwise, the game progression will be tied only to the local device. In case the user loses access to their local device, they will not be able to recover the game progression if it is only associated with this account type. Supported with [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm), [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_UPLAY_ACCESS_TOKEN`|Uplay Access Token|
|`EpicGames_ECT_OPENID_ACCESS_TOKEN`|OpenID Provider Access Token Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_DEVICEID_ACCESS_TOKEN`|Device ID access token that identifies the current locally logged in user profile on the local device. The local user profile here refers to the operating system user login, for example the user's Windows Account or on a mobile device the default active user profile. This credential type is used to automatically login the local user using the EOS Connect Device ID feature. The intended use of the Device ID feature is to allow automatically logging in the user on a mobile device and to allow playing the game without requiring the user to necessarily login using a real user account at all. This makes a seamless first-time experience possible and allows linking the local device with a real external user account at a later time, sharing the same EpicGames_ProductUserId that is being used with the Device ID feature. Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_APPLE_ID_TOKEN`|Apple ID Token; Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_GOOGLE_ID_TOKEN`|Google ID Token; Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_OCULUS_USERID_NONCE`|Oculus User ID and Nonce (call **ovr_User_GetUserProof** , to retrieve the nonce). Then pass the local User ID and the Nonce as a "{UserID}|{Nonce}" formatted string for the [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm) Token parameter. Note that in order to successfully retrieve a valid non-zero id for the local user using **ovr_User_GetUser** , your Oculus App needs to be configured in the Oculus Developer Dashboard to have the User ID feature enabled. Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_ITCHIO_JWT`|itch.io JWT Access Token. Use the itch.io app manifest to receive a JWT access token for the local user via the ITCHIO_API_KEY process environment variable. The itch.io access token is valid for 7 days after which the game needs to be restarted by the user as otherwise EOS Connect authentication session can no longer be refreshed. Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_ITCHIO_KEY`|itch.io Key Access Token. This access token type is retrieved through the OAuth 2.0 authentication flow for the itch.io application. Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_EPIC_ID_TOKEN`|Epic Games ID Token. Acquired using [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyIdToken.htm) that returns **JsonWebToken** . Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|
|`EpicGames_ECT_AMAZON_ACCESS_TOKEN`|Amazon Access Token. Supported with [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm).|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="ELogin_Credential_Type">ELogin Credential Type

  These constants represent all possible types of login methods, availability depends on permissions granted to the client.

|Argument|Description|
|----|----|
|`EpicGames_LCT_Password`|The argument to be passed in|
|`EpicGames_LCT_ExchangeCode`|A short-lived one-time use exchange code to login the local user. When started, the application is expected to consume the exchange code by using the [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) API as soon as possible. This is needed in order to authenticate the local user before the exchange code would expire. Attempting to consume an already expired exchange code will return `AuthExchangeCodeNotFound` error by the [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) API.|
|`EpicGames_LCT_PersistentAuth`|Desktop and Mobile only; deprecated on Console platforms in favor of EOS_LCT_ExternalAuth login method. Long-lived access token that is stored on the local device to allow persisting a user login session over multiple runs of the application. When using this login type, if an existing access token is not found or it is invalid or otherwise expired, the error result `EpicGames_InvalidAuth` is returned. On Console platforms, after a successful login using the `EOS_LCT_DeviceCode` login type, the persistent access token is retrieved using the [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm) API and stored by the application for the currently logged in user of the local device.|
|`EpicGames_LCT_DeviceCode`|Deprecated and no longer used.|
|`EpicGames_LCT_Developer`|Login with named credentials hosted by the EOS SDK Developer Authentication Tool.|
|`EpicGames_LCT_RefreshToken`|Refresh token that was retrieved from a previous call to [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) API in another local process context. Mainly used in conjunction with custom launcher applications. in-between that requires authenticating the user before eventually starting the actual game client application. In such scenario, an intermediate launcher will log in the user by consuming the exchange code it received from the Epic Games Launcher. To allow the game client to also authenticate the user, it can copy the refresh token using the [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm) API and pass it via launch parameters to the started game client. The game client can then use the refresh token to log in the user.|
|`EpicGames_LCT_AccountPortal`|Desktop and Mobile only. Initiate a login through the Epic account portal. for example when starting the application through a proprietary ecosystem launcher or otherwise.|
|`EpicGames_LCT_ExternalAuth`|Login using external account provider credentials, such as Steam, PlayStation(TM)Network, Xbox Live, or Nintendo. This is the intended login method on Console. On Desktop and Mobile, used when launched through any of the commonly supported platform clients (see the [External Login Flow Guide](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Guides\External_Login_Flow_Guide.htm) for more details)|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EAuth_Scope_Flags">EAuth Scope Flags

  List of the supported scope flags associated with the login API calls:

* [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm)
* [EpicGames_Auth_LinkAccount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_LinkAccount.htm)

|EAuth Scope Flags|Description|
|----|----|
|`EpicGames_AS_NoFlags`||
|`EpicGames_AS_BasicProfile`|Permissions to see your account ID, display name, language and country|
|`EpicGames_AS_FriendsList`|Permissions to see a list of your friends who use this application|
|`EpicGames_AS_Presence`|Permissions to set your online presence and see presence of your friends|
|`EpicGames_AS_FriendsManagement`|Permissions to manage the Epic friends list. This scope is restricted to Epic first party products, and attempting to use it will result in authentication failures.|
|`EpicGames_AS_Email`|Permissions to see email in the response when fetching information for a user. This scope is restricted to Epic first party products, and attempting to use it will result in authentication failures.|


<br><br>

---