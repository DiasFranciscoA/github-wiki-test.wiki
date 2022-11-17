<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Auth">Auth

  The Auth Interface lets players (users) log into their Epic Account from your game (product) so they can access the features provided by  **Epic Account Services**  (EAS), such as Friends, Presence, UserInfo and Ecom interfaces. The  **[Auth Interface](https://dev.epicgames.com/docs/epic-account-services/auth-interface)**  handles Epic account-related interactions with EOS, providing the ability to authenticate users and obtain access tokens.

## Guides

  This guide provides details on the [Authentication Flow](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Guides\External_Login_Flow_Guide.htm).

## Functions

  These functions are provided for handling authentication:

* [EpicGames_Auth_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_AddNotifyLoginStatusChanged.htm)
* [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyIdToken.htm)
* [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm)
* [EpicGames_Auth_DeletePersistentAuth](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_DeletePersistentAuth.htm)
* [EpicGames_Auth_GetLoginStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_GetLoginStatus.htm)
* [EpicGames_Auth_GetSelectedAccountId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_GetSelectedAccountId.htm)
* [EpicGames_Auth_LinkAccount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_LinkAccount.htm)
* [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm)
* [EpicGames_Auth_Logout](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Logout.htm)
* [EpicGames_Auth_QueryIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_QueryIdToken.htm)
* [EpicGames_Auth_RemoveNotifyLoginStatusChanged](#EpicGames_Auth_RemoveNotifyLoginStatusChanged)
* [EpicGames_Auth_VerifyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_VerifyIdToken.htm)

## Constants

  These are the constants used by this API:

* [EAuth Scope Flags](Auth_Constants#EAuth_Scope_Flags)
* [ELogin Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\ELogin_Credential_Type.htm)
* [External Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\External_Credential_Type.htm)
* [Login Status](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\Login_Status.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="External_Login_Flow_Guide">External Login Flow Guide

  This is a detailed login flow for external accounts (the required credentials depend on the [External Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\External_Credential_Type.htm) used with the [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) API)

1. Game [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) calls with the `EOS_LCT_ExternalAuth` credential type.
2. [EpicGames_Auth_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_Login.htm) callback returns a status `EpicGames_InvalidUser` with a non-undefined EOS_ContinuanceToken in the EOS_Auth_LoginCallbackInfo data.
3. Game calls [EpicGames_Auth_LinkAccount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_LinkAccount.htm) with the EOS_ContinuanceToken to initiate the login flow for linking the platform account with the user&#39;s Epic account.
4. EOS SDK automatically opens the local default web browser and takes the user to the Epic account portal web page.
      <ol>
        <li>The user is able to login to their existing Epic account or create a new account if needed.</li>
        <li>In the meantime, EOS SDK will internally keep polling the backend for a completion status of the login flow.</li>
      </ol>

5. The user is able to login to their existing Epic account or create a new account if needed.
6. In the meantime, EOS SDK will internally keep polling the backend for a completion status of the login flow.
7. Once user completes the login, cancels it or if the login flow times out, [EpicGames_Auth_LinkAccount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_LinkAccount.htm) invokes the completion callback to the caller.
8. If the user was logged in successfully, `EpicGames_Success` is returned in the callback event. Otherwise, an error result code is returned accordingly.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_AddNotifyLoginStatusChanged">EpicGames_Auth_AddNotifyLoginStatusChanged

  Register to receive login status updates.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_AddNotifyLoginStatusChanged/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_AddNotifyLoginStatusChanged()
```

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Auth_AddNotifyLoginStatusChanged"`|
|CurrentStatus|[EpicGames Login Status](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\Login_Status.htm)|The status at the time of the notification|
|PrevStatus|[EpicGames Login Status](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\Login_Status.htm)|The status prior to the change|

<br>

**Example:**

```gml
identifier = EpicGames_Auth_AddNotifyLoginStatusChanged()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Auth_AddNotifyLoginStatusChanged")
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_CopyIdToken">EpicGames_Auth_CopyIdToken

  Fetch an ID token for an Epic Account ID. ID tokens are used to securely verify user identities with online services. The most common use case is using an ID token to authenticate the local user by their selected account ID, which is the account ID that should be used to access any game-scoped data for the current application. An ID token for the selected account ID of a locally authenticated user will always be readily available. To retrieve it for the selected account ID, you can use [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyIdToken.htm) directly after a successful user login.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_CopyIdToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_CopyIdToken/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_CopyIdToken(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the user being queried.|

<br>

**Returns:**

```gml
Struct
```

|key|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|JsonWebToken|string|The ID token as a Json Web Token (JWT) string.|
|AccountId|string|The Epic Account ID described by the ID token. Use EpicGames_EpicAccountId_FromString to populate this field when validating a received ID token.|

<br>

**Example:**

```gml
var struct = EpicGames_Auth_CopyIdToken(accountID)
if(struct.status == EpicGames_Success)
{
    JsonWebToken = struct.JsonWebToken
}
```
  The above code will show an example of how the function should be used. The token associated with the provided account id is returned inside the struct, alongside other useful information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_CopyUserAuthToken">EpicGames_Auth_CopyUserAuthToken

  Fetch a user auth token for an Epic Account ID. A user authentication token allows any code with possession (backend/client) to perform certain actions on behalf of the user. Because of this, for the purposes of user identity verification, the [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EpicGames_Auth_CopyIdToken.htm) should be used instead.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_CopyUserAuthToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_CopyUserAuthToken/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_CopyUserAuthToken(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the user being queried|

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|JsonWebToken|string|The ID token as a Json Web Token (JWT) string|
|AccountId|string|The Epic Account ID associated with this auth token|
|AccessToken|string|Access token for the current user login session|
|App|string|Name of the app related to the client ID involved with this token|
|AuthType|real|Type of auth token (EpicGames_ATT_Client or EpicGames_ATT_User)|
|ClientId|string|Client ID that requested this token|
|ExpiresAt|string|Absolute time in UTC before the access token expires, in ISO 8601 format|
|ExpiresIn|real|Time before the access token expires, in seconds, relative to the call to [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm)|
|RefreshToken|string|Refresh token.|
|RefreshExpiresAt|string|Absolute time in UTC before the refresh token expires, in ISO 8601 format|
|RefreshExpiresIn|real|Time before the access token expires, in seconds, relative to the call to [EpicGames_Auth_CopyUserAuthToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyUserAuthToken.htm)|

<br>

**Example:**

```gml
var struct = EpicGames_Auth_CopyUserAuthToken(accountID)
if(struct.status == EpicGames_Success)
{
     var AccessToken = struct.AccessToken
}
```
  The above code will show an example of how the function should be used. The access token associated with the provided account id is returned inside the struct along side other useful information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_DeletePersistentAuth">EpicGames_Auth_DeletePersistentAuth

  Deletes a previously received and locally stored persistent auth access token for the currently logged in user of the local device. On Desktop and Mobile platforms, the access token is deleted from the keychain of the local user and a backend request is made to revoke the token on the authentication server. On Console platforms, even though the caller is responsible for storing and deleting the access token on the local device, this function should still be called with the access token before its deletion to make the best effort in attempting to also revoke it on the authentication server. If the function would fail on Console, the caller should still proceed as normal to delete the access token locally as intended.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_DeletePersistentAuth](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_DeletePersistentAuth/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_DeletePersistentAuth(refreshToken)
```

|Argument|Type|Description|
|----|----|----|
|refreshToken|string|A long-lived refresh token that is used with the `EpicGames_LCT_PersistentAuth` login type and is to be revoked from the authentication server. Only used on Console platforms. On Desktop and Mobile platforms, set this parameter to `undefined`.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Auth_DeletePersistentAuth(refreshtoken)
```
  The above code will show an example of how the function should be used. The refresh token provided will be revoked and invalidated.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_GetLoginStatus">EpicGames_Auth_GetLoginStatus

  Fetches the login status for an Epic Account ID.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_GetLoginStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_GetLoginStatus/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_GetLoginStatus(accountId)
```

|Argument|Type|Description|
|----|----|----|
|accountId|string|The Epic Account ID of the user being queried|

<br>

**Returns:**

```gml
real (EpicGames Login Status)
```

<br>

**Example:**

```gml
switch(EpicGames_Auth_GetLoginStatus(AccountID))
{
    case EpicGames_LS_NotLoggedIn:
        draw_text(100,190,"LoginStatus: NotLoggedIn");
    break;

    case EpicGames_LS_UsingLocalProfile:
        draw_text(100,190,"LoginStatus: UsingLocalProfile");
    break;

    case EpicGames_LS_LoggedIn:
        draw_text(100,190,"LoginStatus: LoggedIn");
    break;
}
```
  The above code will show an example of how the function should be used. A login status constant is returned and checked against the provided builtin constants.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_GetSelectedAccountId">EpicGames_Auth_GetSelectedAccountId

  Fetch the selected account ID to the current application for a local authenticated user.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_GetSelectedAccountId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_GetSelectedAccountId/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_GetSelectedAccountId(account)
```

|Argument|Type|Description|
|----|----|----|
|account|string|The selected account ID corresponding to the given account ID.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var _accountID = EpicGames_Auth_GetSelectedAccountId(accountID)
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_LinkAccount">EpicGames_Auth_LinkAccount

  Link external account by continuing previous login attempt with a continuance token. On Desktop and Mobile platforms, the user will be presented the Epic Account Portal to resolve their identity. On Console, the user will login to their Epic Account using an external device, e.g. a mobile device or a desktop PC, by browsing to the presented authentication URL and entering the device code presented by the game on the console. On success, the user will be logged in at the completion of this action. This will commit this external account to the Epic Account and cannot be undone in the SDK.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_LinkAccount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_LinkAccount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_LinkAccount(accountID, scope_flags)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the logged in local user whose Epic Account will be linked with the local Nintendo NSA ID Account. By default set to `undefined`.|
|scope_flags|[EAuth Scope Flags](Auth_Constants#EAuth_Scope_Flags)|Combination of the enumeration flags to specify how the account linking operation will be performed.|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Auth_LinkAccount"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|AccountID|string|The epic account ID used upon calling the function that generated this callback.|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Auth_Login(
                accountID,
                EpicGames_AS_BasicProfile | EpicGames_AS_FriendsList | EpicGames_AS_Presence)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Auth_LinkAccount")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_Login">EpicGames_Auth_Login

  Login/Authenticate with user credentials.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_Login](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_Login/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_Login(type, scope_flags, id, token, external_type)
```

|Argument|Type|Description|
|----|----|----|
|type|[ELogin Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\ELogin_Credential_Type.htm)|Type of login. Needed to identify the auth method to use|
|scope_flags|[EAuth Scope Flags](Auth_Constants#EAuth_Scope_Flags)|Auth scope flags are permissions to request from the user while they are logging in. This is a bitwise-or union (|, pipe symbol) of [EAuth Scope Flags](Auth_Constants#EAuth_Scope_Flags).|
|id|string|ID of the user logging in, based on [ELogin Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\ELogin_Credential_Type.htm)|
|token|string|Credentials or token related to the user logging in|
|external_type|[External Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\External_Credential_Type.htm)|Type of external login. Needed to identify the external auth method to use. Used when login type is set to `EpicGames_LCT_ExternalAuth`, ignored otherwise (see [External Login Flow Guide](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Guides\External_Login_Flow_Guide.htm) for more details)|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Auth_Login"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|
|AccountID|string|The Epic Account ID of the local user who has logged in|
|SelectedAccountId|string|The Epic Account ID that has been previously selected to be used for the current application. Applications should use this ID to authenticate with online backend services that store game-scoped data for users. Only when status is success :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
identifier = EpicGames_Auth_Login(
                EpicGames_LCT_ExchangeCode,
                EpicGames_AS_BasicProfile | EpicGames_AS_FriendsList | EpicGames_AS_Presence,
                "",
                code,
                noone)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Auth_Login")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_Logout">EpicGames_Auth_Logout

  Signs the player out of the online service.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_Logout](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_Logout/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_Logout(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local user who is being logged out|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Auth_Logout"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Auth_Logout(accountID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Auth_Logout")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_QueryIdToken">EpicGames_Auth_QueryIdToken

  Query the backend for an ID token that describes one of the merged account IDs of a local authenticated user. The ID token can be used to impersonate a merged account ID when communicating with online services. An ID token for the selected account ID of a locally authenticated user will always be readily available and does not need to be queried explicitly.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_QueryIdToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_QueryIdToken/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_QueryIdToken(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local authenticated user.|
|accountID_target|string|The target Epic Account ID for which to query an ID token. This account id may be the same as the input LocalUserId or another merged account id associated with the local user's Epic account. An ID token for the selected account id of a locally authenticated user will always be readily available. To retrieve it for the selected account ID, you can use [EpicGames_Auth_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_CopyIdToken.htm) directly after a successful user login.|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Auth_QueryIdToken"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Auth_QueryIdToken(accountID,accountID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Auth_QueryIdToken")
if(async_load[? "identifier"] = identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"])
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Auth_RemoveNotifyLoginStatusChanged">EpicGames_Auth_RemoveNotifyLoginStatusChanged

  Unregister from receiving login status updates.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Auth_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Auth/EOS_Auth_RemoveNotifyLoginStatusChanged/index.html)

<br>

**Syntax:**

```gml
EpicGames_Auth_RemoveNotifyLoginStatusChanged(id)
```

|Argument|Type|Description|
|----|----|----|
|id|real|handle ID representing the registered callback (from [EpicGames_Auth_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EpicGames_Auth_AddNotifyLoginStatusChanged.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml

var handle = EpicGames_Auth_AddNotifyLoginStatusChanged()
//...
//...later
//...
EpicGames_Auth_RemoveNotifyLoginStatusChanged(handle)
```
  The code sample above enables the login status notifications ([EpicGames_Auth_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\EOS_Auth_AddNotifyLoginStatusChanged.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---