<a id="top"></a>
<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_accept_p2p_session

  Accepts a P2P session request from the specified user. Returns whether successful or not.

<br>

**Syntax:**

```gml
steam_net_accept_p2p_session(userID);
```

|Argument|Type|Description|
|----|----|----|
|userID|int64|The User ID of the user that sent the initial packet to us.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (isMyFriend(userID))
{
    steam_net_accept_p2p_session(userID);
}
```
  The code above uses a custom implemented function that will check if a given `userID` is a friend and if it is it will accept the P2P session.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_close_p2p_session

  Closes a P2P session with the specified user. Returns whether successful or not.
  Steam will automatically close sessions after a period of inactivity, but you could also do it manually if you so desired.

<br>

**Syntax:**

```gml
steam_net_close_p2p_session(user_id)
```

|Argument|Type|Description|
|----|----|----|
|user_id|int64|The user ID of the user to close the connection with.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
if (global.chat_closed)
{
     steam_net_close_p2p_session(user_id)
}
```
  The code above check to see if a global variable (`chat_closed`) is true and if so, it will close the P2P session.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_set_auto_accept_p2p_sessions

  Sets whether to auto-accept session requests coming from players in the same lobby. This is enabled by default for convenience. If you disable it, you will need to handle the async event when someone uses the [steam_lobby_join_id](../wiki/../wiki/../wiki/Lobbies/Functions/Current#steam_lobby_join_id) function.

<br>

**Syntax:**

```gml
steam_net_set_auto_accept_p2p_sessions(enable);
```

|Argument|Type|Description|
|----|----|----|
|enable|bool|disable/enable auto accept sessions|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Steam Event (for each request, if disabled)
```

|Key|Type|Description|
|----|----|----|
|type|string|The string value `"lobby_join_requested"`|
|lobby_id|int64|The lobby unique identifier|
|friend_id|int64|The friend unique identifier|

<br>

**Example:**

```gml
steam_net_set_auto_accept_p2p_sessions(false);
```
  The code above will disable the auto accept P2P sessions functionality meaning we  should deal with the requests manually. In order to do so we need to use the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) to catch the callback:

```gml
if (async_load[?"event_type"] == "lobby_join_requested")
{
    steam_net_accept_p2p_session(async_load[?"friend_id"]);
}
```


<br><br>

---