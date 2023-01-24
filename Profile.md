<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Profile">Profile

## Overview

  This module aims to provide functionality to interact with user data. 

## Functions

  The following functions are given for working with profiles:

* [gxc_profile_get_info](#gxc_profile_get_info)

## Structs

  The following structs are provided to work with profiles:

* [Player](#Player)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="gxc_profile_get_info">gxc_profile_get_info

## Overview

  This function is used to retrieve information about the current user&#39;s profile. You can specify an optional callback method which is called when a response arrives from the server. As explained on the [Callbacks](Callbacks) page, if you don&#39;t specify this argument, an Async Social event will be triggered when a response is received.

> **NOTE** : The data retrieved using this function is more readily available in the URL parameters, which can be retrieved using `[gxc_get_query_param()](General#gxc_get_query_param)`. (Note that URL parameters only work when the game is being played on GXC and not locally.)

  The function will always return a request ID, which can be used to identify the request in an Async Social event if a callback method is not specified.

## Callback Arguments

  The callback method will receive two arguments: `_httpStatus` and `_result`, where the former is the status code for the HTTP response and the latter is a struct containing all returned data. This `_result` struct (or the `async_load` map in the Async Social event if a callback is not specified) will contain the following keys:

|Key|Type|Value|
|----|----|----|
| **data** |Struct.[Player](#Player)|A struct containing information about the current user (see [Player](#Player))|
| **errors** |Array<[Response Error Codes](#Response_Error_Codes)>|An array containing the errors that occurred for this request (see [Response Error Codes](#Response_Error_Codes))|

<br>

**Syntax:**

```gml
gxc_profile_get_info([callback]);
```

|Argument|Type|Description|
|----|----|----|
|callback|Function|A callback method which is called when an HTTP response is received :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
Real (HTTP Request ID)
```

<br>

**Example:**

```gml
gxc_profile_get_info( function(_status, _result)
{
    if (_status == 200)
    {
        username = _result.data.username;

        var _avatar_url = _result.data.avatarUrl;

        user_sprite = sprite_add(_avatar_url, 0, 0, 0, 0, 0);
    }
});

```
  The above code sends a request for the user&#39;s profile data, and in the callback function retrieves the username and the avatar URL. It then uses `sprite_add()` to download the avatar image through the given URL and stores its new ID in a variable.
  Note that the status code is being checked against `200` as that indicates that the request was successful.

> **NOTE** : Due to CORS, you will not be able to load the avatar image when the game is running locally. For it to work you are required to have uploaded your game to GXC and run it from there.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Player">Player

  The Player struct is returned by all the function that query scores or profile data from the server as shown on the list below,

* [gxc_challenge_get_global_scores](Challenges#gxc_challenge_get_global_scores)
* [gxc_challenge_get_user_scores](Challenges#gxc_challenge_get_user_scores)

  The struct will contain the following keys:

|Key|Type|Value|
|----|----|----|
| **username** |String|The username of the current user|
| **userId** |String|The ID of the current user|
| **avatarUrl** |String|A URL to the current user's avatar image (can be used with [sprite_add()](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) to be displayed in-game)|


<br><br>

---