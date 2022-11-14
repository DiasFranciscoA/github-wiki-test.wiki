<a id="top"></a>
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