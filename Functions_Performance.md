<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_isPerformanceCollectionEnabled">FirebasePerformance_isPerformanceCollectionEnabled

  Returns whether performance monitoring is enabled or disabled. This respects the Firebase Performance specific values first, and if these aren&#39;t set, uses the Firebase wide data collection switch.

<br>

**Syntax:**

```gml
FirebasePerformance_isPerformanceCollectionEnabled()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled())
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_setPerformanceCollectionEnabled">FirebasePerformance_setPerformanceCollectionEnabled

  Enables or disables performance monitoring. This setting is persisted and applied on future invocations of your application. By default, performance monitoring is enabled.
  To disable performance monitoring before of start the app in the extension injection change ***firebase_performance_collection_enabled*** to ***false*** 

<br>

**Syntax:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(bool)
```

|Argument|Description|
|----|----|
|bool|Should performance monitoring be enabled|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled())
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Attribute_Get">FirebasePerformance_HttpMetric_Attribute_Get

  Returns the value of an attribute.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Attribute_Get(name,attribute)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|attribute|Attribute name|

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Attribute_GetAll">FirebasePerformance_HttpMetric_Attribute_GetAll

  Returns all attribute in json format.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Attribute_GetAll(name)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|attribute|Attribute name|

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Attribute_Put">FirebasePerformance_HttpMetric_Attribute_Put

  Sets a String value for the specified attribute. Updates the value of the attribute if the attribute already exists.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Attribute_Put(name,attribute,vale)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|attribute|Attribute name|
|value|Value fo the attribute|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Attribute_Remove">FirebasePerformance_HttpMetric_Attribute_Remove

  Removes an already added attribute from the HttpMetric.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Attribute_Remove(name,attribute)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|attribute|Attribute name|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Create">FirebasePerformance_HttpMetric_Create

  Creates a HttpMetric object for collecting network performance data for one request/response

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Create(name,url,method)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|url|a valid url String, cannot be empty|
|method|One of the values GET, PUT, POST, DELETE, HEAD, PATCH, OPTIONS, TRACE, or CONNECT|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET") FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
 FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
 show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
 FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc... FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
 FirebasePerformance_HttpMetric_Start(httpMetric)

 //After some time
 FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_SetHttpResponseCode">FirebasePerformance_HttpMetric_SetHttpResponseCode

  Sets the httpResponse code of the request

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_SetHttpResponseCode(name,responseCode)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|responseCode|valid values are greater than 0|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_SetRequestPayloadSize">FirebasePerformance_HttpMetric_SetRequestPayloadSize

  Sets the size of the request payload

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_SetRequestPayloadSize(name,bytes)
```

|Argument|Description|
|----|----|
|arg|The argument to be passed in|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_SetResponseContentType">FirebasePerformance_HttpMetric_SetResponseContentType

  Content type of the response such as text/html, application/json, etc...

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_SetResponseContentType(name,contentType)
```

|Argument|Description|
|----|----|
|name|HttpMetric Name|
|contentType|valid string of MIME type. Invalid usage will be logged.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_SetResponsePayloadSize">FirebasePerformance_HttpMetric_SetResponsePayloadSize

  Sets the size of the response payload

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_SetResponsePayloadSize(name,bytes)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|
|bytes|Valid values are greater than or equal to 0. Invalid usage will be logged.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc...
FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
FirebasePerformance_HttpMetric_Start(httpMetric)

//After some time

FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Start">FirebasePerformance_HttpMetric_Start

  Marks the start time of the request

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Start(name)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET") FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
 FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
 show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
 FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc... FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
 FirebasePerformance_HttpMetric_Start(httpMetric)

 //After some time
 FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_HttpMetric_Stop">FirebasePerformance_HttpMetric_Stop

  Marks the end time of the response and queues the network request metric on the device for transmission. Check logcat for transmission info.

<br>

**Syntax:**

```gml
FirebasePerformance_HttpMetric_Stop(name)
```

|Argument|Description|
|----|----|
|name|HttpMetric name|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_HttpMetric_Create(httpMetric,"yoyogames.com","GET") FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key1","value1")
 FirebasePerformance_HttpMetric_Attribute_Put(httpMetric,"key2","value2")
 show_debug_message(FirebasePerformance_HttpMetric_Attribute_Get(httpMetric))
 FirebasePerformance_HttpMetric_SetRequestPayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetResponseContentType(httpMetric,"text/html")//, application/json, etc... FirebasePerformance_HttpMetric_SetResponsePayloadSize(httpMetric,100)
 FirebasePerformance_HttpMetric_SetHttpResponseCode(httpMetric,200)
 FirebasePerformance_HttpMetric_Start(httpMetric)

 //After some time
 FirebasePerformance_HttpMetric_Stop(httpMetric)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Attribute_GetAll">FirebasePerformance_Trace_Attribute_GetAll

  Returns the map of all the attributes added to this trace.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Attribute_GetAll(name)
```

|Argument|Description|
|----|----|
|name|Trace name|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Attribute_Put">FirebasePerformance_Trace_Attribute_Put

  Sets a String value for the specified attribute.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Attribute_Put(name,attribute,value)
```

|Argument|Description|
|----|----|
|name|Trace name|
|attribute|Attribute name|
|value|Value of the attribute|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Attribute_Remove">FirebasePerformance_Trace_Attribute_Remove

  Removes an already added attribute from the Traces. If the trace has been stopped, this method returns without removing the attribute.
  Note: this function is only available in android

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Attribute_Remove(name,attribute)
```

|Argument|Description|
|----|----|
|name|Trace name|
|attribute|Name of the attribute to be removed from the running Traces.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName)
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
FirebasePerformance_Trace_Start(TraceName)

//After some time...

FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Create">FirebasePerformance_Trace_Create

  Creates a Trace object with given name.

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Create(name)
```

|Argument|Description|
|----|----|
|name|Trace name|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Metric_GetLong">FirebasePerformance_Trace_Metric_GetLong

  Gets the value of the metric with the given name in the current trace. If a metric with the given name doesn&#39;t exist, it is NOT created and a 0 is returned. This method is atomic.

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Metric_GetLong(name,metric)
```

|Argument|Description|
|----|----|
|name|Trace name|
|metric|Metric name|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Metric_Increment">FirebasePerformance_Trace_Metric_Increment

  Atomically increments the metric with the given name in this trace by the incrementBy value. If the metric does not exist, a new one will be created. If the trace has not been started or has already been stopped, returns immediately without taking action.

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Metric_Increment(name,metric,value)
```

|Argument|Description|
|----|----|
|name|Trace name|
|metric|Metric name|
|value|Amount by which the metric has to be incremented.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName)
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
FirebasePerformance_Trace_Start(TraceName)

//After some time...

FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Metric_Put">FirebasePerformance_Trace_Metric_Put

  Sets the value of the metric with the given name in this trace to the value provided. If a metric with the given name doesn&#39;t exist, a new one will be created. If the trace has not been started or has already been stopped, returns immediately without taking action. This method is atomic.

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Metric_Put(name,metric,value)
```

|Argument|Description|
|----|----|
|name|Trace name|
|metric|Metric name|
|value|The value to which the metric should be set to.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Start">FirebasePerformance_Trace_Start

  Starts this trace.<br>

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Start(name)
```

|Argument|Description|
|----|----|
|name|Trace nam|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName)
FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
FirebasePerformance_Trace_Start(TraceName)

//After some time...

FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_Trace_Stop">FirebasePerformance_Trace_Stop

  Stops this trace.

<br>

**Syntax:**

```gml
FirebasePerformance_Trace_Stop(name)
```

|Argument|Description|
|----|----|
|name|Trace name|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_Trace_Create(TraceName) FirebasePerformance_Trace_Attribute_Put(TraceName,"key1","value1")
 FirebasePerformance_Trace_Attribute_Put(TraceName,"key2","value2")
 show_debug_message(FirebasePerformance_Trace_Attribute_Get(TraceName,"key1"))
 show_debug_message(FirebasePerformance_Trace_Attribute_GetAll(TraceName))
 FirebasePerformance_Trace_Metric_Put(TraceName,"key3",10)
 FirebasePerformance_Trace_Metric_Increment(TraceName,"key3",1)
 show_debug_message(FirebasePerformance_Trace_Metric_GetLong(TraceName,"key3"))
 FirebasePerformance_Trace_Start(TraceName)

 //After some time...
 FirebasePerformance_Trace_Stop(TraceName)

```
  The above code will show a code example.


<br><br>

---