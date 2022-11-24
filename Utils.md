<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Utils">Utils

  This is a module for managing various aspects of the framework (ie.: overlay, images, services...).

## Functions

  The following functions are provided to interact with this module:

* [GOG_Utils_DisableOverlayPopups](#GOG_Utils_DisableOverlayPopups)
* [GOG_Utils_GetGogServicesConnectionState](#GOG_Utils_GetGogServicesConnectionState)
* [GOG_Utils_GetImageRGBA](#GOG_Utils_GetImageRGBA)
* [GOG_Utils_GetImageSize](#GOG_Utils_GetImageSize)
* [GOG_Utils_GetOverlayState](#GOG_Utils_GetOverlayState)
* [GOG_Utils_IsOverlayVisible](#GOG_Utils_IsOverlayVisible)
* [GOG_Utils_ShowOverlayWithWebPage](# GOG_Utils_ShowOverlayWithWebPage)

## Constants

  This module exposes the following constants:

* [OverlayState](#OverlayState)
* [ServicesConnectionState](#ServicesConnectionState)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_DisableOverlayPopups">GOG_Utils_DisableOverlayPopups

  Disable overlay pop-up notifications.
  Hides overlay pop-up notifications based on the group specified below:

* `"chat_message"` - New chat messages received.
* `"friend_invitation"` - Friend request received, new user added to the friend list.
* `"game_invitation"` - Game invitation sent or received.

> **:information_source: NOTE**
>
> For this call to work, the overlay needs to be initialized first. To check whether the overlay is initialized successfully, call [GOG_Utils_GetOverlayState](#GOG_Utils_GetOverlayState).

<br>

**Syntax:**

```gml
GOG_Utils_DisableOverlayPopups(popupGroup)
```

|Argument|Type|Description|
|----|----|----|
|popupGroup|string|The name of the notification pop-up group.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Utils_DisableOverlayPopups("chat_message")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_GetGogServicesConnectionState">GOG_Utils_GetGogServicesConnectionState

  Return current state of the connection to GOG services, see [ServicesConnectionState](#ServicesConnectionState).

<br>

**Syntax:**

```gml
GOG_Utils_GetGogServicesConnectionState()
```

<br>

**Returns:**

```gml
real (ServicesConnectionState)
```

<br>

**Example:**

```gml
GOG_Utils_GetGogServicesConnectionState()
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_GetImageRGBA">GOG_Utils_GetImageRGBA

  Reads the image of a specified ID, into a buffer.

> **:information_source: NOTE**
>
> The size of the output buffer will be 4 * height * width (see function [GOG_Utils_GetImageSize](#GOG_Utils_GetImageSize)).

> <span class="warning">WARNING This function creates a new buffer everytime it is called you need to ensure you correctly delete the buffer when you don&#39;t need it anymore using the [buffer_delete](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_delete.htm) function. Failing to do so will result in memory leaks.

<br>

**Syntax:**

```gml
GOG_Utils_GetImageRGBA(imageID)
```

|Argument|Type|Description|
|----|----|----|
|imageID|real|The ID of the image.|

<br>

**Returns:**

```gml
Id.Buffer
```

<br>

**Example:**

```gml
var buff = GOG_Utils_GetImageRGBA(imageID)

var size = buffer_get_size(buff)
var L = sqrt(size/4)

surf = surface_create(L,L)
buffer_set_surface(buff,surf,0)

buffer_delete(buff)

```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_GetImageSize">GOG_Utils_GetImageSize

  Reads width and height of the image of a specified ID.

<br>

**Syntax:**

```gml
GOG_Utils_GetImageSize(imageID)
```

|Argument|Type|Description|
|----|----|----|
|imageID|real|The ID of the image.|

<br>

**Returns:**

```gml
struct
```

|Struct Member|Type|Description|
|----|----|----|
|width|real|The width of the image.|
|height|real|The height of the image.|

<br>

**Example:**

```gml
var struct = GOG_Utils_GetImageSize(imageID)
var width = struct.width
var height = struct.height
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_GetOverlayState">GOG_Utils_GetOverlayState

  Return current state of the overlay.

<br>

**Syntax:**

```gml
GOG_Utils_GetOverlayState()
```

<br>

**Returns:**

```gml
real (OverlayState)
```

<br>

**Example:**

```gml
if(GOG_Utils_GetOverlayState() == GOG_OVERLAY_STATE_INITIALIZED)
{
   //Overlay initialized, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GOG_Utils_IsOverlayVisible">GOG_Utils_IsOverlayVisible

  Return current visibility of the overlay.

<br>

**Syntax:**

```gml
GOG_Utils_IsOverlayVisible()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if(GOG_Utils_IsOverlayVisible())
{
   //Overlay visible, do something
}
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name=" GOG_Utils_ShowOverlayWithWebPage"> GOG_Utils_ShowOverlayWithWebPage

  Shows web page in the overlay.

<br>

**Syntax:**

```gml
GOG_Utils_ShowOverlayWithWebPage(url)
```

|Argument|Type|Description|
|----|----|----|
|url|string|The URL address of a specified web page with the limit of 2047 bytes.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Example:**

```gml
GOG_Utils_ShowOverlayWithWebPage("https://gamemaker.io")
```
  The code above provides a simple usage example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="OverlayState">OverlayState

  These constants represent the currect overlay state, and are used with the following function calls:

* [GOG_Utils_GetOverlayState](#GOG_Utils_GetOverlayState)

|Overlay State Constant|Description|
|----|----|
|`GOG_OVERLAY_STATE_UNDEFINED`|Overlay state is undefined.|
|`GOG_OVERLAY_STATE_NOT_SUPPORTED`|Overlay is not supported.|
|`GOG_OVERLAY_STATE_DISABLED`|Overlay is disabled by the user in the Galaxy Client.|
|`GOG_OVERLAY_STATE_FAILED_TO_INITIALIZE`|Galaxy Client failed to initialize the overlay or inject it into the game.|
|`GOG_OVERLAY_STATE_INITIALIZED`|Overlay has been successfully injected into the game.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="ServicesConnectionState">ServicesConnectionState

  These constants represent the current state of the services connection, are used with the following function calls:

* [GOG_Utils_GetGogServicesConnectionState](#GOG_Utils_GetGogServicesConnectionState)

|Avatar Type Constant|Description|
|----|----|
|`GOG_SERVICES_CONNECTION_STATE_UNDEFINED`|Connection state is undefined.|
|`GOG_SERVICES_CONNECTION_STATE_CONNECTED`|Connection to the GOG services has been established.|
|`GOG_SERVICES_CONNECTION_STATE_DISCONNECTED`|Connection to the GOG services has been lost.|
|`GOG_SERVICES_CONNECTION_STATE_AUTH_LOST`|Connection to the GOG services has been lost due to lose of peer authentication.|


<br><br>

---