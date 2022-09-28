<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# LobbyFilterComparisonType

  These constants specify the comparison type when applying a filter to a lobby list request by calling the following functions:

* [steam_lobby_list_add_numerical_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_numerical_filter)
* [steam_lobby_list_add_string_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_string_filter)

|Lobby Filter Comparison Type Constant|Description|
|----|----|
|`steam_lobby_list_filter_eq`|Equal (==).|
|`steam_lobby_list_filter_ne`|Not-equal (!=)|
|`steam_lobby_list_filter_lt`|Less-than (<), only applies to [steam_lobby_list_add_numerical_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_gt`|Greater-than (>), only applies to [steam_lobby_list_add_numerical_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_le`|Less-than-or-equal (<=), only applies to [steam_lobby_list_add_numerical_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_numerical_filter)|
|`steam_lobby_list_filter_ge`|Greater-than-or-equal (>=), only applies to [steam_lobby_list_add_numerical_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_numerical_filter)|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Lobby Filter Distance Mode

  These constants specify the distance mode to be used when applying a filter to a lobby list request by calling the [steam_lobby_list_add_distance_filter](../wiki/Functions/Matchmaking#steam_lobby_list_add_distance_filter) function.

|Constant|Description|
|----|----|
|`steam_lobby_list_distance_filter_close`|Only allows lobbies in same immediate region|
|`steam_lobby_list_distance_filter_default`|Allows lobbies in same or nearby regions (same continent)|
|`steam_lobby_list_distance_filter_far`|Allows lobbies from up to half-way around the globe (nearby continents)|
|`steam_lobby_list_distance_filter_worldwide`|Allows any lobbies. May result in very high latencies, so use with care|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Lobby Type

  These constants specify the type of lobby should be used creating a new lobby using the [steam_lobby_create](../wiki/Functions/Current#steam_lobby_create) function.

|Lobby Type Constant|Description|
|----|----|
|`steam_lobby_type_private`|The lobby can only be joined by invitation|
|`steam_lobby_type_friends_only`|The lobby can be joined by invitation or via friends-list (by opening the user's menu and picking "Join game")|
|`steam_lobby_type_public`|The lobby can be joined by invitation, via friends-list and shows up in the public list (see matchmaking functions)|


<br><br>

---