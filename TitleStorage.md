<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Title_Storage">Title Storage

  The [Title Storage Interface](https://dev.epicgames.com/docs/game-services/title-storage) enables developers using  **Epic Online Services**  (EOS) to retrieve encrypted data from cloud servers. Data that you store through this interface is accessible to any user on any device where they can log in. While similar to the [Player Data Storage](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\PlayerDataStorage.htm), this interface is specialized to handle game-specific data rather than user-specific data, and can provide different versions of files based on the user&#39;s platform, region, or other conditions.

## Functions

  These functions are provided for handling title storage:

* [EpicGames_TitleStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_TitleStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_CopyFileMetadataByFilename.htm)
* [EpicGames_TitleStorage_DeleteCache](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_DeleteCache.htm)
* [EpicGames_TitleStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_GetFileMetadataCount.htm)
* [EpicGames_TitleStorage_QueryFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFile.htm)
* [EpicGames_TitleStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFileList.htm)
* [EpicGames_TitleStorage_ReadFile](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_ReadFile.htm)
* [EpicGames_TitleStorageFileTransferRequest_CancelRequest](#EpicGames_TitleStorageFileTransferRequest_CancelRequest)

## Structures

  These are the structures used by this API:

* [TitleFileMetadata](TitleStorage_Structures#TitleFileMetadata)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_TitleStorage_CopyFileMetadataAtIndex">EpicGames_TitleStorage_CopyFileMetadataAtIndex

  Get the cached copy of a file&#39;s metadata by index. The metadata will be for the last retrieved version.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_TitleStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_CopyFileMetadataAtIndex/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_CopyFileMetadataAtIndex(userID,index)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user who is requesting file metadata (optional)|
|index|The index to get data for|

<br>

**Returns:**

```gml
struct (TitleFileMetadata)
```

<br>

**Example:**

```gml
var count = EpicGames_TitleStorage_GetFileMetadataCount(userID)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_TitleStorage_CopyFileMetadataAtIndex(userID,i);
    Filename = struct.Filename;
}
```
  The above code will show an example of how the function should be used. The title file metadata is returned for the provided file index.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_TitleStorage_CopyFileMetadataByFilename">EpicGames_TitleStorage_CopyFileMetadataByFilename

  Create a cached copy of a file&#39;s metadata by filename. The metadata will be for the last retrieved or successfully saved version, and will not include any changes that have not completed writing.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_TitleStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_CopyFileMetadataByFilename/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_CopyFileMetadataByFilename(userID,name)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user who is requesting file metadata (optional)|
|name|The file's name to get data for|

<br>

**Returns:**

```gml
struct (TitleFileMetadata)
```

<br>

**Example:**

```gml
var struct = EpicGames_TitleStorage_CopyFileMetadataByFilename(userID,i);
if(struct.status == EpicGames_Success)
{
    Filename = struct.Filename;
}
```
  The above code will show an example of how the function should be used. The title file metadata is returned for the provided file name.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_TitleStorage_DeleteCache">EpicGames_TitleStorage_DeleteCache

  Clear previously cached file data. This operation will be done asynchronously. All cached files except those corresponding to the transfers in progress will be removed. Warning: Use this with care. Cache system generally tries to clear old and unused cached files from time to time. Unnecessarily clearing cache can degrade performance as SDK will have to re-download data.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_DeleteCache](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_DeleteCache/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_DeleteCache(userID)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user who is deleting his cache (optional)|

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
|type|string|The string `"EpicGames_TitleStorage_DeleteCache"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_TitleStorage_DeleteCache(userID)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_TitleStorage_DeleteCache")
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

# <a name="EpicGames_TitleStorage_GetFileMetadataCount">EpicGames_TitleStorage_GetFileMetadataCount

  Get the count of files we have previously queried information for and files we have previously read from / written to.

> **:information_source: NOTE**
>
> Requires a previous call to [EpicGames_TitleStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFileList.htm) to store values in cache.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_GetFileMetadataCount/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_GetFileMetadataCount(userID)
```

|Argument|Description|
|----|----|
|userID|Object containing properties related to which user is requesting the metadata count|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
var count = EpicGames_TitleStorage_GetFileMetadataCount(userID)
for(var i = 0 ; i < count ; i ++)
{
    var struct = EpicGames_TitleStorage_CopyFileMetadataAtIndex(userID,i);
    Filename = struct.Filename;
}
```
  The above code will show an example of how the function should be used. After a successcull call to[EpicGames_TitleStorage_QueryFileList](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_QueryFileList.htm), the function [EpicGames_TitleStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_GetFileMetadataCount.htm) will return the number of entries in the query array which can then be accessed using the [EpicGames_TitleStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_CopyFileMetadataAtIndex.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_TitleStorage_QueryFile">EpicGames_TitleStorage_QueryFile

  Query a specific file&#39;s metadata, such as file names, size, and a MD5 hash of the data. This is not required before a file may be opened. Once a file has been queried, its metadata will be available by the [EpicGames_TitleStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EpicGames_TitleStorage_CopyFileMetadataAtIndex.htm) and [EpicGames_TitleStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EpicGames_TitleStorage_CopyFileMetadataByFilename.htm) functions.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_QueryFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_QueryFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_QueryFile(userID,file)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user requesting file metadata (optional)|
|file|The requested file's name|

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
|type|string|The string `"EpicGames_TitleStorage_QueryFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_TitleStorage_QueryFile(userID,"myFile.dat")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_TitleStorage_QueryFile")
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

# <a name="EpicGames_TitleStorage_QueryFileList">EpicGames_TitleStorage_QueryFileList

  Query the file metadata, such as file names, size, and a MD5 hash of the data, for all files available for current user based on their settings (such as game role) and tags provided. This is not required before a file can be downloaded by name.
  Once the callback has been fired with a successful [EpicGames Result](EpicGames_Result#Heading), it is possible to call one of the following functions:

* [EpicGames_TitleStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_TitleStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_CopyFileMetadataByFilename.htm)
* [EpicGames_TitleStorage_GetFileMetadataCount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EOS_TitleStorage_GetFileMetadataCount.htm)

  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_QueryFileList](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_QueryFileList/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_QueryFileList(userID, tag)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user who requested file metadata|
|tag|List of tags to use for lookup.|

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
|type|string|The string `"EpicGames_TitleStorage_QueryFileList"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_TitleStorage_QueryFileList(userID,"Tag1")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_TitleStorage_QueryFileList")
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

# <a name="EpicGames_TitleStorage_ReadFile">EpicGames_TitleStorage_ReadFile

  Retrieve the contents of a specific file, potentially downloading the contents if we do not have a local copy, from the cloud. This request will occur asynchronously, potentially over multiple frames.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorage_ReadFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_ReadFile/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorage_ReadFile(userID,file,path)
```

|Argument|Description|
|----|----|
|userID|Product User ID of the local user who is reading the requested file|
|file|The file name to read; this file must already exist|
|path|Local path where save the file|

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
|type|string|The string `"EpicGames_TitleStorage_ReadFile"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_TitleStorage_ReadFile(userID,"Preferences.json","/path/to/save/Preferences.json")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_TitleStorage_ReadFile")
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

# <a name="EpicGames_TitleStorageFileTransferRequest_CancelRequest">EpicGames_TitleStorageFileTransferRequest_CancelRequest

  Attempt to cancel this file request in progress. This is a best-effort command and is not guaranteed to be successful if the request has completed before this function is called.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_TitleStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorageFileTransferRequest_CancelRequest/index.html)

<br>

**Syntax:**

```gml
EpicGames_TitleStorageFileTransferRequest_CancelRequest(filename)
```

|Argument|Description|
|----|----|
|filename|Filename contained in the process to cancel|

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
|type|string|The string `"EpicGames_TitleStorageFileTransferRequest_CancelRequest"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_TitleStorageFileTransferRequest_CancelRequest("myFile.txt")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_TitleStorageFileTransferRequest_CancelRequest")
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