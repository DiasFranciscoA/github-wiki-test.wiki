<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Apps">Apps

  This a module that manages application activities.

## Functions

  The following functions are provided to interact with this module:

* [GOG_Apps_GetCurrentGameLanguage](#GOG_Apps_GetCurrentGameLanguage)
* [GOG_Apps_IsDlcInstalled](#GOG_Apps_IsDlcInstalled)

  <dl>
  </dl>

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Apps_GetCurrentGameLanguage">GOG_Apps_GetCurrentGameLanguage

  Returns current game language for given product ID.

<br>

**Syntax:**

```gml
GOG_Apps_GetCurrentGameLanguage(productID)
```

|Argument|Type|Description|
|----|----|----|
|productID|int64|The ID of the game or DLC to check.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var language = GOG_Apps_GetCurrentGameLanguage(productID)
```
  The code sample above will return the current game language for the provided product identifier.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Apps_IsDlcInstalled">GOG_Apps_IsDlcInstalled

  Checks if specified DLC is installed.

<br>

**Syntax:**

```gml
GOG_Apps_IsDlcInstalled(productID)
```

|Argument|Type|Description|
|----|----|----|
|productID|int64|The ID of the DLC to check.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Apps_IsDlcInstalled(productID))
{
   //Do something with this DLC
}
```
  The code sample above will check if a given DLC is installed, the developer can then decide what should be done if it is.


<br><br>

---