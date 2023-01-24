<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Response_Error_Codes">Response Error Codes

  You may get one or more errors as part of your response for your Async request, for example after calling `[gxc_challenge_submit_score()](Challenges#gxc_challenge_submit_score)` or another similar function. You will receive an array with any errors that occurred, provided as part of the &quot;data&quot; object; so for callback methods, it will be available as `_result.data.errors` (where `_result` is the second argument of your method) and for Async Social events, it will be available as `async_load[? "data"].errors`. For more information on callback methods and Async Social events, please see [Callbacks &amp; Async Events](#Callbacks_&amp;_Async_Events).
  The `errors` array may contain one or more structs, each containing just one variable: `code`. This `code` variable will be equal to a `gxc_error_*` constant which indicate the errors that resulted in your request not being completed. The `code` variable in an error struct will be equal to any one of the following constants:

|Constant|Description|
|----|----|
|`gxc_error_game_not_found`|The given game ID was invalid|
|`gxc_error_challenge_not_found`|The given challenge ID was invalid|
|`gxc_error_track_not_found`|The given track ID was invalid|
|`gxc_error_challenge_not_active`|The challenge is not active (it either has not started yet, or is already over)|
|`gxc_error_challenge_not_published`|The challenge has not been published on the selected track|
|`gxc_error_invalid_hash`|The given hash is incorrect|
|`gxc_error_negative_score`|The provided score is negative, which is not allowed|
|`gxc_error_sign_in_required`|Signing into GXC is required for this request|
|`gxc_error_page_invalid`|The provided page number is invalid|
|`gxc_error_page_less_than_0`|The provided page number is less than 0|
|`gxc_error_page_size_invalid`|The provided page size is invalid|
|`gxc_error_page_size_less_than_1`|The provided page size is less than 1 (as an empty page is not possible)|
|`gxc_error_page_size_too_high`|The provided page size is too high|

  This means that the `errors` structure will be laid out as shown below, in case of two errors:

```gml
errors:
[
    {
        code: gxc_error_game_not_found
    },
    {
        code: gxc_error_track_not_found
    }
]
```


<br><br>

---