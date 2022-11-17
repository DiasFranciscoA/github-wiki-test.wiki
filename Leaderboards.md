<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Leaderboards">Leaderboards

  The [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/leaderboards) gives developers using  **Epic Online Services**  (EOS) the ability to rank scores from their entire player base, so that players can compete with their friends or other players worldwide for the top score. Each game can support multiple leaderboards, collecting scores from different sources, and ranking them with different scoring modes.

## Functions

  These functions are provided for handling leaderboards:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardDefinitionByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId.htm)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardRecordByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardRecordByUserId.htm)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardUserScoreByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardUserScoreByUserId.htm)
* [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardDefinitionCount.htm)
* [EpicGames_Leaderboards_GetLeaderboardRecordCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardRecordCount.htm)
* [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardUserScoreCount.htm)
* [EpicGames_Leaderboards_QueryLeaderboardDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardDefinitions.htm)
* [EpicGames_Leaderboards_QueryLeaderboardRanks](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardRanks.htm)
* [EpicGames_Leaderboards_QueryLeaderboardUserScores](#EpicGames_Leaderboards_QueryLeaderboardUserScores)

## Structures

  These are the structures used by this API:

* [LeaderboardDefinition](Leaderboards_Structures#LeaderboardDefinition)
* [LeaderboardRecord](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\Structures\LeaderboardRecord.htm)
* [LeaderboardUserScore](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\Structures\LeaderboardUserScore.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex">EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex

  Fetches a leaderboard definition from the cache using an index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardDefinitionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index of the leaderboard definition to retrieve from the cache|

<br>

**Returns:**

```gml
struct (LeaderboardDefinition)
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardDefinitionCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(i)
    var LeaderboardId = struct.LeaderboardId
}
```
  The above code will show an example of how the function should be used. The leaderboard definition data is returned providing an leaderboard index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId">EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId

  Fetches a leaderboard definition from the cache using a leaderboard ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId(leaderboardID)
```

|Argument|Type|Description|
|----|----|----|
|leaderboardID|string|The ID of the leaderboard whose definition you want to copy from the cache|

<br>

**Returns:**

```gml
struct (LeaderboardDefinition)
```

<br>

**Example:**

```gml
var struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId("MyLeaderboard")
if(struct.status == EpicGames_Success)
{
    var LeaderboardId = struct.LeaderboardId
}
```
  The above code will show an example of how the function should be used. The leaderboard definition data is returned providing an leaderboard id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardRecordByIndex">EpicGames_Leaderboards_CopyLeaderboardRecordByIndex

  Fetches a leaderboard record from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardRanks.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardRecordByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index of the leaderboard record to retrieve from the cache|

<br>

**Returns:**

```gml
struct (LeaderboardRecord)
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardRecordCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(i)
    var Rank = struct.Rank
}
```
  The above code will show an example of how the function should be used. The leaderboard record data is returned providing an leaderboard index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardRecordByUserId">EpicGames_Leaderboards_CopyLeaderboardRecordByUserId

  Fetches a leaderboard record from a given user ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardRanks.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardRecordByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByUserId/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardRecordByUserId(userId)
```

|Argument|Type|Description|
|----|----|----|
|userId|string|Leaderboard data will be copied from the cache if it relates to the user matching this Product User ID|

<br>

**Returns:**

```gml
struct (LeaderboardRecord)
```

<br>

**Example:**

```gml
var struct = EpicGames_Leaderboards_CopyLeaderboardRecordByUserId("MyLeaderboard")
if(struct.status == EpicGames_Success)
{
    var Rank = struct.Rank
}
```
  The above code will show an example of how the function should be used. The leaderboard record data is returned providing an user id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex">EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex

  Fetches leaderboard user score from a given index.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](#EpicGames_Leaderboards_QueryLeaderboardUserScores) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardUserScoreByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(index, statName)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index of the sorted leaderboard user score to retrieve from the cache.|
|statName|string|Name of the stat used to rank the leaderboard.|

<br>

**Returns:**

```gml
struct (LeaderboardUserScore)
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardUserScoreCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(i)
    var Score = struct.Score
}
```
  The above code will show an example of how the function should be used. The leaderboard user  score is returned providing an index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId">EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId

  Fetches leaderboard user score from a given user ID.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](#EpicGames_Leaderboards_QueryLeaderboardUserScores) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_CopyLeaderboardUserScoreByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByUserId/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId(userId, statName)
```

|Argument|Type|Description|
|----|----|----|
|userId|string|The Product User ID to look for when copying leaderboard score data from the cache|
|statName|string|The name of the stat that is used to rank this leaderboard|

<br>

**Returns:**

```gml
struct (LeaderboardUserScore)
```

<br>

**Example:**

```gml
var struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId("MyLeaderboard")
if(struct.status == EpicGames_Success)
{
    var Score = struct.Score
}
```
  The above code will show an example of how the function should be used. The leaderboard user  score is returned providing an user id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_GetLeaderboardDefinitionCount">EpicGames_Leaderboards_GetLeaderboardDefinitionCount

  Fetch the number of leaderboards definitions that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardDefinitions.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_GetLeaderboardDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardDefinitionCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_GetLeaderboardDefinitionCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardDefinitionCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(i)
    var LeaderboardId = struct.LeaderboardId
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardDefinitions.htm), the function [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardDefinitionCount.htm) will return the number of entries in the query array which can then be accessed using the[EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardDefinitionByIndex.htm)  function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_GetLeaderboardRecordCount">EpicGames_Leaderboards_GetLeaderboardRecordCount

  Fetch the number of leaderboard records that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardRanks.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_GetLeaderboardRecordCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardRecordCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_GetLeaderboardRecordCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardRecordCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(i)
    var Rank = struct.Rank
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Leaderboards_QueryLeaderboardRanks](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_QueryLeaderboardRanks.htm), the function [EpicGames_Leaderboards_GetLeaderboardRecordCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardRecordCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardRecordByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_GetLeaderboardUserScoreCount">EpicGames_Leaderboards_GetLeaderboardUserScoreCount

  Fetch the number of leaderboard user scores that are cached locally.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](#EpicGames_Leaderboards_QueryLeaderboardUserScores) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_GetLeaderboardUserScoreCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardUserScoreCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_GetLeaderboardUserScoreCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_Leaderboards_GetLeaderboardUserScoreCount()
for(var i = 0 ; i < count ; i++)
{
    var struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(i)
    var Score = struct.Score
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](#EpicGames_Leaderboards_QueryLeaderboardUserScores), the function [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardUserScoreCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardUserScoreByIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Leaderboards_QueryLeaderboardDefinitions">EpicGames_Leaderboards_QueryLeaderboardDefinitions

  Query for a list of existing leaderboards definitions including their attributes.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardDefinitionByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId.htm)
* [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardDefinitionCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_QueryLeaderboardDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardDefinitions/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_QueryLeaderboardDefinitions(userID, startTime, endTime)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|Product User ID for user who is querying definitions. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available.|
|startTime|int64|An optional POSIX timestamp for the leaderboard's start time, or EpicGames_LEADERBOARDS_TIME_UNDEFINED|
|endTime|int64|An optional POSIX timestamp for the leaderboard's end time, or EpicGames_LEADERBOARDS_TIME_UNDEFINED|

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
|type|string|`"EpicGames_Leaderboards_QueryLeaderboardDefinitions"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardDefinitions
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardDefinitions")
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

# <a name="EpicGames_Leaderboards_QueryLeaderboardRanks">EpicGames_Leaderboards_QueryLeaderboardRanks

  Retrieves top leaderboard records by rank in the leaderboard matching the given leaderboard ID. 
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardRecordByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardRecordByUserId.htm)
* [EpicGames_Leaderboards_GetLeaderboardRecordCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardRecordCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_QueryLeaderboardRanks](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardRanks/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_QueryLeaderboardRanks(userID, LeaderboardId)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The ID of the leaderboard whose information you want to retrieve|
|LeaderboardId|string|Product User ID for user who is querying ranks. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available|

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
|type|string|`"EpicGames_Leaderboards_QueryLeaderboardRanks"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardRanks(userID, LeaderboardId);
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardRanks")
if (async_load[? "identifier"] = identifier)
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

# <a name="EpicGames_Leaderboards_QueryLeaderboardUserScores">EpicGames_Leaderboards_QueryLeaderboardUserScores

  Query for a list of scores for a given list of users.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardUserScoreByIndex.htm)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_CopyLeaderboardUserScoreByUserId.htm)
* [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Leaderboards\EOS_Leaderboards_GetLeaderboardUserScoreCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Leaderboards_QueryLeaderboardUserScores](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardUserScores/index.html)

<br>

**Syntax:**

```gml
EpicGames_Leaderboards_QueryLeaderboardUserScores(userID, LeaderboardId, name, aggregation, startTime, endTime)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The argument to be passed in|
|LeaderboardId|string|Product User ID indicating the users whose scores you want to retrieve|
|name|string|The name of the stat to query.|
|aggregation|real|Aggregation used to sort the cached user scores.|
|startTime|int64|An optional POSIX timestamp, or EpicGames_LEADERBOARDS_TIME_UNDEFINED; results will only include scores made after this time|
|endTime|int64|An optional POSIX timestamp, or EpicGames_LEADERBOARDS_TIME_UNDEFINED; results will only include scores made before this time|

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
|type|string|`"EpicGames_Leaderboards_QueryLeaderboardUserScores"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardUserScores(userID, LeaderboardId, name, aggregation, startTime, endTime)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardUserScores")
if (async_load[? "identifier"] = identifier)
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