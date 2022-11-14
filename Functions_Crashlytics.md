<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_Crash">FirebaseCrashlytics_Crash

  This function throws an error that crashes the app and creates a fatal report to be sent to Crashlytics server. A crash created using this function can be tracked during the next application execution using the method [FirebaseCrashlytics_DidCrashOnPreviousExecution](#FirebaseCrashlytics_DidCrashOnPreviousExecution).

> **:warning: IMPORTANT**
>
> This function needs to be called at least once to enable Crashlytics for the first time.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_Crash(errorMessage);
```

|Argument|Type|Description|
|----|----|----|
|errorMessage|string|The error message to report (this will be a **fatal** report).|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseCrashlytics_Crash("Test Crash");
```
  The code above logs a **fatal error** report to the Crashlytics server. Another way to deal with error reporting would be to call the [exception_unhandled_handler](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FDebugging%2Fexception_unhandled_handler.htm) function and override the default error handling function with the example below.

```gml
exception_unhandled_handler(function(_exception) {
    var _info = json_stringify(_exception);

    FirebaseCrashlytics_Crash(_info);
    show_debug_message(_info);
});
```
  The code above catches all the exceptions and trigger a **fatal error** report with the information from the exception converted to a string (using the function [json_stringify](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_stringify.htm)) and it will also print the same information to the debug console.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check">FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check

  This function returns whether automatic data collection is enabled or not. The function uses two ways to check whether automatic data collection is enabled, in order of priority:

* If [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set](#FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set) was called, uses its value.
* If the `FirebaseCrashlyticsCollectionEnabled` key is in your app's `Info.plist`, uses that.

> **:warning: IMPORTANT**
>
> This function is only available on **iOS** targets.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check()
```

<br>

**Returns:**

```gml
Bool
```

<br>

**Example:**

```gml
if (FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check())
{
     FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(false);
}
```
  The code above checks if Crashlytics automatic data collection is enabled and if so it will disable it (using the function [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set](#FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set)).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set">FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set

  This function is used to enable or disable the automatic data collection configuration for Crashlytics. If this is set, it overrides any automatic data collection settings configured in the extension options as well as any Firebase-wide settings.
  If automatic data collection is disabled for Crashlytics, crash reports are stored on the device. To check for unsent reports, use the [FirebaseCrashlytics_UnsentReports_Check](#FirebaseCrashlytics_UnsentReports_Check) function. Use [FirebaseCrashlytics_UnsentReports_Send](#FirebaseCrashlytics_UnsentReports_Send) to upload existing reports when automatic data collection is disabled. Use [FirebaseCrashlytics_UnsentReports_Delete](#FirebaseCrashlytics_UnsentReports_Delete) to delete any reports stored on the device without sending them to Crashlytics.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(enabled)
```

|Argument|Type|Description|
|----|----|----|
|enabled|boolean|Whether to enable automatic data collection.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check())
{
     FirebaseCrashlytics_CrashlyticsCollectionEnabled_Set(false);
}
```
  The code above checks if automatic data collection is enabled (using [FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check](#FirebaseCrashlytics_CrashlyticsCollectionEnabled_Check)) and if so it will disable it.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_Log">FirebaseCrashlytics_Log

  This function logs a message that is included in the next fatal or non-fatal report. Logs are visible in the session view on the Firebase Crashlytics console. Newline characters are stripped and extremely long messages are truncated. The maximum log size is 64k. If exceeded, the log rolls such that messages are removed, starting from the oldest.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_Log(message)
```

|Argument|Type|Description|
|----|----|----|
|message|string|The message to be logged.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseCrashlytics_Log("Entered the " + room_get_name(room) + " room");
```
  The code example above will log a message that will be included in the next report; this might be useful for identifying the source of the error within the game (e.g. in the example above we log the name of the current room so we know which room the error originated in).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_RecordException">FirebaseCrashlytics_RecordException

  Records a non-fatal report to send to Crashlytics. Non-fatal reports are manually thrown by the developer and may not represent crashes that occurred during code execution.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_RecordException(errorMessage)
```

|Argument|Type|Description|
|----|----|----|
|errorMessage|string|Error message to include in the report.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
switch (characterClass)
{
    case "hero":
        // Do something
        break;

    case "enemy":
        // Do something else
        break;

    default:
        // There are no more classes, so we shouldn't be hitting this line
        FirebaseCrashlytics_RecordException("characterClass has an unknown value of :" + characterClass);
        break;
}

```
  In the code above we have a switch statement where the variable (`characterClass`) is expected to only be equal to either `&quot;hero&quot;` or `&quot;enemy&quot;`. If it happens to be none of these then we might want to report this even though it&#39;s not a fatal error.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_SetCustomKey">FirebaseCrashlytics_SetCustomKey

  This function sets a custom key-value pair that is associated with subsequent fatal and non-fatal reports. Calling this function with an existing key will simply update the value for that key. The value of any key at the time of a fatal or non-fatal event is associated with that event. Keys and associated values are visible in the session view on the Firebase Crashlytics console.
  Crashlytics supports a maximum of 64 key/value pairs. New keys beyond that limit are ignored. Keys or values that exceed 1024 characters are truncated.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_SetCustomKey(key, value)
```

|Argument|Type|Description|
|----|----|----|
|key|string|A unique key.|
|value|real/string|The value to be associated with the given key.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseCrashlytics_SetCustomKey("level", room_get_name(room));
```
  The code above sets the custom key `&quot;level&quot;` to be included in subsequent reports, which can help the developer know which room caused a certain crash.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_SetUserIdentifier">FirebaseCrashlytics_SetUserIdentifier

  This function records a user ID (identifier) that is associated with subsequent fatal and non-fatal reports. The user ID is visible in the session view on the Firebase Crashlytics console. Identifiers longer than 1024 characters will be truncated.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_SetUserIdentifier(identifier)
```

|Argument|Type|Description|
|----|----|----|
|identifier|string|A unique identifier for the current user.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseCrashlytics_SetUserIdentifier("MyUser1234567");
```
  The code above will add additional user information to the any subsequent reports.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_UnsentReports_Check">FirebaseCrashlytics_UnsentReports_Check

  This function checks the device for any fatal or non-fatal crash reports that haven&#39;t yet been sent to Crashlytics. If automatic data collection is enabled, then reports are uploaded automatically and this always returns false in its Async event. If automatic data collection is disabled, this function can be used to check whether the user opted in to send crash reports from their device.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

> **:warning: IMPORTANT**
>
> If there are any unsent reports, this function will only (asynchronously) return `true` for the first time it is called in each game execution.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_UnsentReports_Check()
```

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
|type|string|The string `"FirebaseCrashlytics_UnsentReports_Check"`|
|value|boolean|Whether or not there are unsent reports.|

<br>

**Example:**

```gml
FirebaseCrashlytics_UnsentReports_Check()
```
  In the code above we are checking for collected unsent reports. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Send();
    }
}
```
  The code above matches the response against the correct event **type** , and if there are unsent reports we proceed to send them to the Crashlytics servers (using the function [FirebaseCrashlytics_UnsentReports_Send](#FirebaseCrashlytics_UnsentReports_Send)).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_UnsentReports_Delete">FirebaseCrashlytics_UnsentReports_Delete

  If automatic data collection is disabled, this function queues up any unsent reports on the device for deletion. Otherwise, it does nothing.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_UnsentReports_Delete()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Delete();
    }
}
```
  The code above exists in the **Async Social** event as a callback for the [FirebaseCrashlytics_UnsentReports_Check](#FirebaseCrashlytics_UnsentReports_Check) function, and checks if there are any unsent reports on the device; in that case, it deletes them.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_UnsentReports_Send">FirebaseCrashlytics_UnsentReports_Send

  If automatic data collection is disabled, this function queues up any unsent reports on the device to be sent to Crashlytics. Otherwise, it does nothing.

<br>

**Syntax:**

```gml
FirebaseCrashlytics_UnsentReports_Send()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (async_load[? "type"] == "FirebaseCrashlytics_UnsentReports_Check")
{
    if (async_load[? "value"])
    {
        FirebaseCrashlytics_UnsentReports_Send();
    }
}
```
  The code above exists in the **Async Social** event as a callback for the [FirebaseCrashlytics_UnsentReports_Check](#FirebaseCrashlytics_UnsentReports_Check) function, and checks if there are any unsent reports on the device; in that case, it proceeds to send them to the Crashlytics server.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCrashlytics_DidCrashOnPreviousExecution">FirebaseCrashlytics_DidCrashOnPreviousExecution

  This function returns whether the app crashed during its previous run (any errors handled by the [FirebaseCrashlytics_Crash](#FirebaseCrashlytics_Crash) function are considered to be crashes by this function).

<br>

**Syntax:**

```gml
FirebaseCrashlytics_DidCrashOnPreviousExecution()
```

<br>

**Returns:**

```gml
boolean
```

<br>

**Example:**

```gml
if (FirebaseCrashlytics_DidCrashOnPreviousExecution())
{
     FirebaseCrashlytics_UnsentReports_Send();
}
```
  The code above checks if the application crashed on its previous execution and in that case, sends all the unsent reports to the Crashlytics servers (using the function [FirebaseCrashlytics_UnsentReports_Send](#FirebaseCrashlytics_UnsentReports_Send)).


<br><br>

---