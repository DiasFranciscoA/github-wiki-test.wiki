<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Progression_Snapshot">Progression Snapshot

  The [Progression Snapshot Interface](https://dev.epicgames.com/docs/epic-account-services/progression-snapshot) allows storing player-specific game data for the purposes of supporting an end-user experience for Epic account merging. As of today, the concept of merging two separate Epic accounts, owned by the same user, into a single Epic account does not exist. However, this type of account merging is a feature that will be made available to users of Epic Accounts in the future.
  The progression snapshot feature becomes relevant for users in cases where they have two separate Epic accounts, and have played the same game on both of the accounts. In such a case, if the user chooses to merge their Epic accounts into a single account, the Epic overlay will be able to present a snapshot view of their game progress for both accounts. This allows users to choose their preferred game progression to preserve as a result of the account merge operation.

## Functions

  These functions are provided for handling progression snapshot:

* [EpicGames_ProgressionSnapshot_AddProgression](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_AddProgression.htm)
* [EpicGames_ProgressionSnapshot_BeginSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_BeginSnapshot.htm)
* [EpicGames_ProgressionSnapshot_DeleteSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_DeleteSnapshot.htm)
* [EpicGames_ProgressionSnapshot_EndSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_EndSnapshot.htm)
* [EpicGames_ProgressionSnapshot_SubmitSnapshot](#EpicGames_ProgressionSnapshot_SubmitSnapshot)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_ProgressionSnapshot_AddProgression">EpicGames_ProgressionSnapshot_AddProgression

  Stores a Key/Value pair in memory for a given snapshot. If multiple calls happen with the same key, the last invocation wins, overwriting the previous value for that given key. The order in which the Key/Value pairs are added is stored as is for later retrieval/display. Ideally, you would make multiple calls to [EpicGames_ProgressionSnapshot_AddProgression](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_AddProgression.htm) followed by a single call to [EpicGames_ProgressionSnapshot_SubmitSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_SubmitSnapshot.htm).

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_ProgressionSnapshot_AddProgression](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_AddProgression/index.html)

<br>

**Syntax:**

```gml
EpicGames_ProgressionSnapshot_AddProgression(snapshotId, key, value);
```

|Argument|Type|Description|
|----|----|----|
|snapshotId|real|The Snapshot Id received via a [EpicGames_ProgressionSnapshot_BeginSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_BeginSnapshot.htm) function.|
|key|string|The key in a key/value pair of progression entry|
|value|string|The value in a key/value pair of progression entry|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId)
EpicGames_ProgressionSnapshot_AddProgression(identifier, "PlayerName", "Hero");
```
  The code sample above shows an example of how to create a snapshot ([EpicGames_ProgressionSnapshot_BeginSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_BeginSnapshot.htm)) and add a progression value to it.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_ProgressionSnapshot_BeginSnapshot">EpicGames_ProgressionSnapshot_BeginSnapshot

  Creates a new progression-snapshot resource for a given user. This function will return a progression-snapshot identifier output parameter. Use that identifier to reference the snapshot in the other functions:

* [EpicGames_ProgressionSnapshot_AddProgression](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_AddProgression.htm)
* [EpicGames_ProgressionSnapshot_DeleteSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_DeleteSnapshot.htm)
* [EpicGames_ProgressionSnapshot_EndSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_EndSnapshot.htm)
* [EpicGames_ProgressionSnapshot_SubmitSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_SubmitSnapshot.htm)

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_ProgressionSnapshot_BeginSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_BeginSnapshot/index.html)

<br>

**Syntax:**

```gml
EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId);
```

|Argument|Type|Description|
|----|----|----|
|local_UserId|string|The Product User ID of the local user to whom the key/value pair belong|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId)
EpicGames_ProgressionSnapshot_AddProgression(identifier, "PlayerName", "Hero");
```
  The code sample above shows how to create a snapshot and add a progression value to it ([EpicGames_ProgressionSnapshot_AddProgression](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EOS_ProgressionSnapshot_AddProgression.htm)).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_ProgressionSnapshot_DeleteSnapshot">EpicGames_ProgressionSnapshot_DeleteSnapshot

  Wipes out all progression data for the given user from the service. However, any previous progression data that haven&#39;t been submitted yet are retained.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_ProgressionSnapshot_DeleteSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_DeleteSnapshot/index.html)

<br>

**Syntax:**

```gml
EpicGames_ProgressionSnapshot_DeleteSnapshot(userId);
```

|Argument|Type|Description|
|----|----|----|
|userId|string|The Product User ID of the local user to whom the key/value pair belong|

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
|type|real|`"EpicGames_ProgressionSnapshot_DeleteSnapshot"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_DeleteSnapshot(userId);
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_ProgressionSnapshot_DeleteSnapshot")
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

# <a name="EpicGames_ProgressionSnapshot_EndSnapshot">EpicGames_ProgressionSnapshot_EndSnapshot

  Cleans up and releases resources associated with the given progression snapshot identifier.

> **:information_source: NOTE**
>
> This function should be called after submission ([EpicGames_ProgressionSnapshot_SubmitSnapshot](#EpicGames_ProgressionSnapshot_SubmitSnapshot)).

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_ProgressionSnapshot_EndSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_EndSnapshot/index.html)

<br>

**Syntax:**

```gml
EpicGames_ProgressionSnapshot_EndSnapshot(snapshotId);
```

|Argument|Type|Description|
|----|----|----|
|snapshotId|string|The Snapshot Id received via a [EpicGames_ProgressionSnapshot_BeginSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_BeginSnapshot.htm) function.|

<br>

**Returns:**

```gml
struct
```

|Key|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|

<br>

**Example:**

```gml
result = EpicGames_ProgressionSnapshot_EndSnapshot(snapshotId)
if (result.status == EpicGames_Success)
{
    show_debug_message("EpicGames_ProgressionSnapshot_EndSnapshot: success");
}
```
  The code above matches the response status and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_ProgressionSnapshot_SubmitSnapshot">EpicGames_ProgressionSnapshot_SubmitSnapshot

  Saves the previously added Key/Value pairs of a given Snapshot to the service. 
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:information_source: NOTE**
>
> This will overwrite any prior progression data stored with the service that&#39;s associated with the user.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_ProgressionSnapshot_SubmitSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_SubmitSnapshot/index.html)

<br>

**Syntax:**

```gml
EpicGames_ProgressionSnapshot_SubmitSnapshot(snapshotId);
```

|Argument|Type|Description|
|----|----|----|
|snapshotId|real|The Snapshot Id received via a [EpicGames_ProgressionSnapshot_BeginSnapshot](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\ProgressionSnapshot\EpicGames_ProgressionSnapshot_BeginSnapshot.htm) function.|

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
|type|string|`"EpicGames_ProgressionSnapshot_SubmitSnapshot"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_SubmitSnapshot(snapshotId);
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_ProgressionSnapshot_SubmitSnapshot")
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