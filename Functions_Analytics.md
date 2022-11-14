<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_LogEvent">FirebaseAnalytics_LogEvent

  This function logs an app event. The event can have up to 25 parameters. Note that events with the same name must have the same parameters. Up to 500 event names are supported. Using predefined [FirebaseAnalytics.Event](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event) and/or [FirebaseAnalytics.Param](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Param) is recommended for optimal reporting.

<br>

**Syntax:**

```gml
FirebaseAnalytics_LogEvent(event, params)
```

|Argument|Tyoe|Description|
|----|----|----|
|event|string|The event data (available [events](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event) reference)|
|params|string|The data as a **JSON formatted** string (available [params](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Param) reference)|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var _data = { screen_name : room_get_name(room) };

FirebaseAnalytics_LogEvent("screen_view", json_stringify(_data))

```
  In the code sample above we will submit a log to the event `&quot;screen_view&quot;` (see [event](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics.Event#SCREEN_VIEW) details), so first create a data struct with a parameter named `&quot;screen_name&quot;` (this is one of the allowed parameters) and convert it to a string using the [json_stringify](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_stringify.htm) function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_ResetAnalyticsData">FirebaseAnalytics_ResetAnalyticsData

  This function clears all analytics data for the app from the current device and resets the app instance ID.

> **:information_source: NOTE**
>
> This will not clear analytics previously collected by the app that have already been pushed to the server.

<br>

**Syntax:**

```gml
FirebaseAnalytics_ResetAnalyticsData()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (global.stopDataCollection)
{
    FirebaseAnalytics_ResetAnalyticsData();
    FirebaseAnalytics_SetAnalyticsCollectionEnabled(false);
}
```
  The code above will check if a global variable is set to true (`global.stopDataCollection`) and if so we will clear the local collected data for this extension and disable the analytics data collection (using the function [FirebaseAnalytics_SetAnalyticsCollectionEnabled](#FirebaseAnalytics_SetAnalyticsCollectionEnabled)).

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_SetAnalyticsCollectionEnabled">FirebaseAnalytics_SetAnalyticsCollectionEnabled

  This function is used to enable or disable analytics collection for the app on the current device. This setting is persisted across app sessions. By default it is enabled.

<br>

**Syntax:**

```gml
FirebaseAnalytics_SetAnalyticsCollectionEnabled(enable)
```

|Argument|Type|Description|
|----|----|----|
|enable|boolean|Whether or not analytics collection should be enabled.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (global.stopDataCollection)
{
    FirebaseAnalytics_ResetAnalyticsData();
    FirebaseAnalytics_SetAnalyticsCollectionEnabled(false);
}
```
  The code above will check if a global variable is set to true and if so we will clear the local collected data (using the function [FirebaseAnalytics_ResetAnalyticsData](#FirebaseAnalytics_ResetAnalyticsData)) for this extension and disable the analytics data collection.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_SetDefaultEventParameters">FirebaseAnalytics_SetDefaultEventParameters

  This function sets &quot;default&quot; parameters that will be provided with every event logged from the SDK, including automatic ones. The values passed in the parameters bundle will be added to the map of default event parameters. These parameters persist across app runs. They are of lower precedence than event parameters, so if an event parameter and a parameter set using this function have the same name, the value of the event parameter will be used. The same limitations on event parameters apply to default event parameters.

<br>

**Syntax:**

```gml
FirebaseAnalytics_SetDefaultEventParameters(parameters)
```

|Argument|Type|Description|
|----|----|----|
|parameters|string|A **JSON**  **formatted** string of a struct to be added to **every** event. These parameters will be added to the default event parameters, replacing any existing parameter with the same name. Valid parameter values are **string** and **double** . Setting a key's value to `pointer_null` will clear that parameter.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var parameters = {
    playerName: "Hero",
    bossName: pointer_null,
};

FirebaseAnalytics_SetDefaultEventParameters(json_stringify(parameters))

```
  With the code above we are setting the default parameters to be used on all further calls to [FirebaseAnalytics_LogEvent](#FirebaseAnalytics_LogEvent). First we create a struct (`parameters`) with a `&quot;playerName&quot;` and `&quot;bossName&quot;` keys, the boss name is set to `pointer_null` meaning it will be removed from the set of default event parameters.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_SetSessionTimeoutDuration">FirebaseAnalytics_SetSessionTimeoutDuration

  This function sets the duration of inactivity (in milliseconds) that terminates the current session. The default value is 1800000 (30 minutes).

<br>

**Syntax:**

```gml
FirebaseAnalytics_SetSessionTimeoutDuration(milliseconds)
```

|Argument|Description|
|----|----|
|milliseconds|Session timeout duration in milliseconds.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseAnalytics_SetSessionTimeoutDuration(3600000) //1 hour
```
  The code above sets the timeout duration to 1 hour, meaning that if no events are logged within this timeout the session will be terminated.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_SetUserId">FirebaseAnalytics_SetUserId

  This function sets the user ID property. This feature must be used in accordance with [Google&#39;s Privacy Policy](https://www.google.com/policies/privacy).

<br>

**Syntax:**

```gml
FirebaseAnalytics_SetUserId(userID)
```

|Argument|Description|
|----|----|
|userID|The user ID string  to assign to the user of this app on this device, which must be non-empty and no more than 256 characters long. Setting the ID to `pointer_null` removes the user ID.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseAnalytics_SetUserId("myUser123");
```
  The above code will set the user ID to the string `&quot;myUser123&quot;`.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAnalytics_SetUserProperty">FirebaseAnalytics_SetUserProperty

  This function sets a user property to the given value. Up to 25 user property names are supported. Once set, user property values persist throughout the app life cycle and across sessions.

<br>

**Syntax:**

```gml
FirebaseAnalytics_SetUserProperty(key,value)
```

|Argument|Description|
|----|----|
|key|The name of the user property to set. Should contain 1 to 24 **alphanumeric**  characters or underscores and must start with an **alphabetic** character.<br> <br> :warning: IMPORTANT The `"firebase_"`, `"google_"` and `"ga_"` prefixes are reserved and should not be used for user property names.|
|value|The value of the user property. Values can be up to 36 characters long. Setting the value to `pointer_null` removes the user property.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseAnalytics_SetUserProperty("location","UK");
```
  The code above will set an user property `&quot;location&quot;` to the value `&quot;UK&quot;`.


<br><br>

---