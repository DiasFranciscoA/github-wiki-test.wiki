<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="User">User

  This is a module for handling the user account.

## Functions

  The following functions are provided to interact with this module:

* [GOG_User_DeleteUserData](#GOG_User_DeleteUserData)
* [GOG_User_GetAccessToken](#GOG_User_GetAccessToken)
* [GOG_User_GetGalaxyID](#GOG_User_GetGalaxyID)
* [GOG_User_GetRefreshToken](#GOG_User_GetRefreshToken)
* [GOG_User_GetSessionID](#GOG_User_GetSessionID)
* [GOG_User_GetUserData](#GOG_User_GetUserData)
* [GOG_User_GetUserDataByIndex](#GOG_User_GetUserDataByIndex)
* [GOG_User_GetUserDataCount](#GOG_User_GetUserDataCount)
* [GOG_User_IsLoggedOn](#GOG_User_IsLoggedOn)
* [GOG_User_IsUserDataAvailable](#GOG_User_IsUserDataAvailable)
* [GOG_User_ReportInvalidAccessToken](#GOG_User_ReportInvalidAccessToken)
* [GOG_User_RequestUserData](#GOG_User_RequestUserData)
* [GOG_User_SetUserData](#GOG_User_SetUserData)
* [GOG_User_SignedIn](#GOG_User_SignedIn)
* [GOG_User_SignInAnonymous](#GOG_User_SignInAnonymous)
* [GOG_User_SignInAnonymousTelemetry](#GOG_User_SignInAnonymousTelemetry)
* [GOG_User_SignInCredentials](#GOG_User_SignInCredentials)
* [GOG_User_SignInGalaxy](#GOG_User_SignInGalaxy)
* [GOG_User_SignInLauncher](#GOG_User_SignInLauncher)
* [GOG_User_SignInServerKey](#GOG_User_SignInServerKey)
* [GOG_User_SignInToken](#GOG_User_SignInToken)
* [GOG_User_SignOut](#GOG_User_SignOut)

## Structures

  This module exposes the following data structures:

* [GalaxyID](#GalaxyID)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_DeleteUserData">GOG_User_DeleteUserData

  Clears a property of user data storage.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_DeleteUserData(key)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the property of the user data storage.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_DeleteUserData"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|string|Name of the leaderboard|

<br>

**Example:**

```gml
GOG_User_DeleteUserData("BestScoresLeaderboard")
```
  The code sample above starts a task for deleting user data, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_DeleteUserData")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var name = async_load[?"name"]
    show_debug_message(" FindLeaderboard SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetAccessToken">GOG_User_GetAccessToken

  Returns the access token for current session.

<br>

**Syntax:**

```gml
GOG_User_GetAccessToken()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var accessToken = GOG_User_GetAccessToken()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetGalaxyID">GOG_User_GetGalaxyID

  Returns the ID of the user, provided that the user is signed in.

<br>

**Syntax:**

```gml
GOG_User_GetGalaxyID()
```

<br>

**Returns:**

```gml
struct (GalaxyID)
```

<br>

**Example:**

```gml
var myUsedID = GOG_User_GetGalaxyID()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetSessionID">GOG_User_GetSessionID

  Returns the ID of current session.
  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_User_GetSessionID()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var sessionID = GOG_User_GetSessionID()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetRefreshToken">GOG_User_GetRefreshToken

  Returns the refresh token for the current version.

<br>

**Syntax:**

```gml
GOG_User_GetRefreshToken()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var refreshToken = GOG_User_GetRefreshToken()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetUserData">GOG_User_GetUserData

  Returns an entry from the data storage of current user.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_GetUserData(key, userID)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the property of the user data storage.|
|userID|[GalaxyID](#GalaxyID)|The ID of the user. It can be omitted when reading own data.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
Discord_Core_Create(appId)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetUserDataByIndex">GOG_User_GetUserDataByIndex

  Returns a property from the user data storage by index.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_GetUserDataByIndex(index, userID)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of entries).|
|userID|[GalaxyID](#GalaxyID)|The ID of the user. It can be omitted when reading own data.|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|key|string|The name of the property of the user data storage.|
|value|string|The value of the property of the user data storage.|

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_User_GetUserDataCount(GOG_User_GetGalaxyID()) ; a ++ )
    draw_text(100,220+a*30,GOG_User_GetUserDataByIndex(a,GOG_User_GetGalaxyID()))
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_GetUserDataCount">GOG_User_GetUserDataCount

  Returns the number of entries in the user data storage.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_GetUserDataCount(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](#GalaxyID)|The ID of the user. It can be omitted when reading own data.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_User_GetUserDataCount(GOG_User_GetGalaxyID()) ; a ++ )
    draw_text(100,220+a*30,GOG_User_GetUserDataByIndex(a,GOG_User_GetGalaxyID()))
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_IsLoggedOn">GOG_User_IsLoggedOn

  Checks if the user is logged on to Galaxy backend services.

<br>

**Syntax:**

```gml
GOG_User_IsLoggedOn()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_User_IsLoggedOn())
{
   //User is logged, do something...
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_IsUserDataAvailable">GOG_User_IsUserDataAvailable

  Checks if user data exists.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_IsUserDataAvailable(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](#GalaxyID)|The ID of the user. It can be omitted when reading own data.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_User_IsUserDataAvailable())
{
   //User data is available, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_ReportInvalidAccessToken">GOG_User_ReportInvalidAccessToken

  Reports current access token as no longer working.

<br>

**Syntax:**

```gml
GOG_User_ReportInvalidAccessToken(accesstToken, info)
```

|Argument|Type|Description|
|----|----|----|
|accessToken|string|The invalid access token.|
|info|string|Additional information.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_User_ReportInvalidAccessToken(accesstToken,"A hacker wanna be...")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_RequestUserData">GOG_User_RequestUserData

  Retrieves/Refreshes user data storage.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_RequestUserData(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](#GalaxyID)|The ID of the user. It can be omitted when reading own data.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_RequestUserData"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_RequestUserData("BestScoresLeaderboard")
```
  The code sample above starts a task for requesting user data, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_RequestUserData")
{
    show_debug_message("RequestUserData SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SetUserData">GOG_User_SetUserData

  Creates or updates an entry in the user data storage.

> **:warning: REQUIREMENT**
>
> Retrieve the user data first by calling [GOG_User_RequestUserData](#GOG_User_RequestUserData).

<br>

**Syntax:**

```gml
GOG_User_SetUserData(key, value)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the property of the user data storage with the limit of 1023 bytes.|
|value|string|The value of the property to set with the limit of 4095 bytes.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SetUserData"`|
|userID|[GalaxyID](#GalaxyID)|The ID of the user.|

<br>

**Example:**

```gml
GOG_User_SetUserData("weapon", "sword");
```
  The code sample above starts a task for setting user data, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SetUserData")
{
    show_debug_message("User data was set for user {0}", async_load[? "userID"]);
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignedIn">GOG_User_SignedIn

  Checks if the user is signed in to Galaxy.
  The user should be reported as signed in as soon as the authentication process is finished.
  If the user is not able to sign in or gets signed out, there might be either a networking issue or a limited availability of Galaxy backend services.
  After loosing authentication the user needs to sign in again in order for the Galaxy Peer to operate.

<br>

**Syntax:**

```gml
GOG_User_SignedIn()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_User_SignedIn())
{
   //user signed in, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInAnonymous">GOG_User_SignInAnonymous

  Authenticates the Galaxy Game Server anonymously.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInAnonymous()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInAnonymous"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInAnonymous()
```
  The code sample above starts a task for signing in anonymously, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInAnonymous")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message(" SignInAnonymous SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInAnonymousTelemetry">GOG_User_SignInAnonymousTelemetry

  Authenticates the Galaxy Peer anonymously.
  This authentication method enables the peer to send anonymous telemetry events.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInAnonymousTelemetry()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInAnonymousTelemetry"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInAnonymousTelemetry()
```
  The code sample above starts a task for signing in anonymously (with anonymous telemetry), which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInAnonymousTelemetry")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message(" SignInAnonymousTelemetry SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInCredentials">GOG_User_SignInCredentials

  Authenticates the Galaxy Peer with specified user credentials.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInCredentials(login, password)
```

|Argument|Type|Description|
|----|----|----|
|login|string|The user's login.|
|password|string|The user's password.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInCredentials"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInServerKey(refreshToken)
```
  The code sample above starts a task for signing in with credentials, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInCredentials")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SignInToken SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInGalaxy">GOG_User_SignInGalaxy

  Authenticates the Galaxy Peer based on Galaxy Client authentication.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInGalaxy(requireOnline)
```

|Argument|Type|Description|
|----|----|----|
|requireOnline|bool|Indicates if sing in with Galaxy backend is required.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInGalaxy"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInGalaxy()
```
  The code sample above starts a task for signing in with galaxy client authentication, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInGalaxy")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message(" SignInGalaxy SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInLauncher">GOG_User_SignInLauncher

  Authenticates the Galaxy Peer based on launcher authentication.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInLauncher()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInLauncher"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInLauncher()
```
  The code sample above starts a task for signing in with launcher authentication, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInLauncher")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SignInLauncher SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInServerKey">GOG_User_SignInServerKey

  Authenticates the Galaxy Peer with a specified server key.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInServerKey(key)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The server key.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInServerKey"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInServerKey(key)
```
  The code sample above starts a task for signing in using a server key, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInServerKey")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SignInServerKey SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignInToken">GOG_User_SignInToken

  Authenticates the Galaxy Peer with refresh token.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_User_SignInToken(refreshToken)
```

|Argument|Type|Description|
|----|----|----|
|refreshToken|string|The refresh token obtained from Galaxy login page.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_User_SignInToken"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_User_SignInServerKey(refreshToken)
```
  The code sample above starts a task for signing in using a refresh token, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_User_SignInToken")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SignInToken SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_User_SignOut">GOG_User_SignOut

  Signs the Galaxy Peer out.

<br>

**Syntax:**

```gml
GOG_User_SignOut()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_User_SignOut()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GalaxyID">GalaxyID

  This structure represents a GOG ID (User or Lobby) and is used all across the GOG API as either a return value or function argument.

> <span class="warning">WARNING These values shouldn&#39;t be used or changed and are to be passed back into the extension to perform the desired actions.

|Key|Type|Description|
|----|----|----|
|ID|real|The real ID value.|
|IDType|real|The type of the ID.|


<br><br>

---