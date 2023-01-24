<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Callbacks_&amp;_Async_Events">Callbacks &amp; Async Events

There are two distinct ways of operating this API: either using `callback methods` or `Async Events`. You can choose your favourite flavour and even mix and match them.

<br>

## Callback Method

  Several functions in this library accept an optional **callback method** as an argument. If specified, it will be called when a response is received for the submitted request, and it will get two arguments: `_httpStatus` and `_result`, where `_httpStatus` is the status of the HTTP response and `_result` is a struct containing all information returned from the response.

```gml
gxc_profile_get_info( function(_status, _result)
{
    // 200 means the request was successful
    if (_status == 200) show_debug_message("The user's name is " + _result.data.username);
});
```
  The `_result` struct will contain the following variables:

* **data** : This will be a struct containing all the data received as part of the response to your request. Note that it will be equal to `pointer_null` if the request resulted in one or more errors.
* **errors** : This will be an array containing any errors that resulted in your request not being completed; for more information please see [Response Error Codes](Error_Codes).
* **success** : This will be `true` if your request was successful, and `false` if it failed.

<br>

## Async Social event

  You also have the option to use the [Async Social](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event instead of a callback method. To do so, you would simply not specify a callback argument in the function (or specify `undefined`) and then listen for a response in an Async Social event instead. (Note that if you do specify a valid callback method, then the Async Social event will **not** be fired.)
  The `_httpStatus` argument is available in the Async Social event as the `"httpStatus"` key inside the `async_load` map, and the contents of the `_result` struct (which you would get in the callback method) are instead available directly inside the `async_load` map (so `_result.data` becomes `async_load[? "data"]`). The `"success"` key will also be available in this map.
  You can check the return value of the original request call against the `"id"` key received in the Async Social event to confirm that the response is intended for a specific request:

```gml
// Create event
profile_request = gxc_profile_get_info();

// Async - Social event
if (async_load[? "id"] == profile_request && async_load[? "success"])
{
    var _data = async_load[? "data"]
    show_debug_message("The user's name is " + _data.username);
}

```
  It is recommended to use a callback method as the Async event approach is only provided for ease of use with Drag And Drop™.


<br><br>

---