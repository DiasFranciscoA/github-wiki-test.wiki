<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="User_Interface">User Interface

   **Epic Online Services**  (EOS) supports product-independent overlay windows through its overlay system; these overlays give users product-independent access to various features. The [UI Interface](https://dev.epicgames.com/docs/epic-account-services/eosui-interface) manages interactions with the overlays by providing status updates, showing or hiding the overlays, and adjusting display and hotkey preferences.

## Functions

  These functions are provided for handling title storage:

* [EpicGames_UI_AddNotifyDisplaySettingsUpdated](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_AddNotifyDisplaySettingsUpdated.htm)
* [EpicGames_UI_GetFriendsVisible](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_GetFriendsVisible.htm)
* [EpicGames_UI_GetNotificationLocationPreference](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_GetNotificationLocationPreference.htm)
* [EpicGames_UI_HideFriends](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_HideFriends.htm)
* [EpicGames_UI_RemoveNotifyDisplaySettingsUpdated](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_RemoveNotifyDisplaySettingsUpdated.htm)
* [EpicGames_UI_SetDisplayPreference](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_SetDisplayPreference.htm)
* [EpicGames_UI_ShowFriends](#EpicGames_UI_ShowFriends)

## Constants

  These are the constants used by this API:

* [UINotificationLocation](UI_Constants#UINotificationLocation)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_AddNotifyDisplaySettingsUpdated">EpicGames_UI_AddNotifyDisplaySettingsUpdated

  Register to receive notifications when the overlay display settings are updated. Newly registered handlers will always be called the next tick with the current state.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_AddNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_AddNotifyDisplaySettingsUpdated/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_AddNotifyDisplaySettingsUpdated()
```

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
|type|string|The string `"EpicGames_UI_AddNotifyDisplaySettingsUpdated"`|
|bIsExclusiveInput|bool|True when the overlay has switched to exclusive input mode. While in exclusive input mode, no keyboard or mouse input will be sent to the game.|
|bIsVisible|bool|True when any portion of the overlay is visible.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_AddNotifyDisplaySettingsUpdated()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UI_AddNotifyDisplaySettingsUpdated")
{
    var bIsExclusiveInput = async_load[?"bIsExclusiveInput"]
    var bIsVisible = async_load[?"bIsVisible"]
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_GetFriendsVisible">EpicGames_UI_GetFriendsVisible

  Gets the friends overlay visibility.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_GetFriendsVisible](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetFriendsVisible/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_GetFriendsVisible(accountID)
```

|Argument|Description|
|----|----|
|accountID|The Epic Account ID of the user whose overlay is being updated.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (EpicGames_UI_GetFriendsVisible(accountID))
{
    PauseGame(); // add logic to pause the game here
}
```
  The above code will show an example of how the function should be used. If the Friends UI is being displayed the developer must make sure the game is set to pause.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_GetNotificationLocationPreference">EpicGames_UI_GetNotificationLocationPreference

  Returns the current notification location display preference.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_GetNotificationLocationPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetNotificationLocationPreference/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_GetNotificationLocationPreference()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("LocationPreference: " + EpicGames_UI_GetNotificationLocationPreference())
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_HideFriends">EpicGames_UI_HideFriends

  Hides the active Social Overlay.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_HideFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_HideFriends/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_HideFriends(accountID)
```

|Argument|Description|
|----|----|
|accountID|The Epic Account ID of the user whose friend list is being shown.|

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
|type|string|The string `"EpicGames_UI_HideFriends"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_HideFriends()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UI_HideFriends")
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

# <a name="EpicGames_UI_RemoveNotifyDisplaySettingsUpdated">EpicGames_UI_RemoveNotifyDisplaySettingsUpdated

  Unregister from receiving notifications when the overlay display settings are updated.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_RemoveNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_RemoveNotifyDisplaySettingsUpdated/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_RemoveNotifyDisplaySettingsUpdated(id)
```

|Argument|Type|Description|
|----|----|----|
|id|real|The handle representing the registered callback (return by [EpicGames_UI_AddNotifyDisplaySettingsUpdated](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_AddNotifyDisplaySettingsUpdated.htm))|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
handle = EpicGames_UI_AddNotifyDisplaySettingsUpdated()
//...
//...Later
//...
EpicGames_UI_RemoveNotifyDisplaySettingsUpdated(handle)
```
  The code sample above enables the display settings update notifications ([EpicGames_UI_AddNotifyDisplaySettingsUpdated](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\UI\EOS_UI_AddNotifyDisplaySettingsUpdated.htm)) and later disables them by refering to the previous generated handle.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_SetDisplayPreference">EpicGames_UI_SetDisplayPreference

  Define any preferences for any display settings.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_SetDisplayPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_SetDisplayPreference/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_SetDisplayPreference(location)
```

|Argument|Type|Description|
|----|----|----|
|Location|[UINotificationLocation](UI_Constants#UINotificationLocation)|Preference for notification pop-up locations.|

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|

<br>

**Example:**

```gml
EpicGames_UI_SetDisplayPreference(EpicGames_UNL_TopLeft)
```
  The above code will show an example of how the function should be used. The position of the notifications will now be the rop left corner of the game screen.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_UI_ShowFriends">EpicGames_UI_ShowFriends

  Opens the Social Overlay with a request to show the friends list.
  This is an asynchronous function that will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) when the task is finished.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_UI_ShowFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_ShowFriends/index.html)

<br>

**Syntax:**

```gml
EpicGames_UI_ShowFriends(accountID)
```

|Argument|Description|
|----|----|
|arg|The argument to be passed in|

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
|type|string|The string `"EpicGames_UI_ShowFriends"`|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|
|identifier|real|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_ShowFriends()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "EpicGames_UI_ShowFriends")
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