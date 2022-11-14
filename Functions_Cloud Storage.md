<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_Cancel">FirebaseStorage_Cancel

  This function is used to cancel an upload (see [FirebaseStorage_Upload](#FirebaseStorage_Download)) or download (see [FirebaseStorage_Download](#FirebaseStorage_Download)) process.

<br>

**Syntax:**

```gml
FirebaseStorage_Cancel(listener)
```

|Argument|Description|
|----|----|
|listener|The upload/download asynchronous listener|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
listener = FirebaseStorage_Upload(localfile, path);

// After some time
FirebaseStorage_Cancel(listener);

```
  The code above will start a file upload to the given `path` (using the [FirebaseStorage_Upload](#FirebaseStorage_Download) function) and after a while cancel it.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_Delete">FirebaseStorage_Delete

  This function deletes a path in the Firebase Cloud Storage and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseStorage_Delete(firebasePath, [bucket])
```

|Argument|Type|Description|
|----|----|----|
|firebasePath|string|The remote path on the Firebase Cloud Storage server|
|bucket|string|Other Firebase Storage bucket **:eight_pointed_black_star: OPTIONAL** |

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseStorage_Delete"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote path.|
|success|bool|Whether or not the download succeeded (if finished) :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
var uid = FirebaseAuthentication_GetUID();
listenerId = FirebaseStorage_Delete("UserProfiles/" + uid + "/img.png");
```
  The code above uses the user identifier (provided by the function `FirebaseAuthentication_GetUID()` from the Firebase Authentication extension) to create a remote path and then deletes a file in that path. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_Delete")
{
    if (async_load[? "success"])
    {
        show_debug_message("File was deleted");
    }
    else
    {
        show_debug_message("File could not be deleted");
    }
}
```
  The code above matches the response against the correct event **type** and logs whether the task was completed successfully or not.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_Download">FirebaseStorage_Download

  This function is used to download files from a remote path and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function is not available on the Web target.

<br>

**Syntax:**

```gml
FirebaseStorage_Download(localPath, firebasePath, [bucket])
```

|Argument|Type|Description|
|----|----|----|
|localPath|string|The local path where the files will be downloaded|
|firebasePath|string|The remote path on the Firebase Cloud Storage server|
|bucket|string|Other Firebase Storage bucket :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseStorage_Download"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote file path.|
|localPath|string|The local file path.|
|success|bool|Whether or not the download succeeded (if finished) :eight_pointed_black_star: OPTIONAL|
|transferred|real|Number of transferred bytes (if NOT finished) :eight_pointed_black_star: OPTIONAL|
|total|real|Total number of bytes (if NOT finished) :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
var uid = FirebaseAuthentication_GetUID()
listenerId = FirebaseStorage_Download("profilePic.png", "UserProfiles/" + uid + "/img.png")
```
  The code above uses the user identifier (provided by the function `FirebaseAuthentication_GetUID()` from the Firebase Authentication extension) to create a remote path string, then downloads a file from the server to a local path. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_Download")
{
    if (ds_map_exists(async_load[? "success"]))
    {
        if (async_load[? "success"])
        {
            global.percent = 100;
            img = sprite_add(async_load[?"localPath"], 0, 0, 0, 0, 0);
            show_message_async("Download SUCCESS")
        }
        else
        {
            global.percent = 0;
            show_message_async("Download FAILED")
        }
    }
    else
    {
        global.percent = 100 * async_load[? "transferred"] / async_load[? "total"];
    }
}
```
  The code above matches the response against the correct event **type** and if the download has not finished yet (`&quot;success&quot;` key is not present) then calculates the download percentage and stores it inside a global variable (`global.percent`). When the download finishes it checks if it was a successful download and if so it adds the downloaded file as a sprite (using the [sprite_add](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function).

> **:information_source: NOTE**
>
> Always remember to [free sprites](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_delete.htm) added this way when you no longer need them, otherwise it can lead to memory leaks.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_GetURL">FirebaseStorage_GetURL

  This function asynchronously retrieves a long lived download URL with a revocable token. This can be used to share the file with others, but can be revoked by the developer in the Firebase Console if desired.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseStorage_GetURL(firebasePath, [bucket])
```

|Argument|Type|Description|
|----|----|----|
|firebasePath|string|The remote path on Firebase Cloud Storage server.|
|bucket|string|Other Firebase Storage bucket :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"FirebaseStorage_GetURL"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote file path.|
|success|bool|Whether or not the task succeeded|
|value|string|The URL of the file (if task succeeded) :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
listenerId = FirebaseStorage_GetURL(path);
```
  The code above tries to retrieve an URL from a remote path on the Firebase Cloud Storage server. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_GetURL")
{
    if (async_load[? "success"])
    {
        show_debug_message(async_load[? "path"] + " URL: " + async_load[? "value"]);
    }
    else
    {
        show_debug_message("There was an error retrieving the URL");
    }
}
```
  The code above matches the response against the correct event **type** and if the task was successful it logs the retrieved URL for the specific path.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_List">FirebaseStorage_List

  This function queries the contents of a Firebase Cloud Storage path, if `pageToken` is provided the query will start after the page number provided. It also returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseStorage_List(path, maxResults, [pageToken, bucket])
```

|Argument|Description|
|----|----|
|path|The remote Firebase path to query|
|maxResults|The max number of results|
|pageToken|Token of the last request :eight_pointed_black_star: OPTIONAL|
|bucket|Other Firebase Storage bucket :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseStorage_List"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote path.|
|success|bool|Whether or not the task succeeded|
|files|string|A JSON formatted string of an array of file paths. :eight_pointed_black_star: OPTIONAL|
|folders|string|A JSON formatted string of an array of folder paths. :eight_pointed_black_star: OPTIONAL|
|pageToken|real|The current query page.|

<br>

**Example:**

```gml
listenerId = FirebaseStorage_List("/testing", 5);
```
  The code above queries for files and folders inside the path `&quot;/testing&quot;`, returning a maximum of `5` results. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_List")
{
    if (async_load[? "success"])
    {
        global.arrayOfFiles = json_parse(async_load[? "files"]);
        global.arrayOfFolders = json_parse(async_load[? "folders"]);
    }
}
```
  The code above matches the response against the correct event **type** and if the task was successful it stores the files and folders paths parsed as arrays (using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) inside global variables (`global.arrayOfFiles` and `global.arrayOfFolders`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_ListAll">FirebaseStorage_ListAll

  This function queries all the contents of a Firebase Cloud Storage path and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseStorage_ListAll(path, [bucket])
```

|Argument|Description|
|----|----|
|path|The remote Firebase path to query|
|bucket|Other Firebase Storage bucket **:eight_pointed_black_star: OPTIONAL** |

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseStorage_ListAll"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote path.|
|success|bool|Whether or not the task succeeded|
|files|string|A JSON formatted string of an array of file paths. :eight_pointed_black_star: OPTIONAL|
|folders|string|A JSON formatted string of an array of folder paths. :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
listenerId = FirebaseStorage_ListAll("/testing");
```
  The code above queries for all files and folders inside the path `&quot;/testing&quot;`. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_ListAll")
{
    if (async_load[? "success"])
    {
        global.arrayOfFiles = json_parse(async_load[? "files"]);
        global.arrayOfFolders = json_parse(async_load[? "folders"]);
    }
}
```
  The code above matches the response against the correct event **type** and if the task was successful it stores the files and folders paths parsed as arrays (using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) inside global variables (`global.arrayOfFiles` and `global.arrayOfFolders`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseStorage_Download">FirebaseStorage_Download

  This function uploads files to a given path and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function is not available on the Web target.

<br>

**Syntax:**

```gml
FirebaseStorage_Upload(localPath, firebasePath, [bucket])
```

|Argument|Type|Description|
|----|----|----|
|localPath|string|The local path to a file|
|firebasePath|string|The remote path on the Firebase Cloud Storage server|
|bucket|string|Other Firebase Storage bucket :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseStorage_Upload"`|
|listener|real|The asynchronous listener ID.|
|path|string|The remote file path.|
|localPath|string|The local file path.|
|success|bool|Whether or not the upload succeeded (if finished) :eight_pointed_black_star: OPTIONAL|
|transferred|real|Number of transferred bytes (if NOT finished) :eight_pointed_black_star: OPTIONAL|
|total|real|Total number of bytes (if NOT finished) :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
var uid = FirebaseAuthentication_GetUID()
listenerId = FirebaseStorage_Upload("profilePic.png", "UserProfiles/" + uid + "/img.png")
```
  The code above uses the user identifier (provided by the function `FirebaseAuthentication_GetUID()` from the Firebase Authentication extension) to create a remote path string, and then uploads a file to the remote server. The function call will return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseStorage_Upload")
{
    if (!ds_map_exists(async_load[? "success"]))
    {
        global.percent = 100 * async_load[? "transferred"] / async_load[? "total"];
    }
    else
    {
        show_debug_message("The upload terminated");
    }
}
```
  The code above matches the response against the correct event **type** and if the upload has not finished yet (`&quot;success&quot;` key is not present) then calculates the upload percentage and stores it inside a global variable (`global.percent`).


<br><br>

---