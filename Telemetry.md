<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Telemetry">Telemetry

  This is a module for handling telemetry.

## Functions

  The following functions are provided to interact with this module:

* [GOG_Telemetry_AddArrayParam](#GOG_Telemetry_AddArrayParam)
* [GOG_Telemetry_AddBoolParam](#GOG_Telemetry_AddBoolParam)
* [GOG_Telemetry_AddFloatParam](#GOG_Telemetry_AddFloatParam)
* [GOG_Telemetry_AddIntParam](#GOG_Telemetry_AddIntParam)
* [GOG_Telemetry_AddObjectParam](#GOG_Telemetry_AddObjectParam)
* [GOG_Telemetry_AddStringParam](#GOG_Telemetry_AddStringParam)
* [GOG_Telemetry_ClearParams](#GOG_Telemetry_ClearParams)
* [GOG_Telemetry_CloseParam](#GOG_Telemetry_CloseParam)
* [GOG_Telemetry_GetVisitID](#GOG_Telemetry_GetVisitID)
* [GOG_Telemetry_ResetVisitID](#GOG_Telemetry_ResetVisitID)
* [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent)
* [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent)
* [GOG_Telemetry_SetSamplingClass](#GOG_Telemetry_SetSamplingClass)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddArrayParam">GOG_Telemetry_AddArrayParam

  Adds an array parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).

<br>

**Syntax:**

```gml
GOG_Telemetry_AddArrayParam(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world") 

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name)  
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()  

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddBoolParam">GOG_Telemetry_AddBoolParam

  Adds a boolean parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).
  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_Telemetry_AddBoolParam(name,value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter or **empty string** when adding a value to an array.|
|value|bool|The value of the parameter.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddFloatParam">GOG_Telemetry_AddFloatParam

  Adds a float parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).
  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_Telemetry_AddFloatParam(name,value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter or **empty string** when adding a value to an array.|
|value|float|The value of the parameter.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddIntParam">GOG_Telemetry_AddIntParam

  Adds an integer parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).
  <dl>
  </dl>

<br>

**Syntax:**

```gml
GOG_Telemetry_AddIntParam(name,value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter or **empty string** when adding a value to an array.|
|value|int|The value of the parameter.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddObjectParam">GOG_Telemetry_AddObjectParam

  Adds an object parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).

<br>

**Syntax:**

```gml
GOG_Telemetry_AddObjectParam(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter or **empty string** when adding a value to an array.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_AddStringParam">GOG_Telemetry_AddStringParam

  Adds a string parameter to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).

<br>

**Syntax:**

```gml
GOG_Telemetry_AddStringParam(name,value)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the parameter or **empty string** when adding a value to an array.|
|value|bool|The value of the parameter.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_ClearParams">GOG_Telemetry_ClearParams

  Clears all parameters that may have been set so far at any level.

<br>

**Syntax:**

```gml
GOG_Telemetry_ClearParams()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world") 

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name)  
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()  

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_CloseParam">GOG_Telemetry_CloseParam

  Closes an object or array parameter and leaves its scope.

<br>

**Syntax:**

```gml
GOG_Telemetry_CloseParam()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world") 

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name)  
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()  

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_GetVisitID">GOG_Telemetry_GetVisitID

  Retrieves current VisitID.

> **:information_source: NOTE**
>
> Visit ID is used to link subsequent telemetry events that corresponds to the same action (e.x. game session).

<br>

**Syntax:**

```gml
GOG_Telemetry_GetVisitID()
```

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var VisitID = GOG_Telemetry_GetVisitID()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_ResetVisitID">GOG_Telemetry_ResetVisitID

  Resets current VisitID.

> **:information_source: NOTE**
>
> Visit ID is used to link subsequent telemetry events that corresponds to the same action (e.x. game session).

<br>

**Syntax:**

```gml
GOG_Telemetry_ResetVisitID()
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ResetVisitID()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_SendAnonymousTelemetryEvent">GOG_Telemetry_SendAnonymousTelemetryEvent

  Sends an anonymous telemetry event.

<br>

**Syntax:**

```gml
GOG_Telemetry_SendAnonymousTelemetryEvent(eventType)
```

|Argument|Type|Description|
|----|----|----|
|eventType|string|The type of the event.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world")

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name) 
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam() 

GOG_Telemetry_SendAnonymousTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_SendTelemetryEvent">GOG_Telemetry_SendTelemetryEvent

  Sends a telemetry event.

<br>

**Syntax:**

```gml
GOG_Telemetry_SendTelemetryEvent(eventType)
```

|Argument|Type|Description|
|----|----|----|
|eventType|string|The type of the event.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_ClearParams()
GOG_Telemetry_AddStringParam("hello","world") 

GOG_Telemetry_AddArrayParam (name)
GOG_Telemetry_AddIntParam("int",123)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()

GOG_Telemetry_AddObjectParam(name)  
GOG_Telemetry_AddBoolParam("bool",true)
GOG_Telemetry_AddFloatParam("float", 987.765)
GOG_Telemetry_CloseParam()  

GOG_Telemetry_SendTelemetryEvent(eventType)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Telemetry_SetSamplingClass">GOG_Telemetry_SetSamplingClass

  Sets a sampling class to be applied next time you call [GOG_Telemetry_SendTelemetryEvent](#GOG_Telemetry_SendTelemetryEvent) or [GOG_Telemetry_SendAnonymousTelemetryEvent](#GOG_Telemetry_SendAnonymousTelemetryEvent).

<br>

**Syntax:**

```gml
GOG_Telemetry_SetSamplingClass(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The name of the sampling class.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Telemetry_SetSamplingClass(name)
```
  The code above provides a simple usage example.


<br><br>

---