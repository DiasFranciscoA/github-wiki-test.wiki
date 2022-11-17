<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Stats">Stats

  The [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface) provides the ability for developers to manage users&#39;  **stats**  for an application, which can include any statistical data that a developer wishes to track, such as the number of items collected, the player&#39;s fastest completion time for a level, the total number of victories or losses, or the number of times that a user has performed a certain action. You can use stats to determine when to unlock [Achievements](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Achievements\Achievements.htm) and how to use rank users in [Leaderboards](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\Leaderboards.htm).

## Functions

  These functions are provided for handling stats:

* [EpicGames_Stats_CopyStatByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_CopyStatByIndex.htm)
* [EpicGames_Stats_CopyStatByName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_CopyStatByName.htm)
* [EpicGames_Stats_GetStatsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_GetStatsCount.htm)
* [EpicGames_Stats_IngestStat](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_IngestStat.htm)
* [EpicGames_Stats_QueryStats](#EpicGames_Stats_QueryStats)

## Structures

  These are the structures used by this API:

* [StatData](Stats_Structures#StatData)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Stats_CopyStatByIndex">EpicGames_Stats_CopyStatByIndex

  Fetches a stat from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Stats_QueryStats](#EpicGames_Stats_QueryStats) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Stats_CopyStatByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Stats_CopyStatByIndex(userID_target, index)
```

|Argument|Type|Description|
|----|----|----|
|userID_target|string|The Product User ID of the user who owns the stat|
|index|real|Index of the stat to retrieve from the cache|

<br>

**Returns:**

```gml
struct (StatData)
```

<br>

**Example:**

```gml

var count = EpicGames_Stats_GetStatsCount(userID_target)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_Stats_CopyStatByIndex(userID_target,i)
    var Name = struct.Name
}
```
  The above code will show an example of how the function should be used. The stats data is returned for the provided stat index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Stats_CopyStatByName">EpicGames_Stats_CopyStatByName

  Fetches a stat from cached stats by name.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Stats_QueryStats](#EpicGames_Stats_QueryStats) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Stats_CopyStatByName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByName/index.html)

<br>

**Syntax:**

```gml
EpicGames_Stats_CopyStatByName(userID_target,name)
```

|Argument|Type|Description|
|----|----|----|
|user_target|string|The Product User ID of the user who owns the stat|
|name|string|Name of the stat to retrieve from the cache|

<br>

**Returns:**

```gml
struct (StatData)
```

<br>

**Example:**

```gml
var struct = EpicGames_Stats_CopyStatByName(userID_target,"MyStatName")
var Name = struct.Name
```
  The above code will show an example of how the function should be used. The stats data is returned for the provided stat name.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Stats_GetStatsCount">EpicGames_Stats_GetStatsCount

  Fetch the number of stats that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Stats_QueryStats](#EpicGames_Stats_QueryStats) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Stats_GetStatsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_GetStatsCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Stats_GetStatsCount(userID_target)
```

|Argument|Type|Description|
|----|----|----|
|userID_target|string|The Product User ID for the user whose stats are being counted|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_Stats_GetStatsCount(userID_target)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_Stats_CopyStatByIndex(userID_target,i)
    var Name = struct.Name
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Stats_QueryStats](#EpicGames_Stats_QueryStats), the function [EpicGames_Stats_GetStatsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_GetStatsCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Stats_CopyStatByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_CopyStatByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Stats_IngestStat">EpicGames_Stats_IngestStat

  Ingest a stat by the amount specified in Options. When the operation is complete and the delegate is triggered the stat will be uploaded to the backend to be processed. The stat may not be updated immediately and an achievement using the stat may take a while to be unlocked once the stat has been uploaded.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Stats_IngestStat](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_IngestStat/index.html)

<br>

**Syntax:**

```gml
EpicGames_Stats_IngestStat(userID, userID_target, statName, amount)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user requesting the ingest. Set to `undefiend` for dedicated server|
|userID_target|string|The Product User ID for the user whose stat is being ingested|
|statName|string|Name of the Stat to ingest|
|amount|real|Amount of the Stat to ingest|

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
|type|string|The string `"EpicGames_Stats_IngestStat"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Stats_IngestStat(userID,userID,"Leaderboard_Stat",183)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Stats_IngestStat")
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

# <a name="EpicGames_Stats_QueryStats">EpicGames_Stats_QueryStats

  Query for a list of stats for a specific player.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Stats_CopyStatByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_CopyStatByIndex.htm)
* [EpicGames_Stats_CopyStatByName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_CopyStatByName.htm)
* [EpicGames_Stats_GetStatsCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EOS_Stats_GetStatsCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around  [EOS_Stats_QueryStats](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_QueryStats/index.html)

<br>

**Syntax:**

```gml
EpicGames_Stats_QueryStats(userID, userID_target, startTime, endTime)
```

|Argument|Description|
|----|----|
|userID|The Product User ID of the local user requesting the stats. Set to `undefined` for dedicated server|
|userID_target|The Product User ID for the user whose stats are being retrieved|
|startTime|The POSIX timestamp for start time :eight_pointed_black_star: OPTIONAL|
|endTime|The POSIX timestamp for end time :eight_pointed_black_star: OPTIONAL|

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
|type|string|The string `"EpicGames_Stats_QueryStats"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Stats_QueryStats()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Stats_QueryStats")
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