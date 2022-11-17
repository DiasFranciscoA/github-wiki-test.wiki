<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="User_Info">User Info

  Each  **Epic Online Services**  (EOS) user account has a unique identifier that the service uses internally to refer to the account. The [User Info Interface](https://dev.epicgames.com/docs/epic-account-services/eos-user-info-interface) bridges the gap between the user&#39;s account identifier and information about the user, such as display name, country and preferred language, and so on. You can retrieve this information for both remote users and logged-in, local users.

## Functions

  These functions are provided for handling user info:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByAccountId.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByAccountType.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByIndex.htm)
* [EpicGames_UserInfo_CopyUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyUserInfo.htm)
* [EpicGames_UserInfo_GetExternalUserInfoCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_GetExternalUserInfoCount.htm)
* [EpicGames_UserInfo_QueryUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_QueryUserInfo.htm)
* [EpicGames_UserInfo_QueryUserInfoByDisplayName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_QueryUserInfoByDisplayName.htm)
* [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount)

## Structures

  These are the structures used by this API:

* [ExternalUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\Structures\ExternalUserInfo.htm)
* [UserInfo](UserInfo_Structures#Heading)

## Constants

  These are the constants used by this API:

* [ExternalAccountType](UserInfo_Constants#ExternalAccountType)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_CopyExternalUserInfoByAccountId">EpicGames_UserInfo_CopyExternalUserInfoByAccountId

  Fetches an external user info for a given external account ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_CopyExternalUserInfoByAccountId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountId/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_CopyExternalUserInfoByAccountId(accountID, accountID_target, accountID_external)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|
|accountID_external|string|The external account ID associated with the (external) user info to retrieve from the cache; cannot be null|

<br>

**Returns:**

```gml
struct (ExternalUserInfo)
```

<br>

**Example:**

```gml
var struct = EpicGames_UserInfo_CopyExternalUserInfoByAccountId(accountID,accountID_target,accountID_external)

if(struct.status == ESO_Success)
{
     DisplayName = struct.DisplayName
}

```
  The above code will show an example of how the function should be used. The external user info data is returned given the provided accountID.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_CopyExternalUserInfoByAccountType">EpicGames_UserInfo_CopyExternalUserInfoByAccountType

  Fetches an external user info for a given external account type.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_CopyExternalUserInfoByAccountType](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountType/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_CopyExternalUserInfoByAccountType(accountID,accountID_target,accountType)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|
|accountType|[ExternalAccountType](UserInfo_Constants#ExternalAccountType)|Account type of the external user info to retrieve from the cache|

<br>

**Returns:**

```gml
struct (ExternalUserInfo)
```

<br>

**Example:**

```gml
var struct = EpicGames_UserInfo_CopyExternalUserInfoByAccountType(accountID,accountID_target,accountType)

if(struct.status == ESO_Success)
{
     DisplayName = struct.DisplayName
}

```
  The above code will show an example of how the function should be used. The external user info data is returned given the provided account type.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_CopyExternalUserInfoByIndex">EpicGames_UserInfo_CopyExternalUserInfoByIndex

  Fetches an external user info from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_CopyExternalUserInfoByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_CopyExternalUserInfoByIndex(accountID, accountID_target, index)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|
|index|real|Index of the external user info to retrieve from the cache|

<br>

**Returns:**

```gml
struct (ExternalUserInfo)
```

<br>

**Example:**

```gml
var count = EpicGames_UserInfo_GetExternalUserInfoCount(accountID,accountID_target)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_UserInfo_CopyExternalUserInfoByIndex(i)
    DisplayName = struct.DisplayName
}
```
  The above code will show an example of how the function should be used. The external user info data is returned given the provided index (from a cached array).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_CopyUserInfo">EpicGames_UserInfo_CopyUserInfo

  This function is used to immediately retrieve a copy of user information based on an Epic Account ID, cached by a previous call to [EpicGames_UserInfo_QueryUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_QueryUserInfo.htm).

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_CopyUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyUserInfo/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_CopyUserInfo(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|

<br>

**Returns:**

```gml
struct (UserInfo)
```

<br>

**Example:**

```gml
var struct = EpicGames_UserInfo_CopyUserInfo();
if(struct.status == EpicGames_Success)
{
     nickname = struct.Nickname
}
```
  The above code will show an example of how the function should be used. The user info data is returned given the provided accountID.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_GetExternalUserInfoCount">EpicGames_UserInfo_GetExternalUserInfoCount

  Fetch the number of external user information that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_GetExternalUserInfoCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_GetExternalUserInfoCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_GetExternalUserInfoCount(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_UserInfo_GetExternalUserInfoCount(accountID,accountID_target)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_UserInfo_CopyExternalUserInfoByIndex(i)
    DisplayName = struct.DisplayName
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](#EpicGames_UserInfo_QueryUserInfoByExternalAccount), the function [EpicGames_UserInfo_GetExternalUserInfoCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_GetExternalUserInfoCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_UserInfo_CopyExternalUserInfoByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UserInfo_QueryUserInfo">EpicGames_UserInfo_QueryUserInfo

  This function is used to start an asynchronous query to retrieve information, such as display name, about another account.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call the function:

* [EpicGames_UserInfo_CopyUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyUserInfo.htm) 

  to receive an [UserInfo](UserInfo_Structures#Heading) containing the available information.

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_QueryUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfo/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_QueryUserInfo(accountID,accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|accountID_target|string|The Epic Account ID of the player whose information is being retrieved|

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
|type|string|The string `"EpicGames_UserInfo_QueryUserInfo"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfo
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfo")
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

# <a name="EpicGames_UserInfo_QueryUserInfoByDisplayName">EpicGames_UserInfo_QueryUserInfoByDisplayName

  This function is used to start an asynchronous query to retrieve user information by display name. This can be useful for getting the AccountId for a display name.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call the function:

* [EpicGames_UserInfo_CopyUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EpicGames_UserInfo_CopyUserInfo.htm) 

  to receive an [UserInfo](UserInfo_Structures#Heading) containing the available information.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_QueryUserInfoByDisplayName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByDisplayName/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_QueryUserInfoByDisplayName(accountID, DisplayName)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|DisplayName|string|Display name of the player being queried|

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
|type|string|The string `"EpicGames_UserInfo_QueryUserInfoByDisplayName"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfoByDisplayName()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfoByDisplayName")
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

# <a name="EpicGames_UserInfo_QueryUserInfoByExternalAccount">EpicGames_UserInfo_QueryUserInfoByExternalAccount

  This function is used to start an asynchronous query to retrieve user information by external accounts. This can be useful for getting the AccountId for external accounts.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByAccountId.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByAccountType.htm)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\EOS_UserInfo_CopyExternalUserInfoByIndex.htm)

  to receive a [ExternalUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UserInfo\Structures\ExternalUserInfo.htm) containing the available information.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UserInfo_QueryUserInfoByExternalAccount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByExternalAccount/index.html)

<br>

**Syntax:**

```gml
EpicGames_UserInfo_QueryUserInfoByExternalAccount(accountID, ExternalAccountId, accountType)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local player requesting the information|
|ExternalAccountId|string|External account ID of the user whose information is being retrieved|
|accountType|real|Account type of the external user info to query|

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
|type|string|The string `"EpicGames_UserInfo_QueryUserInfoByExternalAccount"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfoByExternalAccount()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfoByExternalAccount")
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