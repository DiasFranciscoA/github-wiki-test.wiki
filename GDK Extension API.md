<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GDK Extension API

  This is a collection of GameMaker Studio functions for interacting with the GDK Extension API. This API is comprised of modules that will allow you to access multiple Xbox Live features such as profile information, stats, leaderboards, achievements, storage and Microsoft Store add-ons (also known as In-App Purchases).

## Management

  Using the GDK Extension **requires** the developer to manually manage it. The following functions are provided for managing the extension:

* [gdk_init](#gdk_init)
* [gdk_update](#gdk_update)
* [gdk_quit](#gdk_quit)

## Modules

  Please look at the following sections for information on the different modules present in this library:

* [Base Module](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\Base\Base_Module.htm) (User)
* [Storage Module](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\Storage\Storage_Module.htm) (Save &amp; Load)
* [Xbox Live Module](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\Live\Xbox_Live_Module.htm) (Stats &amp; Achievements)
* [IAP Module](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\IAP_Module.htm) (In-App Purchases)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_init

  This function must be called before any other GDK extension function. It is recommended to use a persistent controller/manager object that is created or placed in the first room and to then call this function in its [Create Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

```gml
gdk_init(scid);
```

|Argument|Type|Description|
|----|----|----|
|scid|string|The service configuration ID (found under **Game setup** on the Partner Center).|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
gdk_init("00000000-0000-0000-0000-000060ddb039");
```
  The code above initialises the GDK Extension with the provided **SCID** string. This value can be acquired from your `MicrosoftGame.Config` file (that needs to be placed in the included files) or from the Partner Center.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_update

  This should be called each frame while GDK extension is active, recommend using a Controller persistent object that is created or placed in the first room and this call is in the [Step Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Object_Events.htm#).

<br>

**Syntax:**

```gml
gdk_update();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
gdk_update();
```
  In the code above we are ticking the update logic of the GDK extension, faling to call this function will make the extension stop working.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_quit

  This should be called on close down and no GDK extension functions should be called after it, recommend using a Controller (persistent) object that is created or placed in the first room and this call is in its [Destroy Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

```gml
gdk_quit();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
gdk_quit();
```
  In the code above will terminate the GDK extension and no GDK extension functions should be called after it.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_get_activating_user

  With this function you can retrieve the user ID pointer for the user that launched the game.

> **:information_source: NOTE**
>
> The returned user ID may not always be accurate as the active account can be changed at any time and this value will always return the user account that was active when the game launched.

<br>

**Syntax:**

```gml
xboxone_get_activating_user();
```

<br>

**Returns:**

```gml
Pointer (The user ID pointer)
```

<br>

**Example:**

```gml
global.main_user = xboxone_get_activating_user();
```
  In the code above we get the ID of the user responsible for launching the game and store it inside a global variable (`global.main_user`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_get_token_and_signature

  This function retrieves xtokens and signatures for web requests.
  This function returns -1 if it fails and 0 if succeeds to request the token/signature.
  This is an asynchronous function that will trigger the [System Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/System.htm) when the task is finished.

<br>

**Syntax:**

```gml
xboxone_get_token_and_signature(user, url, method, json_headers, body, force_refresh);
```

|Argument|Type|Description|
|----|----|----|
|index|int64|The user's unique identifier|
|url|string|The URL for the web request|
|method|string|The method type for the web request (http method)|
|json_headers|string|Headers for the web request (json formated string)|
|body|string/buffer ID|A buffer that contains the body of the web request (also accepts strings)|
|force_refresh|bool|Whether a refresh should be forced or not|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous System Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string `"tokenandsignature_result"`|
|status|real|Returns `-1` if request failed, `0` if succeeded|
|token|string|The token for the provided user|
|signature|string|The signature of the http request|

<br>

**Example:**

```gml
var headers = ds_map_create();
headers[?"this"] = "that";
headers[?"woot"] = "this";

var body = buffer_create(1, buffer_grow, 1);
buffer_write(body, buffer_string, "hello");

var url = "https://profile.xboxlive.com/users/me/profile/settings?settings=GameDisplayName";
var request_method = "GET";

if (xboxone_get_token_and_signature(xboxone_get_activating_user(), url, request_method, json_encode(headers), body, true) < 0) {
    show_message("Token query failed");
}
else {
    show_debug_message("Requested token.");
}

buffer_delete(body);
ds_map_destroy(headers);    

```
  In the code above we get perform a token request for the activating used ([xboxone_get_activating_user](#xboxone_get_activating_user)), this function behaves similarly to to a simple [http_request](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asynchronous_Functions/HTTP/http_request.htm) in the way you are required to provide a URL, http method (GET, POST, ...), the headers to be used in the request and the body that can be either in buffer or string format. We can catch the function callback inside the [System Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/System.htm), following the code below.

```gml
// Early exit if event type doesn't match
if (async_load[?"event_type"] != "tokenandsignature_result") exit

// Validate status
var status = async_load[?"status"];
if (status == 0) {

    // Success
    show_message("Token query succeeded. See output.");
    show_debug_message("The token of the user that opened the app: " + async_load[?"token"]);
    if (ds_map_exists(async_load, "signature")) {
        show_debug_message("The signature of the http request: " + async_load[?"signature"]);
    }
}
else {
    // Failure
    show_message("Token query failed");
}

```


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_get_user

  With this function you can retrieve the user ID pointer for the indexed user. If the user does not exist, the function will return the constant `pointer_null` instead. You can find the number of users currently logged in with the function [xboxone_get_user_count](#xboxone_get_user_count).

<br>

**Syntax:**

```gml
xboxone_get_user(index);
```

|Argument|Type|Description|
|----|----|----|
|index|integer|The index to get the user ID from.|

<br>

**Returns:**

```gml
Pointer (The user ID pointer)
```

<br>

**Example:**

```gml
for (var i = 0; i < xboxone_get_user_count(); i++)
  {
      user_id[i] = xboxone_get_user(i);
    }
```
  In the code above we loop through all the users currently singed in (using the `[xboxone_get_user_count](#xboxone_get_user_count)` function) and store their user IDs into an array (`user_id`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_get_user_count

  With this function you can find the total number of users currently signed in to the system. The returned value will be an integer.

<br>

**Syntax:**

```gml
xboxone_get_user_count();
```

<br>

**Returns:**

```gml
Real (The total number of users currently signed in to the system)
```

<br>

**Example:**

```gml
for (var i = 0; i < xboxone_get_user_count(); i++)
  {
      user_id[i] = xboxone_get_user(i);
    }
```
  In the code above we loop through all the users currently singed in to the system and store their user IDs into an array (using the [xboxone_get_user](#xboxone_get_user) function).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_show_account_picker

  This function launches the system's account picker for the specified pad ID, where selecting an account will associate it with the specified pad. The `guests` argument is either `true` or `false` – if `false` is specified no guest accounts can be selected, while `true` allows guest accounts. 

> **:warning: IMPORTANT**
>
> The argument `pad_id` is ignored by the GDK Extension and is only used when the function is called on console.

  This is an asynchronous function that will trigger the **Async Dialog** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_show_account_picker(pad_id, guests);
```

|Argument|Type|Description|
|----|----|----|
|pad_id|real|:warning: UNUSED Pad ID of the user to select the account for|
|guests|boolean|Whether we should allow guest accounts|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Dialog Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"xboxone_accountpicker"`|
|succeeded|boolean|Returns `true` if an account was select, `false` if cancelled|
|user|pointer|The store ID used when acquiring the license.|

<br>

**Example:**

```gml
xboxone_show_account_picker(0, false);
```
  In the code above we first request for an account selection dialog that allows no guest accounts. The function callback can be caught inside an [Async Dialog](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Dialog.htm) event, following the code below.

```gml
if (async_load[? "type"] == "xboxone_accountpicker")
{
    if (async_load[? "succeeded"] == false)
    {
        show_debug_message("User cancelled account selection!");
    }
}
```
  The code above matches the response against the correct event **id** , providing a failure message if `&quot;succeeded&quot;` is `false`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_load_buffer

  This function is used to load data from a file that you previously saved using the [gdk_save_buffer](#gdk_save_buffer) function. The data from the file is loaded into a buffer that you need to have created previously.
  The `offset` defines the starting position within the buffer for loading (in bytes), and the `size` is the size of the buffer area to be loaded from that offset onwards (also in bytes). You can supply a value of -1 for the size argument and the entire buffer will be loaded.
  Note that the function will load from a &quot;default&quot; folder, which does not need to be included as part of the file path you provide. This folder will be created if it doesn&#39;t exist when you save a file using [gdk_save_buffer](#gdk_save_buffer).

> **:warning: IMPORTANT**
>
> Before using this function it&#39;s required to set the workspace for storage operations using the function [xboxone_set_savedata_user](#xboxone_set_savedata_user).

  This is an asynchronous function that will trigger the **Async Save/Load** event when the task is finished.

<br>

**Syntax:**

```gml
gdk_load_buffer(buffer_idx, filename, offset, size);
```

|Argument|Type|Description|
|----|----|----|
|buffer_idx|integer|The index of the buffer to load data into.|
|filename|string|The name of the file to load.|
|offset|integer|The offset within the buffer to load from (in bytes).|
|size|integer|The size of the buffer area to load (in bytes).|

<br>

**Returns:**

```gml
Real (-1 if there was an error, otherwise the task request ID)
```

<br>

**Triggers:**

```gml
Asynchronous Save/Load Event
```

|Key|Type|Description|
|----|----|----|
|id|integer|The unique identifier of the asynchronous request.|
|error|real|0 is successful, some other value if there has been as error (error code).|
|status|real|1 if successful, 0 if failed.|
|file_size|real|The total size of the file being loaded.|
|load_size|real|The amount of bytes loaded into the buffer.|

<br>

**Example:**

```gml
requestId = gdk_load_buffer(buff, "Player_Save.sav", 0, 16384);
```
  In the code above we load a file into a buffer (`buff`). The function call will then return a request ID (`requestId`) that can be used inside an [Async Save/Load](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm) event.

```gml
if (async_load[? "id"] == requestId)
  {
      if (async_load[? "status"] == false)
      {
          show_debug_message("Load failed!");
      }
      else
      {
          show_debug_message("Load succeeded!");
      }
  }
```
  The code above matches the response against the correct request **id** , providing a success message if **status** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_save_buffer

  With this function you can save a buffer (or a part of it) to a file, ready to be read back into memory using the [gdk_load_buffer](#gdk_load_buffer) function. The `offset` defines the start position within the buffer to start saving from (in bytes), and the `size` is the size of the buffer area to be saved from that offset onwards (also in bytes).
  All files saved using this function will be placed in a &quot;default&quot; folder. This folder does not need to be included in the file path as it is added automatically by GameMaker. For example the filename path `&quot;Data\Player_Save.sav&quot;` would actually be saved to `&quot;default\Data\Player_Save.sav&quot;`. However, if you then load the file using the function [gdk_load_buffer](#gdk_load_buffer), you do not need to supply the &quot;default&quot; part of the path either.

> **:warning: IMPORTANT**
>
> Before using this function it&#39;s required to set the workspace for storage operations using the function [xboxone_set_savedata_user](#xboxone_set_savedata_user).

  This is an asynchronous function that will trigger the **Async Save/Load** event when the task is finished.

<br>

**Syntax:**

```gml
gdk_save_buffer(buffer_idx, filename, offset, size);
```

|Argument|Type|Description|
|----|----|----|
|buffer_idx|integer|The index of the buffer to save.|
|filename|string|The place where to save the buffer to (path + filename + extension).|
|offset|integer|The start position within the buffer for saving (in bytes).|
|size|integer|The size of the buffer area to be saved (in bytes).|

<br>

**Returns:**

```gml
Real (-1 if there was an error, otherwise the task request ID)
```

<br>

**Triggers:**

```gml
Asynchronous Save/Load Event
```

|Key|Type|Description|
|----|----|----|
|id|integer|The unique identifier of the asynchronous request.|
|error|real|0 is successful, some other value if there has been as error (error code).|
|status|real|1 if successful, 0 if failed.|

<br>

**Example:**

```gml
requestId = gdk_save_buffer(buff, "Player_Save.sav", 0, 16384);
```
  In the code above we save a buffer (`buff`) into a file. The function call will then return a request ID (`requestId`) that can be used inside an [Async Save/Load](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm) event.

```gml
if (async_load[? "id"] == requestId)
  {
      if (async_load[? "status"] == false)
      {
          show_debug_message("Save failed!");
      }
      else
      {
          show_debug_message("Save succeeded!");
      }
  }
```
  The code above matches the response against the correct request **id** , providing a success message if **status** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_save_group_begin

  This function is called when you want to begin the saving of multiple buffers to multiple files. The `container_name` is a string and will be used as the directory name for where the files will be saved, and should be used as part of the file path when loading the files back into the IDE later (using the [gdk_load_buffer](#gdk_load_buffer) function). This function is only for use with the [gdk_save_buffer](#gdk_save_buffer) function and you must also end the group save by calling [gdk_save_group_end](#gdk_save_group_end) function otherwise the files will not be saved out.

  This is an asynchronous function that will trigger the **Async Save/Load** event when the task is finished.

<br>

**Syntax:**

```gml
gdk_save_group_begin(container_name);
```

|Argument|Type|Description|
|----|----|----|
|container_name|string|The name of the container.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
gdk_save_group_begin("SaveGame");
  save1 = gdk_save_buffer(buff1, "Player_Save1.sav", 0, 16384);
  save2 = gdk_save_buffer(buff2, "Player_Save2.sav", 0, 16384);
    save3 = gdk_save_buffer(buff3, "Player_Save3.sav", 0, 16384);
      save4 = gdk_save_buffer(buff4, "Player_Save4.sav", 0, 16384);
        gdk_save_group_end();
```
  In the code above we save multiple buffers into different files using a buffer group for them. All the files will be saved inside the same `&quot;SaveGame&quot;` folder.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# gdk_save_group_end

  This function finishes the definition of a buffer save group. You must have previously called the function [gdk_save_group_begin](#gdk_save_group_begin) to initiate the group, then call the function [gdk_save_buffer](#gdk_save_buffer) for each file that you wish to save out. Finally you call this function, which will start the saving of the files. 
  This is an asynchronous function that will trigger the **Async Save/Load** event when the task is finished.

<br>

**Syntax:**

```gml
gdk_save_group_end();
```

<br>

**Returns:**

```gml
Real (-1 if there was an error, otherwise the task request ID)
```

<br>

**Triggers:**

```gml
Asynchronous Save/Load Event
```

|Key|Type|Description|
|----|----|----|
|id|integer|The unique identifier of the asynchronous request.|
|error|real|0 is successful, some other value if there has been as error (error code).|
|status|real|1 if successful, 0 if failed.|

<br>

**Example:**

```gml
gdk_save_group_begin("SaveGame");
    gdk_save_buffer(buff1, "Player_Save1.sav", 0, 16384);
    gdk_save_buffer(buff2, "Player_Save2.sav", 0, 16384);
      gdk_save_buffer(buff3, "Player_Save3.sav", 0, 16384);
        gdk_save_buffer(buff4, "Player_Save4.sav", 0, 16384);
          requestId = gdk_save_group_end();
```
  In the code above we save multiple buffers into different files using a buffer group for them. All the files will be saved inside the same `&quot;SaveGame&quot;` folder. Afterwards we end the group with a `gdk_save_group_end()` call, which will then return a requestID (`requestId`) that can be used inside an [Async Save/Load](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm) event.

```gml
if (async_load[? "id"] == requestId)
  {
      if (async_load[? "status"] == false)
      {
          show_debug_message("Group save failed!");
      }
      else
      {
          show_debug_message("Group save succeeded!");
      }
  }
```
  The code above matches the response against the correct request **id** , providing a success message if **status** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_get_savedata_user

  This function returns the user ID pointer (or the constant `pointer_null`) currently associated with file saving. See [xboxone_set_savedata_user](#xboxone_set_savedata_user) for further details.

<br>

**Syntax:**

```gml
xboxone_get_savedata_user();
```

<br>

**Returns:**

```gml
Pointer (The user ID currently being used for save data)
```

<br>

**Example:**

```gml
if (xboxone_get_savedata_user() != user_id[0])
{
    xboxone_set_savedata_user(user_id[0]);
}
```
  In the code above we check to see if the current savedata user is set to the user in the index 0 of the `user_id` array, and if not, we set it to that user id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_set_savedata_user

  This function sets all future file operations operating in the save game area (i.e. all file reads and writes made using the [gdk_load_buffer](#gdk_load_buffer) and [gdk_save_buffer](#gdk_save_buffer) functions) to be associated with the specified user. This can be called as often as necessary to redirect save data to the appropriate user, or you can use the constant `pointer_null` to lock save/load features.

<br>

**Syntax:**

```gml
xboxone_set_savedata_user(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (xboxone_get_savedata_user() != user_id[0])
{
    xboxone_set_savedata_user(user_id[0]);
}
```
  In the code above we check to see if the current savedata user is set to the user in the index 0 of the `user_id` array, and if not, we set it to that user id.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_achievements_set_progress

  This function can be used to update the progress of an achievement. You supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user), a string containing the `achievement`&#39;s numeric ID (as assigned in the Partner Center when it was created), and finally the `progress` value to set (from 0 to 100).

> **:warning: IMPORTANT**
>
> Note that the achievement system will refuse updates that are lower than the current progress value.<br>

  This is an asynchronous function that will trigger the **Async System** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_achievements_set_progress(user_id, achievement, progress);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|achievement|string|The achievement identification string (obtained from the Partner Center).|
|progress|real|The new progress value of the achievement (is a value between 0 and 100).|

<br>

**Returns:**

```gml
Real (negative if error, otherwise the System Request ID)
```

|Error|Description|
|----|----|
|-1|Invalid `user_id` was specified.|
|-2|Xbox Live context could not be retrieved.|

<br>

**Triggers:**

```gml
Asynchronous System Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string `"achievement result"`|
|requestID|real|The id of the request that fired this callback.|
|achievement|string|The achievement ID string passed to the function call.|
|progress|real|The updated progress value.|
|error|real|This will be: `0` if the progress update was successful; `xboxone_achievement_already_unlocked` if the achievement was unlocked in a previous request; or a negative number with the error code if request fails.|

<br>

**Example:**

```gml
requestId = xboxone_achievements_set_progress(user_id, "KilledFirstBoss", 100);
```
  In the code above we setting the `&quot;KilledFirstBoss&quot;` achievement as 100% complete, tshe function call will then return a request ID (`requestId`) that can be used inside an [Async System](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/System.htm) event. 

```gml
if (async_load[? "event_type"] == "achievement_result")
  {
    if (async_load[? "requestID"] == requestId)
      {
        if (async_load[? "error"] >= 0)
        {
            show_debug_message("Request succeeded");
        }
      }
}

```
  The code above matches the response against the correct **event_type** and **requestID** , and prints a debug message if the request was successful.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_check_privilege

  With this function you can check whether the given user has a privilege. If you set the `attempt_resolution` argument to `true` and the privilege isn&#39;t enabled, it will also open a system dialogue (suspending the game) to prompt the user to upgrade their account or to get the privilege in a different way as required. If the user then acquires the required privilege, the function will return `true`.
  This is an asynchronous function that will trigger the **Async System** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_check_privilege(user_id, privilege_id, attempt_resolution);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|privilege_id|constant|The privilege to check for (is a `xboxone_privilege_*` constant)|
|attempt_resolution|boolean|Requests for this privilege.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous System Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string `"check_privilege_result"`.|
|result|integer|One or more (bit-wise combined) of the `xboxone_privilege_*` constants.|
|privilege|constant|The privilege you have requested (is a `xboxone_privilege_*` constant)|

<br>

**Example:**

```gml
var user_one = xboxone_get_activating_user();
  xboxone_check_privilege(user_one, xboxone_privilege_multiplayer_sessions, true);
```
  In the code above we are getting the ID of the user that launched the game (using the function [xboxone_get_activating_user](#xboxone_get_activating_user)) and checking if they have privilege for multiplayer sessions and requesting for attempting resolution.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_fire_event

  This function can be used to fire a stat event. The `event_name` argument is the name of the event to be fired as defined in the Partner Center console for your game, and the following additional parameters will also depend on what you have a set up for the stat.
  The function will return 0 if the event was sent (and should be received/processed by the server) or -1 if there was an error (e.g. your events manifest file is outdated).

> **:information_source: NOTE**
>
> The first two parameters for an event usually default to the `user_id` (obtained from the [xboxone_get_user](#xboxone_get_user) function) and the game&#39;s `scid` (obtained from the Microsoft Partner Center).

<br>

**Syntax:**

```gml
xboxone_fire_event(event_name, ...);
```

|Argument|Type|Description|
|----|----|----|
|event_name|string|The name of the event to be triggered.|
|...|*|The parameters to be passed to the event as individual arguments.|

<br>

**Returns:**

```gml
Real (-1 on error, 0 if the function was successful)
```

<br>

**Example:**

```gml
var uid = xboxone_get_activating_user();
  var result = xboxone_fire_event("PlayerSessionStart", uid, global.scid, 0, 42, 42);
```
  In the code above we are firing the `&quot;PlayerSessionStart&quot;` event and passing some parameters, including the player&#39;s ID and the game&#39;s SCID as the first two parameters for the specified event.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_read_player_leaderboard

  This function allows you to read a leaderboard starting at the specified user, regardless of the user&#39;s rank or score, and ordered by percentile rank. You supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user) and a `friendfilter` that is one of the `achievement_filter_*` constants.

> **:warning: IMPORTANT**
>
>  This function requires [xboxone_stats_setup](#xboxone_stats_setup) before it can be used.

  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_read_player_leaderboard(ident, user_id, numitems, friendfilter);
```

|Argument|Type|Description|
|----|----|----|
|ident|string|The leaderboard id (if filter is `all_players`) or stat to read.|
|user_id|pointer|The user ID pointer.|
|numitems|real|The number of items to retrieve.|
|friendfilter|constant|One of the `achievement_filter_*` constants.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_leaderboard_info`|
|leaderboardid|string|The unique ID of the leaderboard as defined on the provider dashboard.|
|numentries|real|The number of entries in the leaderboard that you have received.|
|PlayerN|string|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|pointer|The unique user id of the player **N** |
|RankN|real|The rank of the player **N** within the leaderboard.|
|ScoreN|real|The score of the player **N** |

<br>

**Example:**

```gml
var uid = xboxone_get_activating_user();
      xboxone_read_player_leaderboard("MyLeaderboard", uid, 10, achievement_filter_all_players);
```
  In the code above we are querying the leaderboard with the ID `&quot;MyLeaderboard&quot;` for the first 10 entries including all players.
  We can catch the triggered callback using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "id"] == achievement_leaderboard_info)
  {
    global.numentries = async_load[? "numentries"];
      for (var i = 0; i < numentries; i++)
        {
            global.playername[i] = async_load[? "Player" + string(i)];
              global.playerid[i] = async_load[? "Playerid" + string(i)];
                global.playerrank[i] = async_load[? "Rank" + string(i)];
                  global.playerscore[i] = async_load[? "Score" + string(i)];
      }
}
```
  The code above matches the response against the correct **id** and stores the information of the top player names, ids, ranks and scores in global arrays.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_set_rich_presence

  This function is used to set the rich presence string for the given user. A Rich Presence string shows the user&#39;s in-game activity after the name of the game that the user is playing, separated by a hyphen. This string is displayed under a player&#39;s Gamertag in the &quot;Friends &amp; Clubs&quot; list as well as in the player&#39;s Xbox Live profile.
  When using this function you need to supply the `user_id` for the user, and then you can flag the user as currently active in the game or not (using `true`/`false`). The next argument is the `rich_presence_string` ID to show, and then finally you can (optionally) supply a `scid` string. Note that this is an optional argument -- if you have called [xboxone_stats_setup](#xboxone_stats_setup) you don&#39;t need to pass the `scid` here.

> **:information_source: TIP**
>
>  For more information on rich presence and how to set up the strings to use in the Partner Center, please see the Microsoft&#39;s [Rich Presence](https://docs.microsoft.com/en-us/gaming/xbox-live/features/social/presence/config/live-presence-config2) documentation.

> **:warning: IMPORTANT**
>
>  On the Windows platform it is not possible to check your rich presence string during development (when it&#39;s a sandboxed project).

<br>

**Syntax:**

```gml
xboxone_set_rich_presence(user_id, is_user_active, rich_presence_id, scid);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer|
|is_user_active|boolean|Flag the user as active or not|
|rich_presence_id|string|The rich present ID (defined in the Partner Center)|
|scid|string|:eight_pointed_black_star: OPTIONAL The Service Configuration ID string|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var user_one = xboxone_get_activating_user();
    xboxone_set_rich_presence(userId, true, "Playing_Challenge", global.scid);
```
  In the code above we are getting the active user (using the function [xboxone_get_activating_user](#xboxone_get_activating_user)) and setting its current presence string. We are providing a scid (`global.scid`) otherwise we were required to first call the function [xboxone_stats_setup](#xboxone_stats_setup).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_gamertag_for_user

  This function is used to get the gamer tag for the given user. This tag is displayed in a players &quot;Friends &amp; Clubs&quot; list as well as in the player&#39;s Xbox Live profile.

> **:information_source: TIP**
>
>  For more information on gamer tags, please see the Microsoft&#39;s [Modern Gamertag](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/live/features/identity/user-profile/gamertags/live-modern-gamertags-overview) documentation.

<br>

**Syntax:**

```gml
xboxone_gamertag_for_user(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|int64|The user unique ID|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var userId = xboxone_get_activating_user();
    var gamertag = xboxone_gamertag_for_user(userId);
```
  In the code above we are getting the active user (using the function [xboxone_get_activating_user](#xboxone_get_activating_user)) and getting its current gamertag. 


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_setup

  This function needs to be called before you can use any of the other Xbox stat functions, and simply initializes the required libraries on the system. The `user_id` argument is the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), while the `scid` and `title_id` are the unique ID&#39;s for your game on the Microsoft Partner Center.

<br>

**Syntax:**

```gml
xboxone_stats_setup(user_id, scid, title_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|scid|string|The Service Configuration ID (SCID)|
|title_id|integer (hex)|The title ID (as shown in `"MicrosoftGame.Config"`)|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var user_id = xboxone_get_user(0);
  xboxone_stats_setup(user_id, "00000000-0000-0000-0000-000000000000", 0xFFFFFFFF);
```
  In the code above first we retrieve the user ID of the user with index 0 (using the [xboxone_get_user](#xboxone_get_user) function) and use it to setup the event based stat system.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xbox_stats_add_user

  This function can be used to add the given user to the statistics manager. This must be done before using any of the other stats functions to automatically sync the game with the Xbox Live server and retrieve the latest values. You supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user), and the function will return -1 if there was an error or the `user_id` is invalid, or an async request ID if the function was successfully called.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_stats_add_user(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|

<br>

**Returns:**

```gml
Real (-1 on error, otherwise an async request ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_stat_event`|
|event|string|The string `"LocalUserAdded"`.|
|userid|pointer|The user ID associated with the request.|
|error|real|0 if successful, some other value on error.|
|errorMessage|string|:eight_pointed_black_star: OPTIONAL A string with an error message|

<br>

**Example:**

```gml
for(var i = 0; i < xboxone_get_user_count(); i++)
  {
      user_id[i] = xboxone_get_user(i);
        xboxone_stats_add_user(user_id[i]);
  }
```
  In the code above we are looping though all the available users (using the function [xboxone_get_user_count](#xboxone_get_user_count)) getting their user id (using the [xboxone_get_user](#xboxone_get_user) function) and adding them to the statistics manager.
  We can catch the triggered callbacks using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "event"] == "LocalUserAdded")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while adding user to statistics manager");
    }
}
```
  The code above matches the response against the correct **event** , providing a failure message if **error** is not 0.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_delete_stat

  This function can be used to delete a stat from the stat manager for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), then the stat string to delete. This clears the stat value and removed it from the stat manager, meaning it will no longer be returned by the functions [xboxone_stats_get_stat_names](#xboxone_stats_get_stat_names) and  [xboxone_stats_get_stat](#xboxone_stats_get_stat).

<br>

**Syntax:**

```gml
xboxone_stats_delete_stat(user_id, stat_name)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat_name|string|The stat to be deleted.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Example:**

```gml
for (var i = 0; i < xboxone_get_user_count(); i++)
    {
        user_id[i] = xboxone_get_user(i);
        xboxone_stats_delete_stat(user_id[i], "highScore");
    }
```
  In the code above we are looping though all the available users (using the function [xboxone_get_user_count](#xboxone_get_user_count)) getting their user id (using the [xboxone_get_user](#xboxone_get_user) function) and deleting the stat `&quot;highScore&quot;` from each one of them.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xbox_stats_flush_user

  This function can be used to flush the stats data for the given user from the statistics manager to the live server, ensuring that the server is up to date with the current values.  To use the function, you supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user), and then give a priority value (0 for low priority and 1 for high priority). The function will will return -1 if there was an error or the user ID was invalid, or an async request ID if the function was successfully called.

> **:warning: IMPORTANT**
>
>  According to Xbox documentation, developers should be careful not to call this too often as the Xbox system will rate-limit the requests, and the GDK Extension will also automatically flush stats approximately every 5 minutes.

  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_stats_flush_user(user_id, high_priority);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|high_priority|boolean|Whether or not flush is high priority.|

<br>

**Returns:**

```gml
Real (-1 on error, otherwise an async request ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_stat_event`|
|event|string|The string `"StatisticUpdateComplete"`.|
|userid|pointer|The user ID associated with the request.|
|error|real|0 if successful, some other value on error.|
|errorMessage|string|A string with an error message **[OPTIONAL]** |

<br>

**Example:**

```gml
for(var i = 0; i < array_length(user_ids); i++)
  {
        xboxone_stats_flush_user(user_ids[i]);
  }
```
  In the code above we are looping though an array of user ids (`user_ids`) and flushing their local data to the live server.
  We can catch the triggered callbacks using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "event"] == "StatisticsUpdateComplete")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while updating user statistics");
    }
}
```
  The code above matches the response against the correct **event** , providing a failure message if **error** is not 0.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_get_leaderboard

  This function can be used to retrieve a global leaderboard with ranks for a given statistic. You supply the user ID (as returned by the function [xboxone_get_user](#xboxone_get_user)), the stat string (as defined when you registered it as a &quot;Featured Stat&quot;), and then you specify a number of details about what leaderboard information you want to retrieve. Note that you can only retrieve a global leaderboard for `int` or `real` stats, but not for `string` stats.

> **:warning: IMPORTANT**
>
> Stats used in global leaderboards must be registered as &quot;Featured Stats&quot; in the Partner Center otherwise an error will be returned. If you want local (social) leaderboards, then please see the function [xboxone_stats_get_social_leaderboard](#xboxone_stats_get_social_leaderboard).

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function. **** 

  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_stats_get_leaderboard(user_id, stat, num_entries, start_rank, start_at_user, ascending);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat|string|The stat to create the global leaderboard from.|
|num_entries|real|The number of entries from the leaderboard to retrieve.|
|start_rank|real|The rank in the leaderboard to start from (set to `0` if `start_at_user` is set to true.|
|start_at_user|boolean|Set to `true` to start at the user ID.|
|ascending|boolean|Set to `true` or ascending or `false` for descending order.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_leaderboard_info`|
|event|string|The string `"GetLeaderboardComplete"`.|
|userid|pointer|The user ID associated with the request.|
|error|real|0 if successful, some other value on error.|
|errorMessage|string|A string with an error message **[OPTIONAL]** |
|displayName|string|The unique ID for the leaderboard as defined on the provider dashboard.|
|numentries|real|The number of entries in the leaderboard that you have received.|
|PlayerN|string|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|pointer|The unique user id of the player **N** |
|RankN|real|The rank of the player **N** within the leaderboard.|
|ScoreN|real|The score of the player **N** |

<br>

**Example:**

```gml
xboxone_stats_get_leaderboard(user_id, "GlobalTime", 20, 1, false, true);
```
  In the code above we are querying a leaderboard for the stat `&quot;GlobalTime&quot;` with the first 20 entries starting on rank 1 in ascending order.
  We can catch the triggered callback using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "id"] == achievement_leaderboard_info)
  {
    if (async_load[? "event"] == "GetLeaderboardComplete")
      {
        global.numentries = async_load[? "numentries"];
          for (var i = 0; i < numentries; i++)
            {
                global.playername[i] = async_load[? "Player" + string(i)];
                  global.playerid[i] = async_load[? "Playerid" + string(i)];
                    global.playerrank[i] = async_load[? "Rank" + string(i)];
                      global.playerscore[i] = async_load[? "Score" + string(i)];
            }
      }
}

```
  The code above matches the response against the correct **id** and **event** , and stores the information of the top player names, ids, ranks and scores in global arrays.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_get_social_leaderboard

  This function can be used to retrieve a social leaderboard with ranks for a given statistic. You supply the user ID (as returned by the function [xboxone_get_user](#xboxone_get_user)), the stat string (as defined when you created it using the `xboxone_stats_set_stat_*` functions), and then you specify a number of details about what leaderboard information you want to retrieve.
  Note that you can only retrieve a social leaderboard for int or real stats, but not for string stats, and that if you flag the `favourites_only` argument as `true`, then the results will only contain data for those friends that are marked by the user as &quot;favorites&quot;.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

> **:information_source: TIP**
>
>  Stats used in social leaderboards do not need to be registered as &quot;Featured Stats&quot; in the Partner Center.

  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_stats_get_social_leaderboard(user_id, stat, num_entries, start_rank, start_at_user, ascending, favourites);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat|string|The stat to create the global leaderboard from.|
|num_entries|real|The number of entries from the leaderboard to retrieve.|
|start_rank|real|The rank in the leaderboard to start from (set to `0` if `start_at_user` is set to true.|
|start_at_user|boolean|Set to `true` to start at the user ID.|
|ascending|boolean|Set to `true` or ascending or `false` for descending order.|
|favourites_only|boolean|Set to `true` to show only friends that are marked as favourites.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_leaderboard_info`|
|event|string|The string `"GetLeaderboardComplete"`.|
|userid|pointer|The user ID associated with the request.|
|error|real|0 if successful, some other value on error.|
|errorMessage|string|A string with an error message **[OPTIONAL]** |
|displayName|string|The unique ID for the leaderboard as defined on the provider dashboard.|
|numentries|real|The number of entries in the leaderboard that you have received.|
|PlayerN|string|The name of the player, where **N** is position within the received entries list.|
|PlayeridN|pointer|The unique user id of the player **N** |
|RankN|real|The rank of the player **N** within the leaderboard.|
|ScoreN|real|The score of the player **N** |

<br>

**Example:**

```gml
xboxone_stats_get_social_leaderboard(user_id, "GlobalTime", 20, 1, false, true, true);
```
  In the code above we are querying a leaderboard for the stat `&quot;GlobalTime&quot;` with the first 20 entries starting on rank 1 in ascending order, selecting only friends marked as favourites.
  We can catch the triggered callback using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "id"] == achievement_leaderboard_info)
  {
    if (async_load[? "event"] == "GetLeaderboardComplete")
      {
        global.numentries = async_load[? "numentries"];
          for (var i = 0; i < numentries; i++)
            {
                global.playername[i] = async_load[? "Player" + string(i)];
                  global.playerid[i] = async_load[? "Playerid" + string(i)];
                    global.playerrank[i] = async_load[? "Rank" + string(i)];
                      global.playerscore[i] = async_load[? "Score" + string(i)];
            }
      }
}

```
  The code above matches the response against the correct **id** and **event** , and store the information of the top favourite friends player names, ids, ranks and scores in global arrays.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_get_stat

  This function can be used to retrieve a single stat value from the stat manager for the given user. You supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user), and then the `stat_name` as defined when you created it using the one of the `xboxone_stats_set_stat_*` functions. The return value can be either a string or a real (depending on the stat being checked) or the GML constant `undefined` if the stat does not exist or there has been an error.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

<br>

**Syntax:**

```gml
xboxone_stats_get_stat(user_id, stat_name)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat_name|string|The statistic to get.|

<br>

**Returns:**

```gml
Real/String (The value for the given stat) or undefined
```

<br>

**Example:**

```gml
if (game_over == true)
    {
        if (xboxone_stats_get_stat(user_id, "PercentDone") < 100)
        {
            var _val = (global.LevelsFinished / global.LevelsTotal)*100;
            xboxone_stats_set_stat_real(user_id, "PercentDone", _val);
        }
    }
```
  In the code above we are checking if the given user complete percentage (`&quot;PercentDone&quot;`) is less then 100 and if so updated it to a new value (using the [xboxone_stats_set_stat_real](#xboxone_stats_set_stat_real) function).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_get_stat_names

  This function can be used to retrieve all the defined stats from the stat manager for the given user. You supply the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), and the function returns an array of strings containing the statistics for the user. If an error occurs or the user has no stats, an empty array will be returned.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

<br>

**Syntax:**

```gml
xboxone_stats_get_stat_names(user_id)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|

<br>

**Returns:**

```gml
Array (Array with all the stat names, strings)
```

<br>

**Example:**

```gml
var _stats = xboxone_stats_get_stat_names(user_id);
    for (var i = 0; i < array_length(_stats); i++)
    {
        xboxone_stats_delete_stat(user_id, _stats[i]);
    }
```
  In the code above we are getting an array of stat names (`_stats`) for a given user and looping though it deleting each stat (using the [xboxone_stats_delete_stat](#xboxone_stats_delete_stat) function).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_remove_user

  This function can be used to remove (unregister) the given user from the statistics manager, performing a flush of the stat data to the live server. According to the Xbox documentation the game does not have to remove the user from the stats manager, as the GDK Extension will periodically flush the stats anyway.
  To use the function, you supply the `user_id` as returned by the function [xboxone_get_user](#xboxone_get_user), and the function will will return -1 if there was an error or the user ID was invalid, or any other value if the function was successfully called.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

> **:warning: IMPORTANT**
>
>  Removing the user can return an error if the statistics that have been set on the user are invalid (such as the stat names containing non-alphanumeric characters).

> **:information_source: TIP**
>
> If you want to flush the stats data to the live server at any time without removing the user, you can use the function [xboxone_stats_flush_user](#xboxone_stats_flush_user).

  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
xboxone_stats_remove_user(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|id|constant|The constant `achievement_stat_event`|
|event|string|The string `"LocalUserRemoved"`.|
|userid|pointer|The user ID associated with the request.|
|error|real|0 if successful, some other value on error.|
|errorMessage|string|A string with an error message **[OPTIONAL]** |

<br>

**Example:**

```gml
for(var i = 0; i < array_length(user_ids); i++)
  {
        xboxone_stats_remove_user(user_ids[i]);
  }
```
  In the code above we are looping though an array of user ids (`user_ids`) and removing them from the statistics manager.
  We can catch the triggered callbacks using the the [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event. 

```gml
if (async_load[? "event"] == "LocalUserRemoved")
{
    if (async_load[? "error"] != 0)
    {
        show_debug_message("Error while removing user from statistics manager");
    }
}
```
  The code above matches the response against the correct **event** , providing a failure message if **error** is not 0.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_set_stat_int

  This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (an **integer** ) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

> **:information_source: TIP**
>
> When setting a stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (ie. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

```gml
xboxone_stats_set_stat_int(user_id, stat_name, stat_value)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat_name|string|The statistic to set.|
|stat_value|integer|The value to set the stat to.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Example:**

```gml
var _highscore = 123;
  xboxone_stats_set_stat_int(users_ids[0], "Highscore", _highscore);
```
  In the code above we are setting the stat `&quot;Highscore&quot;` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_set_stat_real

  This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (a **real** ) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

> **:information_source: TIP**
>
> When setting the stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (ie. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

```gml
xboxone_stats_set_stat_real(user_id, stat_name, stat_value)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat_name|string|The statistic to set.|
|stat_value|real|The value to set the stat to.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Example:**

```gml
var _bestTime = 123.45;
  xboxone_stats_set_stat_real(users_ids[0], "BestTime", _bestTime);
```
  In the code above we are setting the stat `&quot;BestTime&quot;` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# xboxone_stats_set_stat_string

  This function can be used to set the value of a stat for the given user ID. You supply the user ID as returned by the function [xboxone_get_user](#xboxone_get_user), then the stat string to set (if the stat string does not already exist then a new stat will be created and set to the given value) and a value (a **string** ) to set the stat to. Note that the stat name must be alphanumeric only, with no symbols or spaces.

> **:warning: IMPORTANT**
>
> The user ID passed into this function should first be added to the statistics manager using the [xboxone_stats_add_user](#xboxone_stats_add_user) function.

> **:information_source: TIP**
>
> When setting the stat value, any previous values will be overwritten, therefore it is up to you to determine if the stat value should be updated or not (ie. check that the high score is actually the highest) by comparing to the current stat value with the new one before setting it.

<br>

**Syntax:**

```gml
xboxone_stats_set_stat_string(user_id, stat_name, stat_value)
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID pointer.|
|stat_name|string|The statistic to set.|
|stat_value|string|The value to set the stat to.|

<br>

**Returns:**

```gml
Real (-1 on error, any other value otherwise)
```

<br>

**Example:**

```gml
xboxone_stats_set_stat_string(users_ids[0], "Team", "YoYo Games");
```
  In the code above we are setting the stat `&quot;Team&quot;` of the selected user (`user_ids[0]`) to a new value, overwriting any previous recorded value.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_AcquireLicenseForDurables

  This function acquires a license for the current game&#39;s specified durable that the user is entitled to. This is only applicable to  **Durable without package**  add-on types. For  **Durable with packages** (DLC) type, use [ms_iap_AcquireLicenseForPackage](#ms_iap_AcquireLicenseForPackage) instead.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when the task is finished.

<br>

**Syntax:**

```gml
ms_iap_AcquireLicenseForDurables(user_id, store_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The store ID of the product.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_AcquireLicenseForDurables_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|store_id|string|The store ID used when acquiring the license.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;

requestId = ms_iap_AcquireLicenseForDurables(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the store ID (`
      _storeId
    `) of the product we want to acquire the license to (note that for convenience we keep the products stored in a global variable). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_AcquireLicenseForDurables_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message("License successfully acquired!");
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , providing a success message if **status** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_AcquireLicenseForPackage

  Acquires a license for the current game&#39;s specified DLC that the user is entitled to use. This is only applicable to  **Durable with package**  add-on type. For  **Durable**  type, use [ms_iap_AcquireLicenseForDurables](#ms_iap_AcquireLicenseForDurables) instead.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when the task is finished.

<br>

**Syntax:**

```gml
ms_iap_AcquireLicenseForPackage(user_id, package_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|package_id|string|A string that uniquely identifies a store package.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_AcquireLicenseForPackage_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|package_id|string|The package ID used when acquiring the license.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _packageId = global.packages[0].packageId;

requestId = ms_iap_AcquireLicenseForPackage(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the package ID (`_packageId`) of the product we want to acquire the license to (note that for convenience we keep the products stored in a global variable). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_AcquireLicenseForPackage_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message("License for package successfully acquired!");
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , providing a success message if **status** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_CanAcquireLicenseForPackage

  This function provides the ability for a game to determine if the user could acquire a license for a particular piece of content without actually acquiring that license and using up that user&#39;s concurrency slot. This cannot be used for the current base game (since it has a license already), but to determine if the user owns some DLC for that game.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_CanAcquireLicenseForPackage(user_id, package_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|package_id|string|A string that uniquely identifies a store package.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_CanAcquireLicenseForPackage_result"`.|
|async_id|real|The asynchronous request ID.|
|async_status|bool|Whether or not the asynchronous request succeeded.|
|package_id|string|A string that uniquely identifies a store package.|
|licensableSku|string|The SKU the user would be able to license.|
|licenseStatus|integer|Indicates if a user would be able to license a package:<br> 0 - The package is not licensable to the user.<br> 1 - The package is licensable to the user.<br> 2 - The product is not individually licensable.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;

requestId = ms_iap_AcquireLicenseForDurables(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the store ID (`_storeId`) of the product we want to acquire the license to (note that for convenience we keep the products stored in a global variable). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_CanAcquireLicenseForPackage_result")
{
    if (async_load[? "async_id"] == requestId)
    {
        if (async_load[? "licensableStatus"] == 1)
        {
            show_debug_message("The product is licensable!");
        }
    }
}
```
  The code above matches the response against the correct event **type** and **async_id** , printing to the debug console if the current product is licensable to the provided user.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_CanAcquireLicenseForStoreId

  This function provides the ability for a game to determine if the user could acquire a license for a particular piece of content without actually acquiring that license and using up that user&#39;s concurrency slot. This is not used for the currently running game (since it has a license already), but to determine if the user owns other games from the same publisher, either to up-sell or to provide special benefits to loyal fans.
   For example: this could be used by a racing game to determine whether to give bonus cars to users who owned prior versions of the game. This function is also used to determine whether or not the game should show content in its in game store based on whether or not the user already owns some content.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_CanAcquireLicenseForStoreId(user_id, store_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The store ID of the product to check the license status.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_CanAcquireLicenseForStoreId_result"`.|
|async_id|real|The asynchronous request ID.|
|async_status|bool|Whether or not the asynchronous request succeeded.|
|store_id|string|The store ID of the product being checked.|
|licensableSku|string|The SKU the user would be able to license.|
|licenseStatus|integer|Indicates if a user would be able to license a package:<br> 0 - The package is not licensable to the user.<br> 1 - The package is licensable to the user.<br> 2 - The product is not individually licensable.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;

requestId = ms_iap_AcquireLicenseForDurables(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the store ID (`_storeId`) of the product we want to acquire the license to (note that for convenience we keep the products stored in a global variable). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_CanAcquireLicenseForStoreId_result")
{
    if (async_load[? "async_id"] == requestId)
    {
        if (async_load[? "licensableStatus"] == 1)
        {
            show_debug_message("The product is licensable!");
        }
    }
}
```
  The code above matches the response against the correct event **type** and **async_id** , printing to the debug console if the current product is licensable to the provided user.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_DownloadAndInstallPackages

  Downloads and installs the specified store packages.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished. The async completion message will only be raised when the package is actually installed (not just registered).

<br>

**Syntax:**

```gml
ms_iap_DownloadAndInstallPackages(user_id, package_ids);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|package_ids|string[]|An array of strings that uniquely identify the store packages.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_DownloadAndInstallPackages_result"`.|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|package_ids|string[]|An array of strings that uniquely identify the store packages.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _package1 = global.package[0].packageId;
var _package2 = global.package[1].packageId;
var _package2 = global.package[2].packageId;

requestId = ms_iap_AcquireLicenseForDurables(_userId, [_package1, _package2, _package3]);

```
  In the code above first we get the user ID (`_userId`) of the activating user and after that we execute the function passing in an array of packages to be downloaded and installed. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_DownloadAndInstallPackages_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"] == 1)
        {
            show_debug_message(async_load[? "package_ids"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console an array will all the installed packages IDs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_EnumeratePackages

  This functions enumerates the results of a package query.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when the task is finished.

<br>

**Syntax:**

```gml
ms_iap_EnumeratePackages(package_kind, scope);
```

|Argument|Type|Description|
|----|----|----|
|package_kind|constant|The value that indicates whether to enumerate app packages or content packages (see [Package Kinds](#Package_Kinds)).|
|scope|constant|The scope of the installation packages (see **[Package Scopes](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Constants\Package_Scope.htm#main_header)** ).|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_EnumeratePackages_result"`.|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Package Details](#Package_Details) structs.|

<br>

**Example:**

```gml
requestId = ms_iap_EnumeratePackages(e_ms_iap_PackageKind_Content, e_ms_iap_PackageEnumerationScope_ThisOnly);
```
  In the code above first we request an enumeration all the packages of type content (`e_ms_iap_PackageKind_Content`) and whose scope is limited to the current game (`e_ms_iap_PackageEnumerationScope_ThisOnly`). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_EnumeratePackages_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"] == 1)
        {
            show_debug_message(async_load[? "results"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console an array will all the [Package Details](#Package_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_MountPackage

  This function mounts the installation of specified content.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_MountPackage(package_id);
```

|Argument|Type|Description|
|----|----|----|
|package_id|string|A string that uniquely identifies the installed package on the disk. Pass in the **packageIdentifier** field from the [Package Details](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Structures\Package_Details.htm#h) struct returned from the [ms_iap_EnumeratePackages](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Functions\ms_iap_EnumeratePackages.htm#h) async callback.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_MountPackage_result"`.|
|id|real|The asynchronous request ID.|
|package_id|string|A string that uniquely identifies the installed package on the disk.|
|mount_path|string|The path to the mounted installation.|

<br>

**Example:**

```gml
var _package = global.package[0].packageId;

requestId = ms_iap_MountPackage(_package);

```
  In the code above first we get the user ID (`_userId`) of the activating user and after that we execute the function passing in an array of packages to be downloaded and installed. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_MountPackage_result")
{
    if (async_load[? "id"] == requestId)
    {
        show_debug_message("Package ID: " + async_load[? "package_id"]);
        show_debug_message("Mount Path: " + async_load[? "mount_path"]);
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the current packages ID and it&#39;s mount path on disk.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryAddOnLicenses

  Retrieves the licenses the user was granted for Add-ons (also known as a durable without bits) of the currently running game. It is generally recommended to use dlc, rather than add-ons, but this API exists for the few that choose to use add-ons anyways.
  Add-ons are typically content or features that require a purchase to unlock but don&#39;t require a download because they are built into the game. They do not work for games that have discs, or may ever have discs.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryAddOnLicenses(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryAddOnLicenses_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|result|array|An array of [Addon License Details](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Structures\Addon_License_Details.htm#h) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();

requestId = ms_iap_QueryAddOnLicenses(_userId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we call the function with it. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryAddOnLicenses_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console if the result of the query; an array of [Addon License Details](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Structures\Addon_License_Details.htm#h) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryAssociatedProducts

  Gets store listing information for the products that can be purchased from within the current game. This API will only return products that can be browsed within the store including any Add-on products that do not have a store page as long as they are not expired. Any product that is hidden, expired, or taken down from the store will not be returned in the results from this API. If you need store info from a hidden, expired, or taken down product use the [ms_iap_QueryProducts](#ms_iap_QueryProducts) passing in the product&#39;s StoreID.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryAssociatedProducts(user_id, product_kinds);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|product_kinds|constant|The type of products to return. For more information read the [Product Kinds](#Product_Kinds) section.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_AcquireLicenseForDurables_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Product Details](#Product_Details) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _product_kinds = e_ms_iap_ProductKind_Consumable;

requestId = ms_iap_QueryAssociatedProducts(_userId, _product_kinds);

```
  In the code above first we get the user ID (`_userId`) of the activating user, afterwards we create a filter for consumable products (`_product_kinds`) and we call the function with both arguments. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryAssociatedProducts_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the result of the query; an array of [Product Details](#Product_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryConsumableBalanceRemaining

  This function gets the consumable balance remaining for the specified product ID.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryConsumableBalanceRemaining(user_id, store_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The ID of the consumable to retrieve the balance for.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryConsumableBalanceRemaining_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|store_id|string|The ID of the consumable to retrieve the balance for.|
|quantity|real|The remaining quantity of the consumable.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[3].storeId;

requestId = ms_iap_QueryConsumableBalanceRemaining(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the store ID (`_storeId`) of the product we want to query the balance for (note that for convenience we keep the products stored in a global variable). The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryConsumableBalanceRemaining_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            var _quantity = async_load[? "quantity"];
            show_debug_message("Amount of potions left: " + string(_quantity));
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , providing a success message with the current available quantity given that the **status** value is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryEntitledProducts

  This function provides the store product information for all add-ons, dlc, and consumables related to the current game that the user has an entitlement to.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryEntitledProducts(user_id, product_kinds);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|product_kinds|constant|The types of products to return. For more information read the [Product Kinds](#Product_Kinds) section.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryEntitledProducts_result"`|
|id|pointer|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Product Details](#Product_Details) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _product_kinds = e_ms_iap_ProductKind_Durable;

requestId = ms_iap_QueryEntitledProducts(_userId, _product_kinds);

```
  In the code above first we get the user ID (`_userId`) of the activating user, afterwards we create a filter for durable products (`_product_kinds`) and we call the function with both arguments. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryEntitledProducts_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the result of the query; an array of [Product Details](#Product_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryGameLicense

  This function retrieves information about the license that was acquired to allow the app to launch.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryGameLicense(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryGameLicense_result"`|
|id|pointer|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|expirationDate|real|Expiration date of the license.|
|isActive|bool|Indicates whether the license is active.|
|isTrial|bool|Indicates whether the license is a trial license.|
|isTrialOwnedByTheUser|bool|Indicates whether the trial is owned by the associated user. If on PC, this will be the currently signed in user to the Windows Store App.|
|isDiscLicense|bool|Indicates whether the license is a disc license.|
|skuStoreId|string|The store ID.|
|trialUniqueId|string|The unique ID for the trial.|
|trialTimeRemainingInSeconds|real|Amount of time remaining for the trial license.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();

requestId = ms_iap_QueryGameLicense(_userId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we call the function with it. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryGameLicense_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "skuStoreId"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the **skuStoreId** of the current game license.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryProductForCurrentGame

  This function provides store product information for the currently running game, such as its SKUs, availabilities and other metadata.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryProductForCurrentGame(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryProductForCurrentGame_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Product Details](#Product_Details) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();

requestId = ms_iap_QueryProductForCurrentGame(_userId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we call the function with it. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryProductForCurrentGame_result")
{
    if (async_load[? "async_id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the result of the query; an array of [Product Details](#Product_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryProductForPackage

  This function retrieves store product information for the specified package.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryProductForPackage(user_id, store_id, product_kinds);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|A string that uniquely identifies a store package.|
|product_kinds|constant|The type of products to find. For more information read the [Product Kinds](#Product_Kinds) section.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryProductForPackage_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Product Details](#Product_Details) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _packageId = "XXXXXXXXXXX";
var _product_kinds = e_ms_iap_ProductKind_Consumable;

requestId = ms_iap_QueryProductForPackage(_userId, _packageId, _product_kinds);

```
  In the code above first we get the user ID (`_userId`) of the activating user, we reference the package ID (`_packageId`) of the target game and afterwards we create a filter for consumable products (`_product_kinds`) finally we call the function with all those arguments. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryProductForPackage_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the result of the query; an array of [Product Details](#Product_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_QueryProducts

  Returns listing information for the specified products that are associated with the current game, regardless of whether the products are currently available for purchase within the current game.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_QueryProducts(user_id, product_kinds, store_ids, action_filters);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|product_kinds|constant|The types of products to return. For more information read the [Product Kinds](#Product_Kinds) section.|
|store_ids|string[]|Restricts the results to the given product IDs.|
|action_filters|string[]|Restricts the results by some action stored in the product document. By default, this API returns all products, even if they are not purchasable, but you can restrict this to *"Purchase"* if you only want purchasable, or *"License"* if you only want licensable. Other action filters include *"Fulfill"* , *"Browse"* , *"Curate"* , *"Details"* , and *"Redeem"* .|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_QueryProducts_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|results|array|An array of [Product Details](#Product_Details) structs.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _product_kinds = e_ms_iap_ProductKind_Consumable;
var _action_filter = ["Purchase"];

requestId = ms_iap_QueryProducts(_userId, _product_kinds, 0, _action_filter );

```
  In the code above first we get the user ID (`_userId`) of the activating user, afterwards we create a filter for consumable products (`_product_kinds`) and finally we call the function with all those arguments providing no store ID filter but selecting only products that are available for purchase. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_QueryProducts_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message(async_load[? "result"]);
        }
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the result of the query; an array of [Product Details](#Product_Details) structs.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ReleaseLicenseForDurables

  This function will release a package license assigned to this console and it is intended to be be used with products of type **Durable** . For  **Durable <strong>with package** </strong> type, use [ms_iap_ReleaseLicenseForPackage](#ms_iap_ReleaseLicenseForPackage) instead.

<br>

**Syntax:**

```gml
ms_iap_ReleaseLicenseForDurables(store_id);
```

|Argument|Type|Description|
|----|----|----|
|store_id|string|The store ID of the product.|

<br>

**Returns:**

```gml
Real (-1 if there was an error, otherwise 0)
```

<br>

**Example:**

```gml
var _storeId = global.products[0].storeId;

var _error = ms_iap_ReleaseLicenseForDurables(_storeId);

if (_error != 0)
{
    show_debug_message("There was an error trying to release the license");
}

```
  In the code above first we get the product ID (`_storeId`) conveniently stored inside a global array and call the function with this value. The returned value (`_error`) is then checked to see if the function was successful or not.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ReleaseLicenseForPackage

  This function will release a package license assigned to this console and it is intended to be be used with products of type **Durable with package** . For  **Durable**  type, use [ms_iap_ReleaseLicenseForDurables](#ms_iap_ReleaseLicenseForDurables) instead.

<br>

**Syntax:**

```gml
ms_iap_ReleaseLicenseForPackage(package_id);
```

|Argument|Type|Description|
|----|----|----|
|package_id|string|The store ID of the product.|

<br>

**Returns:**

```gml
Real (-1 if there was an error, otherwise 0)
```

<br>

**Example:**

```gml
var _packageId = global.packages[0].packageId;

var _error = ms_iap_ReleaseLicenseForPackage(_packageId);

if (_error != 0)
{
    show_debug_message("There was an error trying to release the license for the package!");
}

```
  In the code above first we get the package ID (`_packageId`) conveniently stored inside a global array and call the function with this value. The returned value (`_error`) is then checked to see if the function was successful or not.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ReportConsumableFulfillment

  Consumes the specified quantity of a consumable. See [Consumable based ecosystems](https://docs.microsoft.com/en-us/gaming/gdk/_content/gc/commerce/fundamentals/xstore-consumable-based-ecosystems) for more information on implementing and using consumable products. This is an asynchronous function that will trigger the Asynchronous In-App Purchase Event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_ReportConsumableFulfillment(user_id, store_id, quantity, tracking_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The Store ID of the consumable add-on that you want to report as fulfilled.|
|quantity|integer|The number of units of the consumable add-on that you want to report as fulfilled. For a Store-managed consumable (that is, a consumable where Microsoft keeps track of the balance), specify the number of units that have been consumed. For a game-managed consumable (that is, a consumable where the developer keeps track of the balance), specify 1.|
|tracking_id|string|A developer-supplied GUID that identifies the specific transaction that the fulfillment operation is associated with for tracking purposes.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"ms_iap_ReportConsumableFulfillment_result"`|
|id|real|The asynchronous request ID.|
|status|bool|Whether or not the asynchronous request succeeded.|
|store_id|string|The store ID of the product.|
|consumed_quantity|integer|The amount of product that was consumed.|
|available_quantity|integer|The amount of product that still remains in the user's possession.|

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;
var _trackingId = guid_generate(); // This function generates a unique identifier for tracking purposes.

requestId = ms_iap_ReportConsumableFulfillment(_userId, _storeId, 10, _trackingId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and we get the store ID (`_storeId`) of the product we want to report as consumed (note that for convenience we keep the products stored in a global variable) and finally we generate a tracking ID (`_trackingId`) required to perform the request. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_ReportConsumableFulfillment_result")
{
    if (async_load[? "id"] == requestId)
    {
        if (async_load[? "status"])
        {
            show_debug_message("We consumed: " + string(async_load[? "consumed_quantity"]));
            show_debug_message("We still have: " + string(async_load[? "available_quantity"]));
        }
    }
}
```
  The code above matches the response against the correct event **type** and **async_id** , printing to the debug console the current consumed and available quantities; upon a successful task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ShowAssociatedProductsUI

  This function will open up the Microsoft Store App and show the set of available add-ons associated with the game. This can be further filtered by product type.

<br>

**Syntax:**

```gml
ms_iap_ShowAssociatedProductsUI(user_id, store_id, product_kinds);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The store ID of the product.|
|product_kinds|constant|The type of products to show. For more information read the [Product Kinds](#Product_Kinds) section.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.gameStoreId;
var _product_kinds = e_ms_iap_ProductKind_Consumable;

ms_iap_ShowAssociatedProductsUI(_userId, _storeId, _product_kinds);

```
  In the code above first we get the user ID (`_userId`) of the activating user, we reference the store ID (`_storeId`) of current game (stored inside a global variable) and afterwards we create a filter for consumable products (`_product_kinds`) finally we call the function with all those arguments. The function call will show up the Microsoft Store App overlay with the associated consumable products.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ShowProductPageUI

  This function will open up the Store app directly to the **Product Details Page** (PDP) of the provided product. This allows titles that have not integrated with the purchase flow or an in-game store UI to still drive users to products related to their title and the purchase flow found on the Product Details Page.

<br>

**Syntax:**

```gml
ms_iap_ShowProductPageUI(user_id, store_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The store ID of the product.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;

ms_iap_ShowProductPageUI(_userId, _storeId);

```
  In the code above first we get the user ID (`_userId`) of the activating user, we reference the store ID (`_storeId`) of product we want to check and finally we call the function with both arguments. The function call will show up the Microsoft Store App overlay directly on the **Product Details Page** (PDP) of the provided Product ID. 


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ShowPurchaseUI

  This function begins the purchase UI overlay for the specified product.

<br>

**Syntax:**

```gml
ms_iap_ShowPurchaseUI(user_id, store_id, name, json);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|store_id|string|The store ID of the product.|
|name|string|Name of the product to purchase.|
|json|string|A JSON blob (JSON formatted string) that is handed to the purchase flow. Allows for insertion of custom campaign IDs, so you can track how the purchase started.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _storeId = global.products[0].storeId;

ms_iap_ShowPurchaseUI(_userId, _storeId, undefined, undefined);

```
  In the code above first we get the user ID (`_userId`) of the activating user, we reference the store ID (`_storeId`) of product we want to purchase and finally we call the function with both arguments (providing no name/json, they are not demanding). The function call will show up the purchase UI overlay for the specified product.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ShowRateAndReviewUI

  Displays a system dialog to pop up to allow the user to provide a review for the current game or decline to do so.
  Note: If the system detects a game is calling this excessively, it will hide the dialog.

<br>

**Syntax:**

```gml
ms_iap_ShowRateAndReviewUI(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();

ms_iap_ShowRateAndReviewUI(_userId);

```
  In the code above first we get the user ID (`_userId`) of the activating user and finally we call the function with it&#39;s value. The function call will show a system dialog pop up to allow the user to provide a review for the current game.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_ShowRedeemTokenUI

  This function triggers a token redemption for a given user and specified token.

<br>

**Syntax:**

```gml
ms_iap_ShowRedeemTokenUI(user_id, token, allowed_store_ids, disallow_cvs_redemption);
```

|Argument|Type|Description|
|----|----|----|
|user_id|pointer|The user ID to use in the store context.|
|token|string|The token to redeem. This value cannot be undefined, if you want to bring up the UI without providing a code to pre-populate in the UI pass in a **single space** .|
|allowed_store_ids|string[]|An array of product store IDs. This allows you to restrict the 5x5 codes to only work with specific products.|
|disallow_cvs_redemption|bool|Prevents CSV (giftcard/money style 5x5s) from being redeemed.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _userId = xboxone_get_activating_user();
var _token = global.finalWeaponToken;

ms_iap_ShowRateAndReviewUI(_userId, _token, undefined, false);

```
  In the code above first we get the user ID (`_userId`) of the activating user and reference a token to be redeemed (`_token`), finally we call the function with those values, applying no restrictions whatsoever. The function call will triggers a token redemption for a given user and specified token.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# ms_iap_UnmountPackage

  This function unmounts the installation of specified content.
  This is an asynchronous function that will trigger the **Async In-App Purchase** event when it is finished.

<br>

**Syntax:**

```gml
ms_iap_UnmountPackage(package_id);
```

|Argument|Type|Description|
|----|----|----|
|package_id|string|A string that uniquely identifies the installed package on the disk. Pass in the **packageIdentifier** field from the [Package Details](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Structures\Package_Details.htm#h) struct returned from the [ms_iap_EnumeratePackages](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GDK_Extension\API\Modules\IAP\Functions\ms_iap_EnumeratePackages.htm#h) async callback.|

<br>

**Returns:**

```gml
Real (In-App Purchase Request ID)
```

<br>

**Triggers:**

```gml
Asynchronous In-App Purchase Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"ms_iap_UnmountPackage_result"`.|
|id|real|The asynchronous request ID.|
|package_id|string|A string that uniquely identifies the installed package on the disk.|
|mount_path|string|The path to the unmounted installation.|

<br>

**Example:**

```gml
var _package = global.package[0].packageId;

requestId = ms_iap_UnmountPackage(_package);

```
  In the code above first we get the user ID (`_userId`) of the activating user and after that we execute the function passing in an array of packages to be downloaded and installed. The function call will then return a request ID (`requestId`) that can be used inside an [Async In-App Purchase](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) event.

```gml
if (async_load[? "type"] == "ms_iap_UnmountPackage_result")
{
    if (async_load[? "id"] == requestId)
    {
        show_debug_message("Package ID: " + async_load[? "package_id"]);
        show_debug_message("Finished unmount!");
    }
}
```
  The code above matches the response against the correct event **type** and **id** , printing to the debug console the current packages ID and a success message.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Addon License Details

  This struct is returned as an async result of the call to [ms_iap_QueryAddOnLicenses](#ms_iap_QueryAddOnLicenses) and it contains details about an add-on license.

|Property|Type|Description|
|----|----|----|
|skuStoreId|string|The SKU ID for the license.|
|isActive|bool|Indicates if the license is active.|
|expirationDate|real|Expiration date of the license ( **-1** , if the license doesn't expire)|
|inAppOfferToken|string|The title defined offer token that you can use to map items internally. For example: *"com.company.product.itemname"* .|

  The entity described above is a **struct** meaning it&#39;s properties can be accessed using the **dot** operator much like when accessing instance variables, for example:

```gml
var _addonLicenseDetails = global.addonLicenses[0];

show_debug_message(_packageDetails.packageIdentifier);
show_debug_message(_packageDetails.version);

```
  The code above will grab a package detail struct from a global variable (where they were previously store for this sample) and we are accessing the **packageIdentifier** and **version** properties of that struct.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Package Details

  This struct is returned as an async result of the call to [ms_iap_EnumeratePackages](#ms_iap_EnumeratePackages) and it contains details about an installation.

|Property|Type|Description|
|----|----|----|
|packageIdentifier|string|A string that uniquely identifies the installed package on the disk.|
|version|string|A store managed consumable product.|
|kind|constant|The value that indicates whether the package is an app package or a content package (see [Package Kinds](#Package_Kinds))|
|displayName|string|The display name.|
|description|string|The description of the package.|
|publisher|string|The publisher of the package.|
|storeId|string|The unique ID of the product.|
|installing|bool|The bool that indicates whether the package is currently installing.|

  The entity described above is a **struct** meaning it&#39;s properties can be accessed using the **dot** operator much like when accessing instance variables, for example:

```gml
var _packageDetails = global.packageDetails[0];

show_debug_message(_packageDetails.packageIdentifier);
show_debug_message(_packageDetails.version);

```
  The code above will grab a package detail struct from a global variable (where they were previously store for this sample) and we are accessing the **packageIdentifier** and **version** properties of that struct.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Product Details

  This struct is returned as an async result of the call to the following API function calls:

* [ms_iap_QueryAssociatedProducts](#ms_iap_QueryAssociatedProducts)
* [ms_iap_QueryEntitledProducts](#ms_iap_QueryEntitledProducts)
* [ms_iap_QueryProductForCurrentGame](#ms_iap_QueryProductForCurrentGame)
* [ms_iap_QueryProductForPackage](#ms_iap_QueryProductForPackage)
* [ms_iap_QueryProducts](#ms_iap_QueryProducts)

  and it contains details that describe a store product.

|Property|Type|Description|
|----|----|----|
|storeId|string|The product ID.|
|title|string|The title of the product.|
|description|string|A description of the store product.|
|language|string|The International Organization of Standards (ISO) identifier representing the language the title and description strings are<br> ([more details](https://msdn.microsoft.com/library/ms693062(v=vs.85).aspx))|
|inAppOfferToken|string|Game defined offer token that you can use to map items internally. For example: " *com.company.product.itemname* ".|
|linkUri|string|The URI to the product.|
|productKind|constant|Indicates the type of store product. For more information read the [Product Kinds](#Product_Kinds) section.|
|price|struct|The price information for the store product (read **Price** below)|
|hasDigitalDownload|bool|Indicates whether the store product has a digital download.|
|isInUserCollection|bool|Indicates if the product is in the user collection.|
|keywords|string[]|Keywords associated with the store product.|
|images|array|Array of images associated with the product (read **Image** below)|

## Price

  Price details inside the product struct use their own **struct** with data, following the schema below:

|Property|Type|Description|
|----|----|----|
|basePrice|real|The normal non-promotional price or MSRP of the product.|
|price|real|The actual price that the user would pay if they purchased the item.|
|recurrecePrice|real|The recurrence price.|
|currencyCode|string|The currency code for the price.|
|formattedBasePrice|string|The formatted basePrice that can be shown in the game's UI.|
|formattedPrice|string|The formatted price that should be used in your UI to advertise the product.|
|formattedRecurrentPrice|string|The formatted recurrence price.|
|isOnSale|bool|Indicates whether the product is on sale.|
|saleEndData|real|The end date for the sale.|

## Image

  Image details inside the product struct use their own array of **structs** with data, following the schema below:

|Property|Type|Description|
|----|----|----|
|uri|real|The URI to the image.|
|height|real|The height of the image.|
|width|real|The width of the image.|
|caption|string|The caption for the image.|
|imagePurposeTag|string|A string containing a tag indicating the purpose of the image.|

  The entity described above is a **struct** meaning it&#39;s properties can be accessed using the **dot** operator much like when accessing instance variables, for example:

```gml
var _productDetails = global.productDetails[0];

show_debug_message(_productDetails.description);
show_debug_message(_productDetails.price.basePrice);

```
  The code above will grab a product detail struct from a global variable (where they were previously store for this sample) and we are accessing the **description** text and **basePrice** (inside the price struct) **** properties of that struct.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Package Kinds

  Package kind indicates the package type. They are used as a filter for the [ms_iap_EnumeratePackages](#ms_iap_EnumeratePackages) function to acquire information about packages of a certain type. It is also a member of the [Package Details](#Package_Details) struct which describes a store product.

|Constant|Description|
|----|----|
|`e_ms_iap_PackageKind_Game`|The installation package contains a game.|
|`e_ms_iap_PackageKind_Content`|The installation package contains downloadable content.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Package Scopes

  Package scope indicates the scope of packages to be returned when installation packages are being enumerated while using the [ms_iap_EnumeratePackages](#ms_iap_EnumeratePackages) function call.

|Constant|Description|
|----|----|
|`e_ms_iap_PackageEnumerationScope_ThisOnly`|Scope is limited to just apps or content associated with the calling process.|
|`e_ms_iap_PackageEnumerationScope_ThisAndRelated`|Scope includes apps or content associated with the calling process and also includes apps or content that are associated with any package the calling process has added to its RelatedProducts section of its game config file.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Products Kinds

  Product kinds indicates the product type. They are used as a filter for many IAP queries to acquire information about products of a certain type. It is also a member of the [Product Details](#Product_Details) struct which describes a store product. The product kind is represented as a flagged constant meaning it can be combined using the **bit-wise or operator** to represent multiple types of product at once.

|Constant|Description|
|----|----|
|`e_ms_iap_ProductKind_None`|Not a product type.|
|`e_ms_iap_ProductKind_Consumable`|A store managed consumable product.|
|`e_ms_iap_ProductKind_Durable`|Durable product.|
|`e_ms_iap_ProductKind_Game`|A game.|
|`e_ms_iap_ProductKind_Pass`|A pass.|
|`e_ms_iap_ProductKind_UnmanagedConsumable`|A game managed consumable product, also known as an unmanaged consumable.|

  As explained above the product kinds can be combined using the **<strong>bit-wise** or operator</strong> following the example below:

```gml
var _consumableAndDurableType = e_ms_iap_ProductKind_Consumable | e_ms_iap_ProductKind_Durable;
```
  The code above will make it so the `_consumableAndDurableType` variable will filter both consumables and durables.


<br><br>

---