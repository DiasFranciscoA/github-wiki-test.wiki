<a id="top"></a>
<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_add_distance_filter

  Restricts results by region and sorts them based on geographical proximity.

<br>

**Syntax:**

```gml
steam_lobby_list_add_distance_filter(mode);
```

|Argument|Type|Description|
|----|----|----|
|mode|[LobbyFilterDistanceMode](../wiki/../wiki/Constants#LobbyFilterDistanceMode)|Distance filter to be applied|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq)
steam_lobby_list_request();
```
  The code above will apply some filters to be lobby list request before requesting the results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_add_near_filter

  Sorts the results based on how close their field&#39;s (<tt>key</tt>)&#39;s value is to the provided one.

> **:information_source: NOTE**
>
> If multiple near-filters are specified, the earlier-set ones take precedence.

<br>

**Syntax:**

```gml
steam_lobby_list_add_near_filter(key, value);
```

|Argument|Type|Description|
|----|----|----|
|key|string|The filter key name to match.|
|value|real|The value that lobbies will be sorted on.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq)
steam_lobby_list_request();
```
  The code above will apply some filters to be lobby list request before requesting the results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_add_numerical_filter

  Sets up a numeric filter for the next lobby list request. That is, lobbies not matching the condition will be excluded from results.

> **:information_source: NOTE**
>
> Lobbies without the given field (<tt>key</tt>) will be excluded.

<br>

**Syntax:**

```gml
steam_lobby_list_add_numerical_filter(key, value, comparison_type)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The filter key name to match|
|value|real|The number to compare.|
|comparison_type|[LobbyFilterComparisonType](../wiki/../wiki/Constants#LobbyFilterComparisonType)|The type of comparison to make.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq)
steam_lobby_list_request();
```
  The code above will apply some filters to be lobby list request before requesting the results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_add_string_filter

  Sets up a string filter for the next lobby list request. That is, lobbies not matching the condition will be excluded from results.

> **:information_source: NOTE**
>
> Lobbies without the given field (<tt>key</tt>) will be assumed to have it as `&quot;&quot;`.

<br>

**Syntax:**

```gml
steam_lobby_list_add_string_filter(key, value, comparison_type)
```

|Argument|Type|Description|
|----|----|----|
|key|string|The filter key name to match|
|value|string|The string to compare|
|comparison_type|[LobbyFilterComparisonType](../wiki/../wiki/Constants#LobbyFilterComparisonType)|The type of comparison to make (strings only accepts equal or not equal comparison)|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq)
steam_lobby_list_request();
```
  The code above will apply some filters to be lobby list request before requesting the results.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_count

  Return count of lobbies, after a successful call to [steam_lobby_list_request](#steam_lobby_list_request).

<br>

**Syntax:**

```gml
steam_lobby_list_get_count();
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var a = 0 ; a < steam_lobby_list_get_count() ; a++)
{
    ins = instance_create_depth(600,200+90*a,0,Obj_Steam_Networking_List_Slot);
    ins.index = a
    ins.lobby_id = steam_lobby_list_get_lobby_id(a)
    ins.creator = steam_lobby_list_get_data(a, "Creator")
}
```
  After a successful [steam_lobby_list_request](#steam_lobby_list_request) this function will return the number of results in the lobby query.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_data

  Gets the metadata associated with the specified key from the specified lobby.

> **:information_source: NOTE**
>
> The argument `lobby_index` is not a lobby id but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

```gml
steam_lobby_list_get_data(lobby_index, key);
```

|Argument|Type|Description|
|----|----|----|
|lobby_index|real|The lobby list index from the queried result.|
|key|string|The key to get the value of.|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
for(var a = 0 ; a < steam_lobby_list_get_count() ; a++)
{
    ins = instance_create_depth(600,200+90*a,0,Obj_Steam_Networking_List_Slot);
    ins.index = a
    ins.lobby_id = steam_lobby_list_get_lobby_id(a)
    ins.creator = steam_lobby_list_get_data(a, "Creator")
}
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_lobby_id

  Gets the lobby id associated to the index.

> **:information_source: NOTE**
>
> The argument `lobby_index` is not a lobby id but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

```gml
steam_lobby_list_get_lobby_id(lobby_index);
```

|Argument|Type|Description|
|----|----|----|
|lobby_index|real|The lobby index in the current lobby list|

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
for(var a = 0; a < steam_lobby_list_get_count(); a++)
{
    ins = instance_create_depth(600, 200+90*a, 0, Obj_Steam_Networking_List_Slot);
    ins.index = a;
    ins.lobby_id = steam_lobby_list_get_lobby_id(a);
    ins.creator = steam_lobby_list_get_data(a, "Creator");
}
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_lobby_member_count

  Gets the number of users in a lobby.****

> **:information_source: NOTE**
>
> The argument `lobby_index` is not a lobby id but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

```gml
steam_lobby_list_get_lobby_member_count(lobby_index);
```

|Argument|Type|Description|
|----|----|----|
|lobby_index|real|The lobby ID of the lobby to get the number of members of.|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
steam_lobby_list_get_lobby_member_count(steam_lobby_get_lobby_id());
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_lobby_member_id

  Gets the Steam ID of the lobby member at the given index.

> **:information_source: NOTE**
>
> The argument `lobby_index` is not a lobby id but instead the index representation of the lobby (ranging from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](#steam_lobby_list_request) async event is triggered. By the same logic the `member_index` is also not the user id but the indexed representation of the user within the lobby (this value ranges from 0 to [steam_lobby_list_get_lobby_member_count](#steam_lobby_list_get_lobby_member_count)).

<br>

**Syntax:**

```gml
steam_lobby_list_get_lobby_member_id(lobby_index, member_index);
```

|Argument|Type|Description|
|----|----|----|
|lobby_index|real|This MUST be an index ranging from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)|
|member_index|real|This MUST be an index ranging from 0 to [steam_lobby_list_get_lobby_member_count](#steam_lobby_list_get_lobby_member_count) of the lobby index|

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
var count = steam_lobby_list_get_lobby_member_count(steam_lobby_get_lobby_id())
for(var i = 0 ; i < count ; i++)
{
     var member = steam_lobby_list_get_lobby_member_id(i)
     //do something with the member id
}
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_get_lobby_owner_id

  Returns the current lobby owner.

> **:information_source: NOTE**
>
> The argument `lobby_index` is not a lobby id but instead the position of the lobby (from 0 to [steam_lobby_list_get_count](#steam_lobby_list_get_count)) on the query array after a [steam_lobby_list_request](#steam_lobby_list_request) async event is triggered.

<br>

**Syntax:**

```gml
steam_lobby_list_get_lobby_owner_id(index);
```

|Argument|Type|Description|
|----|----|----|
|index|real|The lobby index from the lobby list request result|

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
steam_lobby_list_get_lobby_owner_id(steam_lobby_get_lobby_id());
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_is_loading

  Returns whether a lobby list request is currently underway.

<br>

**Syntax:**

```gml
steam_lobby_list_is_loading();
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_list_request();

// Later in code

if (steam_lobby_list_is_loading)
    show_message("Loading");

```
  The above will code will check to see if the lobby list request is still loading or has finished.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_join

  Starts joining a lobby with the given ID.
  This is an asynchronous function that will trigger the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

<br>

**Syntax:**

```gml
steam_lobby_list_join(index);
```

|Argument|Description|
|----|----|
|index|Position of the lobby in the list|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_joined"`|
|lobby_id|int64|The lobby unique identifier|
|success|bool|Whether or not the task was successful|
|result|real|The code of the result|

<br>

**Example:**

```gml
steam_lobby_list_join(0)
```
  The code sample above can be used to join a lobby with the given index after a [steam_lobby_list_request](#steam_lobby_list_request) as been preformed.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_list_request

  Starts loading the list of lobbies matching the current filters.
  This is an asynchronous function that will trigger the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

> **:information_source: NOTE**
>
> Filters are reset afterwards and have to be set again for subsequent request(s).

> **:information_source: NOTE**
>
> Existing results are kept up until the event is dispatched.

<br>

**Syntax:**

```gml
steam_lobby_list_request()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_list"`|
|lobby_count|int64|The number of lobbies in retrieved (same as [steam_lobby_list_get_count](#steam_lobby_list_get_count))|
|success|bool|Whether or not the task was successful|
|result|real|The code of the result|

<br>

**Example:**

```gml
steam_lobby_list_add_distance_filter(steam_lobby_list_distance_filter_far);
steam_lobby_list_add_near_filter("myNearFilter", 77);
steam_lobby_list_add_numerical_filter("level", 10, steam_lobby_list_filter_gt);
steam_lobby_list_add_string_filter("Stage","BattleZone", steam_lobby_list_filter_eq)
steam_lobby_list_request();
```
  In this extended example we will request the lobby list that matches the requested filter criteria and parse its results in the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm). to start with we need to request the lobbies with the code above. And afterwards proceed to catch the results **after/during** the corresponding asynchronous event:

```gml
var type = ds_map_find_value(async_load, "event_type");
if (type == "lobby_list")
{
    var lb_count = steam_lobby_list_get_count();
    for (var i = 0; i < lb_count; i++)
    {
        var lb_ID = steam_lobby_list_get_lobby_id(i);
        var lb_owner = steam_lobby_list_get_lobby_owner_id(i);
        var lb_members_count = steam_lobby_list_get_lobby_member_count(i);
        for (var j = 0; j < lb_members_count; j++)
        {
            var lb_member_ID = steam_lobby_list_get_lobby_member_id(i, j);
            // Do what even you need with the queried information
        }
    }
}
```
  This code will loop through all the loobies and respective members on the query result.


<br><br>

---