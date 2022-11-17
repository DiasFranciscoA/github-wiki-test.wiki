<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Other">Other

  This section provides miscellaneous/debug functions.

## Functions

  Provided functions:

* [EpicGames_GetVersion](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\new_topic.htm)
* [EpicGames_Logging_SetLogLevel](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\New_Topic-copy.htm)
* [EpicGames_Shutdown](#EpicGames_Shutdown)

## Constants

  These are the constants used by this API:

* [EpicGames Logging Category](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\Constants\EpicGames_Logging_Category.htm)
* [EpicGames Logging Level](Other_Constants#EpicGames_Logging_Level)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_GetVersion">EpicGames_GetVersion

  Get the version of the EOSSDK binary

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

<br>

**Syntax:**

```gml
EpicGames_GetVersion()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("EpicOnlineServices Version: " + EpicGames_GetVersion())
```
  The above code will show an example of how the function should be used. The function [EpicGames_GetVersion](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\new_topic.htm) will return the current version of the SDK.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Logging_SetLogLevel">EpicGames_Logging_SetLogLevel

  Set the logging level for the specified logging category.

> **:information_source: NOTE**
>
> By default all log categories will callback for Warnings, Errors, and Fatals.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Logging_SetLogLevel](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Logging_SetLogLevel/index.html)

<br>

**Syntax:**

```gml
EpicGames_Logging_SetLogLevel(category, logLevel)
```

|Argument|Type|Description|
|----|----|----|
|category|[EpicGames Logging Category](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\Constants\EpicGames_Logging_Category.htm)|The specific log category to configure. Use `EpicGames_LC_ALL_CATEGORIES` to configure all categories simultaneously to the same log level. Check the constants  [EpicGames Logging Category](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Others\Constants\EpicGames_Logging_Category.htm)|
|logLevel|[EpicGames Logging Level](Other_Constants#EpicGames_Logging_Level)|the log level to use for the log category. Check the constants [EpicGames Logging Level](Other_Constants#EpicGames_Logging_Level)|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Logging_SetLogLevel(EpicGames_LC_ALL_CATEGORIES, EpicGames_LOG_Off)
```
  The above code will show an example of how the function should be used. This will turn off logging for all categories.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Shutdown">EpicGames_Shutdown

  Tear down the Epic Online Services SDK. Once this function has been called, no more SDK calls are permitted.
  Calling anything after [EpicGames_Shutdown](#EpicGames_Shutdown) will result in undefined behavior. 

1. `EpicGames_Success` is the returned status if the SDK is successfully torn down.
2. `EpicGames_NotConfigured` is returned status if the extension didn&#39;t initialize correctly.
3. `EpicGames_UnexpectedError` is returned status if [EpicGames_Shutdown](#EpicGames_Shutdown) has already been called.

> **:warning: IMPORTANT**
>
> This should be called at the end of your game.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Shutdown](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Shutdown/index.html)

<br>

**Syntax:**

```gml
EpicGames_Shutdown()
```

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|status|[EpicGames Result](EpicGames_Result#Heading)|EpicGames_EResult|
|status_message|string|Text representation of the status code|

<br>

**Example:**

```gml
var struct = EpicGames_Shutdown()
if(struct.status == EpicGames_Success)
{
     show_debug_message("Shutdown Success")
}
else
{
     show_debug_message("Shutdown Failed")
}
```
  The above code will show an example of how the function should be used. This should be called at the end of your game.


<br><br>

---