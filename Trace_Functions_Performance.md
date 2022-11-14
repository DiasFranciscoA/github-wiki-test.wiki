<a id="top"></a>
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