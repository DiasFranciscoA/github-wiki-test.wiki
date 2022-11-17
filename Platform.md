<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Platform">Platform

  The [Platform Interface](https://dev.epicgames.com/docs/game-services/eos-platform-interface) sits at the heart of the  **Epic Online Services**  (EOS) SDK and holds the handles you need to access every other interface and keep them all running. When your application starts up, you can initialize the SDK and get a handle to the Platform Interface. This handle is usable for the lifetime of the SDK.

## Functions

  These functions are provided for handling platform functionality:

* [EpicGames_Platform_CheckForLauncherAndRestart](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_CheckForLauncherAndRestart.htm)
* [EpicGames_Platform_GetActiveCountryCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_GetActiveCountryCode.htm)
* [EpicGames_Platform_GetActiveLocaleCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_GetActiveLocaleCode.htm)
* [EpicGames_Platform_GetOverrideCountryCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_GetOverrideCountryCode.htm)
* [EpicGames_Platform_GetOverrideLocaleCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_GetOverrideLocaleCode.htm)
* [EpicGames_Platform_Release](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_Release.htm)
* [EpicGames_Platform_SetOverrideCountryCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_SetOverrideCountryCode.htm)
* [EpicGames_Platform_SetOverrideLocaleCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Platform\EOS_Platform_SetOverrideLocaleCode.htm)
* [EpicGames_Platform_Tick](#EpicGames_Platform_Tick)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_CheckForLauncherAndRestart">EpicGames_Platform_CheckForLauncherAndRestart

  Checks if the app was launched through the Epic Launcher, and relaunches it through the Epic Launcher if it wasn&#39;t.
  Returns one of 3 possible results:

1. `EpicGames_Success` is returned if the app is being restarted. You should quit your process as soon as possible. 
2. `EpicGames_NoChange` is returned if the app was already launched through the Epic Launcher, and no action needs to be taken.
3. `EpicGames_UnexpectedError` is returned if the **LauncherCheck** module failed to initialize, or the module tried and failed to restart the app.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_CheckForLauncherAndRestart](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_CheckForLauncherAndRestart/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_CheckForLauncherAndRestart()
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
if (EpicGames_Platform_CheckForLauncherAndRestart() != EpicGames_NoChange) game_end();
```
  The above code will show an example of how the function should be used. If the output of the function is other than `EpicGames_NoChange` it will force close the project.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_GetActiveCountryCode">EpicGames_Platform_GetActiveCountryCode

  Returns the active country code. This only will return the value set as the override otherwise empty string is returned. 

> **:information_source: NOTE**
>
> This is NOT currently used for anything internally.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_GetActiveCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetActiveCountryCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_GetActiveCountryCode(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The account to get the active country code of|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("CountryCode: " + EpicGames_Platform_GetActiveCountryCode(accountID))
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_GetActiveLocaleCode">EpicGames_Platform_GetActiveLocaleCode

  Get the active locale code that the SDK will send to services which require it. This returns the override value otherwise it will use the locale code of the given user. This is used for localization. This follows ISO 639.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_GetActiveLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetActiveLocaleCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_GetActiveLocaleCode(accountID)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|The account to get the local code of|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("LocaleCode: " + EpicGames_Platform_GetActiveLocaleCode(accountID))
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_GetOverrideCountryCode">EpicGames_Platform_GetOverrideCountryCode

  Get the override country code that the SDK will send to services which require it. This is not currently used for anything internally.

> **:information_source: NOTE**
>
> This is NOT currently used for anything internally.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_GetOverrideCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetOverrideCountryCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_GetOverrideCountryCode()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("CountryCode: " + EpicGames_Platform_GetOverrideCountryCode())
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_GetOverrideLocaleCode">EpicGames_Platform_GetOverrideLocaleCode

  Get the override locale code that the SDK will send to services which require it. This is used for localization. This follows ISO 639.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_GetOverrideLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetOverrideLocaleCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_GetOverrideLocaleCode()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
show_debug_message("LocaleCode: " + EpicGames_Platform_GetOverrideCountryCode())
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_Release">EpicGames_Platform_Release

  Release an Epic Online Services platform. This function should only be called when terminating your application right before calling [EpicGames_Shutdown](Other#EpicGames_Shutdown).
  Undefined behavior will result in calling it more than once.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_Release](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_Release/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_Release()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Platform_Release();
EpicGames_Shutdown();

game_end();

```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_SetOverrideCountryCode">EpicGames_Platform_SetOverrideCountryCode

  Set the override country code that the SDK will send to services which require it. This is not currently used for anything internally.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_SetOverrideCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_SetOverrideCountryCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_SetOverrideCountryCode(countryCode)
```

|Argument|Type|Description|
|----|----|----|
|countryCode|string|New country code ISO 639|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Platform_SetOverrideCountryCode("UK")
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_SetOverrideLocaleCode">EpicGames_Platform_SetOverrideLocaleCode

  Set the override locale code that the SDK will send to services which require it. This is used for localization. This follows ISO 639.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_SetOverrideLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_SetOverrideLocaleCode/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_SetOverrideLocaleCode(localCode)
```

|Argument|Type|Description|
|----|----|----|
|localCode|string|New local code|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Platform_SetOverrideLocaleCode("en")
```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Platform_Tick">EpicGames_Platform_Tick

  Notify the platform instance to do work. This function must be called frequently in order for the services provided by the SDK to properly.

1. For tick-based applications, it is usually desirable to call this once per-tick.

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Platform_Tick](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_Tick/index.html)

<br>

**Syntax:**

```gml
EpicGames_Platform_Tick()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
EpicGames_Platform_Tick()
```
  The above code will show a code example.


<br><br>

---