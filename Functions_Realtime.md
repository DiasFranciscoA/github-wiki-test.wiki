<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseRealTime">FirebaseRealTime

  This function is the entry point for database interactions using the Firebase Realtime Database extension.  It returns a ***&lt;<strong><em>dbEntryRef* ** &gt;</strong></em> that can be further modified and configured using chained methods.

> **:information_source: NOTE**
>
> The Firebase Realtime Database implements a fluent-API meaning almost all functions return **self** allowing them to be chained and for you to build complex database interactions while keeping the code clean and easy to follow. Entries in the database are structs and are referred to in this documentation as ** *&lt;dbEntryRef&gt;* ** *.* **** These, under the hood, are structs that point to a specific path in the database (they are NOT the actual entry). **** 

<br>

**Syntax:**

```gml
FirebaseRealTime([database])
```

|Argument|Description|
|----|----|
|database|:eight_pointed_black_star: OPTIONAL Overwrite the default database|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
// 1) This will use the default database
FirebaseRealTime().Path("players/hero/hp").Set(100);

// 2) This will use a custom database url
FirebaseRealTime(dbUrl).Path("players/hero/hp").Set(100);

```
  Above we have two database interaction examples. In the first one we create a reference to a database entry (`&quot;players/hero/hp&quot;`, using the chained method [Path](#&lt;dbEntryRef&gt;_Path)) and afterwards we set that entry to the value `100` (using the method [Set](#&lt;dbEntryRef&gt;_Set)). The second example is very similar but we pass in a specific database URL (`dbUrl`) to the main function call; this is very powerful and allows the developer to have access as many different databases as needed.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Listener">&lt;dbEntryRef&gt;.Listener

  The method listens for changes to a given entry in the database. If you need to stop listening to changes you can use [ListenerRemove](#&lt;dbEntryRef&gt;_ListenerRemove) for a specific database reference or [ListenerRemoveAll](#&lt;dbEntryRef&gt;_ListenerRemoveAll) to remove all listeners.
  This is an asynchronous function that will trigger the **Async Social** event each time there is a change to the document.

> **:warning: IMPORTANT**
>
> When you no longer need to listen to changes make sure to remove the listeners, as not doing so can lead to memory leaks.

<br>

**Syntax:**

```gml
<dbentryref>.Listener()
```</dbentryref>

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
|type|string|The string `"FirebaseRealTime_Listener"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|real/string/struct|The new value of the entry :eight_pointed_black_star: OPTIONAL|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseRealTime("players/hero").Listener();
```
  The code above starts listening for updates on the database entry (`&quot;player/hero&quot;`). If this reference gets updated, set or deleted an async event will be triggered. The function call will return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRealTime_Listener")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Changes were made to this entry");
    }
    else
    {
        var errorMessage = async_load[? "errorMessage"];
    }
}
```
  The code above matches the response against the correct event **type** and logs when changes are made to the database reference being listened to.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Exists">&lt;dbEntryRef&gt;.Exists

  This method checks if a reference exists on the database and returns a listener identifier for tracking purposes.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbentryref>.Exists()
```</dbentryref>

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
|type|string|The string `"FirebaseRealTime_Exists"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|values|boolean|Whether or not the database path exists. :eight_pointed_black_star: OPTIONAL|
|errorMessage|string|The readable error message. **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("myCollection/oldDoc").Exists()
```
  In the code above we first get the reference to a database path (`&quot;myCollection/oldDoc&quot;`, using the function [Path](#&lt;dbEntryRef&gt;_Path)) and check if that entry exists in our database. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRealTime_Exists")
{
    if (async_load[? "status"] == 200 && async_load[? "values"])
    {
        show_debug_message("Database entry exists.");
    }
    else
    {
        var errorMessage = async_load[?"errorMessage"]
    }
}
```
  The code above matches the response against the correct event **type** , providing a success message if the entry exists in the database.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Delete">&lt;dbEntryRef&gt;.Delete

  This method deletes a reference on the database and returns a listener identifier for tracking purposes.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbentryref>.Delete()
```</dbentryref>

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
|type|string|The string `"FirebaseRealTime_Delete"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("myCollection/oldDoc").Delete();
```
  In the code above we first get the reference to a database path (`&quot;myCollection/oldDoc&quot;`, using the method [Path](#&lt;dbEntryRef&gt;_Path)) and then delete that entry. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRealTime_Delete")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Database entry was successfully deleted.");
    }
    else
    {
        var errorMessage = async_load[?"errorMessage"];
    }
}
```
  The code above matches the response against the correct event **type** , providing a success message if **status** is valid.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_ListenerRemove">&lt;dbEntryRef&gt;.ListenerRemove

  This method removes a previously created listener (that was created using the function [Listener](#&lt;dbEntryRef&gt;_Listener)).

> **:information_source: TIP**
>
> If you wish to remove all created listeners use the function [ListenerRemoveAll](#&lt;dbEntryRef&gt;_ListenerRemoveAll) instead.

<br>

**Syntax:**

```gml
<dbentryref>.ListenerRemove()
```</dbentryref>

|Argument|Type|Description|
|----|----|----|
|listenerId|real|The listener Id to be removed.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
listenerId = FirebaseRealTime("players/hero").Listener();

// Some time later

FirebaseRealTime().ListenerRemove(listenerId);

```
  The code sample above starts by creating a listener to a database entry reference (using the [Listener](#&lt;dbEntryRef&gt;_Listener) method). This function returns a listener ID (`listenerId`) and at a later stage we use that ID to remove the listener.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_ListenerRemoveAll">&lt;dbEntryRef&gt;.ListenerRemoveAll

  This method removes all previously created listeners (that were created using the function [Listener](#&lt;dbEntryRef&gt;_Listener)).

> **:information_source: TIP**
>
> If you wish to remove a specific listener use the function [ListenerRemove](#&lt;dbEntryRef&gt;_ListenerRemove) instead.

<br>

**Syntax:**

```gml
<dbentryref>.ListenerRemoveAll()
```</dbentryref>

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
listenerId1 = FirebaseRealTime().Path("players/hero").Listener();
listenerId2 = FirebaseRealTime().Path("players/knight").Listener();

// Some time later
FirebaseRealTime().ListenerRemoveAll()

```
  The code above creates two listeners (using the [Listener](#&lt;dbEntryRef&gt;_Listener) function) on different database entries (using the [Path](#&lt;dbEntryRef&gt;_Path) method) and after some time it removes them all.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Path">&lt;dbEntryRef&gt;.Path

  This method attaches a path reference to the current database&#39;s ***&lt;dbEntryRef&gt;** .* 

> **:information_source: NOTE**
>
> Paths are a representation of references in the database (i.e.: the path to get `&quot;Opera X YoYoGames&quot;` is `&quot;Testing/String&quot;`).

<br>

**Syntax:**

```gml
<dbentryref>.Path(path)
```</dbentryref>

|Argument|Description|
|----|----|
|path|The path reference to the database entry.|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
FirebaseRealTime().Path("Testing/String").Read();
```
  The code above first creates the reference to a database entry (`&quot;Testing/String&quot;`) and then reads that entry (using the [Read](#&lt;dbEntryRef&gt;_Read) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Child">&lt;dbEntryRef&gt;.Child

  This method appends the given relatives path to the current path of a Realtime Database ***&lt;<em><strong>dbEntryRef*** &gt;</strong></em> struct.

<br>

**Syntax:**

```gml
<dbentryref>.Child(path)
```</dbentryref>

|Argument|Description|
|----|----|
|path|Relative child path|

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
var parentNode = "characters/player";
var nodeRef = FirebaseRealTime().Path(parentNode).Child("heath");
```
  The code sample above will create a ***&lt;dbNodeRef&gt;*** to the `&quot;characters/player&quot;` path (using the [Path](#&lt;dbEntryRef&gt;_Path) method) and afterwards append the relative path `&quot;health&quot;` to it, meaning the resulting reference (`nodeRef`) now points to the `&quot;characters/player/health&quot;` path.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Parent">&lt;dbEntryRef&gt;.Parent

  This method goes up the hierarchy to the parent path of the current ***&lt;dbEntryRef&gt;*** struct.

<br>

**Syntax:**

```gml
<dbentryref>.Parent()
```</dbentryref>

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
var dbPath = "players/hero/name";
var dbEntryRef = FirebaseRealTime().Path(dbPath).Parent().Child("magic").Set(99);
```
  The code above creates a ***&lt;dbEntryRef&gt;*** to the `&quot;players/hero/name&quot;` path (using the [Path](#&lt;dbEntryRef&gt;_Path) function) and afterwards goes up to the parent path meaning the resulting reference (`dbEntryRef`) now points to the `&quot;players/hero&quot;` path. We then go into the child database entry (using the [Child](#&lt;dbEntryRef&gt;_Child) method) and finally set this new reference (`&quot;players/hero/magic&quot;`) to the value `99` (using the [Set](#&lt;dbEntryRef&gt;_Set) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Push">&lt;dbEntryRef&gt;.Push

  This method is useful for storing arrays inside the database. Database elements can be of type **string** , **real** or **struct** , meaning that arrays are not a valid type within a Firebase Realtime Database. This method attaches an auto-generated child location to the current database entry reference.
  In this image below we can see the auto-generated keys in &quot;Testing/List&quot;.

<br>

**Syntax:**

```gml
<dbentryref>.Push()
```</dbentryref>

<br>

**Returns:**

```gml
dbEntryRef Struct
```

<br>

**Example:**

```gml
var data = { health: 100, magic: 99 };
var jsonData = json_stringify(data);

FirebaseRealTime().Path("Enemies/List").Push().Set(jsonData);

```
  The code above first creates the reference to a database entry (`&quot;Enemies/List&quot;`, using the [Path](#&lt;dbEntryRef&gt;_Path) method) and then pushes a new auto-generated key into that reference (this is what emulates arrays/collections). Finally it sets that database entry with the previously created data (using the [Set](#&lt;dbEntryRef&gt;_Set) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Read">&lt;dbEntryRef&gt;.Read

  This method reads the current database reference and returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbentryref>.Read()
```</dbentryref>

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
|type|string|The string `"FirebaseRealTime_Read"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|real/string/struct|The value being read :eight_pointed_black_star: OPTIONAL|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseRealTime().Path("players/hero").Read()
```
  The code above first gets the reference to a database entry (`&quot;players/hero&quot;`, using the [Path](#&lt;dbEntryRef&gt;_Path) method) and then reads that entry. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRealTime_Read")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The entry data is: " + async_load[? "value"]);
    }
    else
    {
        var errorMessage = async_load[?"errorMessage"]
    }
}
```
  The code above matches the response against the correct event **type** , providing the document **data** if the task succeeded.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_Set">&lt;dbEntryRef&gt;.Set

  This method creates or overwrites a database entry value of type  **real** ,  **string** , or **struct** (arrays are not a valid type) and returns a listener ID to be used for tracking purposes.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

> **:information_source: TIP**
>
> **I** t&#39;s also possible to add a time-stamp value to the database entry if you set it to `{ .sv: &quot;timestamp&quot; }` (example below).

<br>

**Syntax:**

```gml
<dbreference>.Set(value)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|value|real/string/struct|The data to be set within the current database entry.|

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
|type|string|The string `"FirebaseRealTime_Set"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
// (1) Set value using a real
listenerId = FirebaseRealTime().Path("enemies/bat/health").Set(999);

// (2) Set value using a string
listenerId = FirebaseRealTime().Path("enemies/bat/name").Set("Monster");

// (3) Set value using a struct
var data = { health: 100, magic: 99 };
listenerId = FirebaseRealTime().Path("enemies/bat").Set(data);

// (4) Time stamps
var data = {};
data[$ ".sv"] = "timestamp";
listenerId = FirebaseRealTime().Path("enemies/bat/timestamp").Set(data);

```
  The code sample above provides three example for setting values in a database entry using a **real** , a **string** and a **struct** (a **timestamp** example is also provided). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseRealTime_Set")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(".Set() function call succeeded!");
    }
    else
    {
        var errorMessage = async_load[? "errorMessage"]
    }
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_LimitToFirst">&lt;dbEntryRef&gt;.LimitToFirst

  This function is a filter that should be used when preforming a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results stop after the first `amount` elements.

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only the first `5` results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByChild">&lt;dbEntryRef&gt;.OrderByChild

  This method should be used when performing a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](#&lt;dbEntryRef&gt;_Listener), and orders the returned results by a child field `path` so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the children `&quot;points&quot;`, returning only the last `5` results (using the [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_EqualTo">&lt;dbEntryRef&gt;.EqualTo

  This function is a filter that should be used when preforming a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results have a specific value.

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only values that are equal to `77`.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_StartAt">&lt;dbEntryRef&gt;.StartAt

  This function is a filter that should be used when preforming a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results start at a specific value.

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only those values that are above or equal to `10`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_EndAt">&lt;dbEntryRef&gt;.EndAt

  This function is a filter that should be used when preforming a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results stop at a specific value.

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only values below or equal to `99`.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_LimitToLast">&lt;dbEntryRef&gt;.LimitToLast

  This function is a filter that should be used when preforming a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating [Listener](#&lt;dbEntryRef&gt;_Listener) that is ordered in some way (see [OrderByChild](#&lt;dbEntryRef&gt;_OrderByChild), [OrderByKey](#&lt;dbEntryRef&gt;_OrderByKey) and [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue)). The filter assures that the returned results are the last `amount` of elements.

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;players/healthList&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordered by the value (using the [OrderByValue](#&lt;dbEntryRef&gt;_OrderByValue) method), returning only the last `5` results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByKey">&lt;dbEntryRef&gt;.OrderByKey

  This method should be used when performing a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](#&lt;dbEntryRef&gt;_Listener), and orders the returned results by key so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies/names&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordering the results by key and returning only the first `5` elements (using the [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) method).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbEntryRef&gt;_OrderByValue">&lt;dbEntryRef&gt;.OrderByValue

  This method should be used when performing a [Read](#&lt;dbEntryRef&gt;_Read) operation or creating a [Listener](#&lt;dbEntryRef&gt;_Listener), and orders the returned results by value so they can be then filtered using one of the filtering methods (see [StartAt](#&lt;dbEntryRef&gt;_StartAt), [EndAt](#&lt;dbEntryRef&gt;_EndAt), [EqualTo](#&lt;dbEntryRef&gt;_EqualTo), [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) and [LimitToLast](#&lt;dbEntryRef&gt;_LimitToLast)).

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
  The code above performs a read operation (using the [Read](#&lt;dbEntryRef&gt;_Read) method) on the database reference `&quot;enemies/names&quot;` (using the [Path](#&lt;dbEntryRef&gt;_Path) method) ordering the results by value and returning only the first `5` elements (using the [LimitToFirst](#&lt;dbEntryRef&gt;_LimitToFirst) method).


<br><br>

---