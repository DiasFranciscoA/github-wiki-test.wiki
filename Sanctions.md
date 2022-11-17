<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Sanctions">Sanctions

  The [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface) manages punitive actions taken against your users. Actions may include temporary or permanent bans from gameplay or communication bans that limit the social aspects of your product for a particular user. You define the disciplinary actions for your product to handle negative behavior based on your use cases.

## Functions

  These functions are provided for handling sanctions:

* [EpicGames_Sanctions_CopyPlayerSanctionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_CopyPlayerSanctionByIndex.htm)
* [EpicGames_Sanctions_GetPlayerSanctionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_GetPlayerSanctionCount.htm)
* [EpicGames_Sanctions_QueryActivePlayerSanctions](#EpicGames_Sanctions_QueryActivePlayerSanctions)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Sanctions_CopyPlayerSanctionByIndex">EpicGames_Sanctions_CopyPlayerSanctionByIndex

  Copies an active player sanction.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Sanctions_QueryActivePlayerSanctions](#EpicGames_Sanctions_QueryActivePlayerSanctions) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Sanctions_CopyPlayerSanctionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_CopyPlayerSanctionByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target, index)
```

|Argument|Type|Description|
|----|----|----|
|UserID_target|string|Product User ID of the user whose active sanctions are to be copied|
|index|real|Index of the sanction to retrieve from the cache|

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|Action|string|The action associated with this sanction|
|ReferenceId|string|A unique identifier for this specific sanction|
|TimeExpires|real|The POSIX timestamp when the sanction will expire. If the sanction is permanent, this will be 0|
|TimePlaced|real|The POSIX timestamp when the sanction was placed|

<br>

**Example:**

```gml
var count = EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target)
for(var i = 0 ; i < count ; i++)
{
    EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target,i)
    var Action = struct.Action
}
```
  The above code will show an example of how the function should be used. The player sanction data is returned for the provided index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Sanctions_GetPlayerSanctionCount">EpicGames_Sanctions_GetPlayerSanctionCount

  Fetch the number of player sanctions that have been retrieved for a given player.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Sanctions_QueryActivePlayerSanctions](#EpicGames_Sanctions_QueryActivePlayerSanctions) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Sanctions_GetPlayerSanctionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_GetPlayerSanctionCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target)
```

|Argument|Description|
|----|----|
|UserID_target|Product User ID of the user whose sanction count should be returned|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target)
for(var i = 0 ; i < count ; i++)
{
    EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target,i)
    var Action = struct.Action
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Sanctions_QueryActivePlayerSanctions](#EpicGames_Sanctions_QueryActivePlayerSanctions), the function [EpicGames_Sanctions_GetPlayerSanctionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_GetPlayerSanctionCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Sanctions_CopyPlayerSanctionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_CopyPlayerSanctionByIndex.htm)  function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Sanctions_QueryActivePlayerSanctions">EpicGames_Sanctions_QueryActivePlayerSanctions

  Start an asynchronous query to retrieve any active sanctions for a specified user.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Sanctions_CopyPlayerSanctionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_CopyPlayerSanctionByIndex.htm)
* [EpicGames_Sanctions_GetPlayerSanctionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Sanctions\EOS_Sanctions_GetPlayerSanctionCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Sanctions_QueryActivePlayerSanctions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_QueryActivePlayerSanctions/index.html)

<br>

**Syntax:**

```gml
EpicGames_Sanctions_QueryActivePlayerSanctions(UserID,UserID_target)
```

|Argument|Description|
|----|----|
|UserID|The Product User ID of the local user who initiated this request. Dedicated servers should set this to null.|
|UserID_target|Product User ID of the user whose active sanctions are to be retrieved.|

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
|type|string|The string `"EpicGames_Sanctions_QueryActivePlayerSanctions"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Sanctions_QueryActivePlayerSanctions()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Sanctions_QueryActivePlayerSanctions")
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