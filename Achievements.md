<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Achievements">Achievements

  The  **[Achievements Interface](https://dev.epicgames.com/docs/game-services/achievements)**  provides a way for developers to retrieve data about a player&#39;s Epic Online Services achievements, unlock achievements for that player, and retrieve data about all of the Epic Online Services achievements belonging to an application.

## Functions

  These functions are provided for handling achievements:

* [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_AddNotifyAchievementsUnlockedV2.htm)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId.htm)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyAchievementDefinitionV2ByIndex.htm)
* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByAchievementId.htm)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByIndex.htm)
* [EpicGames_Achievements_GetAchievementDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetAchievementDefinitionCount.htm)
* [EpicGames_Achievements_GetPlayerAchievementCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetPlayerAchievementCount.htm)
* [EpicGames_Achievements_QueryDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryDefinitions.htm)
* [EpicGames_Achievements_QueryPlayerAchievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryPlayerAchievements.htm)
* [EpicGames_Achievements_RemoveNotifyAchievementsUnlocked](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_RemoveNotifyAchievementsUnlocked.htm)
* [EpicGames_Achievements_UnlockAchievement](#EpicGames_Achievements_UnlockAchievement)

## Structures

  These are the structures used by this API:

* [AchievementDefinition](Achievements_Structures#AchievementDefinition)
* [PlayerAchievement](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\Structures\PlayerAchievement.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_AddNotifyAchievementsUnlockedV2">EpicGames_Achievements_AddNotifyAchievementsUnlockedV2

  Register to receive achievement unlocked notifications.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_AddNotifyAchievementsUnlockedV2](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_AddNotifyAchievementsUnlockedV2/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_AddNotifyAchievementsUnlockedV2()
```

<br>

**Returns:**

```gml
int64
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|`"EpicGames_Achievements_AddNotifyAchievementsUnlockedV2"`|
|UnlockTime|int64|POSIX timestamp when the achievement was unlocked|
|AchievementId|string|The Achievement ID for the achievement that was unlocked. Pass this to [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByAchievementId.htm) to get the full achievement information|
|UserId|string|The Product User ID for the user who received the unlocked achievements notification|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_AddNotifyAchievementsUnlockedV2()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Achievements_AddNotifyAchievementsUnlockedV2")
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

# <a name="EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId">EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId

  Fetches an [AchievementDefinition](Achievements_Structures#AchievementDefinition) from a given achievement ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByAchi/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId(AchievementId)
```

|Argument|Type|Description|
|----|----|----|
|AchievementId|string|Achievement ID to look for when copying the definition from the cache|

<br>

**Returns:**

```gml
struct (AchievementDefinition)
```

<br>

**Example:**

```gml
var struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId("MyAchievement1")
if(struct.status == EpicGames_Success)
{
    var AchievementId = struct.AchievementId
}
```
  The above code will show an example of how the function should be used. The achievement definition data is returned providing an achievement id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex">EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex

  Fetches an [AchievementDefinition](Achievements_Structures#AchievementDefinition) from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_CopyAchievementDefinitionV2ByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index of the achievement definition to retrieve from the cache|

<br>

**Returns:**

```gml
struct (AchievementDefinition)
```

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetAchievementDefinitionCount() ; i ++)
{
    var struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(i)
    if(struct.status == EpicGames_Success)
    {
         var AchievementId = struct.AchievementId
    }
}
```
  The above code will show an example of how the function should be used. The achievement definition data is returned providing an achievement index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_CopyPlayerAchievementByAchievementId">EpicGames_Achievements_CopyPlayerAchievementByAchievementId

  Fetches a player achievement from a given achievement ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryPlayerAchievements.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_CopyPlayerAchievementByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_CopyPlayerAchievementByAchievementId(userID, userID_target, achievementID)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this should be null.|
|userID_target|string|The Product User ID for the user whose achievement is to be retrieved.|
|achievementID|string|Achievement ID to search for when retrieving player achievement data from the cache.|

<br>

**Returns:**

```gml
struct (PlayerAchievement)
```

<br>

**Example:**

```gml
var struct = EpicGames_Achievements_CopyPlayerAchievementByAchievementId(userID,userID_target,achievementID)
if(struct.status == EpicGames_Success)
{
    var AchievementId = struct.AchievementId
}
```
  The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_CopyPlayerAchievementByIndex">EpicGames_Achievements_CopyPlayerAchievementByIndex

  Fetches a player achievement from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryPlayerAchievements.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_CopyPlayerAchievementByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_CopyPlayerAchievementByIndex(userID, userID_target, index)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this should be null.|
|userID_target|string|The Product User ID for the user whose achievement is to be retrieved.|
|index|real|The index of the player achievement data to retrieve from the cache.|

<br>

**Returns:**

```gml
struct (PlayerAchievement)
```

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetPlayerAchievementCount(userID) ; i ++)
{
    var struct = EpicGames_Achievements_CopyPlayerAchievementByIndex(i)
    if(struct.status == EpicGames_Success)
    {
         var AchievementId = struct.AchievementId
    }
}
```
  The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_GetAchievementDefinitionCount">EpicGames_Achievements_GetAchievementDefinitionCount

  Fetch the number of achievement definitions that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_GetAchievementDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetAchievementDefinitionCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_GetAchievementDefinitionCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetAchievementDefinitionCount() ; i ++)
{
    var struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(i)
    if(struct.status == EpicGames_Success)
    {
         var AchievementId = struct.AchievementId
    }
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Achievements_QueryDefinitions,](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryDefinitions.htm) the function [EpicGames_Achievements_GetAchievementDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetAchievementDefinitionCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyAchievementDefinitionV2ByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_GetPlayerAchievementCount">EpicGames_Achievements_GetPlayerAchievementCount

  Fetch the number of player achievements that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryPlayerAchievements.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_GetPlayerAchievementCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetPlayerAchievementCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_GetPlayerAchievementCount(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID for the user whose achievement count is being retrieved.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetPlayerAchievementCount(userID) ; i ++)
{
    var struct = EpicGames_Achievements_CopyPlayerAchievementByIndex(i)
    if(struct.status == EpicGames_Success)
    {
         var AchievementId = struct.AchievementId
    }
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Achievements_QueryPlayerAchievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_QueryPlayerAchievements.htm), the function [EpicGames_Achievements_GetPlayerAchievementCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetPlayerAchievementCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Achievements_CopyPlayerAchievementByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_QueryDefinitions">EpicGames_Achievements_QueryDefinitions

  Query for a list of definitions for all existing achievements, including localized text, icon IDs and whether an achievement is hidden.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId.htm)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyAchievementDefinitionV2ByIndex.htm)
* [EpicGames_Achievements_GetAchievementDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetAchievementDefinitionCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_QueryDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryDefinitions/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_QueryDefinitions(userId)
```

|Argument|Type|Description|
|----|----|----|
|userId|string|Product User ID for user who is querying definitions.|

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
|type|string|`"EpicGames_Achievements_QueryDefinitions"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_QueryDefinitions(userId)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Achievements_QueryDefinitions")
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

# <a name="EpicGames_Achievements_QueryPlayerAchievements">EpicGames_Achievements_QueryPlayerAchievements

  Query for a list of achievements for a specific player, including progress towards completion for each achievement.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByAchievementId.htm)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_CopyPlayerAchievementByIndex.htm)
* [EpicGames_Achievements_GetPlayerAchievementCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_GetPlayerAchievementCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_QueryPlayerAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryPlayerAchievements/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_QueryPlayerAchievements(userID, userID_target)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID for the user who is querying for player achievements. For a Dedicated Server this should be null.|
|userID_target|string|The Product User ID for the user whose achievements are to be retrieved.|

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
|type|string|`"EpicGames_Achievements_QueryPlayerAchievements"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_QueryPlayerAchievements(userID,userID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Achievements_QueryPlayerAchievements")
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

# <a name="EpicGames_Achievements_RemoveNotifyAchievementsUnlocked">EpicGames_Achievements_RemoveNotifyAchievementsUnlocked

  Unregister from receiving achievement unlocked notifications, should be passed the identifier returned from the function:

* [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EpicGames_Achievements_AddNotifyAchievementsUnlockedV2.htm)

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_RemoveNotifyAchievementsUnlocked](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_RemoveNotifyAchievementsUnlocked/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_RemoveNotifyAchievementsUnlocked(id)
```

|Argument|Type|Description|
|----|----|----|
|id|real|The notification registration handle (return by [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_AddNotifyAchievementsUnlockedV2.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
handle = EpicGames_Achievements_AddNotifyAchievementsUnlockedV2()
//...
//later...
//...
EpicGames_Achievements_RemoveNotifyAchievementsUnlocked(handle)
```
  The code sample above enables the achievement unlock notifications ([EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\EOS_Achievements_AddNotifyAchievementsUnlockedV2.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Achievements_UnlockAchievement">EpicGames_Achievements_UnlockAchievement

  Unlock a achievement for a specific player.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Achievements_UnlockAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_UnlockAchievements/index.html)

<br>

**Syntax:**

```gml
EpicGames_Achievements_UnlockAchievement(userID, AchievementID)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID for the user whose achievements we want to unlock.|
|AchievementID|string|Achievement ID to unlock.|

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
|type|string|The string `"EpicGames_Achievements_UnlockAchievement"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_UnlockAchievement()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Achievements_UnlockAchievement")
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