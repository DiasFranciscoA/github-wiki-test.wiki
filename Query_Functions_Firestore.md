<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_EndAt">&lt;dbReference&gt;.EndAt

  This method is a filter that should be used when preforming a [Query](#&lt;dbReference&gt;_Query) that is ordered by a specific field. The filter assures that the queried documents stop at a specific value (relative to the field specified in [OrderBy](#&lt;dbReference&gt;_OrderBy)).

<br>

**Syntax:**

```gml
<dbreference>.EndAt(value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|value|real/string|The value to stop the query at.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").EndAt(99).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` ordered by the `&quot;Points&quot;` field in an ascending order (using the [OrderBy](#&lt;dbReference&gt;_OrderBy) function) ending the query results when the `&quot;Points&quot;` reach the value `99`.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Limit">&lt;dbReference&gt;.Limit

  This method is a filter that should be used when preforming a [Query](#&lt;dbReference&gt;_Query) that will limit the number of queried documents. 

<br>

**Syntax:**

```gml
<dbreference>.Limit(value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|value|real|The maximum number of documents to return.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` ordered by the `&quot;Points&quot;` field in an ascending order (using the [OrderBy](#&lt;dbReference&gt;_OrderBy) function) and returns the first `10` elements.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_OrderBy">&lt;dbReference&gt;.OrderBy

  This method is a filter that should be used when preforming a [Query](#&lt;dbReference&gt;_Query) that will return documents ordered by a specific field.

> **:information_source: NOTE**
>
> This function does not ensure that the data you receive from your query will be sorted, however any other filter functions being called after this will see the data sorted in the correct order. For example, if you call this function to sort a collection in an **ascending order** and then call `.Limit(5)`, you will get the first 5 items from that **sorted list** however those 5 items may not get to you in the same order.

<br>

**Syntax:**

```gml
<dbreference>.OrderBy(path, direction)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to the field to be used for sorting/ordering|
|direction|string|The direction to order by `"ASCENDING"` or `"DESCENDING"`|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` ordered by the `&quot;Points&quot;` field in an ascending order and returns the first `10` elements (using the [Limit](#&lt;dbReference&gt;_Limit) function).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Query">&lt;dbReference&gt;.Query

  This method executes a query and returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbreference>.Query()
```</dbreference>

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseFirestore_Collection_Query"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A JSON formatted string of an **array** |
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").Limit(10).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` ordered by the `&quot;Points&quot;` field in an ascending order and returns the first `10` elements (using the [Limit](#&lt;dbReference&gt;_Limit) function). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Collection_Query")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(async_load[? "value"]);
    }
    else
    {
        var errorMessage = async_load[? "errorMessage"];
    }
}
```
  The code above matches the response against the correct event **type** and logs the results of the performed query.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_StartAt">&lt;dbReference&gt;.StartAt

  This method is a filter that should be used when preforming a [Query](#&lt;dbReference&gt;_Query) that is ordered by a specific field. The filter assures that the queried documents start at a specific value (relative to the field specified in [OrderBy](#&lt;dbReference&gt;_OrderBy)).

<br>

**Syntax:**

```gml
<dbreference>.StartAt(value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|value|real/string|The value to start the query at.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").OrderBy("Points", "ASCENDING").StartAt(10).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` ordered by the `&quot;Points&quot;` field in an ascending order (using the [OrderBy](#&lt;dbReference&gt;_OrderBy) function) starting the query results when the `&quot;Points&quot;` fields is higher then `10`.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Where">&lt;dbReference&gt;.Where

  This method is a filter that should be used when preforming a [Query](#&lt;dbReference&gt;_Query) and allows you to perform comparison operations on a field&#39;s values.

<br>

**Syntax:**

```gml
<dbreference>.Where(path, operation, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|operation|string|Any one of the following operations (as strings): `"=="`,`"!="`,`""`,`">"`,`">="`,`"="`|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").Where("Points", ">=", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is more than or equal to `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereEqual">&lt;dbReference&gt;.WhereEqual

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is equal to `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereEqual(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereEqual("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is equal to `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereGreaterThan">&lt;dbReference&gt;.WhereGreaterThan

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is greater than `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereGreaterThan(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereGreaterThan("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is greater than `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereGreaterThanOrEqual">&lt;dbReference&gt;.WhereGreaterThanOrEqual

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is greater than or equal to `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereGreaterThanOrEqual(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereGreaterThanOrEqual("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is greater than or equal to `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereLessThan">&lt;dbReference&gt;.WhereLessThan

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is less than `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereLessThan(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereLessThan("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is less than `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereLessThanOrEqual">&lt;dbReference&gt;.WhereLessThanOrEqual

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is less than or equal to `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereLessThanOrEqual(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereLessThanOrEqual("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is less than or equal to `1000`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_WhereNotEqual">&lt;dbReference&gt;.WhereNotEqual

  This method is a filter that can be used when preforming a [Query](#&lt;dbReference&gt;_Query) and selects elements where the field&#39;s `path` value is not equal to `value`.

<br>

**Syntax:**

```gml
<dbreference>.WhereNotEqual(path, value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The path to field.|
|value|real/string|The value used for the comparison.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection").WhereNotEqual("Points", 1000).Query();
```
  The code above performs a query (using the [Query](#&lt;dbReference&gt;_Query) function) on the database reference `&quot;myCollection&quot;` returning every element where the `&quot;Points&quot;` field is not equal to `1000`.


<br><br>

---