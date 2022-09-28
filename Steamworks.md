<a id="top"></a>
<a id="top"></a>
<a id="top"></a>
<!--<div class="body-scroll" style="top: 150px;">-->

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_get_app_ownership_ticket_data

  Takes a buffer and fills it up with a reasonable &quot;future proof&quot; view of an app ownership ticket for a given app ID.

<br>

**Syntax:**

```gml
steam_get_app_ownership_ticket_data(buffer,app_id)
```

|Argument|Type|Description|
|----|----|----|
|buffer|real|The query handle to use.|
|app_id|int64|is the Steam App ID to retrieve ownership data for. If not specified|

<br>

**Returns:**

```gml
Bool
```

<br>

**Example:**

```gml

```
  The above code will 

  <!-- KEYWORDS
steam_stats_ready
-->
  <!-- TAGS
steam_stats_ready
-->

<br><br>

---
  <!--<div class="body-scroll" style="top: 150px;">-->

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_user_request_encrypted_app_ticket

  Requests an application ticket encrypted with the secret &quot;encrypted app ticket key&quot;.<br>
      The encryption key can be obtained from the [Encrypted App Ticket Key](https://partner.steamgames.com/apps/sdkauth/) page on the App Admin for your app.
  This function is async.<br>
    Once ready, it will dispatch the following Async - Steam event:

* <tt>&quot;event_type&quot;</tt>: will be <tt>&quot;user_encrypted_app_ticket_response_received&quot;</tt>.
* <tt>&quot;success&quot;</tt>: will be <tt>true</tt> or <tt>false</tt> depending on whether the operation succeeded.
* <tt>&quot;result&quot;</tt>: will hold the extended EResult ID if you need that.
* <tt>&quot;ticket_data&quot;</tt>: will hold base64 of returned binary data.<br>
      You&#39;ll probably want to <tt>buffer_base64_decode</tt> it.

<br>

**Syntax:**

```gml
steam_user_request_encrypted_app_ticket(key);
```

|Argument|Type|Description|
|----|----|----|
|key|String|Encripted key|

<br>

**Returns:**

```gml
Bool
```

<br>

**Example:**

```gml
steam_user_request_encrypted_app_ticket("YOUR_KEY");
```

  <!-- KEYWORDS
steam_stats_ready
-->
  <!-- TAGS
steam_stats_ready
-->

<br><br>

---