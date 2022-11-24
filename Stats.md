<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Stats">Stats

  This is a module for managing statistics, achievements and leaderboards.

## Functions

  The following functions are provided to interact with this module:

* [GOG_Stats_ClearAchievement](#GOG_Stats_ClearAchievement)
* [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)
* [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard)
* [GOG_Stats_GetAchievement](#GOG_Stats_GetAchievement)
* [GOG_Stats_GetAchievementDescription](#GOG_Stats_GetAchievementDescription)
* [GOG_Stats_GetAchievementDisplayName](#GOG_Stats_GetAchievementDisplayName)
* [GOG_Stats_GetLeaderboardDisplayName](#GOG_Stats_GetLeaderboardDisplayName)
* [GOG_Stats_GetLeaderboardDisplayType](#GOG_Stats_GetLeaderboardDisplayType)
* [GOG_Stats_GetLeaderboardEntryCount](#GOG_Stats_GetLeaderboardEntryCount)
* [GOG_Stats_GetLeaderboardSortMethod](#GOG_Stats_GetLeaderboardSortMethod)
* [GOG_Stats_GetRequestedLeaderboardEntry](#GOG_Stats_GetRequestedLeaderboardEntry)
* [GOG_Stats_GetStatFloat](#GOG_Stats_GetStatFloat)
* [GOG_Stats_GetStatInt](#GOG_Stats_GetStatInt)
* [GOG_Stats_GetUserTimePlayed](#GOG_Stats_GetUserTimePlayed)
* [GOG_Stats_IsAchievementVisible](#GOG_Stats_IsAchievementVisible)
* [GOG_Stats_IsAchievementVisibleWhileLocked](#GOG_Stats_IsAchievementVisibleWhileLocked)
* [GOG_Stats_RequestLeaderboardEntriesAroundUser](#GOG_Stats_RequestLeaderboardEntriesAroundUser)
* [GOG_Stats_RequestLeaderboardEntriesGlobal](#GOG_Stats_RequestLeaderboardEntriesGlobal)
* [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards)
* [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements)
* [GOG_Stats_RequestUserTimePlayed](#GOG_Stats_RequestUserTimePlayed)
* [GOG_Stats_ResetStatsAndAchievements](#GOG_Stats_ResetStatsAndAchievements)
* [GOG_Stats_SetAchievement](#GOG_Stats_SetAchievement)
* [GOG_Stats_SetLeaderboardScore](#GOG_Stats_SetLeaderboardScore)
* [GOG_Stats_SetLeaderboardScoreWithDetails](#GOG_Stats_SetLeaderboardScoreWithDetails)
* [GOG_Stats_SetStatFloat](#GOG_Stats_SetStatFloat)
* [GOG_Stats_SetStatInt](#GOG_Stats_SetStatInt)
* [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements)
* [GOG_Stats_UpdateAvgRateStat](#GOG_Stats_UpdateAvgRateStat)

## Constants

  This module exposes the following constants:

* [LeaderboardDisplayType](#LeaderboardDisplayType)
* [LeaderboardSortMethod](#LeaderboardSortMethod)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_ClearAchievement">GOG_Stats_ClearAchievement

  Clears an achievement.

> **:information_source: NOTE**
>
> In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements).

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_ClearAchievement(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the achievement.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Stats_ClearAchievement("100kills")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_FindLeaderboard">GOG_Stats_FindLeaderboard

  Performs a request for definition of a specified leaderboard.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_FindLeaderboard(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|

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
|type|string|`"GOG_Stats_FindLeaderboard"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|string|Name of the leaderboard|

<br>

**Example:**

```gml
GOG_Stats_FindLeaderboard("BestScoresLeaderboard")
```
  The code sample above starts a task for finding a leaderboard which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_FindLeaderboard")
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

# <a name="GOG_Stats_FindOrCreateLeaderboard">GOG_Stats_FindOrCreateLeaderboard

  Performs a request for definition of a specified leaderboard, creating it if there is no such leaderboard yet.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_FindOrCreateLeaderboard(name,displayName,sortMethod,displayType)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|
|displayName|string|The display name of the leaderboard.|
|sortMethod|[LeaderboardSortMethod](#LeaderboardSortMethod)|The sort method of the leaderboard.|
|displayType|[LeaderboardDisplayType](#LeaderboardDisplayType)|The display method of the leaderboard.|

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
|type|string|`"GOG_Stats_FindOrCreateLeaderboard"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|string|Name of the leaderboard|

<br>

**Example:**

```gml
GOG_Stats_FindOrCreateLeaderboard("BestScoresLeaderboard")
```
  The code sample above starts a task for finding or creating a leaderboard which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_FindOrCreateLeaderboard")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var name = async_load[?"name"]
    show_debug_message(" FindOrCreateLeaderboard SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetAchievement">GOG_Stats_GetAchievement

  Reads the state of an achievement of a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_GetAchievement(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the achievement.|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|unlocked|bool|Indicates if the achievement has been unlocked.|
|unlockedTime|real|The time at which the achievement was unlocked.|

<br>

**Example:**

```gml
var struct = GOG_Stats_GetAchievement("100kills")
var unlocked = struct.unlocked
if(unlocked)
{
    unlockTime = struct.unlockTime
    //Achievement unlocked, do something....
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetAchievementDescription">GOG_Stats_GetAchievementDescription

  Returns description of a specified achievement.

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_GetAchievementDescription(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the achievement.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var description = GOG_Stats_GetAchievementDescription("100kills")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetAchievementDisplayName">GOG_Stats_GetAchievementDisplayName

  Returns display name of a specified achievement.

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_GetAchievementDisplayName(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the achievement.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var displayName = GOG_Stats_GetAchievementDisplayName("100kills")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetLeaderboardDisplayName">GOG_Stats_GetLeaderboardDisplayName

  Returns display name of a specified leaderboard.

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

<br>

**Syntax:**

```gml
GOG_Stats_GetLeaderboardDisplayName(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var displayName = GOG_Stats_GetLeaderboardDisplayName("100kills")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetLeaderboardDisplayType">GOG_Stats_GetLeaderboardDisplayType

  Returns display type of a specified leaderboard.

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

<br>

**Syntax:**

```gml
GOG_Stats_GetLeaderboardDisplayType(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|

<br>

**Returns:**

```gml
real (LeaderboardDisplayType)
```

<br>

**Example:**

```gml
var displayType = GOG_Stats_GetLeaderboardDisplayType(name)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetLeaderboardEntryCount">GOG_Stats_GetLeaderboardEntryCount

  Returns the leaderboard entry count for requested leaderboard.

> **:warning: REQUIREMENT**
>
> In order to retrieve leaderboard entry count, first you need to call [GOG_Stats_RequestLeaderboardEntriesGlobal](#GOG_Stats_RequestLeaderboardEntriesGlobal).

<br>

**Syntax:**

```gml
GOG_Stats_GetLeaderboardEntryCount(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = GOG_Stats_GetLeaderboardEntryCount(name)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetLeaderboardSortMethod">GOG_Stats_GetLeaderboardSortMethod

  Returns sort method of a specified leaderboard.

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either  [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

<br>

**Syntax:**

```gml
GOG_Stats_GetLeaderboardSortMethod(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|

<br>

**Returns:**

```gml
real (LeaderboardSortMethod)
```

<br>

**Example:**

```gml
GOG_Stats_GetLeaderboardSortMethod(name)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetRequestedLeaderboardEntry">GOG_Stats_GetRequestedLeaderboardEntry

  Returns data from the currently processed request for leaderboard entries.

> **:warning: REQUIREMENT**
>
> In order to retrieve leaderboards and get their count, first you need to call [GOG_Stats_RequestLeaderboardEntriesGlobal](#GOG_Stats_RequestLeaderboardEntriesGlobal)..

<br>

**Syntax:**

```gml
GOG_Stats_GetRequestedLeaderboardEntry(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of entries fetched).|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|rank|bool|User's rank in the leaderboard.|
|score|real|User's score in the leaderboard.|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user.|

<br>

**Example:**

```gml
var struct = GOG_Stats_GetRequestedLeaderboardEntry(index)
var rank = struct.rank
var score = struct.score
var userID = struct.userID
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetStatFloat">GOG_Stats_GetStatFloat

  Reads floating point value of a statistic of a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_GetStatFloat(name, userID)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the statistic.|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user. It can be omitted when requesting for own data.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var value = GOG_Stats_GetStatFloat(nameStat,GOG_User_GetGalaxyID())
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetStatInt">GOG_Stats_GetStatInt

  Reads integer value of a statistic of a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_GetStatInt(name, userID)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the statistic.|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user. It can be omitted when requesting for own data.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var value = GOG_Stats_GetStatInt(name,GOG_User_GetGalaxyID())
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_GetUserTimePlayed">GOG_Stats_GetUserTimePlayed

  Reads the number of seconds played by a specified user.

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserTimePlayed](#GOG_Stats_RequestUserTimePlayed).

<br>

**Syntax:**

```gml
GOG_Stats_GetUserTimePlayed(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user. It can be omitted when requesting for own data.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
GOG_Stats_GetUserTimePlayed(GOG_User_GetGalaxyID())
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_IsAchievementVisible">GOG_Stats_IsAchievementVisible

  Returns visibility status of a specified achievement.

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_IsAchievementVisible(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the achievement.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Stats_IsAchievementVisible(name))
{
    //Achievement is visible, do something...
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_IsAchievementVisibleWhileLocked">GOG_Stats_IsAchievementVisibleWhileLocked

  Returns visibility status of a specified achievement before unlocking.

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_IsAchievementVisibleWhileLocked(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the achievement.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Stats_IsAchievementVisibleWhileLocked(appId))
{
    //Achievement visible while locked
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_RequestLeaderboardEntriesAroundUser">GOG_Stats_RequestLeaderboardEntriesAroundUser

  Performs a request for entries of a specified leaderboard for and near the specified user.
  The specified numbers of entries before and after the specified user are treated as hints. If the requested range would go beyond the set of all leaderboard entries, it is shifted so that it fits in the set of all leaderboard entries and preserves its size if possible.

  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

<br>

**Syntax:**

```gml
GOG_Stats_RequestLeaderboardEntriesAroundUser(name, countBefore, countAfter)
```

|Argument|Type|Description|
|----|----|----|
|name|string|Name of the leaderboard|
|countBefore|real|The number of entries placed before the user's entry to retrieve (hint).|
|countAfter|real|The number of entries placed after the user's entry to retrieve (hint).|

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
|type|string|`"GOG_Stats_RequestLeaderboardEntriesAroundUser"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboardEntriesAroundUser("NearScores",1,10)
```
  The code sample above starts a task that requests leadboard entries around user which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboardEntriesAroundUser")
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

# <a name="GOG_Stats_RequestLeaderboardEntriesGlobal">GOG_Stats_RequestLeaderboardEntriesGlobal

  Performs a request for entries of a specified leaderboard in a global scope, i.e. without any specific users in the scope of interest.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

<br>

**Syntax:**

```gml
GOG_Stats_RequestLeaderboardEntriesGlobal(name, rangeStart, rangeEnd)
```

|Argument|Type|Description|
|----|----|----|
|name|string|Name of the leaderboard|
|rangeStart|real|The index position of the entry to start with.|
|rangeEnd|real|The index position of the entry to finish with.|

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
|type|string|`"GOG_Stats_RequestLeaderboardEntriesGlobal"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboardEntriesGlobal("BestScores",1,10)
```
  The code sample above starts a task that requests global leadboard entries which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboardEntriesGlobal")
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

# <a name="GOG_Stats_RequestLeaderboards">GOG_Stats_RequestLeaderboards

  Performs a request for definitions of leaderboards.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_RequestLeaderboards()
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
|type|string|`"GOG_Stats_RequestLeaderboards"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestLeaderboards()
```
  The code sample above starts a task that requests all leadboard definitions which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_RequestLeaderboards")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestLeaderboards SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_RequestUserStatsAndAchievements">GOG_Stats_RequestUserStatsAndAchievements

  Performs a request for statistics and achievements of a specified user.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_RequestUserStatsAndAchievements(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user. It can be omitted when requesting for own data.|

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
|type|string|`"GOG_Stats_RequestUserStatsAndAchievements"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestUserStatsAndAchievements(GOG_User_GetGalaxyID())
```
  The code sample above starts a task that requests data for stats and achievements which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_RequestUserStatsAndAchievements ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    show_debug_message("RequestUserStatsAndAchievements SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_RequestUserTimePlayed">GOG_Stats_RequestUserTimePlayed

  Performs a request for user time played.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_RequestUserTimePlayed(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|[GalaxyID](User#GalaxyID)|The ID of the user. It can be omitted when requesting for own data.|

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
|type|string|`"GOG_Stats_RequestUserTimePlayed"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_RequestUserTimePlayed (GOG_User_GetGalaxyID())
```
  The code sample above starts a task that requests user&#39;s play time and which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_RequestUserTimePlayed ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var userID = async_load[?"userID"]
    show_debug_message(" RequestUserTimePlayed SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_ResetStatsAndAchievements">GOG_Stats_ResetStatsAndAchievements

  Resets all statistics and achievements.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:information_source: NOTE**
>
> This is the same as setting statistics and achievements to their initial values and calling [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_ResetStatsAndAchievements()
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
|type|string|`"GOG_Stats_ResetStatsAndAchievements "`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_ResetStatsAndAchievements()
```
  The code sample above starts a task for resetting stats and achievements and which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_ResetStatsAndAchievements ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    show_debug_message("ResetStatsAndAchievements     SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_SetAchievement">GOG_Stats_SetAchievement

  Unlocks an achievement.

> **:information_source: NOTE**
>
> In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements).

> **:warning: REQUIREMENT**
>
> Retrieve the achievements first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_SetAchievement(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the achievement.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Stats_SetAchievement("100kills")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_SetLeaderboardScore">GOG_Stats_SetLeaderboardScore

  Updates entry for own user in a specified leaderboard.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.
  <dl>
    <dd>

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

    </dd>
    <dd>

> **:information_source: NOTE**
>
> For this call to work while the user is logged off, the definition of the leaderboard must have been retrieved at least once while the user was logged on.

    </dd>
  </dl>

<br>

**Syntax:**

```gml
GOG_Stats_SetLeaderboardScore(name, score, forceUpdate)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|
|score|real|The score to set.|
|forceUpdate|bool|If the update should be performed in case the score is worse than the previous score.|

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
|type|string|`"GOG_Stats_SetLeaderboardScore "`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|string|Name of the Leaderboard|
|score|real|Score submited|

<br>

**Example:**

```gml
GOG_Stats_SetLeaderboardScore ("BestScores",992,false)
```
  The code sample above starts a task for updating the score of a given leaderboard, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_SetLeaderboardScore ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    show_debug_message("SetLeaderboardScore           SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_SetLeaderboardScoreWithDetails">GOG_Stats_SetLeaderboardScoreWithDetails

  Updates entry with details for own user in a specified leaderboard.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.
  <dl>
    <dd>

> **:warning: REQUIREMENT**
>
> Retrieve definition of this particular leaderboard first by calling either [GOG_Stats_FindLeaderboard](#GOG_Stats_FindLeaderboard)  or [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard), or definitions of all existing leaderboards by calling [GOG_Stats_RequestLeaderboards](#GOG_Stats_RequestLeaderboards).

    </dd>
    <dd>

> **:information_source: NOTE**
>
> For this call to work while the user is logged off, the definition of the leaderboard must have been retrieved at least once while the user was logged on.

    </dd>
  </dl>

<br>

**Syntax:**

```gml
GOG_Stats_SetLeaderboardScore(name, score, forceUpdate, details)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the leaderboard.|
|score|real|The score to set.|
|forceUpdate|bool|If the update should be performed in case the score is worse than the previous score.|
|details|id.buffer|An extra game-defined information regarding how the user got that score with the limit of 3071 bytes.|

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
|type|string|`"GOG_Stats_SetLeaderboardScore "`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|name|string|Name of the Leaderboard|
|score|real|Score submited|

<br>

**Example:**

```gml
GOG_Stats_SetLeaderboardScore ("BestScores",992,false)
```
  The code sample above starts a task for updating the score (with extra details) of a given leaderboard, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_SetLeaderboardScore ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    show_debug_message("SetLeaderboardScore           SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_SetStatFloat">GOG_Stats_SetStatFloat

  Updates a statistic with a floating point value.

> **:information_source: NOTE**
>
> In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements).

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_Stats_SetStatFloat(name, value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the statistic.|
|value|real|The value of the statistic to set.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Stats_SetStatFloat("speed", 12.2)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_SetStatInt">GOG_Stats_SetStatInt

  Updates a statistic with an integer value.

> **:information_source: NOTE**
>
> In order to make this and other changes persistent, call [GOG_Stats_StoreStatsAndAchievements](#GOG_Stats_StoreStatsAndAchievements).

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_SetStatInt(name, value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the statistic.|
|value|real|The value of the statistic to set.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Stats_SetStatInt("attack", 100)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_StoreStatsAndAchievements">GOG_Stats_StoreStatsAndAchievements

  Persists all changes in statistics and achievements.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Stats_StoreStatsAndAchievements()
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
|type|string|`"GOG_Stats_StoreStatsAndAchievements    "`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GOG_Stats_StoreStatsAndAchievements()
```
  The code sample above starts a task to store stats and achievements data and which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Stats_StoreStatsAndAchievements  ")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }
    var userID = async_load[?"userID"]
    show_debug_message(" StoreStatsAndAchievements     SUCCESS")
}
```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Stats_UpdateAvgRateStat">GOG_Stats_UpdateAvgRateStat

  Updates an average-rate statistic with a delta.

> **:warning: REQUIREMENT**
>
> Retrieve the statistics first by calling [GOG_Stats_RequestUserStatsAndAchievements](#GOG_Stats_RequestUserStatsAndAchievements).

<br>

**Syntax:**

```gml
GOG_Stats_UpdateAvgRateStat(name, countThisSession, sessionLenght)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The code name of the statistic.|
|countThisSession|real|The delta of the count.|
|sessionLenght|real|The delta of the session.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Stats_UpdateAvgRateStat("coins", 100, 1000)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="LeaderboardDisplayType">LeaderboardDisplayType

  These constants represent the display type of the leaderboard data, and are used with the following function calls:

* [GOG_Stats_GetLeaderboardDisplayType](#GOG_Stats_GetLeaderboardDisplayType)
* [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard)

|Avatar Type Constant|Description|
|----|----|
|`GOG_LEADERBOARD_DISPLAY_TYPE_NONE`|No display type specified.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_NUMBER`|Simple numerical score.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_TIME_SECONDS`|The score represents time, in seconds.|
|`GOG_LEADERBOARD_DISPLAY_TYPE_TIME_MILLISECONDS`|The score represents time, in milliseconds.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="LeaderboardSortMethod">LeaderboardSortMethod

  These constants represent the method used to sort scores within a leaderboard, and are used with the following function calls:

* [GOG_Stats_GetLeaderboardSortMethod](#GOG_Stats_GetLeaderboardSortMethod)
* [GOG_Stats_FindOrCreateLeaderboard](#GOG_Stats_FindOrCreateLeaderboard)

|Avatar Type Constant|Description|
|----|----|
|`GOG_LEADERBOARD_SORT_METHOD_NONE`|No sorting method specified.|
|`GOG_LEADERBOARD_SORT_METHOD_ASCENDING`|Top score is lowest number.|
|`GOG_LEADERBOARD_SORT_METHOD_DESCENDING`|Top score is highest number.|


<br><br>

---