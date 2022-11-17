<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Friends">Friends

  Playing games with your friends and meeting new players online are important parts of many online services. The  **Epic Online Services**  (EOS) SDK uses the [Friends Interface](https://dev.epicgames.com/docs/epic-account-services/eos-friends-interface) to retrieve the friends lists for a logged-in user.
  Friends lists are stored by the online service&#39;s servers, and can change during a session as friends are added or removed or if friends grant or revoke consent for the game to use their information.

## Functions

  These functions are provided for handling friend lists:

* [EpicGames_Friends_AcceptInvite](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_AcceptInvite.htm)
* [EpicGames_Friends_AddNotifyFriendsUpdate](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_AddNotifyFriendsUpdate.htm)
* [EpicGames_Friends_GetFriendAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendAtIndex.htm)
* [EpicGames_Friends_GetFriendsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendsCount.htm)
* [EpicGames_Friends_GetStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetStatus.htm)
* [EpicGames_Friends_QueryFriends](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_QueryFriends.htm)
* [EpicGames_Friends_RejectInvite](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_RejectInvite.htm)
* [EpicGames_Friends_RemoveNotifyFriendsUpdate](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_RemoveNotifyFriendsUpdate.htm)
* [EpicGames_Friends_SendInvite](#EpicGames_Friends_SendInvite)

## Constants

  These are the constants used by this API:

* [EpicGames Friendship Status](Friends_Constants#EpicGames_Friendship_Status)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Friends_AcceptInvite">EpicGames_Friends_AcceptInvite

  Starts an asynchronous task that accepts a friend invitation from another user. The completion delegate is executed after the backend response has been received.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_AcceptInvite(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local, logged-in user who is accepting the friends list invitation|
|accountID_target|string|The Epic Account ID of the user who sent the friends list invitation|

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
|type|string|The string `"EpicGames_Friends_AcceptInvite"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_AcceptInvite(accountID, accountID_target)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Friends_AcceptInvite")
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

# <a name="EpicGames_Friends_AddNotifyFriendsUpdate">EpicGames_Friends_AddNotifyFriendsUpdate

  Listen for changes to friends for a particular account.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_AddNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AddNotifyFriendsUpdate/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_AddNotifyFriendsUpdate()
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
|type|string|The string `"EpicGames_Friends_AddNotifyFriendsUpdate"`|
|CurrentStatus|[EpicGames Friendship Status](Friends_Constants#EpicGames_Friendship_Status)|The current status of the user.|
|PreviousStatus|[EpicGames Friendship Status](Friends_Constants#EpicGames_Friendship_Status)|The previous status of the user.|
|TargetUserId|string|The Epic Account ID of the user whose status is being updated.|
|LocalUserId|string|The Epic Account ID of the local user who is receiving the update|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_AddNotifyFriendsUpdate()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Friends_AddNotifyFriendsUpdate")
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

# <a name="EpicGames_Friends_GetFriendAtIndex">EpicGames_Friends_GetFriendAtIndex

  Retrieves the Epic Account ID of an entry from the friends list that has already been cached. The Epic Account ID returned by this function may belong to an account that has been invited to be a friend or that has invited the local user to be a friend. To determine if the Epic Account ID returned by this function is a friend or a pending friend invitation, use the [EpicGames_Friends_GetStatus](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EpicGames_Friends_GetStatus.htm) function.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Friends_QueryFriends](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_QueryFriends.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_GetFriendAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendAtIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_GetFriendAtIndex(accountID, index)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The user account identifier to get the friend data from.|
|index|real|Index into the friend list. This value must be between 0 and [EpicGames_Friends_GetFriendsCount()](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendsCount.htm) - 1 inclusively.|

<br>

**Returns: **

```gml
string
```

<br>

**Example:**

```gml
var count = EpicGames_Friends_GetFriendsCount(accountID)
for(var i = 0 ; i < count; i++)
{
    var friend_account = EpicGames_Friends_GetFriendAtIndex(accountID,i)
}
```
  The above code will show an example of how the function should be used. The friends data is returned providing an index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Friends_GetFriendsCount">EpicGames_Friends_GetFriendsCount

  Retrieves the number of friends on the friends list.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Friends_QueryFriends](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_QueryFriends.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_GetFriendsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendsCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_GetFriendsCount(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the user whose friends should be counted|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var account = EpicGames_Friends_GetFriendsCount(accountID)
for(var i = 0 ; i < account ; i++)
{
    var friend_account = EpicGames_Friends_GetFriendAtIndex(accountID,i)
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Friends_QueryFriends](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_QueryFriends.htm), the function [EpicGames_Friends_GetFriendsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendsCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Friends_GetFriendAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendAtIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Friends_GetStatus">EpicGames_Friends_GetStatus

  Retrieve the friendship status between the local user and another user.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_GetStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetStatus/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_GetStatus(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local, logged in user|
|accountID_target|string|The Epic Account ID of the user whose friendship status with the local user is being queried|

<br>

**Returns:**

```gml
real (EpicGames Friendship Status)
```

<br>

**Example:**

```gml
if(EpicGames_Friends_GetStatus(accountID,accountID_target) == EpicGames_FS_Friends)
{
     show_debug_message("It's my friend!!!")
}
else
{
     show_debug_message("Not my friend :(")
}
```
  The above code will show an example of how the function should be used. The friendship status is returned from the function call.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Friends_QueryFriends">EpicGames_Friends_QueryFriends

  Starts an asynchronous task that reads the user&#39;s friends list from the backend service, caching it for future use.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Friends_GetFriendAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendAtIndex.htm)
* [EpicGames_Friends_GetFriendsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_GetFriendsCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_QueryFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_QueryFriends/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_QueryFriends(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local, logged-in user whose friends list you want to retrieve|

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
|type|string|The string `"EpicGames_Friends_QueryFriends"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_QueryFriends(accountID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Friends_QueryFriends")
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

# <a name="EpicGames_Friends_RejectInvite">EpicGames_Friends_RejectInvite

  Starts an asynchronous task that rejects a friend invitation from another user. The completion delegate is executed after the backend response has been received.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_RejectInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RejectInvite/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_RejectInvite(accountID, accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local, logged-in user who is rejecting a friends list invitation|
|accountID_target|string|The Epic Account ID of the user who sent the friends list invitation|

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
|type|string|The string `"EpicGames_Friends_RejectInvite"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_RejectInvite(accountID, accountID_target)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Friends_RejectInvite")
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

# <a name="EpicGames_Friends_RemoveNotifyFriendsUpdate">EpicGames_Friends_RemoveNotifyFriendsUpdate

  Stop listening for friends changes on a previously bound handler.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_RemoveNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RemoveNotifyFriendsUpdate/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_RemoveNotifyFriendsUpdate(id)
```

|Argument|Type|Description|
|----|----|----|
|id|real|The handle representing the registered callback (return by [EpicGames_Friends_AddNotifyFriendsUpdate](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_AddNotifyFriendsUpdate.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
handle = EpicGames_Friends_AddNotifyFriendsUpdate()
//...
//...later
//...
EpicGames_Friends_RemoveNotifyFriendsUpdate(handle)
```
  The code sample above enables the friend update notifications ([EpicGames_Friends_AddNotifyFriendsUpdate](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Friends\EOS_Friends_AddNotifyFriendsUpdate.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Friends_SendInvite">EpicGames_Friends_SendInvite

  Starts an asynchronous task that sends a friend invitation to another user. The completion delegate is executed after the backend response has been received. It does not indicate that the target user has responded to the friend invitation.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_SendInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_SendInvite/index.html)

<br>

**Syntax:**

```gml
EpicGames_Friends_SendInvite(accountID,accountID_target)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The Epic Account ID of the local, logged-in user who is sending the friends list invitation|
|accountID_target|string|The Epic Account ID of the user who is receiving the friends list invitation|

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
|type|string|The string `"EpicGames_Friends_SendInvite"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_SendInvite(accountID, accountID_target)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Friends_SendInvite")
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