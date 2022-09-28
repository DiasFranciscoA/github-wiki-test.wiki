<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Leaderboard Entry

  A leaderboard entry is represented by a json formatted string that can be returned by the async callback event of the following functions:

* [steam_download_scores](../wiki#steam_download_scores)
* [steam_download_scores_around_user](../wiki#steam_download_scores_around_user)
* [steam_download_friends_scores](../wiki#steam_download_friends_scores)

  This string can be decoded into a [DS map](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Maps/DS_Maps.htm) (see [json_decode](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_decode.htm), needs to be destroyed afterwards) or into a [struct](https://manual-en.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm) (see [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm), recommended) and will provide the following members.

|Key|Type|Description|
|----|----|----|
|rank|real|The rank of the entry on the specified leaderboard|
|data|string|The base64 encoded string with the data provided when uploading scores using the [steam_upload_score_buffer](../wiki#steam_upload_score_buffer) or <br> [steam_upload_score_buffer_ext](../wiki#steam_upload_score_buffer_ext) functions :eight_pointed_black_star: OPTIONAL|
|score|real|The score attributed to this entry|
|name|string|The display name of the player for this entry|
|userID|int64|The unique user id of the player for this entry|

> **:information_source: NOTE**
>
> If [steam_upload_score_buffer](../wiki#steam_upload_score_buffer) or [steam_upload_score_buffer_ext](../wiki#steam_upload_score_buffer_ext) were used to upload the score, the decoded entry will now have a `&quot;data&quot;` key so you can retrieve the data of the uploaded buffer (see the [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) extended code example for further details). This data will be base64 encoded and so you will need to use the function [buffer_base64_decode](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_base64_decode.htm) on the data before reading from the buffer.


<br><br>

---