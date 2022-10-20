<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# WebView_Create

  Creates a WebView with assigned url.

<br>

**Syntax:**

```gml
WebView_Create(url);
```

|Argument|Type|Description|
|----|----|----|
|url|string|The URL that the web view will open|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"onCloseWindow"`|

<br>

**Example:**

```gml
WebView_Create("https://www.yoyogames.com/")
```
  The code sample above will create a new webview (with the specified url). This view can be destroyed at any time using the function [WebView_Destroy](#WebView_Destroy) triggering a callback that can be called inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[?"type"] == "WebView")
switch(async_load[?"event"])
{
    case "onCloseWindow":
        show_debug_message("[WebView] This webview is was closed!")
        break
}
```
  The code above matches the response against the correct event **type** and logs it to the console.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# WebView_Destroy

  Destroys a previously created WebView.

> **:information_source: NOTE**
>
> If there is no created WebView nothing will happen.

<br>

**Syntax:**

```gml
WebView_Destroy();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
WebView_Create();

// Later in the code

WebView_Button_Destroy();
WebView_Destroy();

```
  The code above provides a sample of a WebView being created (using [WebView_Create,](#WebView_Create) there&#39;s a full sample on that function&#39;s reference) and later in the code being destroyed.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# WebView_Button_Add

  Attaches a button to the WebView. When the button is pressed an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event is triggered.

> **:information_source: NOTE**
>
> If this function is called before the WebView is created, the called is ignored.

<br>

**Syntax:**

```gml
WebView_Button_Add(path);
```

|Argument|Type|Description|
|----|----|----|
|path|string|The path to the image to be used as button.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"onButtonPressed"`|

<br>

**Example:**

```gml
WebView_Create("https://www.yoyogames.com/")
WebView_Button_Add("WebView/img_close.png")
```
  The code sample above creates a WebView and attaches a button to it, after this we can catch the click of the button inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[?"type"] == "WebView")
switch(async_load[?"event"])
{
    case "onButtonPressed":
        WebView_Button_Destroy()
        WebView_Destroy()
    break
}
```
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# WebView_Button_Destroy

  Destroys the button from the WebView.

> **:warning: WARNING**
>
> Always make sure to destroy the button before destroying the WebView.

<br>

**Syntax:**

```gml
WebView_Button_Destroy();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
WebView_Create();

// Later in the code

WebView_Button_Destroy();
WebView_Destroy();

```
  The code above provides a sample of a WebView being created (using [WebView_Create,](#WebView_Create) there&#39;s a full sample on that function&#39;s reference) and later in the code being destroyed (using the function [WebView_Destroy](#WebView_Destroy)). Note that the button should always be destroyed before the WebView does.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# WebView_Button_SetAlpha

  Sets alpha value of the button attached to the WebView. This should be a value ranging from 0 to 1, where 0 means hidden and 1 means fully visible.

<br>

**Syntax:**

```gml
WebView_Button_SetAlpha(alpha);
```

|Argument|Type|Description|
|----|----|----|
|alpha|real|Value from 0-1|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
WebView_Create("https://www.yoyogames.com/");
WebView_Button_Add("WebView/img_close.png");
WebView_Button_SetAlpha(0.5);
```
  The code above will create a WebView attach it a button and make sure that the button is semi-transparent.


<br><br>

---