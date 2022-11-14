<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_LimitToFirst">&lt;dbEntryRef&gt;.LimitToFirst

  This function is a filter that should be used when preforming a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results stop after the first `amount` elements.

> **:information_source: INFO**
>
> This method will filter elements from the start of the ordered group; if you want to read from the end, use [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast) instead.

<br>

**Syntax:**

```gml
<dbentryref>.LimitToFirst(amount)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|amount|real|The number of results to read (from the start)|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().LimitToFirst(5).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only the first `5` results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByChild">&lt;dbEntryRef&gt;.OrderByChild

  This method should be used when performing a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener), and orders the returned results by a child field `path` so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

> **:information_source: NOTE**
>
> The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

```gml
<dbentryref>.OrderByChild(path)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|path|real|The path to the specified field to sort the values by.|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies").OrderByChild("points").LimitToLast(5).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the children `&quot;points&quot;`, returning only the last `5` results (using the [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_EqualTo">&lt;dbEntryRef&gt;.EqualTo

  This function is a filter that should be used when preforming a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results have a specific value.

<br>

**Syntax:**

```gml
<dbentryref>.EqualTo(value)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|value|real/string|The value to equal to.|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().EqualTo(77).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only values that are equal to `77`.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_StartAt">&lt;dbEntryRef&gt;.StartAt

  This function is a filter that should be used when preforming a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results start at a specific value.

<br>

**Syntax:**

```gml
<dbentryref>.StartAt(value)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|value|real/string|The value to start the query at.|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().StartAt(10).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only those values that are above or equal to `10`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_EndAt">&lt;dbEntryRef&gt;.EndAt

  This function is a filter that should be used when preforming a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results stop at a specific value.

<br>

**Syntax:**

```gml
<dbentryref>.EndAt(value)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|value|real/string|The value to stop the query at.|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().EndAt(99).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only values below or equal to `99`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_LimitToLast">&lt;dbEntryRef&gt;.LimitToLast

  This function is a filter that should be used when preforming a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results are the last `amount` of elements.

> **:information_source: INFO**
>
> This method will filter elements from the end of the ordered group; if you want to read from the start, use [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) instead.

<br>

**Syntax:**

```gml
<dbentryref>.LimitToLast(amount)
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|amount|real|The number of results to read (from the end)|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/healthList").OrderByValue().LimitToLast(5).Read()
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only the last `5` results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByKey">&lt;dbEntryRef&gt;.OrderByKey

  This method should be used when performing a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener), and orders the returned results by key so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

> **:information_source: NOTE**
>
> The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

```gml
<dbentryref>.OrderByKey()
```</dbentryref>

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies/names").OrderByKey().LimitToFirst(5).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies/names&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordering the results by key and returning only the first `5` elements (using the [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByValue">&lt;dbEntryRef&gt;.OrderByValue

  This method should be used when performing a [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener), and orders the returned results by value so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

> **:information_source: NOTE**
>
> The final result from the `Read()` call will not be sorted; the sort order is only used by any filter methods chained after this.

<br>

**Syntax:**

```gml
<dbentryref>.OrderByValue()
```</dbentryref>

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("enemies/names").OrderByValue().LimitToFirst(5).Read();
```
  The code above performs a read operation (using the [Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies/names&quot;` (using the [Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path) method) ordering the results by value and returning only the first `5` elements (using the [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) method).


<br><br>

---