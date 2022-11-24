<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Friends">Friends

  This a module that manages social info and activities.

## Functions

  The following functions are provided to interact with this module:

* [GOG_Friends_ClearRichPresence](#GOG_Friends_ClearRichPresence)
* [GOG_Friends_DeleteFriend](#GOG_Friends_DeleteFriend)
* [GOG_Friends_DeleteRichPresence](#GOG_Friends_DeleteRichPresence)
* [GOG_Friends_FindUser](#GOG_Friends_FindUser)
* [GOG_Friends_GetDefaultAvatarCriteria](#GOG_Friends_GetDefaultAvatarCriteria)
* [GOG_Friends_GetFriendAvatarImageID](#GOG_Friends_GetFriendAvatarImageID)
* [GOG_Friends_GetFriendAvatarImageRGBA](#GOG_Friends_GetFriendAvatarImageRGBA)
* [GOG_Friends_GetFriendAvatarUrl](#GOG_Friends_GetFriendAvatarUrl)
* [GOG_Friends_GetFriendByIndex](#GOG_Friends_GetFriendByIndex)
* [GOG_Friends_GetFriendCount](#GOG_Friends_GetFriendCount)
* [GOG_Friends_GetFriendInvitationByIndex](#GOG_Friends_GetFriendInvitationByIndex)
* [GOG_Friends_GetFriendInvitationCount](#GOG_Friends_GetFriendInvitationCount)
* [GOG_Friends_GetFriendPersonaName](#GOG_Friends_GetFriendPersonaName)
* [GOG_Friends_GetFriendPersonaState](#GOG_Friends_GetFriendPersonaState)
* [GOG_Friends_GetPersonaName](#GOG_Friends_GetPersonaName)
* [GOG_Friends_GetPersonaState](#GOG_Friends_GetPersonaState)
* [GOG_Friends_GetRichPresence](#GOG_Friends_GetRichPresence)
* [GOG_Friends_GetRichPresenceByIndex](#GOG_Friends_GetRichPresenceByIndex)
* [GOG_Friends_GetRichPresenceCount](#GOG_Friends_GetRichPresenceCount)
* [GOG_Friends_GetRichPresenceKeyByIndex](#GOG_Friends_GetRichPresenceKeyByIndex)
* [GOG_Friends_IsFriend](#GOG_Friends_IsFriend)
* [GOG_Friends_IsFriendAvatarImageRGBAAvailable](#GOG_Friends_IsFriendAvatarImageRGBAAvailable)
* [GOG_Friends_IsUserInformationAvailable](#GOG_Friends_IsUserInformationAvailable)
* [GOG_Friends_IsUserInTheSameGame](#GOG_Friends_IsUserInTheSameGame)
* [GOG_Friends_RequestFriendInvitationList](#GOG_Friends_RequestFriendInvitationList)
* [GOG_Friends_RequestFriendList](#GOG_Friends_RequestFriendList)
* [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence)
* [GOG_Friends_RequestSentFriendInvitationList](#GOG_Friends_RequestSentFriendInvitationList)
* [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation)
* [GOG_Friends_RespondToFriendInvitation](#GOG_Friends_RespondToFriendInvitation)
* [GOG_Friends_SendFriendInvitation](#GOG_Friends_SendFriendInvitation)
* [GOG_Friends_SendInvitation](#GOG_Friends_SendInvitation)
* [GOG_Friends_SetDefaultAvatarCriteria](#GOG_Friends_SetDefaultAvatarCriteria)
* [GOG_Friends_SetRichPresence](#GOG_Friends_SetRichPresence)
* [GOG_Friends_ShowOverlayInviteDialog](#GOG_Friends_ShowOverlayInviteDialog)

## Constants

  These are the constants used by this module:

* [AvatarType](#AvatarType)
* [PersonaState](#PersonaState)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_ClearRichPresence">GOG_Friends_ClearRichPresence

  Removes all rich presence data for the user.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_ClearRichPresence()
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
|type|string|`"GOG_Friends_ClearRichPresence"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_ClearRichPresence()
```
  The code sample above starts a clear rich presence task which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_ClearRichPresence")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("ClearRichPresence SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_DeleteFriend">GOG_Friends_DeleteFriend

  Removes a user from the friend list.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_DeleteFriend(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The [GalaxyID](User#GalaxyID) of the user to be removed from the friend list.|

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
|type|string|`"GOG_Friends_DeleteFriend"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|userID|struct|GOG Galaxy user identifier|

<br>

**Example:**

```gml
GOG_Friends_DeleteFriend(myFriendID)
```
  The code sample above starts a friend deletion task which result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_DeleteFriend")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var deletedFriend = async_load[?"userID"]
    show_debug_message("Friend Deleted")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_DeleteRichPresence">GOG_Friends_DeleteRichPresence

  Removes the variable value under a specified name. If the variable doesn&#39;t exist method call has no effect.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_DeleteRichPresence(key)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the variable to be removed.|

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_Friends_DeleteRichPresence"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_DeleteRichPresence("playing")
```
  The code sample above starts a rich presence delete task which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_DeleteRichPresence")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("DeleteRichPresence SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_FindUser">GOG_Friends_FindUser

  Finds a specified user.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_FindUser(userSpecifier)
```

|Argument|Type|Description|
|----|----|----|
|userSpecifier|string|The specifier of the user.|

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
|type|string|`"GOG_Friends_FindUser"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Example:**

```gml
GOG_Friends_FindUser(userSpecifier)
```
  The code sample above starts a find user task which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_FindUser")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var user = async_load[?"userID"]
    show_debug_message("FindUser SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetDefaultAvatarCriteria">GOG_Friends_GetDefaultAvatarCriteria

  Returns the default avatar criteria which is a real with the bit sum of default [AvatarType](#AvatarType).

<br>

**Syntax:**

```gml
GOG_Friends_GetDefaultAvatarCriteria()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var AvatarCriteria = GOG_Friends_GetDefaultAvatarCriteria()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendAvatarImageID">GOG_Friends_GetFriendAvatarImageID

  Returns the ID of the avatar of a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the avatar image first by calling [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation) with appropriate avatar criteria.

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendAvatarImageID(userID, avatarType)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|avatarType|[AvatarType](#AvatarType)|The type of avatar. |

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var ImageID = GOG_Friends_GetFriendAvatarImageID(userID, GOG_AVATAR_TYPE_SMALL)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendAvatarImageRGBA">GOG_Friends_GetFriendAvatarImageRGBA

  Copies the avatar of a specified user.

> **:warning: REQUIREMENT**
>
> You might need to retrieve the data first by calling [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation).

> **:information_source: NOTE**
>
> The size of the output buffer will be 4 * height * width (check [AvatarType,](#AvatarType) for width and height values).

> <span class="warning">WARNING This function creates a new buffer everytime it is called you need to ensure you correctly delete the buffer when you don&#39;t need it anymore using the [buffer_delete](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendAvatarImageRGBA(userID, avatarType)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|AvatarType|[AvatarType](#AvatarType)|The type of avatar.|

<br>

**Returns:**

```gml
id.buffer
```

<br>

**Example:**

```gml
if(GOG_Friends_IsFriendAvatarImageRGBAAvailable(userID,GOG_AVATAR_TYPE_LARGE))
{
    var buff = GOG_Friends_GetFriendAvatarImageRGBA(userID,GOG_AVATAR_TYPE_LARGE)

    var size = buffer_get_size(buff)
    var L = sqrt(size/4)

    surf = surface_create(L,L)
    buffer_set_surface(buff,surf,0)

    buffer_delete(buff)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendAvatarUrl">GOG_Friends_GetFriendAvatarUrl

  Returns the URL of the avatar of a specified user.

> **:warning: REQUIREMENT**
>
> You might need to retrieve the data first by calling [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation).

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendAvatarUrl(userID, AvatarType)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|avatarType|[AvatarType](#AvatarType)|The type of avatar.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var url = GOG_Friends_GetFriendAvatarUrl(userID, GOG_AVATAR_TYPE_SMALL)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendByIndex">GOG_Friends_GetFriendByIndex

  Returns the [GalaxyID](User#GalaxyID) for a friend.

> **:warning: REQUIREMENT**
>
> Retrieve the list of friends first by calling [GOG_Friends_RequestFriendList](#GOG_Friends_RequestFriendList).

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of friends).|

<br>

**Returns:**

```gml
struct (GalaxyID)
```

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_Friends_GetFriendCount() ; a++)
{
    var friendID = GOG_Friends_GetFriendByIndex(a),GOG_AVATAR_TYPE_LARGE)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendCount">GOG_Friends_GetFriendCount

  Returns the number of retrieved friends in the user&#39;s list of friends.

> **:warning: REQUIREMENT**
>
> Retrieve the list of friends first by calling [GOG_Friends_RequestFriendList](#GOG_Friends_RequestFriendList).

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var a = 0 ; a < GOG_Friends_GetFriendCount() ; a++)
{
    var friendID = GOG_Friends_GetFriendByIndex(a),GOG_AVATAR_TYPE_LARGE)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendInvitationByIndex">GOG_Friends_GetFriendInvitationByIndex

  Reads the details of the friend invitation.

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendInvitationByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of friend invitations).|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user who sent the invitation.|
|sendTime|real|The time at which the friend invitation was sent.|

<br>

**Example:**

```gml
for(var i = 0 ; i < GOG_Friends_GetFriendInvitationCount() ; i++)
{
    var struct = GOG_Friends_GetFriendInvitationByIndex(i)
    var userID = struct.userID
    var sendTime = struct.sendTime
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendInvitationCount">GOG_Friends_GetFriendInvitationCount

  Returns the number of retrieved friend invitations.

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendInvitationCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GOG_Friends_GetFriendInvitationCount() ; i++)
{
    var struct = GOG_Friends_GetFriendInvitationByIndex(i)
    var userID = struct.userID
    var sendTime = struct.sendTime
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendPersonaName">GOG_Friends_GetFriendPersonaName

  Returns the nickname of a specified user.

> **:warning: REQUIREMENT**
>
> You might need to retrieve the data first by calling [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation).

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendPersonaName(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var name = GOG_Friends_GetFriendPersonaName(GOG_User_GetGalaxyID())
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetFriendPersonaState">GOG_Friends_GetFriendPersonaState

  Returns the state of a specified user, see [PersonaState](#PersonaState).

> **:warning: REQUIREMENT**
>
> You might need to retrieve the data first by calling [GOG_Friends_RequestUserInformation](#GOG_Friends_RequestUserInformation).

<br>

**Syntax:**

```gml
GOG_Friends_GetFriendPersonaState(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
real (PersonaState)
```

<br>

**Example:**

```gml
if (GOG_Friends_GetFriendPersonaState(myFriendID) == GOG_PERSONA_STATE_ONLINE)
{
    //My friend is online, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetPersonaName">GOG_Friends_GetPersonaName

  Returns the user&#39;s nickname.

<br>

**Syntax:**

```gml
GOG_Friends_GetPersonaName()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var name = GOG_Friends_GetPersonaName()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetPersonaState">GOG_Friends_GetPersonaState

  Returns the user&#39;s state.

<br>

**Syntax:**

```gml
GOG_Friends_GetPersonaState (userID)
```

<br>

**Returns:**

```gml
real (PersonaState)
```

<br>

**Example:**

```gml
if(GOG_Friends_GetPersonaState() == GOG_PERSONA_STATE_ONLINE)
{
    // I'm online right now
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetRichPresence">GOG_Friends_GetRichPresence

  Returns the rich presence of a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the rich presence first by calling [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence).

<br>

**Syntax:**

```gml
GOG_Friends_GetRichPresence(key, userID)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the property of the user's rich presence.|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var value = GOG_Friends_GetRichPresence("playing",GOG_User_GetGalaxyID())
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetRichPresenceByIndex">GOG_Friends_GetRichPresenceByIndex

  Returns a property from the rich presence storage by index.

> **:warning: REQUIREMENT**
>
> Retrieve the rich presence first by calling [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence).

<br>

**Syntax:**

```gml
GOG_Friends_GetRichPresenceByIndex(index, userID)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of entries).|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|key|string|The name of the property of the user's rich presence.|
|value|string|The value of the property.|

<br>

**Example:**

```gml
for(var i = 0 ; i < GOG_Friends_GetRichPresenceCount(GOG_User_GetGalaxyID()) ; i++)
{
    var struct = GOG_Friends_GetRichPresenceByIndex(i,GOG_User_GetGalaxyID())
    var key = struct.key
    var value = struct.value
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetRichPresenceCount">GOG_Friends_GetRichPresenceCount

  Returns the number of retrieved properties in user&#39;s rich presence.

> **:warning: REQUIREMENT**
>
> Retrieve the rich presence first by calling [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence).

<br>

**Syntax:**

```gml
GOG_Friends_GetRichPresenceCount(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GOG_Friends_GetRichPresenceCount(GOG_User_GetGalaxyID()) ; i++)
{
    var struct = GOG_Friends_GetRichPresenceByIndex(i,GOG_User_GetGalaxyID())
    var key = struct.key
    var value = struct.value
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_GetRichPresenceKeyByIndex">GOG_Friends_GetRichPresenceKeyByIndex

  Returns a key from the rich presence storage by index.

> **:warning: REQUIREMENT**
>
> Retrieve the rich presence first by calling [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence).

<br>

**Syntax:**

```gml
GOG_Friends_GetRichPresenceKeyByIndex(index, userID)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of entries).|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
for (var i = 0; i < GOG_Friends_GetRichPresenceCount(GOG_User_GetGalaxyID()); i++)
{
    var key = GOG_Friends_GetRichPresenceKeyByIndex(i,GOG_User_GetGalaxyID())
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_IsFriend">GOG_Friends_IsFriend

  Checks if a specified user is a friend.

> **:warning: REQUIREMENT**
>
> Retrieve the list of friends first by calling [GOG_Friends_RequestFriendList](#GOG_Friends_RequestFriendList).

<br>

**Syntax:**

```gml
GOG_Friends_IsFriend(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (GOG_Friends_IsFriend(friendID))
{
    //Is my friend, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_IsFriendAvatarImageRGBAAvailable">GOG_Friends_IsFriendAvatarImageRGBAAvailable

  Checks if a specified avatar image is available.

<br>

**Syntax:**

```gml
GOG_Friends_IsFriendAvatarImageRGBAAvailable(userID, avatarID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|avatarID|[AvatarType](#AvatarType)|The type of avatar.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (GOG_Friends_IsFriendAvatarImageRGBAAvailable(userID,GOG_AVATAR_TYPE_LARGE))
{
    var buff = GOG_Friends_GetFriendAvatarImageRGBA(userID,GOG_AVATAR_TYPE_LARGE)

    var size = buffer_get_size(buff)
    var L = sqrt(size/4)

    surf = surface_create(L,L)
    buffer_set_surface(buff,surf,0)

    buffer_delete(buff)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_IsUserInformationAvailable">GOG_Friends_IsUserInformationAvailable

  Checks if the information of specified user is available.

<br>

**Syntax:**

```gml
GOG_Friends_IsUserInformationAvailable(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (GOG_Friends_IsUserInformationAvailable(GOG_User_GetGalaxyID()))
{
   var name = GOG_Friends_GetPersonaName(GOG_User_GetGalaxyID())
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_IsUserInTheSameGame">GOG_Friends_IsUserInTheSameGame

  Checks if a specified user is playing the same game.

> **:warning: REQUIREMENT**
>
> Retrieve the rich presence first by calling [GOG_Friends_RequestRichPresence](#GOG_Friends_RequestRichPresence).

<br>

**Syntax:**

```gml
GOG_Friends_IsUserInTheSameGame(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Friends_IsUserInformationAvailable(friendID))
{
   if(GOG_Friends_IsUserInTheSameGame(friendID))
   {
       //my friend is on same game, do something
   }
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RequestFriendInvitationList">GOG_Friends_RequestFriendInvitationList

  Performs a request for the user&#39;s list of incoming friend invitations.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_RequestFriendInvitationList()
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
|type|string|`"GOG_Friends_RequestFriendInvitationList"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_RequestFriendInvitationList()
```
  The code sample above starts task for requesting friends invitation data which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RequestFriendInvitationList")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestFriendInvitationList SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RequestFriendList">GOG_Friends_RequestFriendList

  Performs a request for the user&#39;s list of friends.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_RequestFriendList()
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
|type|string|`"GOG_Friends_RequestFriendList"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_RequestFriendList()
```
  The code sample above starts task for requesting friends data which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RequestFriendList")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestFriendList SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RequestRichPresence">GOG_Friends_RequestRichPresence

  Performs a request for the user&#39;s rich presence.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_RequestRichPresence(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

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
|type|string|`"GOG_Friends_RequestRichPresence"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_RequestRichPresence() 
```
  The code sample above starts task for requesting rich presence data which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RequestRichPresence")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestRichPresence SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RequestSentFriendInvitationList">GOG_Friends_RequestSentFriendInvitationList

  Performs a request for the user&#39;s list of outgoing friend invitations.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_RequestSentFriendInvitationList()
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
|type|string|`"GOG_Friends_RequestSentFriendInvitationList"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_RequestSentFriendInvitationList() 
```
  The code sample above starts task for requesting sent friendship invitation data which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RequestSentFriendInvitationList")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestSentFriendInvitationList SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RequestUserInformation">GOG_Friends_RequestUserInformation

  Performs a request for information about specified user.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_RequestUserInformation(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"GOG_Friends_RequestUserInformation"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Friends_RequestUserInformation() 
```
  The code sample above starts task for requesting user information data which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RequestUserInformation")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("GOG_Friends_RequestUserInformation SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_RespondToFriendInvitation">GOG_Friends_RespondToFriendInvitation

  Responds to the friend invitation.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
Discord_Core_Create(userID, accept)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user who sent the friend invitation.|
|accept|bool|True when accepting the invitation, false when declining.|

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
|type|string|`"GOG_Friends_RespondToFriendInvitation"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|accept|bool|true to accept invitation, false to refuse|

<br>

**Example:**

```gml
GOG_Friends_RespondToFriendInvitation()
```
  The code sample above starts task for responding to a pending invitation which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RespondToFriendInvitation") 
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RespondToFriendInvitation SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_SendFriendInvitation">GOG_Friends_SendFriendInvitation

  Sends a friend invitation.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_SendFriendInvitation(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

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
|type|string|`"GOG_Friends_SendFriendInvitation"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Example:**

```gml
GOG_Friends_SendFriendInvitation (friendID)
```
  The code sample above starts task for sending a friend invitation which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GOG_Friends_SendFriendInvitation")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SendFriendInvitationSUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_SendInvitation">GOG_Friends_SendInvitation

  Sends a game invitation without using the overlay.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_SendInvitation(userID, connectionString)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|connectionString|string|The string which contains connection info with the limit of 4095 bytes.|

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
|type|string|`"GOG_Friends_RespondToFriendInvitation"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|
|connectionString|string|connectionString|

<br>

**Example:**

```gml
GOG_Friends_SendInvitation(userID,connectionString)
```
  The code sample above starts task for sending a play invitation which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_RespondToFriendInvitation")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("SendInvitation SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_SetDefaultAvatarCriteria">GOG_Friends_SetDefaultAvatarCriteria

  Sets the default avatar criteria.

<br>

**Syntax:**

```gml
GOG_Friends_SetDefaultAvatarCriteria(defaultAvatarCriteria)
```

|Argument|Type|Description|
|----|----|----|
|defaultAvatarCriteria|real|The bit sum of default [AvatarType](#AvatarType).|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Friends_SetDefaultAvatarCriteria(GOG_AVATAR_TYPE_SMALL)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_SetRichPresence">GOG_Friends_SetRichPresence

  Sets the variable value under a specified name.
  There are three keys that can be used:

* `"status"` - The description visible in Galaxy Client with the limit of 3000 bytes.
* `"metadata"` - The metadata that describes the status to other instances of the game with the limit of 2048 bytes.
* `"connect"` - The string which contains connection info with the limit of 4095 bytes. It can be regarded as a passive version of [GOG_Friends_SendInvitation](#GOG_Friends_SendInvitation) because it allows friends that notice the rich presence to join a multiplayer game.

  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Friends_SetRichPresence(key, value)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The name of the property of the user's rich presence (see above).|
|value|string|The value of the property to set.|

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
|type|string|`"GOG_Friends_RespondToFriendInvitation"`|
|error|string|Only if request failed|

<br>

**Example:**

```gml
GOG_Friends_RespondToFriendInvitation()
```
  The code sample above starts task for setting the rich presence value which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Friends_SetRichPresence")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

   show_debug_message("SetRichPresence SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Friends_ShowOverlayInviteDialog">GOG_Friends_ShowOverlayInviteDialog

  Shows game invitation dialog that allows to invite users to game.

> **:information_source: NOTE**
>
> For this call to work, the overlay needs to be initialized first. To check whether the overlay is initialized, call [GOG_Utils_GetOverlayState](Utils#GOG_Utils_GetOverlayState).

<br>

**Syntax:**

```gml
GOG_Friends_ShowOverlayInviteDialog(connectionString)
```

|Argument|Type|Description|
|----|----|----|
|connectionString|string|The string which contains connection info with the limit of 4095 bytes.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Friends_ShowOverlayInviteDialog(connectionString)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="PersonaState">PersonaState

  These constants represent state of a user, are used with the following function calls:

* [GOG_Friends_GetFriendPersonaState](#GOG_Friends_GetFriendPersonaState)

|Persona State Constant|Description|
|----|----|
|`GOG_PERSONA_STATE_OFFLINE`|User is not currently logged on.|
|`GOG_PERSONA_STATE_ONLINE`|User is logged on.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="AvatarType">AvatarType

  These constants represent type of an user avatar, are used with the following function calls:

* [GOG_Friends_GetFriendAvatarImageID](#GOG_Friends_GetFriendAvatarImageID)

  and are also used as a bit mask sum in the return value of [GOG_Friends_GetDefaultAvatarCriteria](#GOG_Friends_GetDefaultAvatarCriteria).

|Avatar Type Constant|Description|
|----|----|
|`GOG_AVATAR_TYPE_NONE`|No avatar type specified.|
|`GOG_AVATAR_TYPE_SMALL`|Avatar resolution size: 32x32.|
|`GOG_AVATAR_TYPE_MEDIUM`|Avatar resolution size: 64x64.|
|`GOG_AVATAR_TYPE_LARGE`|Avatar resolution size: 184x184.|


<br><br>

---