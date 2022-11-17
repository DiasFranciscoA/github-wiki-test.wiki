<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Connect">Connect

  The [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface) enables an external identity provider to integrate with and use the  **Epic Online Services**  (EOS) ecosystem.

## Functions

  These functions are provided for handling connectivity:

* [EpicGames_Connect_AddNotifyAuthExpiration](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyAuthExpiration.htm)
* [EpicGames_Connect_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyLoginStatusChanged.htm)
* [EpicGames_Connect_CopyIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_CopyIdToken.htm)
* [EpicGames_Connect_CopyProductUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_CopyProductUserInfo.htm)
* [EpicGames_Connect_CreateUser](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_CreateUser.htm)
* [EpicGames_Connect_GetLoginStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_GetLoginStatus.htm)
* [EpicGames_Connect_Login](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_Login.htm)
* [EpicGames_Connect_RemoveNotifyAuthExpiration](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_RemoveNotifyAuthExpiration.htm)
* [EpicGames_Connect_RemoveNotifyLoginStatusChanged](#EpicGames_Connect_RemoveNotifyLoginStatusChanged)

## Structures

  These are the structures used by this API:

* [ExternalAccountInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\Structures\ExternalAccountInfo.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Connect_AddNotifyAuthExpiration">EpicGames_Connect_AddNotifyAuthExpiration

  Register to receive upcoming authentication expiration notifications. Notification is approximately 10 minutes prior to expiration. Call EpicGames_Connect_Login again with valid third party credentials to refresh access.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_AddNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyAuthExpiration/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_AddNotifyAuthExpiration()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"EpicGames_Connect_AddNotifyAuthExpiration"`|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_AddNotifyAuthExpiration()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Connect_AddNotifyAuthExpiration")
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

# <a name="EpicGames_Connect_AddNotifyLoginStatusChanged">EpicGames_Connect_AddNotifyLoginStatusChanged

  Register to receive user login status updates.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyLoginStatusChanged/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_AddNotifyLoginStatusChanged()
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
|type|string|The string `"EpicGames_Connect_AddNotifyLoginStatusChanged"`|
|CurrentStatus|[EpicGames Login Status](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\Login_Status.htm)|The status at the time of the notification|
|PrevStatus|[EpicGames Login Status](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\Login_Status.htm)|The status prior to the change|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_AddNotifyLoginStatusChanged()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Connect_AddNotifyLoginStatusChanged")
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

# <a name="EpicGames_Connect_CopyIdToken">EpicGames_Connect_CopyIdToken

  Fetches an ID token for a Product User ID.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_CopyIdToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyIdToken/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_CopyIdToken(user)
```

|Argument|Description|
|----|----|
|user|The local Product User ID whose ID token should be copied.|

<br>

**Returns:**

```gml
struct
```

|keys|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|JsonWebToken|string|The ID token as a Json Web Token (JWT) string.|
|ProductUserId|string|The Product User ID described by the ID token.|

<br>

**Example:**

```gml
var struct = EpicGames_Connect_CopyIdToken(user)
if(struct.status = EpicGames_Success)
{
    JsonWebToken = struct.JsonWebToken
}
```
  The above code will show an example of how the function should be used. The JWT associated with the provided product user id is returned inside the struct, alongside other useful information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Connect_CopyProductUserInfo">EpicGames_Connect_CopyProductUserInfo

  Fetch information about a Product User, using the external account that they most recently logged in with as the reference.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_CopyProductUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyProductUserInfo/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_CopyProductUserInfo(userID_target)
```

|Argument|Description|
|----|----|
|userID_target|Product user ID to look for when copying external account info from the cache.|

<br>

**Returns:**

```gml
struct (ExternalAccountInfo)
```

<br>

**Example:**

```gml
var struct = EpicGames_Connect_CopyProductUserInfo(userID_target)
if(struct.status = EpicGames_Success)
{
    // access the data here
}
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Connect_CreateUser">EpicGames_Connect_CreateUser

  Create an account association with the Epic Online Service as a product user given their external auth credentials.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_CreateUser](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CreateUser/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_CreateUser()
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
|type|string|The string `"EpicGames_Connect_CreateUser"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|
|LocalUserId|string|If the operation succeeded, this is the Product User ID of the local user who was created. :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_CreateUser()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Connect_CreateUser")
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

# <a name="EpicGames_Connect_GetLoginStatus">EpicGames_Connect_GetLoginStatus

  Fetches the login status for an Product User ID. This Product User ID is considered logged in as long as the underlying access token has not expired.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_GetLoginStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_GetLoginStatus/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_GetLoginStatus(user)
```

|Argument|Type|Description|
|----|----|----|
|user|string|The Product User ID of the user being queried.|

<br>

**Returns:**

```gml
(real) EpicGames Login Status
```

<br>

**Example:**

```gml
if(EpicGames_Connect_GetLoginStatus(user) == EpicGames_LS_LoggedIn)
    show_debug_message(user + ": is logged")
else
    show_debug_message(user + ": not logged")
```
  The above code will show an example of how the function should be used. A login status constant is returned and checked against the provided builtin constants.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Connect_Login">EpicGames_Connect_Login

  Login/Authenticate given a valid set of external auth credentials.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_Login](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_Login/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_Login(type, access_token, display_name)
```

|Argument|Type|Description|
|----|----|----|
|type|[External Credential Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Auth\Constants\External_Credential_Type.htm)|Type of external login; identifies the auth method to use.|
|access_token|string|External token associated with the user logging in.|
|display_name|string|The user's display name on the identity provider systems.|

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
|type|string|The string `"EpicGames_Connect_Login"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|
|LocalUserId|string|If the operation succeeded, this is the Product User ID of the local user who logged in. :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_Login()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Connect_Login")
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

# <a name="EpicGames_Connect_RemoveNotifyAuthExpiration">EpicGames_Connect_RemoveNotifyAuthExpiration

  Unregister from receiving expiration notifications.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_RemoveNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyAuthExpiration/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_RemoveNotifyAuthExpiration(id)
```

|Argument|Type|Description|
|----|----|----|
|id|real|The handle representing the registered callback (return by [EpicGames_Connect_AddNotifyAuthExpiration](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyAuthExpiration.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
AddNotifyAuthExpiration_id = EpicGames_Connect_AddNotifyAuthExpiration()
//...
//...Later
//...
EpicGames_Connect_RemoveNotifyAuthExpiration(AddNotifyAuthExpiration_id)
```
  The code sample above enables the auth expiration notifications ([EpicGames_Connect_AddNotifyAuthExpiration](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyAuthExpiration.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Connect_RemoveNotifyLoginStatusChanged">EpicGames_Connect_RemoveNotifyLoginStatusChanged

  Unregister from receiving user login status updates.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Connect_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyLoginStatusChanged/index.html)

<br>

**Syntax:**

```gml
EpicGames_Connect_RemoveNotifyLoginStatusChanged(Id)
```

|Argument|Type|Description|
|----|----|----|
|Id|real|The handle representing the registered callback (return by [EpicGames_Connect_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyLoginStatusChanged.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
NotifyLoginStatusChanged_id = EpicGames_Connect_AddNotifyLoginStatusChanged()
//...
//...Later
//...
EpicGames_Connect_RemoveNotifyLoginStatusChanged(NotifyLoginStatusChanged_id)
```
  The code sample above enables the login status changed notifications ([EpicGames_Connect_AddNotifyLoginStatusChanged](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Connect\EOS_Connect_AddNotifyLoginStatusChanged.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---