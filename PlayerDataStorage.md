<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Player_Data_Storage">Player Data Storage

  The [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage) enables developers using  **Epic Online Services**  (EOS) to save encrypted, user-specific, game-specific data to cloud servers. Data that you store through this interface is accessible to the user on any device where they can log in. The Player Data Storage Interface supports any file format; typical use cases would include saved games and replay data.

## Functions

  These functions are provided for handling player data storage:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_CopyFileMetadataByFilename.htm)
* [EpicGames_PlayerDataStorage_DeleteCache](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_DeleteCache.htm)
* [EpicGames_PlayerDataStorage_DeleteFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_DeleteFile.htm)
* [EpicGames_PlayerDataStorage_DuplicateFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_DuplicateFile.htm)
* [EpicGames_PlayerDataStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_GetFileMetadataCount.htm)
* [EpicGames_PlayerDataStorage_QueryFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFile.htm)
* [EpicGames_PlayerDataStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFileList.htm)
* [EpicGames_PlayerDataStorage_ReadFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_ReadFile.htm)
* [EpicGames_PlayerDataStorage_WriteFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_WriteFile.htm)
* [EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest](#EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest)

## Structures

  These are the structures used by this API:

* [PlayerFileMetadata](PlayerDataStorage_Structures#PlayerFileMetadata)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex">EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex

  Get the cached copy of a file&#39;s metadata by index. The metadata will be for the last retrieved or successfully saved version, and will not include any local changes that have not been committed by calling [EpicGames_PlayerDataStorage_WriteFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_WriteFile.htm).

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataAtIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID,index)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user who is requesting file metadata|
|index|real|The index to get metadata for|

<br>

**Returns:**

```gml
struct (PlayerFileMetadata)
```

<br>

**Example:**

```gml
var count = EpicGames_PlayerDataStorage_GetFileMetadataCount(userID)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID,i);
    Filename = struct.Filename;
}
```
  The above code will show an example of how the function should be used. The player file metadata is returned providing an index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_PlayerDataStorage_CopyFileMetadataByFilename">EpicGames_PlayerDataStorage_CopyFileMetadataByFilename

  Create the cached copy of a file&#39;s metadata by filename. The metadata will be for the last retrieved or successfully saved version, and will not include any changes that have not completed writing.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataByFilename/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_CopyFileMetadataByFilename(userID, filename)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user who is requesting file metadata|
|filename|string|The file's name to get metadata for|

<br>

**Returns:**

```gml
struct (PlayerFileMetadata)
```

<br>

**Example:**

```gml
var struct = EpicGames_PlayerDataStorage_CopyFileMetadataByFilename(userID, filename)
if(struct.status == EpicGames_Success)
{
    var Filename = struct.Filename
}
```
  The above code will show an example of how the function should be used. The player file metadata is returned for a provided filename.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_PlayerDataStorage_DeleteCache">EpicGames_PlayerDataStorage_DeleteCache

  Clear previously cached file data. This operation will be done asynchronously. All cached files except those corresponding to the transfers in progress will be removed. Warning: Use this with care. Cache system generally tries to clear old and unused cached files from time to time. Unnecessarily clearing cache can degrade performance as SDK will have to re-download data.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_DeleteCache](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteCache/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_DeleteCache(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|Product User ID of the local user who is deleting his cache|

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
|type|string|`"EpicGames_PlayerDataStorage_DeleteCache"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DeleteCache(userID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DeleteCache")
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

# <a name="EpicGames_PlayerDataStorage_DeleteFile">EpicGames_PlayerDataStorage_DeleteFile

  Deletes an existing file in the cloud. If successful, the file&#39;s data will be removed from our local cache.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_DeleteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_DeleteFile(userID,filename)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user who authorizes deletion of the file; must be the file's owner|
|filename|string|The name of the file to delete|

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
|type|string|`"EpicGames_PlayerDataStorage_DeleteFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DeleteFile(userID,"MyFilename.txt")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DeleteFile")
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

# <a name="EpicGames_PlayerDataStorage_DuplicateFile">EpicGames_PlayerDataStorage_DuplicateFile

  Copies the data of an existing file to a new filename. This action happens entirely on the server and will not upload the contents of the source destination file from the host. This function paired with a subsequent [EpicGames_PlayerDataStorage_DeleteFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_DeleteFile.htm) can be used to rename a file. If successful, the destination file&#39;s metadata will be updated in our local cache.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_DuplicateFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DuplicateFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_DuplicateFile(userID,source,destination)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user who authorized the duplication of the requested file; must be the original file's owner|
|source|string|The name of the existing file to duplicate|
|destination|string|The name of the new file|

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
|type|string|`"EpicGames_PlayerDataStorage_DuplicateFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DuplicateFile(userID,"myNiceFile.dat","myNiceFile2.dat")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DuplicateFile")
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

# <a name="EpicGames_PlayerDataStorage_GetFileMetadataCount">EpicGames_PlayerDataStorage_GetFileMetadataCount

  Get the count of files we have previously queried information for and files we have previously read from / written to.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_GetFileMetadataCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_GetFileMetadataCount(userID)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user who is requesting file metadata|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_PlayerDataStorage_GetFileMetadataCount(userID)
for (var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID,i);
    Filename = struct.Filename;
}
```
  The above code will show an example of how the function should be used. After a successcull call to [EpicGames_PlayerDataStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_QueryFileList.htm), the function [EpicGames_PlayerDataStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_GetFileMetadataCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_CopyFileMetadataAtIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_PlayerDataStorage_QueryFile">EpicGames_PlayerDataStorage_QueryFile

  Query a specific file&#39;s metadata, such as file names, size, and a MD5 hash of the data. This is not required before a file may be opened, saved, copied, or deleted. Once a file has been queried, its metadata will be available by the one of the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EpicGames_PlayerDataStorage_CopyFileMetadataByFilename.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_QueryFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_QueryFile(userID,filename)
```

|Argument|Type|Description|
|----|----|----|
|userID|string|The Product User ID of the local user requesting file metadata|
|filename|string|The name of the file being queried|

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
|type|string|`"EpicGames_PlayerDataStorage_QueryFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_QueryFile(userID,"myFile.txt")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_QueryFile")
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

# <a name="EpicGames_PlayerDataStorage_QueryFileList">EpicGames_PlayerDataStorage_QueryFileList

  Query the file metadata, such as file names, size, and a MD5 hash of the data, for all files owned by this user for this application. This is not required before a file may be opened, saved, copied, or deleted.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_CopyFileMetadataByFilename.htm)
* [EpicGames_PlayerDataStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EOS_PlayerDataStorage_GetFileMetadataCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_QueryFileList](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFileList/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_QueryFileList(userID)
```

|Argument|Description|
|----|----|
|userID|The Product User ID of the local user who requested file metadata|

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
|type|string|`"EpicGames_PlayerDataStorage_QueryFileList"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_QueryFileList(userID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_QueryFileList")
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

# <a name="EpicGames_PlayerDataStorage_ReadFile">EpicGames_PlayerDataStorage_ReadFile

  Retrieve the contents of a specific file, potentially downloading the contents if we do not have a local copy, from the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_ReadFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_ReadFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_ReadFile(userID, file, path)
```

|Argument|Description|
|----|----|
|userID|The Product User ID of the local user who is reading the requested file|
|filen|The file name to read; this file must already exist|
|path|local path where save the file|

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
|type|string|`"EpicGames_PlayerDataStorage_ReadFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_ReadFile(userID,"MyFavPic.png","path/to/save/MyFavPic.png")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_ReadFile")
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

# <a name="EpicGames_PlayerDataStorage_WriteFile">EpicGames_PlayerDataStorage_WriteFile

  Write new data to a specific file, potentially overwriting any existing file by the same name, to the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorage_WriteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_WriteFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorage_WriteFile(userID,file,path)
```

|Argument|Description|
|----|----|
|userID|The Product User ID of the local user who is writing the requested file to the cloud|
|file|The name of the file to write; if this file already exists, the contents will be replaced if the write request completes successfully|
|path|Local path of the file to upload|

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
|type|string|`"EpicGames_PlayerDataStorage_WriteFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_WriteFile(userID,"myData.dat",/path/to/file/myData.dat)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_WriteFile")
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

# <a name="EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest">EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest

  Attempt to cancel this file request in progress. This is a best-effort command and is not guaranteed to be successful if the request has completed before this function is called.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_PlayerDataStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorageFileTransferRequest_CancelRequest/index.html)

<br>

**Syntax:**

```gml
EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest(filename)
```

|Argument|Type|Description|
|----|----|----|
|filename|string|Filename contained in the process to cancel|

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
|type|string|`"EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest("myFile.txt")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest")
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