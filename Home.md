<div>
<!--<div class="body-scroll" style="top: 150px;">-->
<h1>steam_get_friends_game_info</h1>
<p><span>Returns an array of information about what the current user's Steam friends are playing.</span></p>
<p><span>Equivalent to what can be seen in Steam Friends UI.</span></p>
<p>&nbsp;</p>
<h4>Syntax:</h4>
<p class="code_plain">steam_get_friends_game_info();</p>
<p>&nbsp;</p>
<h4>Returns:</h4>
<p class="code_plain">array of structs</p>
<table>
<colgroup>
<col style="width: 109px;">
<col style="width: 129px;">
<col style="width: 627px;">
</colgroup>
<tbody>
<tr>
<th colspan="3">struct Contents</th>
</tr>
<tr>
<th>Key</th>
<th style="">Type</th>
<th style="">Description</th>
</tr>
<tr>
<td>friendId</td>
<td style="">int64</td>
<td style="">The Steam user id</td>
</tr>
<tr>
<td>gameId</td>
<td style="">real</td>
<td style=""><span>The Steam game id</span></td>
</tr>
<tr>
<td>lobbyId</td>
<td style="">int64</td>
<td style="">The Steam lobby id&nbsp;<span>(if hosting a lobby that is open for friends to join - otherwise <span class="inline">0</span>)</span></td>
</tr>
<tr>
<td>name</td>
<td style="">string</td>
<td style=""><span>The friend's user name</span></td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h4>Example:</h4>
<p class="code hljs language-gml"><span class="hljs-keyword">var</span> info_arr = <span class="hljs-built_in">steam_get_friends_game_info</span>();<br>
<span class="hljs-keyword">var</span> info_num = <span class="hljs-built_in">array_length</span>(info_arr);<br>
<span class="hljs-keyword">var</span> _steam_app_id = <span class="hljs-built_in">steam_get_app_id</span>();<br>
<span class="hljs-keyword">for</span> (<span class="hljs-keyword">var</span> i = <span class="hljs-number">0</span>; i &lt; info_num; i++)<br>
{<br>
&nbsp; &nbsp; <span class="hljs-keyword">var</span> info = info_arr[i];<br>
&nbsp; &nbsp;&nbsp;<span class="hljs-comment">// same game!<br></span>
&nbsp; &nbsp; <span class="hljs-keyword">if</span> (info.gameId == _steam_app_id)<br>
&nbsp; &nbsp; {<br>
&nbsp; &nbsp; &nbsp; &nbsp; <span class="hljs-keyword">var</span> lobby_id = info.lobbyId;<br>
&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<span class="hljs-comment">// has an open lobby!<br></span>
&nbsp; &nbsp; &nbsp; &nbsp; <span class="hljs-keyword">if</span> (lobby_id != <span class="hljs-number">0</span>)<br>
&nbsp; &nbsp; &nbsp; &nbsp; {<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="hljs-keyword">var</span> user_id = info.friendId;<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="hljs-keyword">var</span> name =&nbsp;info.name;<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="hljs-comment">// Use steam_lobby_join_id(lobby_id) to join the lobby when asked<br></span>
&nbsp; &nbsp; &nbsp; &nbsp; }<br>
&nbsp; &nbsp; }<br>
}</p>
<p>The above code will check all you friends to see if anyone of them is playing the same game as you are (<a href="../General/steam_get_app_id.htm">steam_get_app_id</a>) and check if they have an open lobbies and if so we can request to join the lobby they are in using&nbsp;<a href="../Lobbies/Functions/Current/steam_lobby_join_id.htm">steam_lobby_join_id</a>.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<!-- KEYWORDS
steam_stats_ready
-->
<!-- TAGS
steam_stats_ready
-->
</div>