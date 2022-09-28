<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_activate_invite_overlay

  Displays an invitation overlay if currently in a lobby.
  The invitation overlay is much akin to the friends-list overlay, but only shows online friends, and shows an &quot;invite&quot; buttons on each row.

<br>

**Syntax:**

```gml
steam_lobby_activate_invite_overlay();
```

<br>

**Returns:**

```gml
bool
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event (when an invitation is accepted)
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_join_requested"`|
|lobby_id|int64|The lobby unique identifier|
|success|bool|Whether or not the task was successful|
|result|real|The code of the result|

<br>

**Example:**

```gml
steam_lobby_activate_invite_overlay();
```
  The above code will show the Steam invite overlay.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_create

  Starts creating a lobby. Returns whether or not the task was successfully created.
  This is an asynchronous function that will trigger the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

<br>

**Syntax:**

```gml
steam_lobby_create(type, max_members);
```

|Argument|Type|Description|
|----|----|----|
|type|[LobbyType](../wiki/../wiki/Constants#LobbyType)|Constant that indicate the status of the lobby|
|max_members|real|Indicates the maximum allowed number of users in the lobby (including the lobby's creator)|

<br>

**Returns:**

```gml
bool
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_created"`|
|lobby_id|int64|The name of the leaderboard|
|success|real|Whether or not the request was successful|
|result|bool|The status code (descriptions can be found in Steam API documentation)|

<br>

**Example:**

```gml
steam_lobby_create(steam_lobby_type_public, 4);
```
  The above code will create a lobby with a maximum of 4 users. We now add the following into the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) for checking the success of task:

```gml
var type = async_load[? "type"];
if (type == "lobby_created")
{
    if (async_load[? "success"])
        show_debug_message("Lobby created");
    else
        show_debug_message("Failed to create lobby");
}
```
  in the example we are simply outputting the success of the lobby creation task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_chat_message_size

  Return the size of a message

<br>

**Syntax:**

```gml
steam_lobby_get_chat_message_size(message_index)
```

|Argument|Type|Description|
|----|----|----|
|message_index|real|The argument to be passed in|

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
// ... INSIDE A STEAM ASYNC EVENT ...
switch (async[? "event_type"])
{
    case "lobby_chat_message":
        size = steam_lobby_get_chat_message_size(async_load[?"message_index"]);
        break;
}
```
  The code above will get the current message size in bytes.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_chat_message_text

  Return the text of a message.

<br>

**Syntax:**

```gml
steam_lobby_get_chat_message_text(index);
```

|Argument|Type|Description|
|----|----|----|
|index|real|Message index|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
// ... INSIDE A STEAM ASYNC EVENT ...
switch (async[? "event_type"])
{
    case "lobby_chat_message":
        text = steam_lobby_get_chat_message_text(async_load[?"message_index"]);
        break;
}
```
  The code above will get the current message text.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_data

  Returns a lobby field value, as set by [steam_lobby_set_data](#steam_lobby_set_data).

<br>

**Syntax:**

```gml
steam_lobby_get_data(key);
```

|Argument|Type|Description|
|----|----|----|
|key|string|String representation of the data|

<br>

**Returns:**

```gml
string
```

<br>

**Example:**

```gml
var title = steam_lobby_get_data("title");
```
  The code above will return the data of the `title` field of the current value.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_lobby_id

  <section>
    <article>
      Returns the Steam ID of the current lobby.
    </article>
  </section>

<br>

**Syntax:**

```gml
steam_lobby_get_lobby_id();
```

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
var lobby_id = steam_lobby_get_lobby_id()
```
  The code above will get the current lobby id and store it in a variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_member_count

  Returns the number of users in the current lobby (including you).
  If the lobby is not valid, returns 0.

<br>

**Syntax:**

```gml
steam_lobby_get_member_count();
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    var user_id = steam_lobby_get_member_id(i)
    //Do something with the user id
}
```
  The code sample above will get the total number of member in the current lobby and iterate over all of them getting their unique ids, using the [steam_lobby_get_member_id](#steam_lobby_get_member_id)  function.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_member_id

  Returns the user ID of the member at the given index in the current lobby.

<br>

**Syntax:**

```gml
steam_lobby_get_member_id(index);
```

|Argument|Type|Description|
|----|----|----|
|index|real|Position of the member of the lobby to return|

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    var user_id = steam_lobby_get_member_id(i)
    //Do something with the user id
}
```
  The code sample above will iterate over all of the members inside a lobby and get their unique ids.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_owner_id

  Returns the lobby&#39;s owner&#39;s Steam ID. If the lobby is not valid, returns ID 0.

<br>

**Syntax:**

```gml
steam_lobby_get_owner_id();
```

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
var lobby_owner = steam_lobby_get_owner_id()
```
  The code above will return the unique id of the owner of the current lobby.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_is_owner

  Returns whether the local player is the lobby&#39;s owner.

> **:information_source: NOTE**
>
> If the lobby is not valid, returns false.

<br>

**Syntax:**

```gml
steam_lobby_is_owner()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
for (var i = 0; i < steam_lobby_get_member_count(); i++)
{
    if (!steam_lobby_is_owner())
    {
        var user_id = steam_lobby_get_member_id(i)
        steam_lobby_set_owner_id(user_id)
        break;
    }
}
```
  The code example will loop through all the members in a lobby and transfers ownership to the first member that is not the owner.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_join_id

  Starts joining a lobby with the given ID. Returns whether or not the API was correctly initialized.
  This is an asynchronous function that will trigger the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) when the task is finished.

<br>

**Syntax:**

```gml
steam_lobby_join_id(lobby_id);
```

|Argument|Type|Description|
|----|----|----|
|lobby_id|int64|Identifier of the lobby|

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
steam_lobby_join_id(lobbyID)
```
  The code will attempt the join a lobby with a given id, the task callback can be listened to inside the the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) with the folllowing sample code:

```gml
var type = async_load[? "type"];
if (type == "lobby_joined")
{
    var lobby_id = async_load[? "lobby_id"];
    var success = async_load[? "success"];

    // Do something with the data
}

```
  In the example we are simply caching the data into variables.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_leave

  Leaves the current lobby (if any). Does not raise any errors if currently not in a lobby.

> **:information_source: NOTE**
>
> If you are the lobby owner and leave the lobby, Steam transfers lobby ownership to any other available user, so you may need to manually handle ownership transfer using [steam_lobby_set_owner_id](#steam_lobby_set_owner_id) before leaving.

<br>

**Syntax:**

```gml
steam_lobby_leave();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
steam_lobby_leave();
```
  The code sample above will make the user leave the current lobby.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_get_chat_message_data

  Returns the data of a message sent using [steam_lobby_send_chat_message_buffer](#steam_lobby_send_chat_message_buffer). Returns whether or not the buffer was successfully filled with the message data.

<br>

**Syntax:**

```gml
steam_lobby_get_chat_message_data(message_index, buffer);
```

|Argument|Type|Description|
|----|----|----|
|message_index|real|The message unique identifier|
|buffer|buffer ID|The buffer to write the data to|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
chat_message_buf = buffer_create(steam_lobby_max_chat_message_size, buffer_fixed, 1);
steam_lobby_get_chat_message_data(_msg_index, chat_message_buf)
```
  The code above will get the current message data and place it into a buffer (resizing if required and allowed, ie.: **buffer_grow**).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_send_chat_message

  Broadcasts a chat text message to all the users in the lobby.

<br>

**Syntax:**

```gml
steam_lobby_send_chat_message(text);
```

|Argument|Type|Description|
|----|----|----|
|text|string|The string to be sent (up to 4000 characters)|

<br>

**Returns:**

```gml
bool
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_chat_message"`|
|user_id|string|The sender unique identifier|
|message_index|real|The message unique identifier|

<br>

**Example:**

```gml
steam_lobby_send_chat_message("Hello World");
```
  The code will broadcast a text message to all the members in the current lobby, the message can be read using the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) callback:

```gml
var type = async_load[? "type"];
if (type == "lobby_chat_message")
{
    var user_id = async_load[? "user_id"];
    var msg_id = async_load[? "message_index"];

    var user_name = steam_get_user_persona_name_sync(user_id);
    var message = steam_lobby_get_chat_message_text(msg_id);

    // Do something with the data
}

```
  In the example we are simply caching the data into variables notice that use use the function [steam_get_user_persona_name_sync](../wiki/../wiki/../wiki/General#steam_get_user_persona_name_sync) and [steam_lobby_get_chat_message_text](#steam_lobby_get_chat_message_text) to get both the user name and the text inside the message, respectively.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_send_chat_message_buffer

  Broadcasts a chat (text or binary data) message to all the users in the lobby.

<br>

**Syntax:**

```gml
steam_lobby_send_chat_message_buffer(buffer, size);
```

|Argument|Type|Description|
|----|----|----|
|buffer|buffer ID|The buffer to be sent (up to 4 Kilobytes in size)|
|size|real|The amount of byte to be sent (there is no offset).|

<br>

**Returns:**

```gml
bool
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event
```

|Key|Type|Description|
|----|----|----|
|event_type|string|The string value `"lobby_chat_message"`|
|user_id|string|The sender unique identifier|
|entry_type|real|Type of message received.|
|message_index|real|The message unique identifier|
|message_size|real|The size of the message being broadcasted|

<br>

**Example:**

```gml
var buff = buffer_create(256, buffer_fixed, 1);
buffer_write(buff, buffer_string, "This is a buffer!");
steam_lobby_send_chat_message_buffer(buff);
```
  The code will broadcast a message (text or binary data) to all the members in the current lobby, the message can be read using the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) callback:

```gml
var type = async_load[? "type"];
if (type == "lobby_chat_message")
{
    var user_id = async_load[? "user_id"];
    var msg_id = async_load[? "message_index"];

    var user_name = steam_get_user_persona_name_sync(user_id);
    var data = steam_lobby_get_chat_message_data(global.chat_buffer, msg_id);

    // Do something with the data
}

```
  In the example we are simply caching the data into variables notice that use use the function [steam_get_user_persona_name_sync](../wiki/../wiki/../wiki/General#steam_get_user_persona_name_sync) and [steam_lobby_get_chat_message_data](#steam_lobby_send_chat_message-copy) to get both the user name and the data inside the message, respectively.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_set_data

  Changes a lobby&#39;s field. You must be the lobby&#39;s owner to do this. Returns whether or not the data was set.
  Fields can then be used to filter lobbies via matchmaking functions.

> **:information_source: NOTE**
>
> If your value is numeric, convert it to string prior to passing it to the function.

<br>

**Syntax:**

```gml
steam_lobby_set_data(key, value);
```

|Argument|Type|Description|
|----|----|----|
|key|string|The key to set the data for|
|value|string|The value to set|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_set_data("LobbyName","GreatLobby")
```
  The code sample will set the `&quot;LobbyName&quot;` lobby field to the provided value (`&quot;GreatLobby&quot;`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_set_joinable

  Sets whether or not a lobby is join-able by other players. This always defaults to enabled for a new lobby. Returns whether or not the property was set.

> **:information_source: NOTE**
>
> If joining is disabled, then no players can join, even if they are a friend or have been invited.

> **:information_source: NOTE**
>
> Lobbies with joining disabled will not be returned from a lobby search.

<br>

**Syntax:**

```gml
steam_lobby_set_joinable(joinable);
```

|Argument|Type|Description|
|----|----|----|
|joinable|bool|Allow (**true**) or prevent (**false**) users from joining this lobby|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_lobby_set_joinable(false);
```
  The code above will prevent user from joining the current lobby.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_set_owner_id

  If you are a lobby owner, transfers the lobby ownership to the specified player, which must be in this same lobby. Returns whether or not the property was set.

> **:information_source: NOTE**
>
> You need to be the lobby owner in order to use the function.

<br>

**Syntax:**

```gml
steam_lobby_set_owner_id(user_id);
```

|Argument|Type|Description|
|----|----|----|
|user_id|bool|The user to set as owner of the lobby|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
for(var i = 0 ; i < steam_lobby_get_member_count() ; i++)
{
    if(!steam_lobby_is_owner())
    {
        var user_id = steam_lobby_get_member_id(i)
        steam_lobby_set_owner_id(user_id)
        break;
    }
}
```
  The code example will loop through all the members in a lobby and transfers ownership to the first member that is not the owner.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_lobby_set_type

  Changes the lobby&#39;s type. Useful, if you don&#39;t allow mid-session joining, you could have the game make lobbies private on session start (or use [steam_lobby_set_joinable](#steam_lobby_set_joinable)).

> **:information_source: NOTE**
>
> You need to be the lobby owner in order to use the function.

<br>

**Syntax:**

```gml
steam_lobby_set_type(type)
```

|Argument|Type|Description|
|----|----|----|
|type|[LobbyType](../wiki/../wiki/Constants#LobbyType)|The lobby visibility|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
steam_lobby_set_type(steam_lobby_type_private)
```
  The code above will change the lobby joining policy.


<br><br>

---