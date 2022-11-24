<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Storage">Storage

  This is a module for managing of cloud storage files.

## Functions

  The following functions are provided to interact with this module:

* [GOG_Storage_DownloadSharedFile](#GOG_Storage_DownloadSharedFile)
* [GOG_Storage_FileDelete](#GOG_Storage_FileDelete)
* [GOG_Storage_FileExists](#GOG_Storage_FileExists)
* [GOG_Storage_FileRead](#GOG_Storage_FileRead)
* [GOG_Storage_FileShare](#GOG_Storage_FileShare)
* [GOG_Storage_FileWrite](#GOG_Storage_FileWrite)
* [GOG_Storage_GetDownloadedSharedFileByIndex](#GOG_Storage_GetDownloadedSharedFileByIndex)
* [GOG_Storage_GetDownloadedSharedFileCount](#GOG_Storage_GetDownloadedSharedFileCount)
* [GOG_Storage_GetFileCount](#GOG_Storage_GetFileCount)
* [GOG_Storage_GetFileNameByIndex](#GOG_Storage_GetFileNameByIndex)
* [GOG_Storage_GetFileSize](#GOG_Storage_GetFileSize)
* [GOG_Storage_GetFileTimestamp](#GOG_Storage_GetFileTimestamp)
* [GOG_Storage_GetSharedFileName](#GOG_Storage_GetSharedFileName)
* [GOG_Storage_GetSharedFileOwner](#GOG_Storage_GetSharedFileOwner)
* [GOG_Storage_GetSharedFileSize](#GOG_Storage_GetSharedFileSize)
* [GOG_Storage_SharedFileClose](#GOG_Storage_SharedFileClose)
* [GOG_Storage_SharedFileRead](#GOG_Storage_SharedFileRead)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_DownloadSharedFile">GOG_Storage_DownloadSharedFile

  Downloads previously shared file.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

<br>

**Syntax:**

```gml
GOG_Storage_DownloadSharedFile(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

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
|type|string|`"GOG_Storage_DownloadSharedFile"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|sharedFileID|string|The ID of the shared file.|
|fileName|string|Name of the shared file|

<br>

**Example:**

```gml
GOG_Storage_DownloadSharedFile(sharedFileID)
```
  The code sample above starts a task for download a shared file, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Storage_DownloadSharedFile")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    var sharedFileID = async_load[?"sharedFileID"]
    var fileName = async_load[?"fileName"]

    show_debug_message("DownloadSharedFile SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_FileDelete">GOG_Storage_FileDelete

  Deletes the file.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

```gml
GOG_Storage_FileDelete(fileName)
```

|Argument|Type|Description|
|----|----|----|
|fileName|string|The name of the file in the form of a path|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Storage_FileDelete (fileName)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_FileExists">GOG_Storage_FileExists

  Returns if the file exists.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

```gml
GOG_Storage_FileExists(fileName)
```

|Argument|Type|Description|
|----|----|----|
|fileName|string|The name of the file in the form of a path|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Storage_FileExists(fileName))
{
   //File exists, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_FileRead">GOG_Storage_FileRead

  Reads file content into the buffer.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

> <span class="warning">WARNING This function creates a new buffer everytime it is called you need to ensure you correctly delete the buffer when you don&#39;t need it anymore using the [buffer_delete](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

```gml
GOG_Storage_FileRead(fileName)
```

|Argument|Type|Description|
|----|----|----|
|fileName|string|The name of the file in the form of a path|

<br>

**Returns:**

```gml
id.buffer
```

<br>

**Example:**

```gml
var buffer = GOG_Storage_FileRead(fileName)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_FileShare">GOG_Storage_FileShare

  Uploads the file for sharing.
  This is an asynchronous function that will trigger the an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

```gml
GOG_Storage_FileShare(fileName)
```

|Argument|Type|Description|
|----|----|----|
|fileName|string|The name of the file in the form of a path|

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
|type|string|`"GOG_Storage_FileShare"`|
|error|string|The error message; only if request failed :eight_pointed_black_star: OPTIONAL|
|sharedFileID|string|The ID of the shared file.|
|fileName|string|Name of the shared file|

<br>

**Example:**

```gml
GOG_Storage_FileShare(fileName)
```
  The code sample above starts a task for sharing a file, which results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "GOG_Storage_FileShare")
{
    if (ds_map_exists(async_load,"error"))
    {
        show_debug_message(async_load[?"error"])
        exit
    }

    var sharedFileID = async_load[?"sharedFileID"]
    var fileName = async_load[?"fileName"]

    show_debug_message("FileShare SUCCESS")
}

```
  This code sample provides an example of handling the returned callback data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_FileWrite">GOG_Storage_FileWrite

  Writes data into the file.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed. 

> **:information_source: NOTE**
>
> The files created using this method will be stored in GOG Galaxy internal directory and should be accessed only via Galaxy SDK methods.

<br>

**Syntax:**

```gml
GOG_Storage_FileWrite(fileName, buffer)
```

|Argument|Type|Description|
|----|----|----|
|fileName|filename|Name of the file|
|buffer|id.buffer|Buffer with data|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml

GOG_Storage_FileWrite(fileName, buffer)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetDownloadedSharedFileByIndex">GOG_Storage_GetDownloadedSharedFileByIndex

  Returns the ID of the open downloaded shared file.

<br>

**Syntax:**

```gml
GOG_Storage_GetDownloadedSharedFileByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|real|Index as an integer in the range of [0, number of open downloaded shared files).|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID= GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner( sharedFileID )
   var buffer = GOG_Storage_SharedFileRead(sharedFileID )
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetDownloadedSharedFileCount">GOG_Storage_GetDownloadedSharedFileCount

  Returns the number of open downloaded shared files.
  <dl>
  </dl>

<br>

**Syntax:**

```gml
GetDownloadedSharedFileCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID= GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner(sharedFileID)
   var buffer = GOG_Storage_SharedFileRead(sharedFileID)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetFileCount">GOG_Storage_GetFileCount

  Returns number of the files in the storage.

<br>

**Syntax:**

```gml
GOG_Storage_GetFileCount()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var filename = GOG_Storage_GetFileNameByIndex(i)
   var fileSize = GOG_Storage_GetFileSize(filename)
   var fileTimestamp = GOG_Storage_GetFileTimestamp(filename)
   var fileSize = GOG_Storage_GetSharedFileSize(filename)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetFileNameByIndex">GOG_Storage_GetFileNameByIndex

  Returns name of the file.

<br>

**Syntax:**

```gml
GOG_Storage_GetFileNameByIndex(index)
```

|Argument|Type|Description|
|----|----|----|
|index|int64|The index as an integer in the range of [0, number of files).|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var filename = GOG_Storage_GetFileNameByIndex(i)
   var fileSize = GOG_Storage_GetFileSize(filename)
   var fileTimestamp = GOG_Storage_GetFileTimestamp(filename)
   var fileSize = GOG_Storage_GetSharedFileSize(filename)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetFileSize">GOG_Storage_GetFileSize

  Returns the size of the file.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

```gml
GOG_Storage_GetFileSize(filename)
```

|Argument|Type|Description|
|----|----|----|
|filename|string|The name of the file in the form of a path.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var filename = GOG_Storage_GetFileNameByIndex(i)
   var fileSize = GOG_Storage_GetFileSize(filename)
   var fileTimestamp = GOG_Storage_GetFileTimestamp(filename)
   var fileSize = GOG_Storage_GetSharedFileSize(filename)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetFileTimestamp">GOG_Storage_GetFileTimestamp

  Returns the timestamp of the last file modification.

> **:warning: REQUIREMENT**
>
> The name that specifies the file has to be provided in the form of a relative path that uses slashes as separators. Every part of the path must not refer to any special or restricted name on any of the supported platforms. Backslashes are not allowed.

<br>

**Syntax:**

```gml
GOG_Storage_GetFileTimestamp(filename)
```

|Argument|Type|Description|
|----|----|----|
|filename|string|The name of the file in the form of a path.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(i = 0 ; i < GOG_Storage_GetFileCount() ; i++)
{
   var filename = GOG_Storage_GetFileNameByIndex(i)
   var fileSize = GOG_Storage_GetFileSize(filename)
   var fileTimestamp = GOG_Storage_GetFileTimestamp(filename)
   var fileSize = GOG_Storage_GetSharedFileSize(filename)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetSharedFileName">GOG_Storage_GetSharedFileName

  Gets name of downloaded shared file.

<br>

**Syntax:**

```gml
GOG_Storage_GetSharedFileName(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner(sharedFileID)
   var buffer = GOG_Storage_SharedFileRead(sharedFileID)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetSharedFileOwner">GOG_Storage_GetSharedFileOwner

  Gets the owner ([GalaxyID](User#GalaxyID)) of downloaded shared file.

<br>

**Syntax:**

```gml
GOG_Storage_GetSharedFileOwner(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

<br>

**Returns:**

```gml
struct (GalaxyID)
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner(sharedFileID)
   var buffer = GOG_Storage_SharedFileRead(sharedFileID)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_GetSharedFileSize">GOG_Storage_GetSharedFileSize

  Gets size of downloaded shared file.

<br>

**Syntax:**

```gml
GOG_Storage_GetSharedFileSize(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner(sharedFileID)
   var buffer = GOG_Storage_SharedFileRead(sharedFileID)
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_SharedFileClose">GOG_Storage_SharedFileClose

  Closes downloaded shared file and frees the memory.

<br>

**Syntax:**

```gml
GOG_Storage_SharedFileClose(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Storage_SharedFileClose(sharedFileID)
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Storage_SharedFileRead">GOG_Storage_SharedFileRead

  Reads downloaded shared file content into the buffer.

> <span class="warning">WARNING This function creates a new buffer everytime it is called you need to ensure you correctly delete the buffer when you don&#39;t need it anymore using the [buffer_delete](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_Storage_SharedFileRead(sharedFileID)
```

|Argument|Type|Description|
|----|----|----|
|sharedFileID|int64|The ID of the shared file.|

<br>

**Returns:**

```gml
id.buffer
```

<br>

**Example:**

```gml
for(var i = 0 ; i < GetDownloadedSharedFileCount() ; i++)
{
   var sharedFileID = GOG_Storage_GetDownloadedSharedFileByIndex(index)
   var fileName = GOG_Storage_GetSharedFileName(sharedFileID)
   var fileSize = GOG_Storage_GetSharedFileSize(sharedFileID)
   var owner = GOG_Storage_GetSharedFileOwner(sharedFileID)
   var buffer = GOG_Storage_SharedFileRead(sharedFileID)
}
```
  The code above provides a simple usage example.


<br><br>

---