<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Migration Changes

  During the migration of the Steamworks function library from the base GameMaker runner into this extension, there were some new functions that were added, and others that were slightly changed. This document covers the changes that happened during that migration.

## Changed Functions

  These are the functions that changed:

* [steam_create_leaderboard](../wiki/Modules/Leaderboards#steam_create_leaderboard)

> This function is now asynchronous, meaning it will return an Async request ID that should be used inside a [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) to check when the task is finished.

## New Functions

  These are the new functions that were added to the Steam extension:

* [steam_update](../wiki/Management#steam_update) :warning: REQUIRED
* [steam_is_subscribed](../wiki/Modules/General#steam_is_subscribed)
* [steam_set_warning_message_hook](../wiki/Modules/General#steam_set_warning_message_hook)
* [steam_upload_score_ext](../wiki/Modules/Leaderboards#steam_upload_score_ext)
* [steam_upload_score_buffer_ext](../wiki/Modules/Leaderboards#steam_upload_score_buffer_ext)
* [steam_ugc_delete_item](../wiki/Modules/UGC#steam_ugc_delete_item)


<br><br>

---