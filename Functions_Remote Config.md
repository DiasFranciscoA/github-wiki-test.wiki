<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_FetchAndActivate">FirebaseRemoteConfig_FetchAndActivate

  This function asynchronously fetches and then activates the fetched configs. If the time elapsed since the last fetch from the Firebase Remote Config backend is more than the set minimum fetch interval, configs are fetched from the backend. After the fetch is complete, the configs are activated so that the fetched key-value pairs take effect.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_FetchAndActivate()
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
|type|string|The string `"FirebaseRemoteConfig_FetchAndActivate"`|
|success|boolean|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseRemoteConfig_FetchAndActivate()
```
  In the code above we are fetching and activating the Remote Config data from the Firebase servers. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_FetchAndActivate")
{
    if (async_load[? "success"])
    {
        var keysJSON = FirebaseRemoteConfig_GetKeys();
        var keys = json_parse(keysJSON);
        var count = array_length(keys);
        show_debug_message("Remote Config Data:");

        for(var i = 0 ; i < count; i++)
        {
            var key = keys[i];
            show_debug_message("key: " + FirebaseRemoteConfig_GetString(key));
        }
    }
}

```
  The code above matches the response against the correct event **type** , and if the function task succeeded it gets all keys (using the function [FirebaseRemoteConfig_GetKeys](#FirebaseRemoteConfig_GetKeys)) that are afterwards parsed into an array (using the [json_parse](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_parse.htm) function). Finally it gets all their values as strings (using [FirebaseRemoteConfig_GetString](#FirebaseRemoteConfig_GetString)) and logs them to the console.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_GetDouble">FirebaseRemoteConfig_GetDouble

  This function returns the parameter value for the given key as a real. It evaluates the value of the parameter in the following order:

1. The activated value, if the last successful [FirebaseRemoteConfig_FetchAndActivate](#FirebaseRemoteConfig_FetchAndActivate) contained the key.
2. The default value, if the key was set with [FirebaseRemoteConfig_SetDefaultsAsync](#FirebaseRemoteConfig_SetDefaultsAsync).
3. The default real value: `0` (zero).

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_GetDouble(key)
```

|Argument|Description|
|----|----|
|key|The key of the remote config parameter to get the value from.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
var magicNumber = FirebaseRemoteConfig_GetDouble("MagicNumber")
```
  The code above reads the **double** value parameter for the key `&quot;MagicNumber&quot;` that is stored in the Remote Config Extension map.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_GetKeys">FirebaseRemoteConfig_GetKeys

  Returns a JSON formatted string of all the available keys.

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_GetKeys();
```

<br>

**Returns:**

```gml
String (json formatted string)
```

<br>

**Example:**

```gml
var keysJSON = FirebaseRemoteConfig_GetKeys();
var keys = json_parse(keysJSON);
var count = array_length(keys);
show_debug_message("Remote Config Data:");

for(var i = 0 ; i < count; i++)
{
     var key = keys[i];
     show_debug_message("key: " + FirebaseRemoteConfig_GetString(key)));
}

```
  The code above gets all keys (using the function [FirebaseRemoteConfig_GetKeys](#FirebaseRemoteConfig_GetKeys)) that are afterwards parsed into an array (using the [json_parse](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_parse.htm) function). Finally it gets all their values as strings (using [FirebaseRemoteConfig_GetString](#FirebaseRemoteConfig_GetString)) and logs them to the console.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_GetString">FirebaseRemoteConfig_GetString

  This function returns the parameter value for the given key as a string. It evaluates the value of the parameter in the following order

1. The activated value, if the last successful [FirebaseRemoteConfig_FetchAndActivate](#FirebaseRemoteConfig_FetchAndActivate) contained the key.
2. The default value, if the key was set with [FirebaseRemoteConfig_SetDefaultsAsync](#FirebaseRemoteConfig_SetDefaultsAsync).
3. The default string value: `&quot;&quot;` (empty string).

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_GetDouble(key)
```

|Argument|Description|
|----|----|
|key|The key of the remote config parameter to get the value from.|

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var configuration = FirebaseRemoteConfig_GetString("Configuration")
```
  The code above reads the **string** value parameter for the key `&quot;Configuration&quot;` that is stored in the Remote Config Extension map.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_Initialize">FirebaseRemoteConfig_Initialize

  This function initializes the Firebase Remote Config extension and sets the minimum interval between successive fetch calls. Any fetches performed within the interval of the last fetch will use values returned during that fetch.

> **:information_source: NOTE**
>
> The default fetch interval is 3600 seconds.

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_Initialize(fetchInterval)
```

|Argument|Type|Description|
|----|----|----|
|fetchInterval|real|The minimum fetch Interval duration in seconds.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseRemoteConfig_Initialize(1000)
```
  The code above initializes the Firebase Remote Config extension and sets the fetch interval to `1000` seconds.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_Reset">FirebaseRemoteConfig_Reset

  This function deletes all activated, fetched and defaults configs and resets all Firebase Remote Config settings.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_Reset()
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
|type|string|The string `"FirebaseRemoteConfig_Reset"`|
|success|boolean|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseRemoteConfig_Reset();
```
  In the code above we request for the reset of the Remote Config value. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_Reset")
{
    if (async_load[? "success"])
    {
        show_debug_message("FirebaseRemoteConfig_Reset() SUCCEEDED")
    }
    else
    {
        show_debug_message("FirebaseRemoteConfig_Reset() FAILED")
    }
}
```
  The code above matches the response against the correct event **type** , and logs the success of the operation.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRemoteConfig_SetDefaultsAsync">FirebaseRemoteConfig_SetDefaultsAsync

  This function asynchronously sets the default configs using the given JSON formatted string with a set of key-value pairs. Contained values can only be strings or reals.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseRemoteConfig_SetDefaultsAsync(jsonString)
```

|Argument|Type|Description|
|----|----|----|
|jsonString|string|The json formatted representation of a struct with default key/value pairs.|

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
|type|string|The string `"FirebaseRemoteConfig_SetDefaultsAsync"`|
|success|boolean|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
var jsonData = { name: "John", age: 10 };

FirebaseRemoteConfig_SetDefaultsAsync(json_stringify(jsonData));

```
  In the code above we request to set the default values for the parameters inside the struct (`jsonData`) the struct is then converted to JSON formatted string (using the built in function [json_stringify](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_stringify.htm)). The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRemoteConfig_SetDefaultsAsync")
{
    if (async_load[? "success"])
    {
        show_debug_message("Default values were set successfully!");
    }
    else
    {
        show_debug_message("Default values failed to be set!");
    }
}
```
  The code above matches the response against the correct event **type** , and logs the success of the operation.


<br><br>

---