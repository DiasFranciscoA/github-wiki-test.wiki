<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Child">&lt;dbReference&gt;.Child

  The method appends the given relative path to the current path of a ***&lt;dbReference&gt;*** struct.

<br>

**Syntax:**

```gml
<dbreference>.Child(path)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|path|string|The relative child path.|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
var rootPath = "database";
var dbReference = FirebaseFirestore(rootPath).Child("players/hero");
```
  The code sample above will create a ***&lt;dbReference&gt;*** to the `&quot;database&quot;` path and afterwards appends the relative path `&quot;player/hero&quot;` to it, meaning the resulting reference (`dbReference`) now points to the `&quot;database/player/hero&quot;` path.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Delete">&lt;dbReference&gt;.Delete

  This method deletes the current document reference and returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

> **:warning: IMPORTANT**
>
> This function will only work on ***dbDocuments*** ; if you pass in a ***dbCollection*** it won&#39;t be deleted.

<br>

**Syntax:**

```gml
<dbreference>.Delete()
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
|type|string|The string `"FirebaseFirestore_Document_Delete"`|
|listener|real|The asynchronous listener ID.|
|path|bool|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/oldDoc").Delete()
```
  In the code above we first get the reference to a database path (`&quot;myCollection/oldDoc&quot;`) and then delete that entry. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Delete")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Document was deleted successfully.");
    }
    else
    {
        var errorMessage = async_load[?"errorMessage"]
    }
}
```
  The code above matches the response against the correct event **type** , providing a success message if **status** is valid.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseFirestore">FirebaseFirestore

  This function is the entry point for database interactions using the Firebase Firestore extension.  It returns a ***&lt;dbReference&gt;*** that can further be modified and configured using chained methods.

> **:information_source: NOTE**
>
> Firebase Firestore implements a fluent-API meaning almost all functions return **self** allowing them to be chained and for you to build complex database interactions while keeping the code clean and easy to follow. Entries in the database are structs and are referred as ** *&lt;<em><strong>dbReference*** &gt;</em></strong> in this documentation (they can be either a ***&lt;dbDocument&gt;*** or a ***&lt;dbCollection&gt;*** depending on the path ** ). These, under the hood, are structs that point to a specific path in the database (they are NOT the actual entry).

<br>

**Syntax:**

```gml
FirebaseFirestore(path)
```

|Argument|Type|Description|
|----|----|----|
|path|string|The path reference to document or collection :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
var data = { name: "Hero", level: 99 };
var json = json_stringify(data);

FirebaseFirestore("playersCollection/heroDocument").Set(json);

```
  The code sample above will create a data structure (`data`) that will be stored inside the database. This data needs to be converted to string using the [json_stringify](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function. Afterwards it creates a ***&lt;dbReference&gt;*** to the path `&quot;playersCollection/heroDocument&quot;` and calls the [Set](#&lt;dbReference&gt;_Set) method on it (setting the database path to the specified value).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Listener">&lt;dbReference&gt;.Listener

  The method listens for changes to a given document in the database. If you need to stop listening to changes you can use [ListenerRemove](#&lt;dbReference&gt;_ListenerRemove) for a specific database reference or [ListenerRemoveAll](#&lt;dbReference&gt;_ListenerRemoveAll) to remove all listeners.
  This is an asynchronous function that will trigger the **Async Social** event each time there is a change to the document.

> **:warning: IMPORTANT**
>
> When you no longer need to listen to changes make sure to remove the listeners; not doing so can lead to memory leaks.

<br>

**Syntax:**

```gml
<dbreference>.Listener()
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
|type|string|The string `"FirebaseFirestore_Document_Listener"` or `"FirebaseFirestore_Collection_Listener"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A JSON formatted string of either a **struct** (document) or **array** (collection)|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/newDoc").Listener();
```
  The code above starts listening for updates on the document (`&quot;myCollection/newDoc&quot;`). If this reference gets updated, set or deleted an Async event will be triggered. The function call will return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Listener")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Changes were made to this document");
    }
    else
    {
        var errorMessage = async_load[? "errorMessage"]
    }
}
```
  The code above matches the response against the correct event **type** and logs when changes are made to the database reference being listened to.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_ListenerRemove">&lt;dbReference&gt;.ListenerRemove

  This function removes a previously created listener (that was created using the function [Listener](#&lt;dbReference&gt;_Listener)).

> **:information_source: TIP**
>
> If you wish to remove all created listeners use the function [ListenerRemoveAll](#&lt;dbReference&gt;_ListenerRemoveAll) instead.

<br>

**Syntax:**

```gml
.ListenerRemove(listenerId)
```

|Argument|Type|Description|
|----|----|----|
|listenerId|real|The listener ID to be removed.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/myDoc").Listener()

// Some time later

FirebaseFirestore().ListenerRemove(listenerId)

```
  The code sample above starts by creating a listener to a database reference path (using the [Listener](#&lt;dbReference&gt;_Listener) function) which returns a listener ID (`listenerId`); at a later stage it removes that listener.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_ListenerRemoveAll">&lt;dbReference&gt;.ListenerRemoveAll

  This function removes all previously created listeners (that were created using the function [Listener](#&lt;dbReference&gt;_Listener)).

> **:information_source: TIP**
>
> If you wish to remove a specific listener use the function [ListenerRemove](#&lt;dbReference&gt;_ListenerRemove) instead.

<br>

**Syntax:**

```gml
<dbreference>.ListenerRemoveAll()
```</dbreference>

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
listenerId1 = FirebaseFirestore("myCollection/myDoc").Listener()
listenerId2 = FirebaseFirestore("myCollection/otherDoc").Listener()
listenerId3 = FirebaseFirestore("myCollection").Listener()

// Some time later
FirebaseFirestore().ListenerRemoveAll()

```
  The code above creates three listeners (using the [Listener](#&lt;dbReference&gt;_Listener) function) and after some time it removes them all.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Parent">&lt;dbReference&gt;.Parent

  This method goes up the hierarchy to the parent path of the current ***&lt;dbReference&gt;*** struct.

<br>

**Syntax:**

```gml
<dbreference>.Parent()
```</dbreference>

<br>

**Returns:**

```gml
dbReference Struct
```

<br>

**Example:**

```gml
var dbPath = "database/player/hero";
var dbReference = FirebaseFirestore(dbPath).Parent();
```
  The code above creates a ***&lt;dbReference&gt;*** to the `&quot;database/player/hero&quot;` path and afterwards goes up to the parent path meaning the resulting reference (`dbReference`) now points to the `&quot;database/player&quot;` path.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="&lt;dbReference&gt;_Read">&lt;dbReference&gt;.Read

  This method reads the current database reference and returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbreference>.Read()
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
|type|string|The string `"FirebaseFirestore_Document_Read"` or `"FirebaseFirestore_Collection_Read"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A JSON formatted string of either a **struct** (document) or **array** (collection)|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseFirestore("myCollection/myDoc").Read()
```
  The code above first gets the reference to a database document (`&quot;myCollection/oldDoc&quot;`) and then reads that entry. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Read")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Document data is: " + async_load[? "value"]);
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

# <a name="&lt;dbReference&gt;_Set">&lt;dbReference&gt;.Set

  This method creates or overwrites a document on the database. If ***&lt;dbReference&gt;*** is a collections then a document will be automatically created with an auto-generated name. If you wish to update an existing document instead of replacing it use [Update](#&lt;dbReference&gt;_Update) instead. This function returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
<dbreference>.Set(json)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|json|string|A JSON formatted string to fill the document with.|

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
|type|string|The string `"FirebaseFirestore_Document_Set"` or `"FirebaseFirestore_Collection_Add"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
var json = json_stringify({ name: "Hero", level: 100 });
listenerId = FirebaseFirestore("myCollection/newDoc").Set(json);
```
  The code above creates a JSON formatted string of a struct (using the [json_stringify](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function) and then sets the database document (`&quot;myCollection/newDoc&quot;`) to the new string. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Set")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Set() function call succeeded!");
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

# <a name="&lt;dbReference&gt;_Update">&lt;dbReference&gt;.Update

  This method updates the given document on the database, without deleting any omitted keys. This function returns a listener identifier.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

> **:information_source: NOTE**
>
> This function will only work on ***dbDocuments*** ; if you pass in a ***dbCollection*** it won&#39;t be updated.

<br>

**Syntax:**

```gml
<dbreference>.Update(json)
```</dbreference>

|Argument|Type|Description|
|----|----|----|
|json|string|A JSON formatted string to update the document with.|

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
|type|string|The string `"FirebaseFirestore_Document_Update"`|
|listener|real|The asynchronous listener ID.|
|path|string|The path of the database reference.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
var json = json_stringify({ level: 200 });
listenerId = FirebaseFirestore("myCollection/newDoc").Update(json);
```
  The code above creates a JSON formatted string of a struct (using the [json_stringify](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm) function) and then updates the document (`&quot;myCollection/newDoc&quot;`) with the new key/value pairs (omitted keys will not be deleted). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseFirestore_Document_Update")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(".Update() function call succeeded!");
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