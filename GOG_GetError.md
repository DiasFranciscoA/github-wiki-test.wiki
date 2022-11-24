<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_GetError">GOG_GetError

  Retrieves error connected with the last API call on the local thread.

> **:information_source: NOTE**
>
> If there was no error the return struct will be empty.

<br>

**Syntax:**

```gml
GOG_GetError();
```

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|Type|real|The type of the error.|
|Msg|string|The error message.|
|Name|string|The name of the error.|

<br>

**Example:**

```gml
var error = GOG_GetError();
if (variable_struct_names_count(error) != 0)
{
    var type = error.Type;
    var message = error.Msg;
    var name = error.Name;
}
```
  The code above provides a simple usage example.


<br><br>

---